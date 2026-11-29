# GitOps & Live-State Discipline

Convention for agents that mutate or diagnose Kubernetes workloads in a
Flux-managed cluster. Codifies failure classes observed in production
sessions (2026-11) where live mutations, stale references, and
file-vs-cluster drift produced silent regressions and thrash.

## Core principle

**The cluster and Git are two truths until Flux reconciles them.** Any
live-object change without a Git change (or a suspended kustomization) is
temporary state that reverts, diverges, or thrashes on the next
reconcile. Any Git change without reconcile inspection is an unverified
intention. Durability lives in Git; truth-at-runtime lives in the
kustomization's applied state.

## Rules

1. **Check Flux ownership before any live mutation.** Before `kubectl
   patch/set/replace/delete` on a workload object, inspect
   `metadata.labels["kustomize.toolkit.fluxcd.io/*"]` and trace to its
   Kustomization and source branch. For a dev-session effect, suspend
   that kustomization (and mirror `resume` in the teardown path); for a
   durable effect, change Git — a live patch on an unsuspended owner
   reverts silently within its reconcile interval.
   *(`kubectl set env NANNY_MODE=dev` and a `kubectl replace` of
   `gpu-nanny-controller` were reverted by
   `kustomization/gpu-nanny-controller` every ~10min, producing
   ReplicaSet thrash; `campfire-purge` CronJob `suspend` was reverted by
   `kustomization/poh-api`.)*

2. **Report durability in four states, separately.** Every repair
   reports: (a) local commits, (b) live-object state, (c) remote
   publication, (d) reconciler ownership. Never claim "GitOps" or
   "durable" for a workload Flux does not manage — local commits and
   `kubectl apply` are not reconciled state.
   *(A telemetry-ingestor repair was live-validated while its manifest
   existed only as local commits on an unmanaged repo — live, pushed,
   and reconciled were three different things.)*

3. **Ship producer/consumer changes in dependency order.** When a
   producer (controller, admission filter, parser) must understand a
   field before a producer config carries it, land the consumer first —
   or land both with the field ignored until read. Unknown fields are
   ignored by older consumers only if the reader tolerates them.
   *(The `deploy_name` registry field was staged to require the
   controller change honoring it; either order was safe because
   `_load_tenant_registry` ignores unknown keys, but the fix is inert
   until both halves are live.)*

4. **Classify policy/capacity blocks as waitable, not errors.** A
   request blocked by residency, serialization, or admission policy is
   valid work awaiting capacity — queue/wait semantics, not terminal
   failure. The caller that turns `admission_block` into an ERROR
   release is the defect, not the admission.
   *(ADR-041 documents `capacity_blocked_by_resident_tenant` as
   `valid_request_awaiting_explicit_tenant_switch`; the Temporal worker
   burned six whisper leases into ERROR by treating the annotation as a
   verdict. Correct output: retryable `gpu_capacity_wait`, not
   non-retryable `lease_terminated`.)*

5. **Stale references to dormant workloads are a defect class.** Service
   names, deployment names, and registry keys outlive the workloads they
   were minted for. Before trusting a name, check that its object is the
   live one (`spec.replicas`/`availableReplicas`), not a dormant
   sibling. When keying differs from the live Deployment name, prefer an
   explicit indirection field (`deploy_name`) over renaming — renames
   cascade through evidence keys, serialization groups, and notes.
   *(`SERVICE_CONFIGS` mapped `whisper` to `toneroot-whisper-service`
   (0/0, dormant 88d) while the running worker was `whisper-worker`
   (1/1) — every lease was charged the full cold-start estimate;
   `cts-worker` hit the same dormant name at `/transcribe` →
   `Connection refused`.)*

6. **Registry/protocol default assumptions fail on plain-HTTP
   registries.** `docker buildx imagetools`, `docker manifest`, and most
   registry clients default to TLS; on an HTTP registry they fail with
   "server gave HTTP response to HTTPS client." Prefer the registry
   manifest API (`GET`/`PUT /v2/<name>/manifests/<tag>`) which is
   scheme-explicit, or configure insecure-registries on the build
   context — not ambient credentials.
   *(Every `reusable-build-and-deploy.yaml` candidate→release promote
   failed on `imagetools create` until replaced by a manifest PUT; the
   infra repo's workflow copy had diverged and never hit the bug.)*

7. **`completed` is not a status contract.** A task reporting
   `completed` while publishes failed, downloads 403'd, or auth lookups
   degraded produces false evidence downstream. Per-item outcomes or a
   `partial` state belong in the result payload; do not read task
   success as item success.
   *(A downloader task logged `status: completed` with three failed
   songs and every Nexus publish erroring on `active_profile_uuid`.)*

8. **Identity is deployment-scoped in single-active-user systems; carry
   it in params/env, not a DB round-trip.** When the API layer has no
   per-request user ("anonymous"), resolving ownership by re-querying
   the users table at worker time creates a secret-role dependency that
   breaks under rotation/lockout. Prefer `params['profile_uuid']` →
   `env` → DB fallback.
   *(`cortex_db_admin` went NOLOGIN under the credential-rotation
   rollout; every Nexus publish failed `requires active_profile_uuid`
   though the enqueue caller already knew the identity.)*

9. **Credentials never appear in diagnostics, logs, or CI output.** Run
   gitleaks before push; capture evidence via `secretKeyRef`/pod env,
   not literals. *(The incident postmortem in
   `global/incidents/archive/2026-11-24-credential-exposure-rotation/postmortem.md`
   covers the full containment/rotation protocol — cited here, not
   duplicated.)*

10. **Apply Git manifests through the same tool Flux uses.** `kubectl
    apply -f` on a raw manifest skips kustomize's hashing/nameReference
    transforms (e.g. hashed `gpu-tenant-registry-*` ConfigMap names) —
    the applied spec diverges from what Flux rendered. Use
    `kubectl apply -k <kustomization-dir>` for parity.
    *(The nanny prod-spec restore needed `-k` to preserve the hashed
    tenant-registry volume reference.)*

11. **Secret consumer census MUST grep literal env values, not only
    `secretKeyRef`.** Workloads occasionally carry hardcoded or inline
    credential values outside `secretKeyRef`/`envFrom`. A rotation
    inventory that searches only secret references silently misses those
    consumers and breaks them at cutover.
    *(`storyloom`/`synthesis-worker` missed the MinIO root rotation during
    the Stage-5 inventory until literal env values were audited.)*

12. **Strip literal `value` before migrating an env var to `valueFrom`.**
    A 3-way `kubectl apply` strategic merge retains the previous literal
    `value` alongside the new `valueFrom`, which fails Kubernetes API
    validation (`may not be specified when value is not empty`). Remove
    or null out `value` explicitly in the patch/migration step.
    *(`storyloom-api` repoint failed mid-apply due to the retained
    literal `value` key.)*

13. **Explicit Kustomize `resources:` lists silently skip unlisted files.**
    Dropping a new manifest or sealed secret into a Kustomize directory
    without adding it to `kustomization.yaml` emits no error and never
    applies the object. Always verify inclusion against rendered output
    (`kustomize build` / `kubectl kustomize`).
    *(`storyloom-minio-creds` remained invisible to Flux until explicitly
    added to `resources:`.)*

14. **`subPath` secret and ConfigMap mounts never live-reload.**
    Kubernetes does not project secret/ConfigMap updates into `subPath`
    volume mounts — pods hold stale bytes indefinitely until restarted.
    Any cutover or rotation touching a `subPath`-mounted secret requires
    an explicit pod rollout/restart and live verification.
    *(pgbouncer credential cutover held stale mounted bytes until
    restarted.)*

15. **Entrypoints MUST NOT mutate read-only mounts or rootfs.** Container
    startup scripts that append to or rewrite mounted config files (or
    write under a read-only root filesystem) fail into `CrashLoopBackOff`.
    Verify mount/rootfs writability and guard mutating entrypoint logic
    (or stage to an explicit writable `emptyDir` / `/tmp`).
    *(pgbouncer `DB_USER` userlist-append check triggered
    `CrashLoopBackOff` on a read-only mount.)*

## Where each class lands

- Repo-local `AGENTS.md`: project-specific lifecycle (e.g. the
  storyloom Tilt ↔ Flux nanny contract — suspend → overlay →
  auto-restore).
- This doc: cluster/GitOps failure classes shared by every repo in the
  workspace.
- `cross-repo-agent-alignment.md`: how findings propagate across repos.
