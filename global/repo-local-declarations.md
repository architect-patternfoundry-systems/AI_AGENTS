# Repo-Local Declarations

Convention for rules that **cannot** be globally uniform. Several
conventions in this workspace legitimately differ per repository —
default branch name, branch prefix sets, merge gates, session-evidence
channels. Hardcoding one answer in `global/` would be wrong; leaving
them unenumerated makes every repo's `AGENTS.md` a scavenger hunt.

The mechanism: **global defines the dimensions and the fallback; each
repo declares its values.** Agents read one predictable block instead of
diffing whole files, and silence has a defined meaning.

## The dimensions

Every repo's `AGENTS.md` SHOULD carry a `## Local declarations` block
answering this fixed list. The global rule then says "per the repo's
declared X" instead of hardcoding.

| Dimension | Question it answers | Observed divergence |
|---|---|---|
| `default_branch` | What to branch off and PR into | `storyloom` = `master`; most others = `main` |
| `branch_prefixes` | Allowed branch names | sets overlap but differ (`hotfix/*`, `docs/*` present in some, absent in others) |
| `merge_gate` | What must pass before merge | strict CI+review vs. undeclared |
| `session_evidence` | Where session reports/artifacts go | **genuine conflict**: some repos *commit* to `docs/artifacts/` + index registration; others mandate `worklog/` untracked, never committed |
| `artifact_index` | Index file + entry format, if artifacts are registered | same mechanism (`ARTIFACTS.md`), different taxonomy (e.g. `ART-YYYYMMDD-NNN` IDs vs `[TAG]` narrative) |
| `exception_approver` | Who can approve force-push / direct-push / skip-backup | named in some repos, undeclared elsewhere |
| `backup_policy` | Whether critical-file edits require a `.backups/` copy first | mandated in some repos |
| `worktree_hygiene` | Extra rules beyond the global "prune or document" default | e.g. never-abandon-stashes clauses |

### Fallbacks — what silence means

When a repo is silent on a dimension, the **strictest observed
convention applies**:

- `default_branch`: detect from `origin/HEAD` — do not assume `main`.
- `branch_prefixes`: `feature/*`, `fix/*`, `docs/*`, `security/*`,
  `infra/*`, `hotfix/*` are all acceptable.
- `merge_gate`: PR required; no direct pushes to the default branch.
- `session_evidence`: keep it out of the commit — PR body or
  repo-declared channel only (untracked is the safe default).
- `exception_approver`: none — the exception is unavailable without a
  named approver.
- Everything else: follow the strictest form observed in the workspace.

### The block format

```markdown
## Local declarations

- default_branch: master
- branch_prefixes: feature/, fix/, docs/, security/, infra/
- merge_gate: PR + review; CI validation build must pass
- session_evidence: worklog/ (untracked, local-only — never commit)
- artifact_index: none
- exception_approver: <name or none>
- backup_policy: none required
- worktree_hygiene: prune on session end; no abandoned stashes
```

## Rules

1. **Read the declarations block before applying any repo-touching
   convention.** Default branch, prefix set, and merge gate all live
   there — a global habit (`git checkout main`, `git add .` proxy,
   direct push) is only safe if the declarations allow it.
2. **Do not paper over divergence with a "best practice" global
   rule.** Where repos differ legitimately, the fix is a declared
   value, not a new global default.
3. **Session evidence follows the repo's declared channel.** Some
   repos require committed artifact registration; some forbid it.
   When undeclared, do not commit session artifacts.
4. **Missing or stale declarations are a defect.** If a repo lacks
   the block, add it as part of the next housekeeping change; if a
   declared value no longer matches reality (e.g. default branch
   renamed), fix the declaration.

## Enforcement direction

`PlatformGovernance`'s landscape pattern — "registries declare *what
should be true*; checks verify it" — is the intended home for
enforcement: a `landscape/repo-conventions.yaml` can hold the expected
declarations per repo, and a `pgov` check can verify each `AGENTS.md`
carries a current `## Local declarations` block. Until that check
exists, the fallback table above governs undeclared repos.
