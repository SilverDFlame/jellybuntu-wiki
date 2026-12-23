# jellybuntu-helm Repo Layout

**Repo**: [SilverDFlame/jellybuntu-helm](https://github.com/SilverDFlame/jellybuntu-helm)
**Local mirror**: `~/coding/jellybuntu-helm`
**Protected branch**: `main` — always branch + PR, never push direct

## Directory Structure

```text
clusters/jellybuntu/
├── flux-system/              # Flux bootstrap (auto-generated, do not edit)
├── kustomization.yaml        # Root kustomization
├── infrastructure.yaml       # Flux Kustomization CRD (layer 1)
├── infrastructure/
│   └── controllers/
│       ├── namespaces.yaml
│       ├── traefik/
│       ├── cilium/
│       ├── nfs-provisioner/
│       └── nvidia-device-plugin/
├── media.yaml                # Flux Kustomization CRD (layer 2)
├── media/
│   ├── kustomization.yaml
│   ├── secrets.yaml          # SOPS-encrypted
│   ├── storage.yaml          # nfs-media PV + PVC (1 Ti)
│   ├── middleware.yaml       # Traefik admin-ipallowlist
│   └── <service>.yaml        # One HelmRelease per service
├── gpu.yaml
├── gpu/
│   ├── kustomization.yaml
│   ├── storage.yaml          # nfs-media-gpu PV + PVC (1 Ti)
│   ├── jellyfin.yaml
│   └── tdarr.yaml
├── net.yaml
├── net/
│   ├── kustomization.yaml
│   └── cilium-lb-config.yaml  # CiliumLoadBalancerIPPool + CiliumL2AnnouncementPolicy
├── ops.yaml
└── ops/
    ├── kustomization.yaml
    ├── keep.yaml             # Keep alert management
    └── middleware.yaml
```

## Helm Sources

All workload HelmReleases use `app-template`. Infrastructure controllers use dedicated charts.

| Chart | Source Type | Repository | Version |
|---|---|---|---|
| traefik | HelmRepository | traefik.github.io/charts | v39.0.5 |
| cilium | HelmRepository | helm.cilium.io | 1.19.4 |
| nfs-subdir-external-provisioner | HelmRepository | kubernetes-sigs.github.io/nfs-subdir-external-provisioner | v4.0.18 |
| nvidia-device-plugin | HelmRepository | nvidia.github.io/k8s-device-plugin | v0.18.2 |
| app-template | OCIRepository | ghcr.io/bjw-s-labs/helm/app-template | 4.6.x |

!!! warning "Version drift"
    Versions above are from documentation — verify before bumping: `flux get sources helm -A`

## SOPS Encryption

Files matching `.*secrets.*\.yaml$` are encrypted at rest. Edit with:

```bash
sops clusters/jellybuntu/<namespace>/secrets.yaml
```

Flux decrypts using the `sops-age` secret in `flux-system`. Age pubkey:
`age1w9zd7jzj63x9ulpc4nf4vs45wp5zmkey9y379xmlax297hx87yjqnqzwva`

## app-template Notes

- Uses bjw-s `app-template` v4.x — check chart schema before guessing field names
- `storageClass` (not `storageClassName`) in v4.x
- All workloads share a single OCI source ref; pin per-release with `spec.chart.spec.version`

## See Also

- [k3s Cluster Operations](k3s-cluster.md)
- [k3s Namespace Reference](k3s-namespaces.md)
