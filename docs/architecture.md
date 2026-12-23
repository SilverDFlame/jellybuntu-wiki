# Architecture

## Overview

Jellybuntu is a hybrid Proxmox homelab running on an AMD EPYC 7313P single-node host. Dedicated VMs handle
stateful or hardware-specific services (NAS, Home Assistant, game servers), while a 5-node k3s cluster managed
by Flux GitOps runs the media automation and ops workloads. Four VLANs segment traffic by function: management,
IoT, media, and games.

## System Diagram

```mermaid
graph TD
    HOST["Proxmox Host\nAMD EPYC 7313P"]

    HOST --> DEDICATED["Dedicated VMs"]
    HOST --> K3S["k3s Cluster"]

    DEDICATED --> NAS["nas (300)\n192.168.30.15\nBtrfs RAID1 + NFS"]
    DEDICATED --> HA["home-assistant (100)\n192.168.20.10\nSmart home hub"]
    DEDICATED --> SAT["satisfactory-server (200)\n192.168.40.11\nGame server"]
    DEDICATED --> MON["monitoring (500)\n192.168.10.16\nPrometheus + Grafana"]
    DEDICATED --> WP["woodpecker-ci (600)\n192.168.10.17\nCI/CD"]
    DEDICATED --> FJ["forgejo (610)\n192.168.10.20\nGit forge"]
    DEDICATED --> BAO["openbao (510)\n192.168.10.18\nSecrets store"]
    DEDICATED --> MC["minecraft-server (101)\n192.168.40.19\nGame server"]
    DEDICATED --> DB["db (415)\n192.168.30.16\nPostgreSQL"]
    DEDICATED --> LC["lancache (700)\n192.168.40.18\nGame download cache"]
    DEDICATED --> UNI["unifi-controller (800)\n192.168.10.19\nNetwork mgmt"]

    K3S --> CTL["k8s-control (410)\n192.168.30.40\nControl plane"]
    K3S --> GPU["k8s-gpu (411)\n192.168.30.41\nJellyfin + Tdarr"]
    K3S --> MED["k8s-media (412)\n192.168.30.42\narr stack + download clients"]
    K3S --> NET["k8s-net (413)\n192.168.30.43\nCilium LB-IPAM + Traefik ingress"]
    K3S --> OPS["k8s-ops (414)\n192.168.30.44\nGeneral pool + MariaDB"]
```

## k3s Cluster Topology

| Node | VMID | IP | Role | Services |
|------|------|----|------|----------|
| k8s-control | 410 | 192.168.30.40 | Control plane | k3s API server, etcd, scheduler |
| k8s-gpu | 411 | 192.168.30.41 | Worker — GPU | Jellyfin, Tdarr (GTX 1080 passthrough), Ollama |
| k8s-media | 412 | 192.168.30.42 | Worker — media | Sonarr, Radarr, Lidarr, Prowlarr, Bazarr, Jellyseerr, Navidrome, Deluge, autobrr, Byparr, Recyclarr, jellyhunt |
| k8s-net | 413 | 192.168.30.43 | Worker — network | Cilium L2 announcer, Traefik ingress controller |
| k8s-ops | 414 | 192.168.30.44 | Worker — ops | General pool shared with k8s-media (Keep and others); game panel MariaDB is pinned here |

Cilium LB-IPAM pool `jellybuntu-pool`: `192.168.30.200/29`, advertised via
`CiliumL2AnnouncementPolicy` pinned to nodes labelled `jellybuntu.io/role=net`.
Traefik VIP: `192.168.30.200`. CNI: Cilium 1.19.4 with kube-proxy replacement (kpr)
and VXLAN overlay on UDP/8472.

## Dedicated VMs

| VM | VMID | IP | Purpose | Why Not k3s |
|----|------|----|---------|-------------|
| nas | 300 | 192.168.30.15 | Btrfs RAID1 storage, NFS server | Physical disk passthrough; must start first |
| home-assistant | 100 | 192.168.20.10 | Smart home automation | Needs USB/Zigbee passthrough; IoT VLAN isolation |
| satisfactory-server | 200 | 192.168.40.11 | Satisfactory dedicated server | CPU pinning (cores 4-7); games VLAN |
| monitoring | 500 | 192.168.10.16 | Prometheus, Alertmanager, Grafana | Predates k3s; standalone stack |
| woodpecker-ci | 600 | 192.168.10.17 | Woodpecker CI server | Builds Proxmox infrastructure; needs host access |
| forgejo | 610 | 192.168.10.20 | Forgejo git forge | Git hosting independent of the cluster |
| openbao | 510 | 192.168.10.18 | OpenBao secrets store | Starts first (boot order 1), before the cluster |
| minecraft-server | 101 | 192.168.40.19 | Minecraft dedicated server | CPU pinning (cores 0-3); games VLAN |
| lancache | 700 | 192.168.40.18 | Game download cache (Steam, Epic) | Games VLAN placement; large NFS cache volume |
| unifi-controller | 800 | 192.168.10.19 | UniFi network management | Management VLAN; MongoDB + Java stack |
| db | 415 | 192.168.30.16 | Centralized PostgreSQL | Persistent DB for k3s services (external to cluster) |

## Ingress Flow

```mermaid
graph LR
    CLIENT["Client"] --> CF["Cloudflare DNS\n*.elysium.industries"]
    CF --> AG["AdGuard Home\nDNS rewrite → 192.168.30.200"]
    AG --> VIP["Cilium LB-IPAM VIP\n192.168.30.200"]
    VIP --> TR["Traefik (k8s-net)\nIngress controller"]
    TR --> POD["Target Pod\n(gpu / media / ops namespace)"]
```

Tailscale-only services (VM-hosted) are reached directly at their VM's `*.discus-moth.ts.net` name.

## Data Flow

```mermaid
graph LR
    NAS["NAS (VMID 300)\nBtrfs RAID1\n192.168.30.15"] --> NFS["NFS Export\n192.168.30.15:/mnt/storage/data"]
    NAS --> LCN["NFS Export\n192.168.30.15:/mnt/storage/lancache"]
    LCN --> LCV["lancache VM"]
    NFS --> PVC["k8s PVCs\nnfs-client StorageClass"]
    PVC --> SVC["k3s Workloads\n(Jellyfin, arr stack, Ollama)"]
```

NFS subdir provisioner dynamically creates per-PVC subdirectories. All media and config data
lives on the NAS — nodes are stateless and replaceable.

## Network VLANs

| VLAN | ID | Subnet | Purpose |
|------|----|--------|---------|
| management | 10 | 192.168.10.0/24 | Infrastructure VMs (monitoring, CI, Forgejo, OpenBao) |
| iot | 20 | 192.168.20.0/24 | Home Assistant, IoT devices |
| media | 30 | 192.168.30.0/24 | NAS, k3s cluster, PostgreSQL |
| games | 40 | 192.168.40.0/24 | Satisfactory, Minecraft, Lancache |

## Cross-Repository Relationship

[`jellybuntu`](https://github.com/SilverDFlame/jellybuntu) provisions all Proxmox VMs via
Terraform and configures them via Ansible roles. Once the k3s nodes are up,
[`jellybuntu-helm`](https://github.com/SilverDFlame/jellybuntu-helm) takes over: Flux CD
watches the repo's `main` branch and reconciles all workloads automatically. This wiki
documents both layers and serves as the operational reference.
