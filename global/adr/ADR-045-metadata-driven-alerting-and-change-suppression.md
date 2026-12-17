# ADR-045: Metadata-Driven Alerting, CMDB-Governed Routing, and Attested Change Suppression

## Status

**Draft (Proposed)** — 2026-12-07 (Draft PR for governance review; `DECISION_LOG.md` reservation per `ADR_NUMBERING.md`; Open Decisions §10 explicitly tracked for future stages)

## Metadata

- **Category:** Observability / Governance
- **Author:** Platform Architecture & Governance
- **Extends / Binds To:**
  - `ADR-028` — Service Delivery and Break-Glass Recovery Framework
  - `ADR-029` — Continuous DR Runbook Graph and Automated Recertification
  - `ADR-031` — Change Impact Analysis, Stakeholder Resolution, and RASCI Governance Framework
  - `ADR-032` — Federated Governance & Multi-Plane Evidence Architecture
  - `ADR-036` — Temporal Integration Standard — Cross-App Durable Orchestration
  - `ADR-039` — Canonical CMDB & Source-Authority Consolidation (Aegis Control Plane)
- **Target Canonical Path (on merge):** `AI_AGENTS/global/adr/ADR-045-metadata-driven-alerting-and-change-suppression.md`

---

## 1. Context

PatternFoundry Systems currently operates two disconnected alerting and notification planes inside the `toneroot` namespace (`kube-prometheus-stack`):

1. **Prometheus + Standalone Alertmanager (`alertmanager:v0.27.0`):** Evaluates `PrometheusRule` CRDs (`infrastructure/apps/observability/rules/`), but currently ships with an unconfigured default Alertmanager routing tree.
2. **Grafana Unified Alerting:** Provisioned via sidecar ConfigMaps (`grafana-ntfy-routes`, `grafana-ntfy-webhook`), routing a single hardcoded matcher (`team = storyloom`) to `https://ntfy.sh/storyloom-alerts`.

Meanwhile, cluster workloads expose inconsistent metadata (`app`, `app.kubernetes.io/name`, `exported_service`, third-party Helm labels), and there is no automated link between the canonical CMDB (`mydatabase.service_management`, `ADR-039`), stakeholder RASCI obligations (`ADR-031`), runbook recertification (`ADR-029`), automated runbook remediation (`ADR-036`), user community impact notices, or change/maintenance blackout windows.

Without a unified, governance-driven notification fabric:
- Adding or transferring service ownership requires hand-editing alert rules and notification configs.
- Upstream infrastructure outages (e.g., PostgreSQL primary or GPU host failure) trigger cascading downstream alert storms because no dependency-driven inhibition exists.
- Planned changes either page operators unnecessarily or rely on manual, ad-hoc, un-audited UI silences that risk outliving their maintenance window or accidentally muting security alerts.
- Known, remediable failure modes wake humans instead of routing first to an attested, bounded runbook orchestrator.
- Silent failures in the notification pipeline itself (broken webhook, dropped config reload, unmapped CI hitting a black hole) go undetected.

---

## 2. Decision

We establish a **single, metadata-driven, CMDB-governed alerting, notification, remediation-ingress, and change-suppression fabric** built directly on PatternFoundry's existing `ADR-028/029/031/036/039` primitives.

### 2.1 Single Routing Brain & Explicit Grafana UI Boundary

- **Canonical Routing, Inhibition & Silence Brain:** **Standalone Alertmanager (`alertmanager:v0.27.0`)** in `toneroot` is the single production routing, grouping, inhibition, mute-timing, and silence engine for all Prometheus and recording-rule alerts.
- **Rationale over Grafana Embedded Alertmanager:**
  1. Native `inhibit_rules` support (Grafana's embedded Alertmanager does not expose custom inhibition rules).
  2. Deterministic offline policy simulation in CI via `amtool check-config` and `amtool config routes test`.
  3. **Tier-0 Fault Isolation (`ADR-039`):** Alert evaluation, inhibition, and emergency delivery remain operational even if the Grafana pod or its database is unavailable.
- **Explicit Grafana UI Boundary:** Grafana connects to standalone Alertmanager via the existing `alertmanager` datasource (`uid: alertmanager`). This gives operators **Silences viewing/creation and live alert state inspection inside Grafana**, plus dashboard **Region Annotations** for change windows. It does **not** provide a first-class Notification Policy tree editor for the external Alertmanager—all route, inhibition, and mute-timing mutations remain **GitOps-only (`infrastructure` + `amtool` CI gates)**, eliminating silent UI drift on routing logic by construction.
- **Grafana-Managed Multi-Datasource Rules (Loki/Postgres):** Any alert authored in Grafana Unified Alerting MUST forward firing alerts to standalone Alertmanager as its external Alertmanager target so all alerts traverse the same inhibition, silence, and policy tree.

### 2.2 Decoupled Ingress Contract (Future-Proofing Downstream Automation)

Alertmanager MUST NOT couple directly to bespoke escalation engines, runbook runners, or per-user subscription lists. Instead, Alertmanager routes team/ops/community alerts to a stable logical **Alert Ingress Contract** (`POST /v1/alerts`, standard Alertmanager v4 webhook payload). Behind this contract, downstream capabilities can evolve independently across stages—from a lean sovereign Dispatcher, to a **Temporal (`ADR-036`) Runbook-First Remediation Orchestrator**, to a dedicated on-call scheduler (Grafana OnCall / GoAlert)—without altering Alertmanager routes, inhibition rules, or CMDB schemas.

### 2.3 Architecture Overview

```mermaid
flowchart TD
    subgraph Gov["1. Canonical Authority (ADR-031 / ADR-039)"]
        CMDB["mydatabase.service_management<br/>CIs, Attested Edges, RASCI, Communities"]
        PGOV["pgov CLI & Gates<br/>Schema, Runbook (ADR-029), Drift Reconcile"]
        CHG["Attested Change Plans (ADR-031)<br/>Expected Behavior Envelope & Windows"]
        AUDIT["governance_cert.governance_audit_events<br/>Append-Only Audit Plane"]
    end

    subgraph Prov["2. Declarative Provisioning (OpenTofu + GitOps)"]
        GEN["Config Compiler (pgov -> GitOps)<br/>alertmanager.yaml, inhibit_rules, amtool tests"]
        TF["OpenTofu (service-readiness)<br/>Chat Rooms, ntfy Topics, Grafana Folders, Mute Timings"]
        EXP["pgov-ci-exporter<br/>Emits low-cardinality pf_ci_info + CMDB snapshot"]
    end

    subgraph Runtime["3. Evaluation, Routing & Suppression"]
        PROM["Prometheus (external_labels: cluster, eval_plane)"]
        AM["Standalone Alertmanager v0.27<br/>Inhibition, Silences, Mute Timings, Route Tree"]
        SIL["Change-to-Silence Controller<br/>Blast-radius traversal + Silence/Annotation API"]
        WD["Off-Cluster Watchdog (Open Decision)<br/>Zero-Budget Pre-Launch -> Prod Dead Man's Switch"]
    end

    subgraph Ingress["4. Decoupled Alert Ingress & Orchestration"]
        ORCH["Optional Runbook Orchestrator (ADR-029 + ADR-036)<br/>Bounded Auto-Remediation Before Human Escalation"]
        DISP["Notification Dispatcher / On-Call Adapter<br/>CMDB Cache + Snapshot Fallback + Ack State Machine"]
        SUB["Subscription Router<br/>Authenticated Opt-In & Community Throttling"]
    end

    subgraph Dest["5. Audiences & Channels"]
        OPS["Owning Team & Ops Centre<br/>(ntfy / WhatsApp / Google Chat / Gmail)"]
        PLAN["Planning & Backlog<br/>(Gmail Digest / Weekly Rollup)"]
        COMM["User Communities<br/>(Status Feed / Community Chat / Email)"]
    end

    CMDB --> PGOV
    CMDB --> GEN
    CMDB --> TF
    CMDB --> EXP
    CMDB --> SIL
    CHG --> SIL
    GEN --> AM
    EXP --> PROM
    PROM --> AM
    SIL --> AM
    SIL --> AUDIT
    AM --> WD
    AM -->|"Stable Webhook Ingress"| ORCH
    ORCH -->|"Auto-remediated (audit)"| AUDIT
    ORCH -->|"Escalation / No auto-runbook"| DISP
    CMDB -.->|"Read-through cache + static snapshot"| DISP
    DISP --> AUDIT
    DISP --> OPS
    DISP --> PLAN
    DISP --> SUB
    SUB --> COMM
```

---

## 3. Three-Layer Metadata & Cardinality-Safe Enrichment

To normalize varied cluster metadata without creating TSDB cardinality explosions or fragile hand-maintained alert rules, metadata is strictly partitioned into three layers:

### Layer A — Minimal Immutable Workload Contract (Kubernetes / Targets)
First-party workloads declare only **3 labels** (enforced by `pgov gate` during onboarding per `AI_AGENTS/global/new_service_onboarding.md`):
- `pf.io/ci-id`: Canonical CI ID matching `ADR-031` (e.g., `ci:storyloom-api:storyloom`, `ci:gpu-nanny:toneroot`)
- `pf.io/env`: `prod | staging | dev`
- `pf.io/component`: Optional sub-role (`api | worker | db | exporter`)

Third-party Helm charts and external targets (Blackbox probes, host exporters) declare `metric_matchers` on their CI record in `mydatabase.service_management`, compiled into Prometheus scrape/relabel rules. Any active scrape target without a resolved `ci_id` increments `pf_cmdb_unmapped_targets_total`.

### Layer B — Two-Tier CMDB Enrichment (Cardinality-Safe)
1. **Prometheus Tier (Routing Keys Only):**
   - `pgov-ci-exporter` emits **exactly 1 time series per active CI** (`~50–200` series total) carrying **only 5 low-churn routing labels**:
     ```promql
     pf_ci_info{
       ci_id="ci:storyloom-api:storyloom",
       owner_group_id="storyloom",
       criticality="tier_1",
       domain="speech-platform",
       notification_policy_id="pol-speech-default"
     } 1
     ```
   - **Hard prohibition:** Individual person emails, chat webhook URLs, RASCI member lists, and user community lists MUST NEVER be exported as Prometheus labels.
   - Alerts joining `pf_ci_info` MUST aggregate to `ci_id` (or evaluate over pre-computed recording rules such as `pf:ci_availability:ratio5m{ci_id}`) before applying `* on(ci_id) group_left(...) pf_ci_info`.
2. **Ingress / Dispatcher Tier (Full Hydration at Delivery Time):**
   - Alertmanager forwards lean alerts to the Alert Ingress / Dispatcher, which hydrates full RASCI contacts (`R`, `A`, `S`, `C`, `I`), `ADR-029` runbook execution metadata (`runbook_id`, `execution_mode`), `internal-kedb-server` known errors, and `user_communities` from a local read-through cache backed by `mydatabase.service_management`.

### Layer C — Signal-Native Labels (Owned by Alert Rules)
Aligned with `infrastructure/apps/observability/intake/schema.json`:

| Label | Allowed Values | Governance Meaning |
|---|---|---|
| `severity` | `page \| ticket \| observe` | Interruption budget (only `page` may wake humans) |
| `alert_class` | `availability \| saturation \| slo_burn \| capacity_planning \| security \| governance \| data_integrity` | Drives inhibition, blackout exemptions, auto-remediation eligibility, and policy overrides |
| `rule_lifecycle` | `shadow \| canary \| production \| retiring` | Promotion gate; `shadow`/`canary` cannot page or auto-remediate prod |
| `user_impact` | `none \| degraded \| outage` | Required gate before any User Community notice may fire |
| `audience` | `ops \| planning \| security \| community` | High-level routing lane |
| `inhibit_source` | `true \| false` | Explicit opt-in marking an alert eligible to inhibit downstream dependents |
| `runbook_id` | `<adr-029-id>` (optional) | Links alert to a recertified `ADR-029` runbook (human or automated) |

### Multi-Cluster & Long-Term Storage Forward Compatibility
Prometheus `external_labels` MUST stamp `cluster` (e.g., `sovereign-cortex`) and `eval_plane` (e.g., `prom-toneroot`) on every alert from day one. All `group_by` keys and `inhibit_rules.equal` arrays MUST include `cluster` so future multi-cluster or Thanos/Mimir Ruler topologies compose without label collisions.

---

## 4. Dispatcher Hydration Fallback & Tier-0 Failure Policy

Because `mydatabase.service_management` runs inside the cluster (`infra-data`), the Dispatcher MUST survive a PostgreSQL or network outage without dropping Tier-0 pages:

1. **Snapshot Pipeline:** Every `5m` (and on every CMDB change), `pgov-ci-exporter` writes a signed, versioned static hydration snapshot (`cmdb-hydration-snapshot.json` with `generated_at` UTC timestamp and SHA-256 digest) to a mounted ConfigMap / local volume readable by the Dispatcher.
2. **Freshness SLA:** Target snapshot age `<= 5m`; **Degraded Freshness Threshold = `15m`**.
3. **Deterministic Fallback Matrix:**

| Condition | Ops Paging & Security (`severity=page` or `alert_class=security`) | Auto-Remediation (`ADR-029`/`036`) | User Community Notices (`user_impact!=none`) |
|---|---|---|---|
| DB reachable (`cache fresh`) | Normal hydrated delivery | Allowed if policy-eligible | Normal hydrated delivery |
| DB unreachable, snapshot age `<= 15m` | **Fail OPEN:** Deliver via snapshot + `snapshot_fallback=true` | **Fail CLOSED:** Skip auto-remediation; escalate directly to human | **Fail OPEN:** Deliver via snapshot |
| DB unreachable AND snapshot age `> 15m` (or snapshot missing/corrupt) | **Fail OPEN (Degraded):** Deliver immediately using raw Alertmanager labels + static emergency Ops Centre receiver (`ntfy` + Gmail), stamped with `[DEGRADED_CMDB_SNAPSHOT age=Xm]` | **Fail CLOSED:** Never execute automated mutations on stale CMDB state | **Fail CLOSED:** Hold automated community broadcast; emit internal `CommunityCommsHeldStaleCMDB` warning to Ops Centre |

---

## 5. Policy-Driven Routing, Grouping, Templates & Resolve Semantics

### 5.1 Notification Policy Tree (Alertmanager `route`)
- **Root Fallback Receiver:** `ops-catchall` (never silent-drop). Every hit increments `pf_alerts_catchall_total{ci_id, alertname}` and triggers a hygiene alert.
- **Branch 1 — Lifecycle Guard (`continue: false`):** `rule_lifecycle=~"shadow|canary"` routes exclusively to `alerts-tuning` (chat/log only; physically impossible to page humans, trigger auto-remediation, or notify communities).
- **Branch 2 — Mandatory Policy Routes (`continue: true` fan-out):**
  - `alert_class="security"` → Security Steward receiver (`ntfy` high + Gmail + audit event).
  - `severity="page"` → Alert Ingress (Runbook-First Orchestrator if eligible, else Owning Team Pager + escalation state machine); `criticality=~"tier_0|tier_1"` also CCs Ops Centre room.
  - `severity="ticket"` → Owning Team Chat room.
  - `audience="planning"` → Planning Digest (daily/weekly Gmail rollup; never pages).
- **Branch 3 — Dynamic Team Receivers (`continue: true`):** Generated deterministically by the `pgov` compiler per `owner_group_id` from `mydatabase.service_management`.
- **Branch 4 — Community & Opt-In Subscribers (`continue: false`):**
  - `user_impact=~"degraded|outage"` → Community Comms Relay (Dispatcher verifies `user_communities` mapping and applies soak/throttle rules).
  - Remaining matched labels → Subscription Router (matches authenticated stakeholder opt-ins stored in `governance.notification_subscriptions` with per-subscriber hourly rate limits and `data_classification` access checks).

### 5.2 Exact `group_by` & Resolve Policy Matrix

| Route Branch | `group_by` | `group_wait` / `group_interval` / `repeat_interval` | `send_resolved` Policy |
|---|---|---|---|
| **Team Pager (`severity=page`)** | `['cluster', 'ci_id', 'alert_class']` | `20s` / `5m` / `2h` (re-pages suppressed while `acked` or `auto_remediating`) | **Yes** (single resolve notice to acker + team chat) |
| **Team Chat (`severity=ticket`)** | `['cluster', 'owner_group_id', 'ci_id']` | `45s` / `5m` / `12h` | **Yes** |
| **Security (`alert_class=security`)** | `['cluster', 'alertname', 'ci_id']` | `10s` / `2m` / `1h` | **Yes** (with audit event) |
| **Planning (`audience=planning`)** | `['domain', 'alertname']` | `5m` / `1h` / `7d` | **No** (trend/backlog digest only) |
| **User Community (`user_impact!=none`)** | `['cluster', 'ci_id', 'user_impact']` | **`3m` soak** / `15m` / no repeat | **State-gated only:** Emit "Resolved" *only* if an Outage/Degraded notice was actually published and alert remains clear for `5m` |

### 5.3 Versioned Notification Templates
Three canonical templates are maintained in Git (`infrastructure/apps/observability/alertmanager/templates/`):
1. **`pager.tmpl` (`ntfy` / WhatsApp):** Concise single-glance line: `[PAGE|{{ criticality }}] {{ ci_id }}: {{ summary }} | Auto-Rem: {{ rem_status }} | Runbook: {{ runbook_url }} | Ack: {{ ack_url }}`.
2. **`ops_card.tmpl` (Google Chat / Gmail):** Structured card with `ci_id`, `cluster`, `owner_group_id`, `alert_class`, active `change_id` (if any), automated remediation transcript/Temporal workflow ID (if attempted), deep link to Grafana dashboard (`?var-ci={{ ci_id }}`), `ADR-029` runbook link, KEDB match (if any), and signed Ack/Transfer action buttons.
3. **`community_status.tmpl` (User Community):** Human-readable product name, impact level, and active Change ETA—strictly strips internal pod names, node IPs, PromQL expressions, and stack traces.

### 5.4 SLO / Error-Budget Burn Mapping
- **Fast burn** (`2%` of 30d budget in `1h` + `5m` short window) → `alert_class="slo_burn", severity="page"`
- **Slow burn** (`5%` of 30d budget in `6h` + `30m` short window) → `alert_class="slo_burn", severity="ticket"`
- **Budget exhaustion forecast** (`>10%` in `3d`) → `alert_class="slo_burn", audience="planning"` (feeds `pgov` scorecard)

---

## 6. Explicit Runbook-First Remediation, Ack, Escalation & Silence State Machine

Delivery channels (`ntfy`, WhatsApp, Google Chat, Gmail) are transports—not remediation or escalation engines. The Alert Ingress / Dispatcher maintains an explicit incident state machine (`ops.alert_incidents`) supporting **optional automated runbook orchestration (`ADR-029` + `ADR-036` Temporal)** before human escalation, while **never conflating active human acknowledgement (`acked`), automated remediation (`auto_remediating`), and maintenance suppression (`silenced`)**:

```mermaid
stateDiagram-v2
    [*] --> firing: Alert enters Ingress
    firing --> auto_remediating: Eligible ADR-029 automated_verified runbook
    auto_remediating --> resolved: Remediation succeeds & alert clears (audit + digest)
    auto_remediating --> escalated: Remediation fails, times out, or circuit-breaker trips (attach transcript)
    auto_remediating --> silenced: Change blackout activates (graceful abort)
    firing --> escalated: Unacked past SLA (10m tier_0 / 30m tier_1)
    escalated --> acked: Secondary or Service Owner (A) claims
    firing --> acked: Engineer clicks signed Ack link
    acked --> acked: Ownership transferred (Team A -> Team B)
    firing --> silenced: Matching Change/Maintenance Silence activates
    acked --> acked_and_silenced: Silence overlaps active acked incident
    silenced --> acked_and_silenced: Engineer proactively claims silenced alert
    acked_and_silenced --> acked: Silence expires while alert still firing
    silenced --> firing: Silence expires while alert still firing
    firing --> resolved: Alertmanager sends resolved
    escalated --> resolved: Alertmanager sends resolved
    acked --> resolved: Alertmanager sends resolved
    silenced --> resolved: Alertmanager sends resolved
    acked_and_silenced --> resolved: Alertmanager sends resolved
    resolved --> [*]: Disposition prompt + KEDB link
```

### 6.1 Pre-Human Automated Runbook Orchestration Guardrails (`firing → auto_remediating`)
An alert MAY enter `auto_remediating` before waking a human **only if ALL of the following non-negotiable invariants hold** (failing any single check skips straight to human escalation):
1. **Attested & Fresh Runbook Link (`ADR-029`):** `runbook_id` resolves to an active `ADR-029` runbook with `execution_mode == automated_verified`, `rule_lifecycle == production`, **and** `last_attested_at` newer than the recertification window (**`<= 90 days`**, or stricter per CI criticality). Expired or unverified attestations fail CLOSED to human escalation.
2. **Fresh CMDB State:** Live `mydatabase.service_management` is reachable (per §4, auto-remediation fails CLOSED on fallback snapshots).
3. **Security & Data-Integrity Guardrail:** Any alert in `alert_class IN ('security', 'data_integrity')` MUST skip straight to human escalation unless the runbook carries an explicit, unexpired `security_containment_approved` attestation.
4. **Circuit Breaker & Bounded Execution (`ADR-036` Temporal):** Orchestrated durably via **Temporal** with hard timeout (`5m` default) and **`max_attempts = 1`** per cooldown window (`30m` default). A second attempt (`max_attempts = 2` with exponential backoff) is permitted **only** if the attested runbook manifest explicitly declares `idempotent_retry_safe: true`. If the alert re-fires within the cooldown window, the circuit breaker trips immediately to human escalation.
5. **Mandatory Remediation Transcript Handoff:** On any failure, timeout, abort, or post-check mismatch, the incident transitions immediately to `escalated` and **always attaches the full remediation transcript** (Temporal `workflow_id`, steps attempted, per-step outcomes, and final observed state) directly to the human page payload so the responder never duplicates work.

### 6.2 Ack & Silence Invariants
1. **`firing → acked`:** Suppresses further repeat pages and stops the escalation timer while recording active human ownership (`owner`, `acked_at`).
2. **`firing → silenced`:** Represents a planned maintenance blackout (`change_id`, `silence_id`), NOT active human triage.
3. **`acked ↔ acked_and_silenced`:** Preserves both human `owner` and `silence_id`. On silence expiry while still firing, returns to `acked` (not `firing`) and emits `SILENCE_EXPIRED_STILL_ACKED`.
4. **`silenced → firing`:** On silence expiry or early cancellation while still firing, transitions immediately to `firing` and enters the normal escalation/remediation path.
5. **Auditability:** Every state transition (including automated runbook triggers and outcomes) appends an immutable row (`incident_id`, `from_state`, `to_state`, `actor`, `workflow_id`, `change_id`, `silence_id`, `timestamp`) to `governance_cert.governance_audit_events`.

---

## 7. Service Readiness Provisioning (OpenTofu + `pgov`)

When a service onboards (`AI_AGENTS/global/new_service_onboarding.md`) or updates its CI record in `mydatabase.service_management`:
1. **`pgov gate` (PR Validation):** Verifies canonical `ci_id`, `owner_group_id`, `operator_group_id`, `criticality` (Cynefin 5-Lens), `depends_on` edges, `user_communities`, and—for every `rule_lifecycle=production` alert with `severity=~"page|ticket"`—a valid, non-expired `ADR-029` `runbook_url` / `runbook_id`.
2. **OpenTofu `infrastructure/opentofu/observability/` Module:** Iterates over validated CIs (`for_each = local.cis`) to declaratively provision:
   - Team channels (Google Chat space/webhook reference, `ntfy` topic ACL, digest alias)
   - Grafana Folder, Team RBAC, and Dashboard permissions (`grafana/grafana` provider)
   - Recurring Mute Timings (e.g., non-prod quiet hours)
3. **Config Compiler (`pgov compile-alerting`):** Generates deterministic `alertmanager.yaml` routes + `inhibit_rules` into GitOps, verified by `amtool` CI tests before Flux reconciles Alertmanager.

---

## 8. Change & Maintenance Integration (Temporal Workflow, Read Model, RBAC & Break-Glass)

### 8.1 Two Suppression Primitives & Single Orchestration Engine
- **Recurring Maintenance Windows** → Alertmanager **`mute_time_intervals`** (declarative GitOps / OpenTofu).
- **Time-Bounded Change Records (`CHG-*`, `ADR-031`)** → **`ChangeSuppressionWorkflow` on Temporal (`ADR-036`)** (`application/apps/change-suppression-worker/`, `temporalio==1.31.0`).
  - **Single-Engine Rule:** Self-hosted Temporal (already deployed in cluster per `ADR-036`) is the sole durable orchestration engine for time-bounded Change Suppression and future Runbook-First Auto-Remediation—no secondary CronJob reconciler loop is introduced.
  - **Self-Hosted First, Cloud-Portable:** Workflow and activity definitions contain zero hosting assumptions. Moving from homelab self-hosted Temporal to Temporal Cloud requires only connection environment changes (`TEMPORAL_TARGET`, `TEMPORAL_NAMESPACE`, and `TEMPORAL_API_KEY` or mTLS `TEMPORAL_TLS_CERT_PATH`/`TEMPORAL_TLS_KEY_PATH`).

### 8.2 `ChangeSuppressionWorkflow` Contract (`change-suppression-{change_id}`)
- **Task Queue:** `change-suppression`
- **Signals (idempotent, recorded in workflow history):**
  - `mark_in_progress(actor, at_iso, reason)`
  - `mark_completed(actor, at_iso, reason)` — immediately expires silences, closes annotation, flips read model `active=false`
  - `mark_rolled_back(actor, at_iso, reason)` — immediately expires silences + emits rollback notice
  - `cancel(actor, at_iso, reason)` — if received prior to `window.start`, aborts with zero silences created
- **Queries:** `get_status()`, `get_active_summary()`
- **Typed Activities (with `dry_run=True` shadow default; policy breaches raise non-retryable `PolicyViolationError`):**
  1. `expand_blast_radius(change)` — BFS over `confidence == "attested"` edges (`depends_on`, `hosts`, `connects_to`)
  2. `compile_matchers(change, blast_radius_cis)` — deterministic Alertmanager v2 matchers
  3. `create_silences(compiled, change)` — `POST /api/v2/silences`
  4. `expire_silences(silence_ids, dry_run)` — `DELETE /api/v2/silence/{id}`
  5. `create_or_update_annotation(change, action="open"|"close", annotation_id)` — Grafana Region Annotation
  6. `send_community_notice(kind="pre"|"start"|"end"|"rollback"|"break_glass", change, blast_radius_cis)`
  7. `update_read_model(summary, accountable, silence_ids, annotation_ids, dry_run)` — upserts `ops.active_change_suppressions`
  8. `emit_audit_event(change_id, event_type, actor, detail)` — appends to `governance_cert.governance_audit_events`

### 8.3 Decoupled Read-Model Contract (`ops.active_change_suppressions`)
Alert Ingress / Dispatcher (`application/apps/alert-ingress/`) NEVER writes silences or couples to Temporal internals. It performs a fail-open, read-only lookup (`SELECT` only, `connect_timeout=2s`) against Postgres (migration `apps/alert-ingress/migrations/001_active_change_suppressions.sql`):

```sql
CREATE TABLE IF NOT EXISTS ops.active_change_suppressions (
    change_id        text PRIMARY KEY,
    title            text NOT NULL,
    status           text NOT NULL,
    active           boolean NOT NULL DEFAULT false,
    accountable      text NOT NULL,
    window_start     timestamptz NOT NULL,
    window_end       timestamptz NOT NULL,
    target_cis       text[] NOT NULL,
    blast_radius_cis text[] NOT NULL,
    silence_classes  text[] NOT NULL,
    silence_ids      text[] NOT NULL DEFAULT '{}',
    annotation_ids   bigint[] NOT NULL DEFAULT '{}',
    updated_at       timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX IF NOT EXISTS idx_active_change_suppressions_cis
    ON ops.active_change_suppressions USING GIN (blast_radius_cis)
    WHERE active = true;
```

### 8.4 Non-Negotiable Safety Guardrails & Break-Glass (`ADR-028`)
- **Blast-Radius & Depth Caps:** Hard caps `max_depth <= 2` and `max_cis <= 25` unless an explicit `accountable_override_reason` is supplied. Unbounded wildcard regexes (`.*`, `.+`) are rejected.
- **Hard `never_silence` & Watchdog Shield:** Every compiled silence MUST enforce `alert_class!~"data_integrity|fabric|security"` AND `alertname!="Watchdog"`, and is strictly scoped to `cluster` and `env`.
- **Least-Privilege RBAC:** Worker holds scoped Alertmanager/Grafana tokens restricted to `/api/v2/silences` and `/api/annotations`, read-only CMDB access, write access limited to `ops.active_change_suppressions`, and append-only `INSERT` on `governance_cert.governance_audit_events`.
- **Break-Glass Emergency Suppression (`type == "emergency_break_glass"`):** Hard maximum TTL = **`2h` (`7200s`)** (rejected non-retryably if exceeded), still enforces `never_silence` + Watchdog shield, drops a Grafana Region Annotation, sends a loud `break_glass` ops notice, and emits an immutable audit event.

---

## 9. Fabric Self-Monitoring, Drift Reconciliation & Noise Budgets

### 9.1 Meta-Monitoring (Alerts on the Alerting Fabric)
| Metric | Alert Name | Condition |
|---|---|---|
| `alertmanager_notifications_failed_total` | `FabricNotificationDeliveryFailing` | `increase(...[5m]) > 0` (triggers channel failover) |
| `alertmanager_config_last_reload_successful` | `FabricAlertmanagerConfigReloadFailed` | `== 0` for `2m` |
| `pf_alerts_catchall_total` | `FabricUnroutedAlertHitCatchall` | `increase(...[5m]) > 0` for `severity=~"page|ticket"` |
| `pf_ci_exporter_last_sync_timestamp_seconds` | `FabricCMDBExporterStale` | `time() - ... > 900` (`15m`) |
| `pf_cmdb_unmapped_targets_total` | `FabricUnmappedProductionTargets` | `> 0` for `1h` |
| `pf_silence_orphaned_total` | `FabricOrphanedChangeSilence` | `> 0` for `5m` (active silence past `window_end` or missing `CHG-*`) |
| `pf_autoremediation_failed_total` | `FabricAutoRemediationCircuitOpen` | `increase(...[30m]) >= 2` for same `(ci_id, runbook_id)` |
| `Watchdog` (`vector(1)`) | **External Dead Man's Switch** | Off-cluster heartbeat monitor (outside `cortex`) pages operator out-of-band if heartbeat absent `> 10m` (see Open Decision §10.1) |

### 9.2 Drift Detection (`pgov reconcile`)
Scheduled daily (and post-deploy), emitting append-only findings into `ADR-039`'s `governance` schema (never silently mutating live state):
1. Live K8s workloads / Prometheus targets vs. `mydatabase.service_management` CIs.
2. Scheduled `tofu plan -detailed-exitcode` against Grafana Folders, Mute Timings, and Channels (`exit 2` opens a drift finding).
3. Active Alertmanager Silences vs. active `CHG-*` / `INC-*` records.

### 9.3 Post-Incident Feedback Loop & Human-Gated Noise Budget
- Every resolved `page`/`ticket` prompts a 1-click disposition tag in team chat: `actionable | noisy_threshold | too_broad_silence | bad_runbook | known_error_kedb`.
- **Human-Gated Demotion Rule:** If a `rule_lifecycle=production` alert exceeds **`30%` non-actionable dispositions over a rolling `14d` window (minimum `>= 5` pages)**, `pgov evaluate` MUST NOT silently mutate `rule_lifecycle`. Instead, it opens a `governance` finding and an automated draft PR proposing demotion to `rule_lifecycle=canary` or threshold adjustment, requiring explicit `owner_group_id (A)` / `operator_group_id (R)` review and merge.

---

## 10. Resolved Decisions, Live Operational Lessons & Implementation Ledger

### 10.1 Off-Cluster Watchdog / Dead Man's Switch — Implemented (`$0/mo` Cloudflare Worker)
- **Decision Implemented:** Zero-origin Cloudflare Worker (`pf-alerting-watchdog` at `https://watchdog.patternfoundry.dev`, proxied `AAAA 100::`, OpenTofu module `infrastructure/opentofu/cloudflare/modules/watchdog_worker/`, Free Tier `$0/mo` with `180s` KV debounce keeping writes `<= 36%` of the `1,000/day` KV quota). Live-verified to `consecutive_ok >= 3` with `cluster: "sovereign-cortex"`.
- **Two Live-Proven Operational Invariants Baked Into Code:**
  1. **Alertmanager Repeat Cadence (`group_interval: 1m`, `repeat_interval: 4m`):** Live verification proved that inheriting the root `group_interval: 5m` alongside `repeat_interval: 5m` causes Alertmanager to defer repeat checks to the next 5m boundary (`~10–11.5m` observed gap), racing `MAX_SILENCE_SECONDS = 600` (`10m`). Explicitly setting `group_interval: 1m` and `repeat_interval: 4m` on the `Watchdog` route locks actual cadence cleanly to `4m–5m` (`infrastructure#565`).
  2. **Shared-IP `ntfy.sh` `HTTP 429` Mitigation & `$0/mo` Personal Channel Baseline:** A live 15-minute programmatic silence drill (`POST /api/v2/silences`) confirmed the Worker detected silence on schedule but surfaced `last_dispatch_error: "http_429"` from unauthenticated `POST` calls to public `https://ntfy.sh` (due to Cloudflare Workers sharing public egress IPs). Furthermore, personal `@gmail.com` accounts cannot create Google Chat incoming webhooks (Workspace-only). Accordingly, the **`$0/mo` personal/pre-launch channel baseline** is **Discord** (free server, unlimited history, rich embeds, per-webhook rate limiting immune to shared Cloudflare IPs, and free Bot API / OpenTofu channel-provisioning support) + **authenticated `ntfy`** (mobile pager with 1-tap `/a/<jwt>` Ack buttons) + **Gmail SMTP** (planning digests), with Google Chat retained as an optional Workspace adapter (`infrastructure#566` + Discord failover PR, `application` `DiscordAdapter` PR).

### 10.2 Downstream Execution Layer: Evolution Path (`A → C → optional B`)
Because §2.2 freezes the **Alertmanager Webhook Ingress Contract (`v1-alerts.schema.json`)**, downstream components evolve without touching Alertmanager policies:
1. **Stage 1–2 (Implemented — `application#379`, `#380`):** Lean Sovereign Alert Ingress / Dispatcher (`apps/alert-ingress/`, `DISPATCH_MODE=dry_run` default, CMDB `15m` snapshot fallback, Loom-pattern `aud="alert-action"` signed Ack callbacks, fail-open `ops.active_change_suppressions` reader).
2. **Stage 2–3 (Implemented — `application#381`):** Temporal (`ADR-036`) `ChangeSuppressionWorkflow` (`apps/change-suppression-worker/`) + future `ADR-029` Runbook-First Auto-Remediation workflows sharing the same Temporal worker infrastructure.
3. **Stage 4 (Optional):** Point human shift escalation to self-hosted GoAlert or Grafana OnCall if multi-person rotating shift calendars grow complex.

### 10.3 Implementation Traceability Ledger (Pre-Ratification Evidence)
| Artifact | Repository / PR | Status |
|---|---|---|
| Stage 0 Scaffold, `v1-alerts.schema.json` & `amtool v0.27.0` CI | `infrastructure#559` | Merged |
| `$0/mo` Cloudflare Watchdog Worker Module (`v5.25.0`) | `infrastructure#560` | Merged |
| Stage 1 Shadow Route Tree & 22-Case `amtool` Fixture Matrix | `infrastructure#561` | Merged |
| Feature-Gated `envs/prod` Watchdog Wiring (`watchdog.patternfoundry.dev`) | `infrastructure#562` | Merged |
| Deterministic Inhibition Compiler & Live `T10`–`T14` Alertmanager CI | `infrastructure#563` | Merged |
| Live Alertmanager `Watchdog` Heartbeat + `externalLabels` | `infrastructure#564` | Merged & Live |
| Watchdog `group_interval: 1m` / `repeat_interval: 4m` Cadence Fix | `infrastructure#565` | Merged & Live |
| Watchdog Google Chat Dual-Dispatch & `429` Awareness | `infrastructure#566` | Merged |
| Lean Alert Ingress / Dispatcher (`apps/alert-ingress/`) | `application#379` | Merged |
| Piece 1: `ops.active_change_suppressions` Migration & `ActiveChangeLookup` | `application#380` | Merged |
| Piece 2: Temporal `ChangeSuppressionWorkflow` & Time-Skipping Tests | `application#381` | Merged |

---

## 11. Consequences

### Positive
- Eliminates dual-plane alerting ambiguity; establishes one testable, GitOps-governed routing and inhibition brain.
- Reuses `ADR-028/029/031/036/039` canonical schemas instead of creating parallel CMDB, orchestration, or audit stores.
- Future-proofs automated runbook-first remediation (`auto_remediating`) and multi-person on-call engines behind a single stable Alertmanager ingress contract.
- Prevents cascading outage alert storms via attested-edge inhibition with static safety verification.
- Guarantees Tier-0 alert resilience even during PostgreSQL, Grafana, or `cortex` failures, with `$0/mo` pre-launch Watchdog paths.

### Trade-offs & Mitigations
- **No Grafana UI editing of production notification routes:** Operators submit a GitOps PR (or update `pgov` CI ownership). *Mitigation:* Fast `amtool` CI validation (`< 30s`) and Grafana UI retained for Silences and alert inspection.
- **Additional lightweight component (Alert Ingress / Dispatcher):** Required for CMDB hydration, WhatsApp/community formatting, Ack state machine, and optional Temporal handoff. *Mitigation:* Stateless service with read-only DB access + mounted static snapshot fallback; Alertmanager retains a direct emergency `ntfy`/SMTP fallback route if the Ingress itself is unreachable.

---

## Appendix A: Policy Test Matrix (`amtool config routes test` CI Fixtures)

Every PR touching `alertmanager.yaml` or `pgov` routing compilation MUST pass `amtool check-config` and the following deterministic route simulation fixtures:

| Test ID | Input Label Fixture | Expected Receiver(s) | Must NOT Match |
|---|---|---|---|
| `T01` | `alertname=Watchdog` | `external-watchdog` | `ops-catchall`, any team pager |
| `T02` | `ci_id=ci:storyloom-api, owner_group_id=storyloom, severity=page, rule_lifecycle=shadow` | `alerts-tuning` | `team-storyloom-page`, `ops-centre`, `community-relay`, `runbook-orchestrator` |
| `T03` | `ci_id=ci:storyloom-api, owner_group_id=storyloom, severity=page, rule_lifecycle=canary` | `alerts-tuning` | `team-storyloom-page`, `runbook-orchestrator` |
| `T04` | `ci_id=ci:storyloom-api, owner_group_id=storyloom, criticality=tier_0, severity=page, alert_class=availability, rule_lifecycle=production` | `team-storyloom-page`, `ops-centre-chat` | `ops-catchall`, `planning-digest` |
| `T05` | `ci_id=ci:storyloom-api, owner_group_id=storyloom, severity=ticket, alert_class=security, rule_lifecycle=production` | `security-steward`, `team-storyloom-chat` | `ops-catchall` |
| `T06` | `ci_id=ci:gpu-nanny, domain=speech-platform, severity=observe, audience=planning, alert_class=capacity_planning, rule_lifecycle=production` | `planning-digest` | any pager, `community-relay` |
| `T07` | `ci_id=ci:storyloom-api, owner_group_id=storyloom, severity=page, user_impact=outage, rule_lifecycle=production` | `team-storyloom-page`, `ops-centre-chat`, `community-relay` | `ops-catchall` |
| `T08` | `ci_id=ci:storyloom-api, severity=page, user_impact=none, rule_lifecycle=production` | `team-storyloom-page` | `community-relay` |
| `T09` | `alertname=MysteryAlert, severity=page` (missing `ci_id` and `owner_group_id`) | `ops-catchall` | any team receiver |
| `T10` | Synthetic `amtool alert add` inhibition test: `ci:postgres-main` (`inhibit_source=true, severity=page`) + `ci:storyloom-api` (`alert_class=availability`) in same `cluster, env` | `ci:storyloom-api` state = `suppressed` | — |
| `T11` | Same as `T10` except `ci:storyloom-api` has `alert_class=security` | `ci:storyloom-api` state = `active` (NOT inhibited) | — |

---

## Appendix B: Inhibition Generator Contract

The compiler (`pgov compile-inhibitions`) transforms `mydatabase.service_management` edges into `alertmanager-inhibit-rules.yaml` under these strict invariants:

1. **Input Qualification:**
   - Only edges with `relationship_type IN ('depends_on', 'hosts', 'connects_to')` AND `confidence == 'attested'` AND both endpoint CIs `lifecycle == 'production'`.
2. **Deterministic Output & Stable Diffs:**
   - Group downstream targets by `(source_ci_id, equal_labels)`.
   - Sort rules lexicographically by `source_ci_id`.
   - Sort `target_ci_ids` lexicographically before joining into the target regex `ci_id=~"..."`.
   - Sort `source_matchers`, `target_matchers`, and `equal` arrays deterministically.
   - Include a header comment with `cmdb_snapshot_sha` (no wall-clock timestamps inside the generated YAML so identical graphs produce byte-identical diffs).
3. **Mandatory Static Feasibility Checks (Compiler MUST Exit Non-Zero on Failure):**
   - **No Self-Inhibition:** `source_matchers` and `target_matchers` MUST be mutually exclusive on at least one label (specifically `source_ci_id ∉ target_ci_ids`), guaranteeing an alert can never inhibit itself.
   - **No Dead / Unsatisfiable Rules:** Static analysis verifies that:
     - Neither `source_matchers` nor `target_matchers` contains contradictory constraints on the same label (e.g., `alert_class="availability"` AND `alert_class="security"`).
     - Every matcher label key and enum value is valid under Layer C's allowed label taxonomy.
     - Both source and target CIs have at least one active alert rule (or declared `inhibit_source` producer) capable of satisfying the matchers; otherwise emit a compile error/warning rather than a dead rule.
   - **Security & Data-Integrity Shield:** Every emitted rule MUST contain `alert_class!~"security|data_integrity"` in `target_matchers` and `equal: ['cluster', 'env']`.

---

## Appendix C: Dual-Plane Cut-Over & Rollback Checklist

Transitioning from today's dual plane (`grafana-ntfy-routes` + default `kube-prometheus-stack-alertmanager`) to ADR-045:

### Stage 0 — CI Harness & Off-Cluster Watchdog (Zero Prod Risk)
- [ ] Add `amtool check-config` + Appendix A fixture suite (`T01–T11`) to `infrastructure` GitHub Actions.
- [ ] Select and stand up off-cluster **Watchdog / Dead Man's Switch** (zero-budget Cloudflare Worker Free tier or Healthchecks.io Free tier per §10.1) with out-of-band `ntfy` + email notification.
- [ ] **Watchdog Drill:** Pause the `Watchdog` route intentionally and confirm out-of-band alert arrives within `< 10m`; restore and confirm **`>= 3` consecutive clean heartbeats (`> 30m` green)**.

### Stage 1 — Parallel Shadow Verification (48h Soak)
- [ ] Configure standalone Alertmanager in `infrastructure/apps/observability/` with the new route tree and inhibition rules, directing all production team/ops receivers to a private `#alerts-shadow-verify` test channel while keeping legacy `grafana-ntfy-routes` active.
- [ ] Verify for 48 hours:
  - `alertmanager_config_last_reload_successful == 1`
  - `alertmanager_notifications_failed_total == 0`
  - `pf_alerts_catchall_total == 0` for all mapped CIs
  - Synthetic inhibition tests (`T10`, `T11`) verified live via `amtool alert add`.

### Stage 2 — Atomic Cut-Over (Single Flux Commit)
- [ ] **Mandatory Pre-Flight Gate:** Confirm off-cluster **Watchdog** has been continuously green (`>= 3` consecutive heartbeats) and out-of-band alerting is verified.
- [ ] In **one atomic PR / Flux commit** to `infrastructure`:
  1. Switch standalone Alertmanager receivers from `#alerts-shadow-verify` to live `ntfy`, Google Chat, and Gmail Contact Points.
  2. Remove `grafana-ntfy-routes` and `grafana-ntfy-webhook` from `apps/observability/notifications/kustomization.yaml` (preventing any dual-paging window).
- [ ] Verify Flux reconciliation + `alertmanager_config_last_reload_successful == 1` + send 1 synthetic `severity=ticket` test alert through the live path.
- [ ] **Rollback Plan:** `git revert` the single Stage 2 commit; Flux restores `grafana-ntfy-routes` and reverts Alertmanager receivers in `< 2m`.

### Stage 3 — CMDB Backfill, OpenTofu Readiness, Runbook Orchestration & Change Automation
- [ ] Import existing `PrometheusRule` targets and `PlatformGovernance/landscape/*.yaml` CIs into `mydatabase.service_management` (`confidence=inferred`), opening a burn-down list to attest edges.
- [ ] Stand up `pgov-ci-exporter` + static snapshot pipeline + Alert Ingress / Dispatcher (with Ack state machine, `> 15m` degraded fallback policy, and optional Temporal `ADR-036` Runbook-First hook).
- [ ] Roll out OpenTofu `service-readiness` module (`grafana/grafana` + channels) and daily `tofu plan` drift check.
- [ ] Enable `Change-to-Silence Controller` (shadow mode first, then live for `standard` changes, then `normal` + `ADR-028` break-glass).
