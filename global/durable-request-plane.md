# Durable Request Plane — Reference Architecture

Reference implementation and adoption guide for the durable request plane
ratified by [ADR-045](adr/ADR-045-durable-request-plane.md). StoryLoom is the
proving implementation (storyloom#124/#127/#128/#130/#131/#132, infra#537);
this doc extracts the pattern for any application.

The plane exists to answer one question durably: *an app declared it wants
an artifact; did the artifact ever exist?* Everything in the architecture
serves making that answer survive crashes, cold-starts, and worker churn.

## 1. Anatomy — five layers

```
submit seam ──> [1] LEDGER        desired_outputs row
                     │            {scope, kind, spec, spec_hash, state}
                     ▼
                [2] RECONCILE     schedule-fired sweep (bounded)
                     │            eligible rows -> deterministic workflow ids
                     ▼
                [3] ADMISSION     nanny lease (GPU-bound kinds)
                     │            fencing token, engine cold-start wakeup
                     ▼
                [4] ATTEMPT       kind-dispatched Temporal workflow
                     │            bind -> admission -> work -> persist
                     ▼
                [5] COVERAGE      coverage predicate -> classify
                                  satisfied / incomplete / defer
```

1. **Ledger** (`desired_outputs`): durable intent. CAS-fenced updates
   (`expected_attempt`), backoff via `next_eligible_at`, attempt binding via
   `bind_attempt`. Idempotent on `spec_hash`.
2. **Reconcile sweep**: a Temporal *Schedule* firing a bounded sweep workflow
   (default 60s, `SKIP` overlap). Lists eligible rows, starts one attempt
   workflow per row on a deterministic workflow id; `AlreadyStarted` counts
   as `live`, not failure.
3. **Admission**: `nanny_admission_activity` acquires a real lease — the
   fencing token is the GPU-use authority for the engine call, and the
   lease *wakes cold-started engines* (`ready` via `ENDPOINT_VERIFIED`).
4. **Attempt workflow**: one bounded run per attempt —
   `bind → admission → work → persist(evidence) → coverage → classify`.
   Failure writeback: a run dying before classify calls
   `record_attempt_lost` (fenced `attempting→desired` + backoff).
5. **Coverage + classify**: the predicate is three-valued —
   `satisfied: True|False|None`. `None` records
   `coverage_observation_failure` + defer; never coerced to False.

### Eligibility & reaping

Eligible = `state IN ('desired','attempting')`, `next_eligible_at` past,
AND (`current_attempt_id IS NULL` OR `state='desired'` OR `state='attempting'
AND updated_at < now − ATTEMPT_STALE_S`). The stale clause (default 900s)
is the reaper: a dead run's row re-qualifies; a live run dedupes on its
workflow id.

## 2. The four-obligation contract

| Obligation | Shape | Failure it prevents |
|---|---|---|
| Spec shape | JSON pinned at declare-time | Upstream mutation changing attempted work mid-flight |
| Output kind | Registered dispatch key | Undispatched rows; unmapped-kind sweep noise |
| Work activity | Returns `{'produced_id', 'job_id'}`; annotation declares dict | Coverage blindness (defect #5); result-decode freeze (defect #6) |
| Coverage predicate | Three-valued probe over `evidence.produced_id` → spec → scope | Perpetual defer + re-generation churn |

The work activity creates its own `generation_jobs` row from the *pinned
spec* — job-id correlation preserved, spec never recomputed from mutable
state. Its internal `bind_attempt` re-binds `current_attempt_id` onto the
job id under CAS (attempt_number increments; this is normal).

## 3. Adoption tiers

See ADR-045 §2.2. The ladder exists so adoption is incremental: T0 is one
idempotent write; T4 is full durable completion. **"Free" ends at T3** —
governed admission requires the app's engine registered in the nanny
`SERVICE_ENDPOINTS` with a verifiable probe. That failure is silent
(`ready` unreachable, attempts burn readiness deadlines), which is why it
is a checklist gate, not a warning.

**Governed engine deployment shape.** A T3 engine's deployment should be
Flux-declared *and* carry `kustomize.toolkit.fluxcd.io/reconcile: disabled`
so the nanny owns the scale subresource — Git owns what the engine *is*,
the nanny owns whether it's *on* (verified pattern:
`shared-infra/ollama`, cold-started 0→1 on lease and TTL'd back to 0).
Do not "fix" the disabled reconcile back on — re-enabling makes Flux and
the nanny fight over the replica count on every reconcile tick.

## 4. Onboarding checklist

1. [ ] Add `create_desired_output` at the submit seam — idempotent on
      `spec_hash` (safe to re-declare, safe under client retries). **T0.**
2. [ ] Register the output kind in the kind→queue dispatch table. **T1.**
3. [ ] Implement the work activity — returns `{'produced_id','job_id'}`,
      annotation `-> Optional[dict]` (temporalio decodes results against
      the declared hint). **T2.**
4. [ ] GPU-bound only: wire `nanny_admission_activity`; **verify the engine
      is in the nanny `SERVICE_ENDPOINTS` and its probe verifies** —
      `lease.ready == True` on a live flight, not a code read. **T3.**
5. [ ] Write the coverage predicate probing `evidence.produced_id` first.
      **T4.**
6. [ ] Deploy the consumer: worker deployment polling the kind's task queue
      (`infra#537` `temporal-worker.yaml` is the template — same image as
      the API, `maxSurge: 0`, 630s drain, declared egress to
      temporal/db/object-store/engine).
7. [ ] Flip flags in order: `TEMPORAL_SCHEDULER` → `<KIND>` dispatch flags.
      Each flip is an env on the API deployment (pod roll); every flag has
      in-process fallback so a failed dispatch cannot strand a submit.

## 5. Defect lessons (inherited by adopters)

| # | Defect | Lesson baked into the contract |
|---|---|---|
| 1 | Declared queue, no consumer (`dead_egress`) | Consumer deployment is part of onboarding, step 6 — not an afterthought |
| 2 | 409-dedupe never set `owns_lease` → `serialization_loser` | Dedupe-hit on a unique-per-attempt idempotency key *is* ownership proof |
| 3 | Engine missing from `SERVICE_ENDPOINTS` → `ready` unreachable | T3 gate: verify `ready` flips on a live lease |
| 4 | No stale-attempt reaper → `attempting` row stranded forever | `ATTEMPT_STALE_S` re-qualification + failure writeback both exist — use them, don't rebuild |
| 5 | Scope↔artifact binding gap → coverage blind | Coverage probes `evidence.produced_id` first; scope is the fallback |
| 6 | `-> None` annotation on dict-returning activity → decode freeze | Declare the real return type; temporalio validates payloads against it |

## 6. Verifying adoption

Adoption is a claim the governance loop can check (see ADR-045 §2.4):
declared kind without coverage predicate; `attempting` rows stale beyond
`ATTEMPT_STALE_S` with no workflow history; declared queue with no poller;
GPU kind whose engine isn't probe-verified; `evidence_ref` missing produced
identity after a completed work activity. A tier claim that fails its check
is a breach.

## 7. Open questions (ratification queue)

- **Coverage-defer latency**: `coverage_observation_failure` keeps
  `state='attempting'`, so the row re-qualifies on the 900s stale clause,
  not its own `next_eligible_at` (300s) — effective defer is 15min not 5.
- **Probe-only attempts**: coverage re-dispatch runs a *new generation*,
  not a re-probe. Fine while coverage-miss is exceptional; if read-model
  lag makes it common, a probe-only attempt type avoids burning GPU
  admission cycles on duplicate generations.
- **Ledger store**: `foundry_vault.db` lives on an NFS RWX mount shared by
  API + worker pods — WAL + 15s busy timeout holds at current write rates;
  watch `database is locked` under heavier adoption before onboarding more
  writers.
- **Commit-mode coverage**: predicates reading external graphs (e.g. Neo4j)
  defer until creds are wired — harmless while no commit-mode rows exist.
