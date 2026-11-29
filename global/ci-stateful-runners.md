# Stateful Runner Hygiene for CI

Cross-cutting rule for CI on persistent self-hosted runners (e.g.
`cortex-cts`, toneroot/infra runners). Applies to every agent authoring or
modifying workflows, and to every agent interpreting CI results.

## Core principle

A persistent self-hosted runner is a **stateful machine**, not a clean
environment. Its workdir accumulates checkouts, sparse-checkout state,
`.dockerignore` files, `/tmp` paths, and an ambient Python/toolchain
environment — written by *whichever job ran last*. Anything in CI that
assumes a clean environment becomes a state-dependent hazard.

Observed instances:

- `build-cts-backend` failed on `COPY application/app_lib/` because
  `db-tests` had left a whitelist `.dockerignore` (`*` + `!webapp`) at the
  shared workdir root — the build's context was filtered to `webapp/` only.
  Fixed by isolating the context under a dedicated `ctx/` dir (AttunementWeaver
  #139).
- A toneroot pipeline race where two jobs shared `/tmp/<repo>` as a scratch
  checkout path.
- `verify-dependencies` permanently red because `pip check` validates the
  runner's ambient site-packages (broken `torch`→setuptools,
  `twine`→rich resolution), not the project's environment.

The fixes that hold treat the mechanism, not the instance.

## Rules

1. **Build contexts MUST be dedicated directories.** Never run
   `docker build`/`buildx` with the workflow workdir root as context on a
   shared runner — foreign `.dockerignore` files and leftover checkouts
   silently rewrite the context. Check out into a purpose directory
   (`ctx/repo`, `ctx/other-repo`) and build with `--context ctx`. Add a
   fail-fast existence check for required context inputs rather than letting
   a BuildKit checksum error be the message.
2. **Scratch state MUST be namespaced per run.** Use `$RUNNER_TEMP`,
   `mktemp -d`, or a path containing the run identifier. Never a fixed shared
   path (`/tmp/<repo>`, `_work/<repo>/<repo>/`) for checkouts, bundles, or
   intermediate state another job could read or leave behind.
3. **Environment-sensitive checks MUST run in a fresh environment.**
   `pip check`, dependency audits, version probes, and similar checks run in
   a job-created venv or container — never against the runner's ambient
   site-packages or toolchain. The ambient env is shared mutable state and is
   allowed to be dirty.
4. **Checkouts MUST NOT rely on prior workdir state.** Assume the checkout
   path may contain a different repo layout, sparse pattern, or ignore file
   from a previous job. `actions/checkout` `clean: true` cleans only inside
   its `path:` — it does not remove foreign files elsewhere in the workdir.
5. **Write a repository `.dockerignore` deliberately per Dockerfile.** A
   whitelist-style ignore authored for one Dockerfile (e.g. Tilt frontend
   context) will poison any other build whose context root can see it.
6. **Local verification MUST mirror the CI gate.** When CI enumerates a fixed
   test set, run the same set locally before pushing — a narrower local gate
   is a false-green hazard (a missed file once shipped a mock that predated a
   select-then-predicate refactor; CI caught what local skipped).

## Failure classification discipline

Before calling a CI failure a flake or fixing anything, classify it.
**Reproduce on an unmodified baseline (clean `main`) when the cause is
ambiguous** — a deterministic failure on `main` is a defect, not a flake.

| Class | Signature | Action |
|---|---|---|
| **Persistent env defect** | Fails identically on clean `main`; depends on runner ambient state | Fix the mechanism or quarantine the check — an always-red gate trains people to ignore CI and is worse than no gate |
| **Persistent code defect** | Deterministic failure on clean `main` independent of runner state | Fix or file a tracked issue; do not dismiss as flake |
| **Transient state** | Leftover from a prior job (sparse pattern, stale checkout, `/tmp` path); self-corrects on a clean run | Fix the sharing mechanism if it recurs; one-off is ignorable |
| **Benign annotation** | Warnings/fallbacks that resolve correctly (deprecation notices, retry-once network flakes) | Track frequency; fix only if it escalates |

**Rule of thumb:** deterministic mock-expectation, checksum, and environment
failures do not self-heal. "Not in my diff" is not a classification — run the
baseline.

## Known active defects (as of 2026-11-29)

Chase these first; they are verified or strongly suspected persistent, not noise:

- **`verify-dependencies` / `pip check` (AttunementWeaver)** — always-red gate;
  runner ambient site-packages broken. Move the check into a job-created venv
  or scope it to the project env. *(persistent env defect)*
- **`test_casting_reconciler` AttributeError (AttunementWeaver)** — verified
  on unmodified `main` (3/3): `casting_reconciler.py:106`
  `except _s3().exceptions.NoSuchKey` evaluates `.exceptions` on a fresh
  `_s3()` call inside the except clause. *(persistent code defect)*
- **`test_durable_lease_ticket` stale-leasing (AttunementWeaver)** —
  deterministic mock-expectation failure; needs one clean-`main` baseline run
  to confirm classification. *(probably persistent)*
- **Gitleaks repo-history findings (AttunementWeaver)** — 54 history findings;
  triage/rotation backlog, not a merge blocker. Staged-file gate is correctly
  scoped.
- **Workdir-root state on `cortex-cts`** — mechanism remains after the `ctx/`
  fix; any future root-context build or ambient-env check trips the same way.
  *(persistent hazard class — this document is the systemic fix)*

## When the ambient environment is legitimately dirty

Do not "repair" the runner's ambient env as a side-effect of a CI fix unless
the task is environment repair — other jobs may depend on it. The fix belongs
in job-level isolation (venv, container, dedicated context dir), not in
mutating shared state to suit one workflow.
