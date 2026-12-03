# ADR-045: Durable Request Plane — Declared Intent over Imperative Dispatch

* **Status**: Proposed
* **Date**: 2026-12-03
* **Decides**: How applications request work that must complete *eventually and observably* — long-running, GPU-bound, or crash-survivable tasks — and the contract such applications must fulfill
* **Related**: ADR-020 (GPU Resource Arbitration — the nanny lease is this plane's admission mechanism), ADR-031 (Change Impact and Stakeholder Governance), ADR-044 (Boundary Error Contracts — `capacity_deferral`/`coverage_observation_failure` are boundary facts, not retry booleans), ADR-014 (Ingestion Gateway)

---

## 1. Context & Problem Statement

Any application that submits work outliving the request — model generation,
GPU-bound rendering, multi-stage ingest — faces the same failure set:
imperative dispatch strands work. `submit → create_job → process exits` means
a crash mid-run, a cold-started engine, or a lost worker leaves intent
unrecorded and unrecoverable; every app that hits this re-implements retries,
admission, and completion detection badly, or not at all.

The concrete instance: StoryLoom ingest submits wrote a job row and hoped a
consumer existed; the `storyloom-ingestion` Temporal queue was declared but
unconsumed (a `dead_egress` finding), avatar submits bypassed nanny admission
entirely (`GPU_NANNY_BYPASS_SD`), and nothing observed whether the produced
artifact ever materialized.

Over November–December 2026 a durable-completion plane was built and flown
for StoryLoom (storyloom#124, #127, #128, #130, #131, #132; infra#537).
Two live flights validated it end-to-end, surfacing six real defects —
each fixed in code, each now a lesson new adopters inherit rather than
rediscover. The mechanism works; the question this ADR decides is whether
it is **the** reference architecture other applications adopt.

## 2. Decision

The **durable request plane** is the reference architecture for any request
whose completion must survive process crashes, engine cold-starts, and worker
churn. Applications do not adopt Temporal machinery — they **declare intent**
and fulfill four obligations; everything downstream is shared substrate.

### 2.1 The public contract is one write plus four obligations

The plane's public surface is a single durable write at the submit seam: a
`desired_outputs` row pinning `{scope_id, output_kind, spec, spec_hash}`.
The row must be **idempotent on `spec_hash`** — the same intent re-declared
resolves to the same row, which is what makes the write safe to place at
submit seams (and safe under client retries).

The app-side obligations:

1. **A spec shape** — JSON, pinned at declare-time; the plane recomputes
   `spec_hash` over it so the attempted work is the *declared* work, never a
   re-read of mutable upstream state.
2. **An output kind** — the dispatch key mapping the row to a task queue
   (`story_chapters`, `avatar`, the adopting app's kind).
3. **A work activity** — produces the artifact; **returns the produced
   artifact's identity** (`{'produced_id', 'job_id'}`). The return annotation
   must declare the dict type: temporalio decodes activity results against
   the declared hint, and a `-> None` annotation on a dict-returning activity
   fails every workflow task on result decode (defect #6).
4. **A coverage predicate** — answers "how would the ledger observe this
   artifact exists?" against the evidence chain — `evidence.produced_id`
   first, never just the declare-time scope (defect #5: scope and produced
   identity are different keys).

### 2.2 Adoption is a maturity ladder, not a flag day

Each tier is independently valuable, flag-gated, and checkable. An app may
hold at any tier; T0 alone is worthwhile telemetry.

| Tier | Adoption step | What the app gets |
|---|---|---|
| **T0 Declare** | `create_desired_output` at the submit seam | Durable intent; backlog visible; zero behavioral change |
| **T1 Reconcile** | Kind registered; sweep sees the row | Eligibility + backoff bookkeeping, still no dispatch |
| **T2 Dispatch** | Work activity + kind→queue mapping | Bounded attempts, deduped workflow ids, in-process fallback preserved |
| **T3 Governed** | `nanny_admission_activity` wired for GPU-bound kinds | Nanny lease with fencing token; engine cold-start wakeup |
| **T4 Durable** | Coverage predicate + classify wired | Completion survives crashes; `satisfied` is evidence-bound |

"Declare intent, get governance free" is true at T0–T2 and stops at T3's
doorstep: governed admission obligates the app to have its engine registered
in the nanny's `SERVICE_ENDPOINTS` with a verifiable probe — otherwise
`ready` is *silently unreachable* and every attempt burns a readiness
deadline (defect #3: ollama's `ENDPOINT_VERIFIED` was unreachable for a
month; found only because the plane actually tried to lease). The T3
checklist gate exists precisely because this failure is silent.

### 2.3 Failure and deferral are boundary facts

Ledger outcomes follow ADR-044: `capacity_deferral`,
`coverage_observation_failure`, `attempt_lost:<ExcType>` are recorded facts
the consumer (the sweep, the ledger, an operator) maps to policy — the
plane does not emit a bare `retryable` boolean. Attempt loss is fenced:
`record_attempt_lost` transitions `attempting→desired` under CAS so a stale
worker cannot overwrite a successor's state; a crashed run's re-dispatch
dedupes on the deterministic workflow id (`WorkflowAlreadyStartedError` is
counted as `live`, not an error).

### 2.4 Verifying adoption

Declare→verify applies to the plane itself. Adoption claims are checkable
predicates, intended as `durable_plane` registry fields + checks in the
governance loop:

- **Declared kind, no coverage predicate** — rows will churn forever
  (coverage can never classify them).
- **`attempting` rows older than N with no workflow history** — the
  reaper should have reclaimed them; its absence is a defect signal.
- **Declared task queue, no polling worker** — the `dead_egress` shape that
  motivated the plane; applies per-app per-queue.
- **GPU-bound kind, engine absent from `SERVICE_ENDPOINTS`** — defect #3
  generalized: `ready` unreachable by construction.
- **`evidence_ref` lacking produced identity post-work** — defect #5's
  signature; coverage will defer indefinitely.

These belong in the ratification: a tier claim that fails its check is a
breach, not a note.

## 3. Consequences

- New and existing apps gain eventual-completion semantics by writing one
  row — retries, cold-start handling, governed admission, and crash-survival
  are inherited, not built.
- The contract's smallness is the feature: four obligations, all testable
  in-pod without cluster access (the storyloom suite runs 52 checks this
  way).
- GPU-bound adoption carries a real gate (T3): engine registration and
  endpoint verifiability are prerequisites, not options.
- A coverage-deferred row re-dispatches a **new generation**, not a
  re-probe — there is no probe-only attempt type (known semantic item, see
  the reference doc's open questions).
- The substrate cost is real per app family: a worker deployment polling
  the kind's task queue(s) (infra#537 is the template), egress rules for
  temporal/db/object-store/engine boundaries, flag envs on the API.
- The flag convention `<APP>_TEMPORAL_<KIND>` keeps each adoption
  off-by-default with in-process fallback — no flag flip can strand a
  submit.

## 4. Alternatives Considered

- **Per-app bespoke retry loops (status quo)** — what produced stranded
  submits, bypassed admission, and unobservable completion; rejected —
  every app pays the correctness cost individually and most get it wrong.
- **Generic job queue without an intent ledger** — queues carry work, not
  intent; a lost message loses the request entirely. The ledger's value is
  that *intent is durable before work starts*, which is what makes the
  reaper and the sweep safe.
- **Resident signal-driven workflows** — the pre-A4 design: a resident
  reconcile workflow holding state, signaled on each submit. Rejected for
  bounded schedule-fired sweeps — a resident run accumulates history, its
  failure mode is subtler than a missed sweep, and `SKIP` overlap gives
  bounded sweeps the same dedupe guarantee trivially.
- **Signal the attempt workflow directly** — signals are not durable
  intent; a signal to a closed run is lost. The ledger row is the durable
  record; the workflow is a disposable executor of it.

## 5. Evidence & References

- **Two live flights** (2026-12-03): flight 1 — real nanny lease with
  fencing token, ollama cold-start 0→1, `ENDPOINT_VERIFIED`, real chapters
  generated and saved; four defects surfaced. Flight 2 — full loop on the
  fixed image: sweep → lease READY in 3.14s → work → evidence-bound
  coverage → `satisfied`.
- **Six defects found and fixed in code**: (1) `dead_egress` unconsumed
  queue — the motivating finding; (2) 409-dedupe never setting
  `owns_lease` → `serialization_loser` retry loop — resolved by dedupe-hit
  = ownership-by-construction (storyloom#130); (3) ollama absent from
  nanny `SERVICE_ENDPOINTS` → `ready` unreachable (application#357);
  (4) no stale-attempt reaper → dead workflow strands `attempting` row
  forever (storyloom#131); (5) scope↔produced-artifact binding gap →
  coverage could never observe the artifact (storyloom#131); (6) activity
  return-type annotation → result-decode failure on every completion
  (storyloom#132).
- **Replay-heal**: defect #6 froze a workflow mid-run on a draining pod
  executing old code; after the fix rolled, the frozen run resumed under
  new code — persist → evidence-bound coverage → classify → `satisfied`.
  Wrong-code execution → deterministic fence → clean recovery under fixed
  code; the durability argument in one incident.
- Worker deployment template: infrastructure#537 (`temporal-worker.yaml`);
  schedule/flag wiring: infrastructure#538, #539.
- Reference documentation: `global/durable-request-plane.md` (anatomy,
  contract, checklist, defect lessons).
