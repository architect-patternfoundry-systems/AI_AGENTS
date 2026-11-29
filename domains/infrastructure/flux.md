# Flux/Infrastructure Domain Rules

Rules and patterns for GitOps and infrastructure as code using Flux.

For cross-cutting cluster mutation, Flux ownership, Kustomize parity, and secret cutover discipline, read `global/gitops-live-state-discipline.md` and `global/adr/ADR-028-service-delivery-and-break-glass-recovery-framework.md`.

## Repository Structure
- `apps/` - Application deployments and Kustomize overlays
- `clusters/` - Cluster Flux Kustomizations and bootstrap config
- `globals/` - Shared cluster-wide configurations
- `namespaces/` - Namespace definitions
- `kustomization.yaml` - Root Kustomization

## Flux & Kustomize Patterns
- Use Kustomize for resource composition and `HelmRelease` for Helm charts.
- Always verify newly added manifests and sealed secrets appear in rendered output (`kustomize build` / `kubectl kustomize`); explicit `resources:` lists silently skip unlisted files.
- When applying manifests directly during authorized recovery or dev sessions, use `kubectl apply -k <kustomization-dir>` (never raw `-f`) to preserve Kustomize hash and `nameReference` transforms.
- Before any live mutation, inspect `kustomize.toolkit.fluxcd.io/*` ownership labels to locate the owning Kustomization and source branch.

## Commit Conventions
- Use conventional commits (`feat`, `fix`, `docs`, `chore`, `refactor`, `security`).
- Reference the tracking GitHub issue, ADR, or WORK item in commit messages/PRs when applicable.
- Keep each commit focused on one review question; run secret scans before push.

## Branch & Deployment Workflow
- `main` is the GitOps source of truth reconciled by Flux.
- Cut dedicated feature/fix branches (and per-agent worktrees for concurrent work) from latest `origin/main`.
- Validate locally (`kustomize build`, `kubeconform` per ADR-028) before opening a PR.
- Merge via reviewed PR into `main`; verify Flux reconciliation status rather than assuming a merge equals live cluster state.
- Report durability separately across four states: local commits, live object state, remote publication, and Flux reconciler ownership.

## Rollback Strategy
- Keep deployment history in Git; prefer `git revert` on `main` and verify Flux reconciles back to the target revision.
- For emergency break-glass recovery, follow the guarded `workflow_dispatch` + post-deploy verification contract in ADR-028 and reconcile hotfix tags back into Git.