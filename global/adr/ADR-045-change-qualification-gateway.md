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
    status           text,          -- CANDIDATE | STANDARD | DEMOTED | COOLDOWN
    profile          text,          -- fast_time_back | low_surprise
    cooldown_until   timestamptz,
    reentry_owner    text,
    PRIMARY KEY (template_id, version)
);
governance.change_runs (
    run_id, template_id, version, started_at, finished_at,
    outcome              text,      -- clean | failed | demoted_mid_run
    mttr_min             numeric,
    evidence_ref         text       -- artifact path / run URL — required
);
governance.demotions (
    template_id, version, demoted_at, trigger, root_cause,
    rollback_executed bool, cooldown_days, fix_and_check_added text
);
```

Ownership: `governance_migrator` (DDL), `governance_api` (DML) — roles that
already exist. Agents get no direct grants; the API is the only write path.

### 2.2 API surface (behind the gateway)

Three endpoints, all authenticated and audit-logged:

| Endpoint | Purpose |
|---|---|
| `POST /v1/change/precheck` | `{template_id, version, context}` → `STANDARD` / `CANDIDATE(hitl)` / `BLOCKED(reason, reentry_owner, cooldown_until)` |
| `POST /v1/change/record-run` | Append a run outcome + evidence ref; may trigger auto-demotion |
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
| Running Hot (incident/rotation active — queried at decision time, not cached) | `CANDIDATE` — HITL token required regardless of score |
| Run-evidence unreadable / count unavailable | `BLOCKED` — never default to zero failures |
| Score ≥ profile threshold AND clean-run floor met AND no overrides | `STANDARD` |

`CANDIDATE` decisions carry a `hitl_token` issuance path; `BLOCKED` carries
the machine-readable reason vocabulary per ADR-044.

### 2.5 Reuse as the SPC evidence gate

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
- Adoption is behavioral: agents must call `change.precheck` — enforcement
  depends on the MCP surface being the *only* convenient path, and on
  templates existing for the ops we actually run. A template-less change is
  `BLOCKED`, which is correct but will feel like friction until coverage
  grows.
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
   change whose cooldown expired — as the conformance test.

## 6. Open questions

- Where does Running-Hot state live — a dedicated flag the incident process
  sets, or derived from Grafana alert state at query time? (Prefer explicit
  flag: incident state shouldn't be inferable only by alert silence.)
- HITL token issuer: piggyback on the existing session/auth plane or a
  dedicated approval action? Needs the governance_api owner's input.
- Should `change.record` be called by the *executing* agent (self-report,
  gameable) or by an independent runner that verifies evidence before
  counting a run as clean? The rubric's "No complaints only is not
  verification" rule pushes toward evidence-verified counting.
