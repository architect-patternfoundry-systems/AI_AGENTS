# ADR-046: Metered Hosted Compute — Self-Hosted Primary with Guarded Break-Glass

* **Status**: Proposed
* **Date**: 2026-12-21
* **Decides**: Where gated CI checks execute, when metered GitHub-hosted minutes may be spent, and how the routing fails when neither pool is available
* **Related**: ADR-028 (Service Delivery and Break-Glass Recovery Framework), ADR-041 (GPU Tenancy Model — analogous governed-resource pattern), `global/ci-stateful-runners.md` (PR #24 — runner state hygiene), workspace `AGENTS.md` (self-hosted runner notes: toolcache symlink, passwordless sudo)

---

## 1. Context & Problem Statement

In December 2026 the org's GitHub billing gate began refusing `ubuntu-latest`
jobs at startup — *"recent account payments have failed or your spending limit
needs to be increased."* The failure is **pre-execution**: the workflow's jobs
never start, so gates defined entirely on GitHub-hosted runners silently stop
existing. The infrastructure repo's `secret-scan` gate (gitleaks over incoming
commit ranges) stopped running entirely; nothing was scanned.

Three properties of the failure constrain the solution space:

1. **Two distinct billing failure modes exist — only one is observable.**
   `GET /orgs/{org}/settings/billing/actions` exposes quota usage
   (`total_minutes_used` vs `included_minutes`, paid usage), but the
   *payment-health* state is not exposed via API. A "check credits, then pick
   a runner" pre-check reports healthy right up until a declined charge
   grounds the runner pool. The only reliable detector for the actual failure
   mode is the job-start failure itself.
2. **A billing pre-check also breaks the secret-isolation contract.** Reading
   org billing requires a billing-scope credential in the repo — which
   conflicts with ADR-028's requirement that PR validation run in a
   secret-free stage.
3. **The self-hosted pool exists but is not a free lunch.** `cortex` runners
   are stateful (toolcache RUNPATH chimera incident, 2026-12-16), sit on the
   tailnet with passwordless sudo, and — as the trust root for any job they
   run — can falsify a gate's verdict even when inputs are pinned. Runner
   compromise is the standing risk; `ubuntu-latest`'s value is an ephemeral,
   off-tailnet trust boundary.

Separately, the estate's FinOps/ZBB posture treats hosted minutes as a
**metered resource**: spending them requires justification, and repair of the
billing gate is itself gated on demonstrated capacity to absorb cost — the
constraint is durable, not transient. This mirrors the GPU tenancy posture
(ADR-041): scarce capacity gets an admission decision, not ambient consumption.

The general problem: **CI routing needs a policy for when metered compute may
be spent, that stays correct under failure modes the billing API cannot see.**

## 2. Decision

GitHub-hosted runner minutes are a **metered, governed resource**. CI gates
in this estate route as follows:

1. **Self-hosted is the primary leg for gated checks.** Zero billing spend in
   steady state; precedent already exists (`manifest-validation.yaml`, PR
   validation builds per storyloom PR #5).
2. **`ubuntu-latest` is a deliberate break-glass leg** — it runs only when
   the self-hosted leg `failure`s or is `skip`ped. The spend is itself the
   exception event: each invocation is a visible, auditable marker that the
   local pool could not serve. Under ZBB this is the correct shape — metered
   capacity consumed only on a recorded exception, never ambiently.
3. **Fork guard on the self-hosted leg.** `pull_request` events whose head
   repo differs from the base repo route to the hosted leg instead — external
   checkouts never execute on the tailnet host. When both billing and the
   fork guard exclude a run, the gate fails closed; an unscan-able external
   PR is correctly blocked.
4. **Single definition, two legs.** The scan body lives in a `workflow_call`
   reusable workflow taking `runs_on` as input (pattern:
   `reusable-build-and-deploy.yaml`), so primary and fallback legs cannot
   drift.
5. **Bounded queue wait.** `timeout-minutes` on the job caps self-hosted
   queue residence (default GitHub behavior holds a queued job ~24 h before
   failing, which would deadlock the fallback); a timed-out leg reports
   `failure` and triggers the break-glass leg.
6. **A summary gate job is the branch-protection check** — `if: always()`,
   succeeds iff at least one leg succeeded; fails closed otherwise.
7. **Stateful-runner hygiene applies to the self-hosted leg** per
   `ci-stateful-runners.md`: install artifacts under `$RUNNER_TEMP` (no
   `/tmp` squatting on the persistent host), inputs pinned (actions by commit
   SHA, gitleaks by sha256), `permissions: contents: read`, no secrets in the
   job.
8. **Local execution remains the zero-cost fallback for humans.** gitleaks
   is a static binary; the identical gate invocation runs on any dev box in
   ~30 ms, so CI unavailability never forces blind pushes.

## 3. Consequences

- Steady-state Actions spend for gated checks drops to zero; the metered leg
  burns ~1–2 wall-clock minutes only during runner-pool outages (or fork PRs,
  while billing permits).
- The gate's trust root on the primary leg is the self-hosted host. Pinning
  protects the *inputs* (binary, actions); it cannot protect the *verdict* —
  a compromised runner can report `no leaks found` for anything. This is
  accepted residual risk, bounded by `contents: read`, no secrets, the fork
  guard, and the fact that every existing self-hosted job already sits on
  this trust root.
- Workflows that adopt this pattern get billing-outage resilience without a
  billing-scope credential — detection *is* the failure, not an API probe.
- No smaller hosted SKU exists: `ubuntu-latest` (Linux, 1× multiplier) is
  the billing floor; the larger-runners tier only goes up. Runner class is
  not a spend lever — invocation frequency is.
- If billing is repaired (subject to FinOps guardrail capacity), nothing
  auto-reverts: the routing stays self-hosted-primary, and the hosted leg
  remains deliberate spend. An explicit future decision is required to move
  back to hosted-primary.

## 4. Alternatives Considered

- **Billing-API pre-check + dynamic `runs-on`** — the proposed "check credits
  first" design. Rejected: blind to the payment-failure mode that actually
  occurred (§1.1), requires a billing-scope secret that violates ADR-028's
  secret-free PR stage (§1.2), and adds a stateful decision point whose
  staleness is itself a failure mode.
- **`ubuntu-latest` primary + self-hosted fallback** — correct trust ordering
  (ephemeral/off-tailnet in steady state) but inverted economics: burns
  metered minutes on every run and would silently resume spending if billing
  is repaired. Rejected under the ZBB posture.
- **Self-hosted only, no fallback** — simplest, but the gate dies with the
  homelab: a runner outage + a pending PR means either no merge or an
  unscanned merge. Break-glass exists precisely so "gate unavailable" never
  becomes "gate bypassed" (ADR-028 principle applied to CI itself).
- **Smaller/cheaper hosted runner** — does not exist (§3); rejected as
  infeasible, not merely undesirable.
- **Wait out the billing fix** — the repair is gated behind FinOps/ZBB
  guardrail capacity checks and, even then, metered. "Fix the payment method"
  is a finance decision outside this ADR's scope; the routing policy is
  correct under both repaired and unrepaired billing.

## 5. Evidence & References

- Triggering failure: infrastructure repo, `secret-scan` run 50956856191 —
  "The job was not started because recent account payments have failed or
  your spending limit needs to be increased."
- First implementation: `infrastructure` repo PR #638 —
  `.github/workflows/secret-scan.yml` (router) +
  `.github/workflows/reusable-secret-scan.yml` (workflow_call scan body with
  `runs_on` input); self-hosted precedent from `manifest-validation.yaml`
  (three `runs-on: self-hosted` jobs).
- Billing API surface: `GET /orgs/{org}/settings/billing/actions` exposes
  minutes usage; no payment-health field.
- Stateful-runner incidents motivating the hygiene requirements: toolcache
  RUNPATH chimera (workspace `AGENTS.md`, 2026-12-16); runner-isolation
  residual risk (storyloom issue #6); `global/ci-stateful-runners.md`.
- Analogous governed-resource pattern: ADR-041 GPU tenancy (registry +
  admission + lease) — this ADR applies the same "scarce capacity gets an
  admission decision" model to hosted CI compute.
- Local fallback verified: gitleaks 8.x static binary runs the identical
  gate (`--log-opts <base>..<head> --config .gitleaks.toml`) in ~30 ms on
  dev hosts; CI-unavailable never means unscannable.
