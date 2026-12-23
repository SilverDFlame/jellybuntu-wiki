# Forgejo

> Self-hosted git forge for the jellybuntu repositories

| Field | Value |
|-------|-------|
| **Runs on** | VM `forgejo` (VMID 610), `192.168.10.20` |
| **Access** | `https://forgejo.discus-moth.ts.net` (Tailscale only) |
| **Ports** | 443 (web UI and API, via `tailscale serve`), 2222 (git over SSH) |
| **Database** | PostgreSQL `forgejo` on `db` VM, through PgBouncer (6432) |
| **Repo** | [`roles/forgejo/`](https://github.com/SilverDFlame/jellybuntu/tree/main/roles/forgejo) and [`host_vars/forgejo.yml`](https://github.com/SilverDFlame/jellybuntu/blob/main/host_vars/forgejo.yml) |

## Key Config

- Rootless Podman container run by the `ansible` user as a Quadlet unit; the image is pinned by digest
- The web server listens on localhost port 3000 only. `tailscale serve` publishes it on the tailnet with HTTPS
- Git SSH (2222) is open to the tailnet, the management VLAN and the media VLAN
- Hosts `jellybuntu` and `jellybuntu-wiki`. `jellybuntu-helm` is still on GitHub until Forgejo P3
- Push mirrors keep frozen GitHub copies of both repos up to date. Never push to those copies: the mirror
  overwrites them
- Forgejo Actions is off. CI runs in [Woodpecker](woodpecker.md), the only host webhooks may reach
- If the `db` VM is down, Forgejo is down
- Secrets come from [OpenBao](openbao.md), so the playbook stops early if OpenBao is sealed

## Backups

`forgejo-backup.timer` runs nightly at 04:30 and writes two independent copies:

| Copy | Location | Retention |
|------|----------|-----------|
| Offsite | restic repository on the external monitoring host | 7 daily, 4 weekly |
| NAS | `/mnt/storage/data/backups/forgejo`, encrypted with age | 30 days |

Restoring:

- **Database:** both copies hold a tar archive with `forgejo-db.dump` inside. In restic it is `forgejo-dump.tar`. On
  the NAS it is `forgejo-dump-<run>.tar.age`, which must first be decrypted with the age identity
  (`vault_forgejo_backup_age_identity` in SOPS). Extract `forgejo-db.dump` and load it with
  `pg_restore --no-owner --role=forgejo`. Do not use the `forgejo-db.sql` next to it: it is not restorable. The
  [restore drill](https://github.com/SilverDFlame/jellybuntu/blob/main/roles/forgejo/molecule/restore/prepare.yml)
  shows every step against a throwaway instance. On the real one, stop Forgejo first and load into an empty `forgejo`
  database. Do not copy the drill's deletes of mirrors and webhooks: they would remove the real ones
- **Data directory** (repos, LFS, SSH host key): use
  [`forgejo-restore-data.yml`](https://github.com/SilverDFlame/jellybuntu/blob/main/playbooks/utility/forgejo-restore-data.yml).
  It overwrites the live directory, so read its header and run its `rehearse` mode first

## Common Operations

```bash
# Deploy / reconfigure
./bin/runtime/ansible-run.sh playbooks/services/forgejo.yml

# Status and logs
ssh ansible@forgejo.discus-moth.ts.net systemctl --user status forgejo
ssh ansible@forgejo.discus-moth.ts.net podman logs --tail 100 forgejo

# Restart
ssh ansible@forgejo.discus-moth.ts.net systemctl --user restart forgejo

# Check the backup timers and the last run
ssh ansible@forgejo.discus-moth.ts.net "systemctl list-timers 'forgejo-*'"
ssh ansible@forgejo.discus-moth.ts.net sudo tail -n 50 /var/log/forgejo-backup.log

# Run a backup now
ssh ansible@forgejo.discus-moth.ts.net sudo systemctl start forgejo-backup.service
```

A few `cached plan must not change result type` errors are normal in the first minutes after an image upgrade.
If they persist, or if the admin password needs recovery, follow the
[role README](https://github.com/SilverDFlame/jellybuntu/blob/main/roles/forgejo/README.md).
