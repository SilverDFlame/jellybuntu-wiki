# Keep

> Alert hub that posts an AI summary of each alert to Discord

| Field | Value |
|-------|-------|
| **Runs on** | k3s `ops` namespace (general pool: `k8s-media` or `k8s-ops`) |
| **Access** | `https://keep.elysium.industries` (tailnet, and VLANs 10 and 30) |
| **Ports** | 3000 (UI), 8080 (API), 6001 (websocket), 30808 (NodePort to the API) |
| **Database** | PostgreSQL `keep` on `db` VM, direct on 5432 |
| **Repo** | `jellybuntu-helm` -> [`clusters/jellybuntu/ops/keep.yaml`](https://github.com/SilverDFlame/jellybuntu-helm/blob/main/clusters/jellybuntu/ops/keep.yaml) |

## How Alerts Flow

```mermaid
graph LR
    AM["Alertmanager\n(monitoring namespace)"] --> KEEP["Keep"]
    KEEP -->|"firing"| AUGUR["augur\n(LLM, gpu namespace)"]
    AUGUR --> DISCORD["Discord"]
    KEEP -->|"resolved"| DISCORD
```

Alertmanager also posts to Discord directly, so alerts still arrive if Keep or augur is down. Only the summaries stop.

## Key Config

- **There is no login.** Anyone the IP allowlist lets in can use the UI
- NodePort 30808 (`k8s-ops.discus-moth.ts.net:30808`) opens the API to senders outside the cluster, and the IP
  allowlist does not cover it. It was added for the external Vultr Grafana, but that stack's config in git sends
  alerts only to Discord, not to Keep
- Two workflows, both defined in `keep.yaml`: `augur-alert-summary` summarizes firing alerts, and
  `augur-alert-resolved` posts a fixed line, with no LLM, when an alert clears
- Summaries come from a small model that sees only the alert text, never the cluster. Treat "Next check" as a hint
- The backend runs one worker with at most five database connections. The old pod stops before the new one starts,
  so a rollout means a few seconds of downtime. Do not raise the worker count or pool size without raising the
  `keep` role's connection limit in `playbooks/services/db.yml`
- Memory: backend 512 Mi request / 1 Gi limit, frontend 256 Mi / 256 Mi, websocket 64 Mi / 128 Mi

## Common Operations

```bash
# Restart
kubectl rollout restart deployment/keep-backend -n ops
kubectl rollout restart deployment/keep-frontend -n ops

# Logs (the backend runs the workflows)
kubectl logs -f deployment/keep-backend -n ops
kubectl logs -f deployment/keep-frontend -n ops
```

**No summaries in Discord:** check the backend log first, then augur with `kubectl logs deployment/augur -n gpu`.
