Companion register to **ADR-045 (Change Qualification Gateway)**, keeping the ADR focused on the operational gateway decision while tracking pre-implementation blockers, contract-tightening items, and open research questions (OQ-01–OQ-21).

## 1. Priority Tiers at a Glance

### Tier 1 — Must Resolve Before Implementation

1. **Decision staleness & execution binding (OQ-02)**
2. **Complete parameter & environment identity (OQ-03)**
3. **Independent verifier contract (OQ-04)**
4. **Evidence sufficiency & typed integrity contract (OQ-05, OQ-07)**
5. **Governance-policy mutation authority (OQ-21)**
6. **Mechanical enforcement & bypass closure (§2.5)** + contract-tightening items below

### Tier 2 — Validate Experimentally Before Autonomous Scale-Up

1. **Qualification independence & run-count validity (OQ-09)**
2. **Qualification decay & environmental drift (OQ-10)**
3. **Dependency-aware demotion (OQ-11)**
4. **Gateway availability & self-recovery (OQ-12–OQ-14)**
5. **SPC sampling validity & aggregate drift (OQ-15–OQ-20)**

### Tier 3 — Longer-Term Research Program

* Autonomous template generation (OQ-08), self-improving verification, autonomous policy evolution, dynamic methodology selection, **Qualification-Execution Separation (H8)**, and **generalization boundaries** (who decides when new work is similar enough to inherit an existing template's qualification).

## 2. ADR-045 Contract Tightening Items

Location,Issue to Clarify / Tighten
§2.2 / §2.3,"Four MCP tools are defined (change.precheck, change.record, change.demote, change.status), but the API table only specifies three endpoints. Define the read/status endpoint contract."
§2.4,"Distinguish permanently HITL (CANDIDATE with an approval token, which still permits execution) from absolutely prohibited operations."
§2.5,"Behavioral enforcement is not mechanical enforcement. Define how rollout prevents STANDARD from being interpreted as proof of enforced gating, and bind execution authorization to actual execution identity and environment, not just parameters_hash."
§2.6,"Define verifier independence and artifact integrity, not merely whether evidence_ref resolves."
§2.7,Define statistical sampling assumptions before making SPC breaches automatic demotion triggers.
§2.8,"Define whether reentry_owner sign-off can be delegated, and whether sign-off alone is sufficient to restore STANDARD (vs. returning to CANDIDATE for fresh clean runs)."
Seed & §5.5,Preserve the original rubric version and provenance when seeding from candidate_to_standard_rubric-v3.xlsx. Explicitly assert the negative case in the §5.5 conformance test: an expired cooldown (Ready for Re-Review) must not silently resolve to STANDARD.

## 3. Open Questions Register (OQ-01–OQ-21)

### A. Decision Integrity

* **OQ-01 — Decision reproducibility:** Can a historical precheck decision be replayed and reproduced from recorded inputs? Beyond rubric_inputs, computed_score, and running_hot, evaluate capturing rubric weights/scoring-engine version, profile/threshold version, exact verified runs included, hard pre-gate results, policy version/effective time, and overrides.
* **OQ-02 — Decision staleness between precheck and execution:** Prevent a STANDARD decision from remaining valid after Running Hot is asserted or the template is demoted. Investigate short-lived, single-use execution authorizations bound to parameters_hash, template version, and decision ID, atomically consumed by the runner with concurrency handling.
* **OQ-03 — Complete identity of a change:** Define what parameters_hash must cover (target environment, DB/schema, execution identity, script/container image digest, dependency versions, feature flags, target resource IDs) so an agent cannot qualify one operation and execute a materially different one.

### B. Evidence Integrity

* **OQ-04 — Who verifies the verifier?:** Establish verifier independence from the producer (different identity and execution context, immutable verification artifacts, reproducibility) and explicitly test for **correlated failure**.
* **OQ-05 — Evidence sufficiency:** Distinguish five evidence types—(1) execution, (2) functional outcome, (3) containment, (4) regression, and (5) negative evidence (prohibited outcomes did not occur)—and have each template declare its required obligations.
* **OQ-06 — Post-qualification evidence mutation or loss:** Define handling when an evidence artifact is deleted/replaced, a verifier is found defective, or a run is retrospectively invalidated (prefer preserving historical decisions with an explicit evidence-revocation mechanism).
* **OQ-07 — Minimum typed evidence contract:** Upgrade evidence_ref from a resolvable path to a typed, integrity-checked contract (artifact_id, artifact_type, subject, template_version, parameters_hash, producer_identity, verifier_identity, observed_at, result, provenance, integrity_digest).

### C. Qualification Lifecycle

* **OQ-08 — Template creation & registration authority:** Define who can propose templates, set parameters/hard pre-gates/verifiers/scoring inputs, and approve registration (e.g., allowing autonomous creation in an untrusted candidate namespace while restricting policy/authority promotion).
* **OQ-09 — Preventing qualification gaming:** Define what counts as a distinct, independent run (environment diversity, parameter variation, minimum temporal separation, multi-agent independence, and whether failed verification counts even if execution succeeds).
* **OQ-10 — Qualification decay:** Evaluate time-based expiry vs. change-sensitive expiry driven by dependency and environment fingerprints.
* **OQ-11 — Unit of demotion:** Define dependency-aware demotion when a shared runner, migration mechanism, or dependency fails across multiple qualified templates.

### D. Fail-Closed Behavior & Availability

* **OQ-12 — Extended governance unavailability:** Keep execution fail-closed (BLOCKED), while defining work queuing, bounded emergency routes, incident declaration, and a recovery protocol for the gate itself that does not bypass controls.
* **OQ-13 — Distinguishing unavailable vs. unsafe:** Differentiate failure modes (gateway down, invalid response, policy DB down, evidence store down, auth down, verifier down) so recovery behavior matches the fault even though all resolve to BLOCKED.
* **OQ-14 — Preventing a single point of failure:** Address replication, consistency, recovery objectives, and stale-replica risks so reliability doesn't incentivize circumvention.

### E. Statistical Process Control (SPC)

* **OQ-15 — Statistical independence:** Verify whether runs satisfy binomial sampling assumptions for p-charts.
* **OQ-16 — Varying sample sizes:** Handle control limits across templates with 10 runs vs. 200 runs per period.
* **OQ-17 — Zero-failure intervals:** Preserve upper confidence bounds on small sample sizes (Max Fail @95% Conf) rather than treating zero failures as zero risk.
* **OQ-18 — False alarms vs. missed deterioration:** Calibrate confidence thresholds per template risk profile rather than assuming 95% fits every template.
* **OQ-19 — Aggregate systemic drift:** Detect shared-cause degradation (e.g., 15 templates showing rising MTTR after a common infra change) before individual templates breach limits.
* **OQ-20 — Process-change baselines:** Decide when a changed runner, dependency, or verifier starts a new qualification series vs. modeling the transition.

### F. Governance Governance (Control Plane B)

* **OQ-21 — Who governs the governor?:** Protect rubric weights, qualification thresholds, hard pre-gates, verifier requirements, and policy versions from unauthorized mutation.
* **Proposed invariant:** *An agent may propose changes to governance policy, but cannot unilaterally authorize, activate, or retrospectively apply changes to the policy governing its own execution.*

### G. Cross-Cutting Research Hypotheses

* **H7 (Evidence-Governed Autonomy)** & **H8 (Qualification-Execution Separation):** Test whether spiral/iterative qualification in CANDIDATE combined with sequential/deterministic execution in STANDARD reduces human interruption density and total operational cost without increasing defect escape rates or shifting the bottleneck into template maintenance.
* **Generalization boundary:** *Who decides that a new kind of work is sufficiently similar to an already qualified template to inherit its qualification?*

