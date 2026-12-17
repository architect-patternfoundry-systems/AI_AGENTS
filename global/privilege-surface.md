# Privilege Surface — cortex host

Registry of root-equivalent capabilities held by the agent account
(`cortex`) on the primary workstation/runner host, with the audit
machinery that watches them. Recorded so "accepted" stays revisited,
not permanent by default.

## Accepted capabilities (root-equivalent)

| Capability | Mechanism | Owner | Justification | Review by |
|---|---|---|---|---|
| `docker` group membership | `docker run --privileged -v /:/h` → host root | cortex (operator: ratwalster) | Container builds and Docker-based workflows run as this user | 2027-03-16 (quarterly, with credential rotation review) |
| Cluster-admin kubeconfig | `~/.kube/config` → `kubectl auth can-i '*' '*'` = yes; privileged pod → node root | cortex (operator: ratwalster) | Deploys, cluster ops, debugging via kubectl | 2027-03-16 (quarterly) |
| `gpu-evictor` NOPASSWD | `/etc/sudoers.d/storyloom-steward` | gpu-evictor service | Single-command scoped grant; acceptable shape | 2027-03-16 (quarterly) |

Broader `cortex ALL=(ALL) NOPASSWD:ALL` (`/etc/sudoers.d/foundry-identities`)
was removed 2026-12-16 — see removal runbook below.

## Containment caveat — read before trusting the audit

The tripwire and `/var/log/sudo-audit.log` guard against **drift and
accidents, not the agent itself**. The same account can stop the timer
or rewrite the log via docker or kubectl. The only tamper-evident
channels are off-host:

- **ntfy drift alert** — fires before the agent can act on it; keep it.
- **Loki via host Alloy** — NOT YET DEPLOYED on this host; the highest-
  value next step because it is the one log the agent cannot rewrite.
  Track as infra work.

Long-term containment requires scoped kubeconfig roles and rootless
docker — both intentionally deferred: they break current deploy/build
workflows. Revisit at each quarterly review.

## Tripwire (deployed 2026-12-16)

- `/usr/local/sbin/sudoers-surface-check` (root:root 0755) — diffs
  NOPASSWD holders in `/etc/sudoers` + `/etc/sudoers.d/*`, `sudo`/
  `docker`/`lxd` membership, and writable non-symlink unit files against
  `/var/lib/foundry-surface/baseline`. Delta → ntfy (high priority).
  `--rebase` re-captures after an approved change.
- `sudoers-surface-check.timer` — daily 06:30, root-owned system unit.
- `ExecStartPost` appends `journalctl -t sudo` via `--cursor-file`
  (`/var/lib/sudo-audit.cursor`) to `/var/log/sudo-audit.log` — durable
  past the journal's ~hour retention, no duplicate re-logging.
  Denied attempts ("a password is required") in this file are the
  friction metric that decides whether an `agent-sudo` broker is built.

## Broker design contract (build only if data justifies)

- Verbs map to reviewed templates in the repo — never free-form
  content on stdin (a tmpfiles entry can write/link/chmod anywhere).
- Argument validation: refuse to overwrite existing paths (`ln -T`,
  no `-f`); `realpath` checks to block traversal.
- Script and directory root:root, not writable by `cortex`.
- `logger -t agent-sudo` on every call, including arguments.

## Removal runbook (foundry-identities, 2026-12-16)

```bash
sudo -v   # prove %sudo password path FIRST — this is the only lockout risk
sudo mv /etc/sudoers.d/foundry-identities /root/foundry-identities.disabled.YYYYMMDD
sudo visudo -c
sudo /usr/local/sbin/sudoers-surface-check --rebase   # seed desired-state baseline
```

Rollback: `sudo mv /root/foundry-identities.disabled.YYYYMMDD /etc/sudoers.d/foundry-identities`
then `--rebase` again.
