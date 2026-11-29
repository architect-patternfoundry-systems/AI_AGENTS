# AI_AGENTS — Agent Guide

Central governance repository for the workspace's hierarchical agent-rule
system. This file is the repository-local layer; `README.md` is the human
index.

## Conventions

- One doc per scope; additive appends to
  `policies/global/cross-agent-operating-protocol.md` at a distinct anchor —
  do not rewrite peers' blocks.
- `global/*.md` and `policies/global/*.md` auto-load for agents via
  `load_policies.sh` — new convention docs go there plus a README index line.
- Cite-don't-duplicate: protocol blocks link convention docs; convention docs
  link incident/postmortem evidence.
- Anchor rules to verified failure instances, not guessed best practice.

## Local declarations

Per `global/repo-local-declarations.md`.

- `default_branch`: `main`
- `branch_prefixes`: `docs/*`, `fix/*`, `feature/*`, `adr/*`, `chore/*` (observed)
- `merge_gate`: PR; global-layer docs require review/consensus sign-off before merge
- `session_evidence`: none committed — session outcomes land as merged docs + PR bodies
- `artifact_index`: `ARTIFACTS.md`
- `exception_approver`: none named
- `backup_policy`: none required
- `worktree_hygiene`: global default
