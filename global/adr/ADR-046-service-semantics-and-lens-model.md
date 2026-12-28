# ADR-046: Service Semantics and Lens Model

**Status:** Proposed
**Date:** 2026-12-28
**Owner:** Platform Team
**Category:** Governance
**Relates to:** ADR-039 (Canonical CMDB and Authority Consolidation), ADR-032 (Federated Governance and Multi-Plane Evidence), ADR-040 (Candidate Matching and Curation), ADR-045 (Change Qualification Gateway)
**Scope:** Defines what a service *means*. Adds no new authority and no new storage.

## Context

The estate has three unreconciled derivations of "service":

| Map | "Service" defined as | Enforcement | Freshness |
|---|---|---|---|
| GACS `Svc` graph | K8s Service objects + env/ConfigMap DNS targets | None (emergent) | Continuous, no per-edge timestamps |
| `app-intent.yaml` | Human-declared app intent | Validated (`manifest_loader validate`) | Stale by default |
| `osi-topology.json` | OSI-layer entities | None | Point-in-time snapshot |

The same name (for example `toneroot-backend`) denotes a different object in each. ADR-039 settles where identity lives and how evidence flows. It does not settle what a service is or how conflicting definitions coexist.

## Decision

### Bindings to ADR-039 / ADR-032

| Concern | Authority |
|---|---|
| Canonical identity | `mydatabase.service_management` |
| Provenance and evidence | `governance.source_snapshot`, `collection_run`, `observation_candidate` |
| Evidence anchoring | `governance.finding_evidence` (content-addressed references) |
| Disagreement | `reconciliation_finding` |
| Lifecycle transitions | `finding_transition` (no initial writer) and the deferred CI-promotion gate |
| Promotion and curation | ADR-040 (matching), ADR-045 (fail-closed qualification rubric) |
| GACS graph, app-intent.yaml, osi-topology | Observation planes (lenses). None is canonical. |
| Git-declared sources | ADR-032 IaC plane. They feed candidates and are never canonical. |

### Axioms

1. **Identity is not definition.** One stable key identifies a service. Every definition is a projection of it.
2. **Every claim carries provenance:** who asserted it, how (declared, observed, inferred, derived), and when.
3. **Declared and observed claims coexist.** Neither overwrites the other. Disagreement is a first-class finding and the check arbitrates.
4. **A service is a consumer-facing promise.** Mechanisms (ClusterIP, route, process) realize it.
5. **Services compose recursively.** Granularity is a lens parameter, not a fixed level.
6. **Facets are independent and optional:** need, contract, mechanism, ownership, lifecycle. A missing facet is a finding, not an error.
7. **Lifecycle belongs to identity.** Transitions are evidence-gated and attributed to an authorized actor. Semantics are declared here; the mechanism is owned by ADR-039's deferred authorization work and ADR-040/045.
8. **Relevance is computed at query time.** Context selects planes, facets, and granularity. Edge salience decays unless re-evidenced.
9. **Vocabulary evolves through versioned crosswalks.** A new paradigm adds a mapping and never replaces an existing term.
10. **Decision-grade facts expose freshness and confidence.**
11. **Value is traced through the service-to-need edge.**

### Decisions on open questions

- **Decay thresholds** are governance parameters, not derivable values. Platform Team owns them. Defaults are set in the follow-on SPEC.
- **`service-intent.yaml`** is not created now. `service_management` rows are seeded through the governed promotion path. A yaml file added later is a candidate source under ADR-032, not a registry.
- **Infrastructure services (for example `pgbouncer`)**: "has consumers" is recorded as a facet flag, not a `ci_type`. A `ci_type` would reintroduce definition at the identity level, which axiom 1 forbids.

### Rules

- Collectors write `observation_candidate` rows only (insert-only). The app-intent collector writes with `origin: app-intent` and never merges into existing records.
- Minimal registration is a key, an owner, and one provenance-tagged candidate. This is the existing candidate, finding, promotion path.

### Crosswalk template (axiom 9)

```yaml
crosswalk: <paradigm>@<version>
term: <paradigm's word>
maps_to:
  identity: <service key rule>
  facets: [need|contract|mechanism|ownership|lifecycle]
  granularity: <part-of depth>
  plane: declared|observed|derived|snapshot
unmapped: <what this paradigm says that the model cannot yet express>
```

## Acceptance cases

- `pgbouncer` has consumers, so it is a service (axiom 4). A NetworkPolicy has none, so it is a mechanism.
- A host-only Streamlit app with no K8s Service registers with a key, an owner, and one claim.
- A canary pod produces an orphan finding and is not registered as a service.
- The SRE lens and the product lens give different answers for the same key, and neither is flagged as an error.

## Consequences

- Full enforcement of axiom 7 waits on ADR-039's deferred authorization design.
- Axiom 4 will generate boundary disputes. The acceptance cases serve as precedent.
- The follow-on SPEC is mechanical: candidate schema, crosswalks, collector contract, decay defaults, and three reconciliation checks (declared-but-absent, present-but-undeclared, lifecycle mismatch).

## Open questions

- Who ratifies decay defaults when lenses disagree on staleness thresholds?
- Does the facet flag for infrastructure services need a controlled vocabulary?
