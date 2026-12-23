# ADR-045: Change Qualification Gateway — Candidate→Standard Rubric as a Fail-Closed Decision Service

* **Status**: Proposed
* **Date**: 2026-12-23
* **Decides**: How the candidate→standard change rubric becomes an operational gate — a queryable decision service behind an API gateway, surfaced to agents as MCP tools, deny-by-default on any lookup failure, reusable as the evidence gate for statistical process control governance
* **Related**: ADR-028 (Service Delivery and Break-Glass Recovery), ADR-030 (MCP Infrastructure Layer), ADR-031 (Change Impact and Stakeholder Governance), ADR-037 (Credential Rotation Lifecycle), ADR-038 (Credential Discovery and Enrollment), ADR-044 (Boundary Error Contracts)

---

## 1. Context & Problem Statement

Two 2026-12-23 events exposed the same missing control:

- **Playlist endpoint 500s**: per-user `user_ran.playlists` tables were seeded
  via `psql -U postgres` (superuser) while the backend connects as
  `cortex_db_admin_r16023_r95347` (a rotating login). The app role had no
  grants; `/api/playlists` 500'd and the frontend hid the feature silently.
  `pg_default_acl` is empty cluster-wide, so *every* out-of-band DDL repeats
  this failure class.
- **Superuser-attributed agent writes**: the same session performed seeds,
  restores, and grants as `postgres` — indistinguishable from system ops,
  unbounded in blast radius. A prior fix granted `lyrics_json_snapshots`
  access to the *rotating login* `cortex_db_admin_r16023_r95347` rather than
  the stable group `cortex_db_admin`; that grant dies at the next credential
  rotation and will reproduce the outage.

Today there is no shared definition of which changes are "standard" (safe to
run unattended) versus "normal" (require review). Agents and humans alike
operate on judgment, and the judgment isn't auditable.

A working rubric already exists in spreadsheet form
(`candidate_to_standard_rubric-v3.xlsx`): weighted scoring across Rollback
Speed & Recovery (35), Blast-Radius & Containment (25), Outcome & Capability
Integrity (25), and Run-Count Confidence (15); promotion profiles
(Fast Time-Back ≥80 + 10 clean runs; Low-Surprise ≥90 + 30); a "Running Hot"
override forcing HITL during incidents/rotation; and a demotion log with
time-boxed cooldowns, re-entry owners, and version linkage. It encodes real
incidents — the 16-second word-timings demotion, the registry hollow-stub
restore, the rotating-login grant failure — but it cannot *gate* anything:
it's a document, not a decision surface.

## 2. Decision

Adopt a **Change Qualification Gateway**: the rubric becomes a deny-by-default
decision service behind the API gateway, exposed to agents via the ADR-030
MCP layer. The only path to unattended change execution is through the gate.

### 2.1 Data model (Postgres, `governance` schema)

```sql
governance.change_templates (
    template_id      text,          -- e.g. word-timings-backfill
    version          int,
    rubric_inputs    jsonb,         -- tier selections → deterministic score
    computed_score   int,
    hard_pregates    text[],        -- alters_permissions | overwrites_manual_edits → permanently CANDIDATE
    status           text,          -- CANDIDATE | STANDARD | DEMOTED | COOLDOWN
    profile          text,          -- fast_time_back | low_surprise
    cooldown_until   timestamptz,
    reentry_owner    text,
    PRIMARY KEY (template_id, version)
);
governance.change_runs (
    run_id, template_id, version, started_at, finished_at,
    outcome              text,      -- attested_clean | attested_failed | verified_clean | verified_failed | demoted_mid_run
    attested_by          text,      -- executing agent/runner identity
    verified_by          text,      -- independent checker identity (null = unverified)
    mttr_min             numeric,
    evidence_ref         text       -- functional-check artifact — required for verified_*
);
governance.demotions (
    template_id, version, demoted_at, trigger, root_cause,
    rollback_executed bool, cooldown_days, fix_and_check_added text,
    precheck_snapshot    jsonb,       -- rubric_inputs, computed_score, running_hot, context at decision time
    just_culture_class   text,        -- human_error | at_risk_behavior | reckless_behavior
    systemic_pressure    text,        -- e.g. missing template coverage, friction, unverified evidence path
    reentry_signed_by    text,        -- reentry_owner sign-off before status leaves COOLDOWN/DEMOTED
    reentry_signed_at    timestamptz
);
governance.running_hot (
    flag_id, set_by, set_at, reason, cleared_at  -- cleared_at null = active
);
```

Ownership: `governance_migrator` (DDL), `governance_api` (DML) — roles that
already exist. Agents get no direct grants; the API is the only write path.

### 2.2 API surface (behind the gateway)

Three endpoints, all authenticated and audit-logged:

| Endpoint | Purpose |
|---|---|
| `POST /v1/change/precheck` | `{template_id, version, parameters_hash, context}` → `STANDARD` / `CANDIDATE(hitl)` / `BLOCKED(reason, reentry_owner, cooldown_until)` — binds the decision to the parameter set (§2.5) |
| `POST /v1/change/record-run` | Append a run outcome + evidence ref; `verified_*` outcomes require independently resolvable evidence (§2.6); may trigger auto-demotion |
| `POST /v1/change/demote` | Force demotion with trigger + root cause; sets cooldown |

Scoring is computed from `rubric_inputs` at template registration — the
service evaluates tier *selections* against the published weights; it does
not accept asserted scores.

### 2.3 MCP tool surface

Per ADR-030 Tier 2, a `change-governance` MCP server wraps the API:

| Tool | Maps to | Agent-facing contract |
|---|---|---|
| `change.precheck` | `/precheck` | Call **before** executing any mutating change; the returned decision is binding |
| `change.record` | `/record-run` | Call **after** each run with outcome + evidence ref |
| `change.demote` | `/demote` | Call on late-discovered problems; starts the cooldown clock |
| `change.status` | read endpoint | Inspect a template's standing before proposing work |

### 2.4 Fail-closed contract

Every evaluation failure resolves to `BLOCKED`, never a default "allow":

| Condition | Decision |
|---|---|
| Gateway or API unreachable / timeout | `BLOCKED` |
| Unknown template ID or version | `BLOCKED` — unrated changes are not standard |
| Version mismatch vs registered | `BLOCKED` — qualification is per-version; a modified script is a new version |
| Template in cooldown | `BLOCKED` + `cooldown_until` + `reentry_owner` |
| Running Hot flag set (queried at decision time, not cached) | `CANDIDATE` — HITL token required regardless of score |
| Run-evidence unreadable / count unavailable | `BLOCKED` — never default to zero failures |
| Hard pre-gate flags on the template (`alters_permissions`, `overwrites_manual_edits`) | `CANDIDATE` **permanently** — always-HITL; cannot promote to `STANDARD` regardless of score or run count (the `bulk-role-permission-update` archetype) |
| Score ≥ profile threshold AND verified clean-run floor met AND no overrides | `STANDARD` |

`CANDIDATE` decisions carry a `hitl_token` issuance path; `BLOCKED` carries
the machine-readable reason vocabulary per ADR-044.

**Running-Hot flag ownership.** `governance.running_hot` is an explicit flag
row (set_by, set_at, reason, cleared_at), never inferred from alert silence.
The incident process (declared by the on-call Platform Team member) sets and
clears it; the `credential-rotation-worker` sets it automatically for the
duration of every rotation window, and the DR-declaration path sets it for
DR events. It may be asserted but never ignored — no self-clearing on the
setter's behalf other than the owning process.

**HITL token issuer.** `hitl_token` is issued by the existing app
session/auth plane — a human approval through the authenticated UI mints a
short-lived, single-use, template-scoped token recorded against the
precheck decision. No separate approval service in this rollout.

### 2.5 Runner isolation and credential containment

The gate answers *may this run*; a **runner** answers *who may run it*.
Target model: agents submit `(template_id, version, parameters)` to a
runner service that alone holds the change-execution write credential, is
not a member of any template-administration role, and cannot modify
templates, rubric weights, or the run record. Agents hold no direct DB
write credentials for gated surfaces.

This rollout ships the decision gate (§2.1–2.4) with the runner contract as
part of the API surface: `precheck` accepts and binds a `parameters` hash so
a future runner can only execute what was decided on. **Closing the
`kubectl exec` / superuser bypass — revoking agent superuser access,
scoping `kubectl exec`, and moving execution behind the runner — is an
explicit follow-on dependency, tracked as the enforcement completion
criterion.** Until it lands, the gate is behavioral: this ADR is honest
that precheck-first adoption is required but not yet mechanically enforced.

### 2.6 Independent evidence verification

The "no complaints ≠ verification" rule is enforced structurally:
`change_runs.outcome` splits into **`attested`** (the executing agent's
self-report — recorded for audit, never counts toward STANDARD) and
**`verified`** (runner/independent check against actual downstream state —
the only value that increments clean-run counts). `record-run` rejects
`verified` submissions lacking an `evidence_ref` that resolves to a
functional-check artifact (timing drift measurement, restored-readback hash,
grant-effective probe — not exit code 0).

### 2.7 Reuse as the SPC evidence gate

The service is intentionally generic: **evidence in → threshold evaluation →
decision + audit ref out**. The change rubric is the first policy plugged in.
The same substrate serves statistical-process-control governance:

- `change_runs.outcome` per template → **p-chart**; the "Max Fail @95% Conf"
  rubric column is already a binomial upper bound — an out-of-limit signal
  is an automatic demotion trigger
- `change_runs.mttr_min` vs declared RTO → **XmR chart**; MTTR excursions
  beyond control limits demote even when individual runs "succeed"
- Cooldown state → OCAP (out-of-control action plan) analogue: bounded pause,
  named re-entry owner, functional re-verification required

New policy families (backup verification, rotation health, data-quality
gates) register as new template namespaces against the same run/demotion
machinery rather than new services.

### 2.8 Demotion Review & Re-Entry Protocol (Just Culture & Local Rationality)

Demotion starts a time-boxed cooldown owned by `reentry_owner` (§2.1, §2.7).
Re-entry is a systemic design review, not a blame exercise: roughly 94% of
organizational problems belong to the system (tools, processes, incentives)
rather than individual actors. Before clearing a template's cooldown or
promoting a new version (v1 → v2), the `reentry_owner` completes the
following checklist:

#### 1. Reconstruct Local Rationality (No Hindsight Bias)

Before judging the outcome, inspect the decision from *inside* the
execution context at the time:

- **Inspect `precheck_snapshot` & `change_runs`:** What `rubric_inputs`,
  `computed_score`, `parameters_hash`, context, and `governance.running_hot`
  state were visible when `change.precheck` ran?
- **Review `attested_by` vs. `verified_by` & `evidence_ref`:** What signals
  did the executing agent/runner see that made the action look clean or
  safe at the time?
- **Answer the systemic question:** *"How did our system allow this to
  fail?"* rather than *"Who failed?"*

#### 2. Classify Under Just Culture & Apply the Matching Systemic Fix

Record `just_culture_class` on `governance.demotions` and ensure
`fix_and_check_added` addresses the system condition:

- **Human Error** *(inadvertent slip, lapse, or mistake while trying to do
  the right thing)* → **Fix the System:** Add guardrails, tighten
  `rubric_inputs` / blast-radius caps, or clarify the template parameters so
  the next run cannot make the same slip.
- **At-Risk Behavior** *(shortcut taken because the system subtly rewarded
  it — e.g., missing template coverage or friction pushing toward
  psql/kubectl exec)* → **Remove the Pressure:** Identify why the shortcut
  made sense at the time, expand template coverage or runner ergonomics,
  and close the bypass path.
- **Reckless Behavior** *(consciously disregarding a substantial,
  unjustifiable risk — e.g., bypassing the isolated runner or tampering
  with templates/run records)* → **Sanction & Enforce:** Apply hard blocks,
  revoke credentials, and confirm `alters_permissions` /
  `overwrites_manual_edits` remain permanently `CANDIDATE`.

#### 3. Verify Anti-Theater & Re-Entry Gate

- **Functional check added:** Confirm `fix_and_check_added` includes an
  independently verifiable `evidence_ref` (not "no complaints" or exit code
  0) so defects cannot be swallowed quietly.
- **Version bump & sign-off:** Confirm whether the fix requires a new
  template version (v1 → v2, resetting clean-run counts) and record
  `reentry_signed_by` / `reentry_signed_at` before lifting the gate.

*(Note: `precheck_snapshot` captures the `POST /v1/change/precheck` context
and `governance.running_hot` state at execution time — populated by the
service from the stored precheck record, never caller-supplied, per the
same "computed, not asserted" rule as scoring — while `change_runs`
already preserves `attested_by`, `verified_by`, and `evidence_ref`.)*

## 3. Consequences

**Positive**
- Unattended agent changes become *proven* rather than *asserted*: STANDARD
  is earned through recorded clean runs, and lost through recorded failures.
- Agent actions become attributable: the audit log names template, version,
  decision, and evidence — replacing today's `postgres`-attributed writes.
- The rotating-login grant failure class gets a structural home: a
  `rotation-snapshot-grant` template whose qualification *requires* grants on
  the stable group.
- Demotion history is preserved and linked (v1 → v2), matching the existing
  spreadsheet's semantics exactly — the rubric is the seed data, not a
  rewrite.

**Negative / costs**
- New service + schema + MCP server to operate; the gateway adds a hop to
  every gated change.
- Adoption is behavioral until the §2.5 follow-on lands: agents must call
  `change.precheck`, and nothing yet stops a `kubectl exec` / superuser
  path around the gate. A template-less change is `BLOCKED`, which is
  correct but will feel like friction until template coverage grows.
- SPC chart computation (p-chart/XmR limits) is deferred to a follow-on —
  this ADR delivers the evidence substrate and the gate, not the analytics.

## 4. Alternatives considered

| Option | Rejected because |
|---|---|
| Keep rubric as a spreadsheet | A document can't fail closed; nothing forces a lookup before execution |
| Enforce via git/PR policy only | Doesn't cover runtime ops (seeds, grants, restores) that never touch a repo |
| Agent-side rule file ("always check first") | Prompt-level policy is not a control; no audit trail, no binding decision |
| Per-user DB roles for separation | Solves a different problem; doesn't produce the run-history evidence that qualifies a change |

## 5. Rollout

1. Reserve this ADR's row in `DECISION_LOG.md` (done in this PR).
2. Create `governance` schema + tables under `governance_migrator`;
   grants to `governance_api` — **granted to the group, not a login**, per
   the lesson that motivated this ADR.
3. Implement the FastAPI service behind the gateway; deny-by-default
   middleware; seed the four rubric templates + three demotion events
   verbatim from `candidate_to_standard_rubric-v3.xlsx`.
4. Ship the `change-governance` MCP server; register in
   `.devin/mcp_config.json` (shared, non-secret config) per ADR-030.
5. First gated change: re-run the `lyrics_json_snapshots` grant fix through
   `change.precheck` under template `rotation-snapshot-grant-v1` — the very
   change whose cooldown expired — as the conformance test. **Expected
   outcome is explicitly `BLOCKED` or `CANDIDATE`**: in the seed data the
   template is `Ready for Re-Review` — cooldown expired, not re-promoted —
   and must remain gated until `reentry_owner` (Database Admin Lead)
   completes re-review and signs off re-entry. A `STANDARD` decision here
   is a conformance failure, not a shortcut.
6. Follow-on (enforcement completion criterion, §2.5): revoke agent
   superuser/`kubectl exec` DB paths; move gated execution behind the
   runner holding the sole write credential.

## 6. Resolved during review

- **Running-Hot flag source (Q1, resolved)** — explicit
  `governance.running_hot` flag, §2.4: set/cleared by the incident process;
  auto-set by `credential-rotation-worker` for rotation windows and by the
  DR-declaration path for DR events. Never inferred from alert silence.
- **HITL token issuer (Q2, resolved)** — the existing app session/auth
  plane mints short-lived, single-use, template-scoped tokens on human
  approval, §2.4. No separate approval service in this rollout.
- **Self-reported outcomes (Q3, resolved)** — §2.6: `attested` outcomes are
  audit-only; only independently `verified` outcomes with a resolvable
  functional-check `evidence_ref` increment clean-run counts.
- **Hard pre-gates (resolved)** — §2.4: `alters_permissions` /
  `overwrites_manual_edits` templates are permanently `CANDIDATE`
  (always-HITL), score-independent.

## 7. Open questions

- Evidence-verifier mechanics: which component performs the independent
  check for each template family (per-template verifier plugins vs. a
  generic probe DSL), and who owns writing them.
- Whether demotion-trigger evaluation (SPC limit breaches, §2.7) runs
  inline in `record-run` or as a scheduled sweep.
