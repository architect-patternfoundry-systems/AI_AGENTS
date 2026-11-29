# Generated-Artifact Contract

**Scope:** Workspace-wide. Applies to every committed file produced by a deterministic renderer from a declared source (routes, configs, scorecards, AGENTS docs, derived manifests).

**When to apply:** Whenever a renderer writes committed output. A generated file that drifts from its source is a silent two-truths defect — the class that caused provenance loss (unmerged `source_commit`), phantom-migration scares (cold-render key diffs), and stale-route exposure in the edge pipeline.

## Core principle

A committed generated artifact is a *checkpoint of a render*, not a document. Its validity is a function of three properties — content ≡ render(source), provenance resolves on the default branch, and key stability — and each property needs its own verification. Checking one and inferring the others is how the drift incidents recurred.

## Rules

### 1. Declare generated artifacts

Every committed generated file carries a header naming its renderer and regeneration command, and is registered in the repo's `## Local declarations` block or the pgov `generated_artifacts` registry. If a file is generated and undeclared, it is indistinguishable from a hand-maintained file and will be hand-edited.

### 2. Every renderer needs a `--check`/`--validate` mode

Compare committed artifact ≡ fresh render, exit non-zero on diff, write nothing. `scripts/render_opentofu_routes.py --check` is the reference implementation. A renderer without a check mode makes drift undetectable except by accident.

### 3. The check runs in CI on the source-change path

Pre-commit hooks are opt-out (--no-verify, missed hooks, agents without hooks installed). The durable gate is the CI job that watches the *source file*: a PR that edits `config/app-intent.yaml` without re-rendering must fail. The routes drift persisted through multiple main commits precisely because enforcement was local-only.

### 4. Provenance stamps must resolve on the default branch

`source_commit` recorded from a working tree names whatever HEAD happened to be — including unmerged local merge commits that never exist on `origin/main`. The `c6dd3b6` stamp was literally unresolvable: not stale, *unverifiable*. Rule: either stamp post-merge (render after the source PR merges), or verify ancestry (`git merge-base --is-ancestor <sha> origin/<default>`) at check time.

### 5. Semantic equality beats stamp equality

The renderer's `--check` correctly pops `source_commit` before comparing — content equality is the drift signal; the stamp is provenance, a separate check. Conflating them either re-renders on every commit (stamp churn) or misses real drift (stamp present, content wrong).

### 6. Key/address stability is part of the contract

When generated keys feed `for_each` or equivalent addressing, the key set *is* state identity. A rename is a destroy/recreate event even when content is unchanged — the 64-key cold-render diff would have migrated the entire edge DNS table if applied. Renderers that own addressed keys need a golden-file or key-stability test, and key changes must be flagged in the diff, not hidden inside it.

### 7. Carry-forward semantics documented at the tool

Renderers that preserve existing keys/fields on warm render must document (a) where carry-forward state is read from, (b) that a cold render (absent artifact / wrong output path) normalizes differently, and (c) the environment variables that locate the artifact. The phantom-rename scare came from `--output` pointing at a nonexistent file, silently disabling carry-forward — a path artifact indistinguishable from a real diff until investigated.

### 8. Destructive diffs require tombstones

Removal of managed entries is explicit opt-in (`--allow-removals`), never a side effect of re-render. A renderer that silently drops entries converts manifest deletions into undeclared destroys.

## Verification checklist

- [ ] Artifact header names renderer + regen command
- [ ] `check_cmd` exits non-zero on drift, zero on match
- [ ] Check runs in CI when the source file changes
- [ ] Provenance field resolves on default branch (ancestry-verified)
- [ ] Keys feeding resource addressing have a stability guard
- [ ] Cold vs warm render behavior documented in tool help/docstring
- [ ] Removals require explicit flag

## Related

- `gitops-live-state-discipline.md` — tofu/Flux application of generated artifacts to live state (moved blocks, adoption)
- `cross-repo-agent-alignment.md` — renderer + artifact spanning repos is a producer/consumer coupling; ship order and tracker ownership apply
- `repo-local-declarations.md` — artifact index/taxonomy is a declared dimension
