# OpenBao

> Secrets store for Ansible and the k3s cluster

| Field | Value |
|-------|-------|
| **Runs on** | VM `openbao` (VMID 510), `192.168.10.18` |
| **Access** | `https://openbao.discus-moth.ts.net:8200` (web UI and API) |
| **Port** | 8200 |
| **Repo** | [`roles/openbao/`](https://github.com/SilverDFlame/jellybuntu/tree/main/roles/openbao) and [`host_vars/openbao.yml`](https://github.com/SilverDFlame/jellybuntu/blob/main/host_vars/openbao.yml) |

!!! warning "OpenBao is sealed after every restart"
    A reboot, a service restart or a config change leaves it sealed until someone unseals it by hand with
    three of the five key shares. There is no auto-unseal, on purpose. Never run `bao operator init` again:
    the key shares you already hold are the only ones that open the existing data.

## Key Config

- Native systemd service, not a container. Single node with file storage, no replication
- The certificate is self-signed, so browsers warn about it. Clients check it against the CA file that the role
  fetches to the control machine
- Reachable from the tailnet, the management VLAN and the media VLAN (k3s)
- Secrets live in the KV v2 engine under `secret/jellybuntu/<namespace>/<service>`
- The audit log, `/var/log/openbao/audit.log`, has no rotation. Watch the disk usage of `/var/log`

**Who reads from it:**

| Client | How it logs in | While OpenBao is sealed |
|--------|----------------|-------------------------|
| Ansible | AppRole `ansible-jellybuntu` | Playbooks that need OpenBao secrets stop at the "Require OpenBao" check |
| k3s (External Secrets Operator) | Kubernetes auth, role `eso`, store `openbao` | Secrets stop refreshing |

The first-time cluster connection is covered in [OpenBao + ESO Setup](../operations/openbao-eso-setup.md).
Secrets that have not moved here are still in SOPS: see [Secrets](../operations/secrets.md).

## Backups

The Proxmox host takes a nightly `vzdump` of this VM and pushes it to the NAS. A restored copy comes up sealed and
needs the same key shares. See
[`roles/proxmox_vzdump_backup/`](https://github.com/SilverDFlame/jellybuntu/tree/main/roles/proxmox_vzdump_backup).

## Common Operations

```bash
# Deploy / reconfigure (a config change restarts it, which seals it)
./bin/runtime/ansible-run.sh playbooks/services/openbao.yml

# Service status and logs
ssh ansible@openbao.discus-moth.ts.net systemctl status openbao
ssh ansible@openbao.discus-moth.ts.net sudo journalctl -u openbao -n 100

# Check that the cluster can use it (expect Valid)
kubectl get clustersecretstore openbao -o jsonpath='{.status.conditions[0].reason}{"\n"}'
```

Unseal after a restart. Run this on the VM, and enter a different key share each time:

```bash
ssh ansible@openbao.discus-moth.ts.net
export BAO_ADDR='https://127.0.0.1:8200'
export BAO_SKIP_VERIFY=true
bao operator unseal
bao operator unseal
bao operator unseal
bao status
```
