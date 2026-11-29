# Secrets Lifecycle

Convention for how secrets are created, sealed, delivered, scoped, and
retired in this workspace. This replaces the generic secret-management
text in `global/security.md` (which predates the actual stack) — the
principles there still hold, but the mechanics live here.

Companion docs, cited not duplicated:

- `global/gitops-live-state-discipline.md` rules 9, 11–15 — credential
  hygiene in diagnostics, literal-env census, `value`/`valueFrom` merge
  trap, `resources:` list registration, `subPath` staleness, entrypoint
  mount guard.
- `global/ci-stateful-runners.md` rule 8 — local `.env`/credential files
  are generated artifacts, never the source of truth.
- `global/incidents/archive/2026-11-24-credential-exposure-rotation/postmortem.md`
  — the full containment/rotation protocol for exposed credentials.
  Read before any rotation or credential-scoping work.

## The layers, and which layer a secret belongs to

| Layer | Mechanism | Examples |
|---|---|---|
| Cluster-delivered secrets | sops+age sealed manifests under `apps/secrets/<ns>/` in the infrastructure repo, applied by Flux | `registry-minio-creds`, `storyloom-minio-creds`, `pgbouncer-userlist` |
| Local-operator credentials | generated `.env` files, gitignored, with a provenance header + regen command | OpenTofu S3 backend env (`tofu-state`) |
| Service-to-service identity | scoped per-consumer credentials, never shared root/admin | `tofu-state` MinIO user, `cts_backend_r44116`, successor DB roles |

The default direction is **scoped per consumer**. Shared root credentials
(MinIO root, PG superuser, `cortex_db_admin`) are a blast-radius problem —
they exist for bootstrap and emergencies, not as workload identity. When a
consumer needs credentials, mint a scoped identity first; reach for a
shared one only with an explicit reason recorded.

## Cluster secrets — the sops + Flux path

The workspace stack is **sops with age**, not Vault/cloud KMS. Flux
decrypts at apply time via its sops integration; nothing plaintext is
committed.

1. **Recipient comes from `.sops.yaml`, not memory.** The infrastructure
   repo carries `creation_rules` at its root (`encrypted_regex:
   ^(data|stringData)$`, an `age:` recipient). Check `.sops.yaml` in the
   repo — some vendored subtrees carry *different* recipients (e.g.
   `infrastructure/neural_mesh_canvas/.sops.yaml` is a local-dev key whose
   private half is gitignored). Sealing with the wrong recipient produces
   a secret Flux cannot decrypt — silently.
2. **Set `SOPS_AGE_KEY_FILE` explicitly.** The agent's env does not
   reliably carry it; point it at the real private key path for that
   repo's recipient.
3. **Seal with `sops encrypt -i` on the manifest**, then verify the
   result is a sealed document before committing — `data`/`stringData`
   values rendered as `ENC[...]` and the `sops:` metadata block present.
   Never commit plaintext "to be encrypted later."
4. **Register the file in the kustomization's `resources:` list.**
   Workspace secret kustomizations use explicit resource lists — a new
   file not in the list is silently skipped by Flux (no error, no drift
   signal). Verify the rendered set (`flux build kustomization` or the
   live object) rather than trusting the file's existence.
5. **Verify landing on the cluster**, not just the commit: the Secret
   exists in the target namespace, and the consuming pod sees the value
   (bearing in mind `subPath` mounts require a restart — see
   `gitops-live-state-discipline.md` rule 14).
6. **Delivery to consumers is `secretKeyRef`** — never a literal `value`.
   Migrating an existing literal env var requires stripping the stale
   `value` field from the live object first (rule 12, same doc).

## Local credential files

`.env` and similar local credential files are **generated artifacts**
(see `ci-stateful-runners.md` rule 8): never committed, never the source
of truth. When one is created as part of a fix:

- Give it a provenance header naming the source of truth and the exact
  regen command (e.g. `kubectl get secret <name> -o jsonpath=...`).
- Gitignore the path pattern, not just the one file.
- Prefer deriving it from the sealed layer over minting a second
  credential source.

## Rotation and exposure

Follow the incident postmortem (linked above) for the full protocol:
consumer census first — **including literal env values, not only
`secretKeyRef` references** — then rotation, then cutover, then
evidence. Key rules that recur:

- Consumer inventories that only search secret references miss
  hardcoded literals (this is rule 11 of the GitOps doc — it was earned
  by missing a live consumer).
- A credential that is "in use" is verified by authenticating against
  the real backend, not by tracing references.
- Drop dead/NOLOGIN identities from allowlists (e.g. PgBouncer
  `userlist`) in the same change that enforces auth — a leaked
  credential that still *authenticates* is a live key.
