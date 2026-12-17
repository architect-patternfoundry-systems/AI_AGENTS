# Reusable Workflow Drift Registry

`reusable-build-and-deploy.yaml` is vendored per-repo — each copy was
ported from `application`'s upstream and has since diverged in both
directions. This doc is the registry of **which copy has which features**,
so the next port knows what it is missing rather than rediscovering it
at incident time.

Known drift instance (2026-12): storyloom's copy was ported before
upstream gained registry layer caching, tag-immutability, and
runtime-import validation — discovered only when a cold-build
investigation (#115) compared the copies. The symmetric risk exists in
reverse: storyloom's PR-validation isolation and fail-loud manifest
loop postdate the port and are absent upstream.

## Feature matrix

| Capability | `application` (~973 lines) | `storyloom` (~350 lines) | `infrastructure` (~60 lines) |
|---|---|---|---|
| Registry layer cache | `type=registry, ref=<img>:cache, mode=max` | `type=registry, ref=<img>:buildcache, mode=max` (#115) | `type=gha, mode=max` |
| Tag immutability (digest pre-check + post-verify) | yes | no | no |
| `runtime_import_check` (in-container import validation) | yes | no | no |
| `INFRA_SSH_KEY` chore(deploy) manifest loop | yes | yes (ported; adds fail-loud `exit 1` on absent manifests) | no |
| PR-validation isolation | `validate_only` input exists; **no caller uses it** (push + dispatch only) | `push_image` + `pull_request` gates — load-bearing, primary gate | no |
| `INTERNAL_PYPI_URL` plumbing | yes | no | yes |
| `base_image_override`, `pre_build_script`, provenance/attestation (`emit_deploy_attestation`, `expected_source_repo`, `manifest_registry_mode`, `candidate_suffix`, `provenance_verification`) | yes | no | no |
| Untracked-files check | yes | yes | no |

## Same concept, different names

The most expensive divergence is the parameter surface — the same
concepts evolved under different names, so unification is reconciliation,
not copy-paste:

| Concept | `application` | `storyloom` | `infrastructure` |
|---|---|---|---|
| Validation mode | `validate_only` | `push_image: false` | — |
| Build context | `build_context` | `build_context` | `docker_context` |
| Infra repo path | `infra_directory` | `infra_directory` | `infrastructure_directory` |
| Cache ref tag | `:cache` | `:buildcache` | (gha backend) |

`validate_only` and `push_image: false` are the same idea evolved twice.
Any canonical workflow must keep both names working (or alias them) for
the duration of migration.

## `infrastructure`'s copy is a different species

~60 lines, `docker_context`/`infrastructure_directory` naming, no
registry resolution, no manifest loop, gha cache. It shares the filename
but not the lineage — the shared name implies shared behavior it does
not have. Rename it or document it as its own workflow; do not port
features into it assuming the application lineage.

## When editing a copy

1. **Check this registry first.** A feature you assume exists may be
   upstream-only (or storyloom-only) in the copy you are editing.
2. **Port decisions belong in the PR description.** When a change lands
   in one copy, state explicitly whether siblings need it — silence is
   how the drift accumulated.
3. **Prefer mechanism over name.** The buildx cache mounts and
   `cache-from`/`cache-to` wiring are mechanisms; per-repo ref naming
   (`:cache` vs `:buildcache`) is cosmetic but should converge when
   touched anyway.

## Long-term: canonical shared workflow

The durable fix is one canonical file —
`uses: architect-patternfoundry-systems/<canonical-repo>/.github/workflows/reusable-build-and-deploy.yaml@ref`
from each consumer. Reconciliation prerequisites before that lands:

- Unify `validate_only` ↔ `push_image` (alias during migration).
- Decide the shared-core input surface vs per-repo overlays
  (attestation/provenance inputs, `INTERNAL_PYPI_URL`, import checks).
- Keep storyloom's PR-isolation boundary: nothing on the `pull_request`
  path may read or write registry refs (cache refs included).
- Rename or quarantine the `infrastructure` variant so its divergent
  semantics stop masquerading under the shared name.

Until then, this registry is the reference. Update the matrix when any
copy gains or drops a feature.
