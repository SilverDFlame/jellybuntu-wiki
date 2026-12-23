# Game Panel

> Pterodactyl web panel for managing the game servers

| Field | Value |
|-------|-------|
| **Runs on** | k3s `games` namespace (general pool: `k8s-media` or `k8s-ops`) |
| **Access** | `https://panel.elysium.industries` (tailnet, and VLANs 10, 30 and 40) |
| **Port** | 80 |
| **Database** | MariaDB `panel`, in the same namespace |
| **Repo** | `jellybuntu-helm` -> [`clusters/jellybuntu/games/`](https://github.com/SilverDFlame/jellybuntu-helm/tree/main/clusters/jellybuntu/games) |

## Components

| Workload | Purpose | Storage |
|----------|---------|---------|
| `deployment/panel` | Web UI, API, queue worker and cron in one container | None; settings come from the `panel-env` secret |
| `statefulset/mariadb` | Panel database, pinned to `k8s-ops` | 8 Gi on that node's disk (`local-path`) |
| `deployment/valkey` | Cache, sessions and queue | None; a restart logs everyone out |
| `statefulset/mariadb-verify` | Throwaway database for the restore drill | None |

## Key Config

- The panel only manages servers. They run on the game VMs under an agent called Wings, and
  [Minecraft](minecraft.md) is the only game the panel manages so far. [Satisfactory](satisfactory.md)'s VM also has
  Wings, but the game still runs as its own service
- **Do not change node settings in the panel UI.** Wings reads its config from a read-only file that Ansible
  writes, so UI changes never reach it. Change the
  [`pterodactyl_wings`](https://github.com/SilverDFlame/jellybuntu/tree/main/roles/pterodactyl_wings) role or
  host vars instead
- The Paper and Velocity templates ("eggs") are forks kept in `games/eggs/`
- Database migrations run on every start, so there is only ever one panel pod
- Memory: 256 Mi request / 1 Gi limit
- Secrets come from [OpenBao](openbao.md) through External Secrets

## Backups

`panel-nightly` dumps the `panel` database to an NFS volume at 03:00 and keeps 14 days. It does not include game
worlds or the databases of individual game servers. A recreated MariaDB instance loads the newest dump by itself.

To prove that the latest dump restores, re-run the drill:

```bash
kubectl delete sqljob/panel-verify-assert restore/panel-verify -n games
flux reconcile kustomization games --with-source

# Watch it; the log ends with "restore verify PASSED"
kubectl get restore/panel-verify sqljob/panel-verify-assert -n games
kubectl logs -n games -l k8s.mariadb.com/sqljob=panel-verify-assert
```

## Common Operations

```bash
# Restart
kubectl rollout restart deployment/panel -n games

# Logs
kubectl logs -f deployment/panel -n games

# Database and backup status
kubectl get mariadbs.k8s.mariadb.com,backups.k8s.mariadb.com -n games
```

After MariaDB is recreated, the panel can fail with `Access denied for user 'panel'` for up to 12 minutes, until the
operator recreates the account.
