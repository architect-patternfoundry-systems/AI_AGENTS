# Agent Base Freshness & Worktree Hygiene

Cross-cutting rule for every agent that edits code. Working on a stale or
already-merged base produces diffs that cannot merge cleanly and must be
re-ported onto the current upstream — rework for the agent, review noise,
and regression risk when the port silently collides with intervening
refactors. CI is the arbiter of correctness, not the local diff.

## Observed instances

- `application` repo, 2026-12-17 (PR #408): an agent began an SFX feature
  on a checked-out branch whose PR had merged 12 days earlier — 116
  commits behind `origin/main`. Upstream had since moved `sfx.download`
  into a Celery task and refactored the publish path, so the edits had to
  be re-ported onto `origin/main` in a fresh worktree. A pre-flight
  `gh pr list --head` would have caught it in seconds.
- Foreign uncommitted changes: the same checkout carried working-tree
  modifications in files the agent needed to edit (authored by a prior
  session/agent). Reverting the agent's own edits required surgical
  hunk-level restore to avoid destroying someone else's WIP.

## Rules

1. **`git fetch origin` before the first edit — always.** Never assume a
   checked-out tree is current. The cost is one command; the failure mode
   is an unmergeable diff discovered after the work is done.
2. **Check the branch's PR state.** `gh pr list --head <branch> --state all`.
   A branch whose PR is merged or closed is **read-only**: branch fresh off
   `origin/main` (`git switch -c feature/<name> origin/main`). Do not stack
   new edits on it and do not reuse it as a base.
3. **Check divergence.** `git log --oneline origin/main..HEAD` and
   `git log --oneline HEAD..origin/main`. If the base is behind upstream,
   rebase or branch fresh — do not layer new work onto an outdated base and
   hope the merge resolves itself.
4. **Check for foreign WIP.** `git status --short` — if files the task
   needs already carry uncommitted changes that aren't the agent's own, do
   not edit in place and do not revert them. Isolate the work in a fresh
   worktree so foreign changes are neither swept into the commit nor
   destroyed by cleanup.
5. **Prefer fresh worktrees over shared checkouts.** For any new task:
   `git worktree add <dir> -b feature/<name> origin/main`. A worktree
   guarantees a clean `origin/main` base, sidesteps whatever branch/dirty
   state the main checkout is sitting on, and isolates parallel agents.
   Remove the worktree when the PR merges (`git worktree remove`); do not
   abandon stashes inside it.
6. **Commit and push early.** A working tree left diverged for days rots —
   every upstream merge widens the eventual port. Push a draft PR once the
   shape is stable; let CI arbitrate early rather than at the end.
7. **Record the base SHA in session evidence.** Where the repo declares a
   `session_evidence` channel, note the `origin/main` SHA the work was
   based on — makes postmortems and re-ports trivially reconstructible.

## Detection quick-check (copy/paste)

```bash
git fetch origin
git branch --show-current
gh pr list --head "$(git branch --show-current)" --state all
git log --oneline origin/main..HEAD | head
git log --oneline HEAD..origin/main | head
git status --short
```

If the PR state shows merged/closed, or `HEAD..origin/main` is non-empty on
a feature branch, stop and create a fresh worktree before writing code.
