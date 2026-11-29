# Cross-Repo Agent Alignment

Cross-cutting rules for agents working in the multi-repository workspace
(`application`, `infrastructure`, `neural_mesh_canvas`, `AttunementWeaver`,
`AI_AGENTS`, and siblings). Applies whenever an agent's finding could exist
in — or be actionable by — another repo or another agent's session.

Companion doc: `global/ci-stateful-runners.md` (failure classification) —
read that first; this doc assumes the classify-then-act discipline.

## Core principle

The workspace is **one system split across repos**, and agents are **one
workforce split across sessions**. Vendored and copied code means identical
defects live in multiple repos; shared runners and shared infra mean
identical hazards live in multiple pipelines; separate sessions mean
findings evaporate unless they land in durable, cross-agent-visible places.
A fix that stops at repo boundaries propagates half its value.

## The relay pattern

The loop that has repeatedly paid off — codified as the expected flow:

1. **Classify** the failure (persistent env / persistent code / transient /
   benign — see `ci-stateful-runners.md`). Baseline-verify on clean `main`
   when ambiguous. "Not in my diff" is not a classification.
2. **Fix the mechanism**, not the instance.
3. **Propagate**: grep sibling repos and sibling manifests for the same
   signature — the check is cheap and hits disproportionately often.
4. **Track** each confirmed sibling instance as an issue in the *owning*
   repo — with class label, evidence, and a fix direction — never only in
   your session transcript.
5. **Codify** the pattern in `global/` when it is cross-cutting; one doc
   per convention, via PR, left for review/consensus.
6. **Report evidence back** to the governing PR/issue — sessions are
   ephemeral; the PR is the durable record the next agent loads.

## Rules

1. **Defect signatures MUST be checked across sibling repos.** Vendored
   code, vendored workflows, and copied adapters carry identical bugs.
   A grep for the signature in each sibling is part of "done."
   *(AttunementWeaver's `except _s3().exceptions.NoSuchKey` existed in
   nmc at three sites — nmc#218.)*
2. **Findings land in the owning repo's tracker.** An agent diagnosing a
   defect in repo B from a session rooted in repo A files the issue in B,
   labeled by class, with reproduction and a fix direction.
   *(AW#140/#141 were filed from a different repo's session.)*
3. **Governance PRs are the evidence channel.** Cross-repo confirmations,
   additional instances, and amendments go as comments on the governing
   PR — that is what the next agent reads. *(nmc posted its #218
   confirmation onto AI_AGENTS#24.)*
4. **State-dependent fixes verify under reproduced conditions.** A fix
   for a state or concurrency bug is proven by the same concurrency/state
   that caused it — a green sequential re-run proves nothing. Seek or
   describe the reproduction condition in the PR.
   *(The `/tmp/infra` scratch-path fix verified itself on the next
   concurrent backend+worker merge.)*
5. **Test doubles MUST raise production-typed errors.** A stub raising
   `Exception("NoSuchKey")` under a typed `except` clause makes the typed
   branch unreachable under test — false coverage that hides the very
   defect it models. Doubles raise the real client error (`ClientError`
   with real codes for boto3) or the test is dishonest.
   *(nmc's typed branch was unreachable until stubs raised `ClientError`;
   fixing both together produced the suite's first all-green run.)*
6. **Parallel-config drift is a defect, not "two truths."** When two
   manifests or two configs claim to describe the same thing, divergence
   is a bug to reconcile or collapse — SSOT. Flag it when found.
   *(The CI bot bumped `apps/toneroot/deployment.yaml` while Flux applied
   `apps/toneroot/app/deployment.yaml` — the rollout didn't move until
   the second file was bumped.)*
7. **Topology changes MUST audit dependent config.** Adding a hostname,
   ingress, or route means auditing everything that pins an origin:
   OAuth redirect bases, CORS/CSP lists, cookie domains, sealed-secret
   URLs. *(A new public ingress existed while `OAUTH_REDIRECT_BASE`
   still named a dead dev host — every OAuth flow NXDOMAIN'd.)*
8. **Long-lived branches rebase onto latest `main` before building on
   shared files.** Parallel merges silently drop fields from branches
   cut from stale main. *(A feature branch needed a rebase to restore
   `workspace`/`lyricsShown` fields merged in the interim.)*
9. **Multi-hostname services SHOULD derive browser-visible origins from
   the request**, not a pinned env var — when an upstream allowlist
   (OAuth registered URIs, host rules) bounds the outcome. Every legit
   hostname then works without config rotation; unregistered hosts fail
   upstream, not in your code. Derive `https` for public hosts — TLS
   termination position is an infra detail the app can't trust.
10. **Cross-reference, don't duplicate.** A rule that already lives in a
    `global/` doc or the operating protocol is cited, not re-stated — the
    hierarchy is the SSOT for rules the same way repos are for code.

## When the ambient environment or runner state is implicated

Do not mutate shared state (runner site-packages, shared workdir,
another job's checkout) to make one job pass — isolation fixes belong in
the job. Full rules: `ci-stateful-runners.md`.

## Where each class of rule lands

| Rule type | Home |
|---|---|
| Cross-cutting convention (all repos, all agents) | `global/` doc + protocol block + README index |
| Technology-specific pattern | `domains/<tech>/rules.md` |
| Workspace/repo-specific override | `context/` + repo `AGENTS.md` |
| Time-stamped decision with alternatives | `global/adr/` |
| One-off incident learning | `global/incidents/` |

New `global/` docs require review/consensus — open the PR, announce it
to the peer channel, leave it unmerged.
