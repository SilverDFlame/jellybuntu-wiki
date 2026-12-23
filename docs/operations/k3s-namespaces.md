# k3s Namespace Reference

Complete service inventory for the k3s cluster, organized by namespace.

## Infrastructure Namespaces

| Namespace | Component | Version | Notes |
|---|---|---|---|
| `traefik-system` | Traefik | v39.0.5 | LoadBalancer VIP on k8s-net; all ingress routes here |
| `kube-system` | Cilium | 1.19.4 | CNI + kpr + LB-IPAM + L2 announcer + Hubble; pool `jellybuntu-pool` `192.168.30.200/29` |
| `kube-system` | nvidia-device-plugin | v0.18.2 | GPU time-slicing: 1 physical → 2 virtual on k8s-gpu |
| `nfs-system` | nfs-subdir-external-provisioner | v4.0.18 | StorageClass: `nfs-client`; NAS at `192.168.30.15` |

## media Namespace (k8s-media, `.42`)

| Service | Port | URL | Access |
|---|---|---|---|
| sonarr | 8989 | sonarr.elysium.industries | IP restricted |
| radarr | 7878 | radarr.elysium.industries | IP restricted |
| lidarr | 8686 | lidarr.elysium.industries | IP restricted |
| prowlarr | 9696 | prowlarr.elysium.industries | IP restricted |
| jellyseerr | 5055 | seerr.elysium.industries | Public |
| bazarr | 6767 | bazarr.elysium.industries | IP restricted |
| navidrome | 4533 | navidrome.elysium.industries | Public |
| byparr | 8191 | byparr.elysium.industries | IP restricted |
| deluge | 8112 | deluge.elysium.industries | IP restricted |
| autobrr | 7474 | autobrr.elysium.industries | IP restricted |
| recyclarr | — | — | No ingress; CronJob runs 04:00 |
| jellyhunt | — | — | No ingress; CronJob every 2 h |
| unrar-cronjob | — | — | No ingress; CronJob every 5 min |

## gpu Namespace (k8s-gpu, `.41`)

| Service | Port | URL | Access |
|---|---|---|---|
| jellyfin | 8096 | jellyfin.elysium.industries | Public |
| tdarr | 8265 / 8266 | tdarr.elysium.industries | IP restricted |
| ollama | 11434 | ollama.elysium.industries | IP restricted |

## ops Namespace (general pool)

| Service | Port | URL | Access |
|---|---|---|---|
| keep-frontend | 3000 | keep.elysium.industries | IP restricted |
| keep-backend | 8080 | keep.elysium.industries/v2 | IP restricted; also NodePort 30808 |
| keep-websocket | 6001 | keep.elysium.industries/websocket | IP restricted |

## games Namespace (general pool)

| Service | Port | URL | Access |
|---|---|---|---|
| panel | 80 | panel.elysium.industries | IP restricted |
| mariadb | 3306 | — | No ingress; pinned to k8s-ops |
| mariadb-verify | 3306 | — | No ingress; restore drill only |
| valkey | 6379 | — | No ingress |

## In-Cluster DNS

Services resolve within the cluster at:

```text
http://<service>.<namespace>.svc.cluster.local:<port>
```

Examples:

```text
http://sonarr.media.svc.cluster.local:8989
http://radarr.media.svc.cluster.local:7878
http://prowlarr.media.svc.cluster.local:9696
http://jellyfin.gpu.svc.cluster.local:8096
```

Short form works within the same namespace (e.g. `http://sonarr:8989` from another `media` pod).

## IP Restriction Policy

"IP restricted" = Traefik `admin-ipallowlist` middleware applied. Allowed CIDRs:

| Range | Description |
|---|---|
| `192.168.30.0/24` | Media VLAN (local network) |
| `100.64.0.0/10` | Tailscale CGNAT range |

Middleware defined in [`clusters/jellybuntu/media/middleware.yaml`](https://github.com/SilverDFlame/jellybuntu-helm/blob/main/clusters/jellybuntu/media/middleware.yaml).

## See Also

- [jellybuntu-helm Repo Layout](helm-repo.md)
- [k3s Cluster Operations](k3s-cluster.md)
