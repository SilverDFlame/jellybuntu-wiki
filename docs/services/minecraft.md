# Minecraft

> Velocity proxy with survival and creative Paper servers, managed from the game panel

| Field | Value |
|-------|-------|
| **Runs on** | VM `minecraft-server` (VMID 101), `192.168.40.19` |
| **Access** | `minecraft-server.discus-moth.ts.net:25565` (tailnet, and VLANs 10, 30 and 40) |
| **Ports** | 25565 (game), 8080 (Wings API), 2022 (Wings SFTP) |
| **Repo** | [`host_vars/minecraft-server.yml`](https://github.com/SilverDFlame/jellybuntu/blob/main/host_vars/minecraft-server.yml), [`roles/pterodactyl_servers/`](https://github.com/SilverDFlame/jellybuntu/tree/main/roles/pterodactyl_servers) and [`roles/pterodactyl_wings/`](https://github.com/SilverDFlame/jellybuntu/tree/main/roles/pterodactyl_wings) |

## Servers

| Server | Software | Memory limit | Disk limit | Reachable on |
|--------|----------|--------------|------------|--------------|
| `velocity` | Velocity | 1 GB | 2 GB | port 25565 |
| `survival` | Paper | 4 GB | 16 GB | through Velocity only |
| `creative` | Paper | 4 GB | 16 GB | through Velocity only |

## Key Config

- Wings, the agent that runs the servers for the [game panel](game-panel.md), is a systemd service. Each game
  server is a Docker container that Wings starts
- Servers, versions and limits are defined in `host_vars/minecraft-server.yml`. The playbook changes the panel to
  match, and never deletes a server
- Changing a pinned version or build stops and reinstalls that server. Other startup settings, such as the MOTD,
  apply at the next server restart
- **The whitelist is in git.** Players added from the server console are removed on the next playbook run
- Game ports are published by Docker, which bypasses UFW. The `pterodactyl-docker-user` service filters them instead
- Host cores 0–3 are pinned to this VM
- Docker is excluded from unattended upgrades, because restarting it stops every game server

!!! warning "The worlds have no scheduled backup"
    World data is in `/var/lib/pterodactyl/volumes` on the VM's own disk. Nothing in the `jellybuntu` repo backs
    it up on a schedule: the nightly VM backup covers only `openbao`, and the panel's nightly dump covers only the
    panel's database. Before a risky change, copy the whole VM as shown below.

## Common Operations

Start, stop and use the console of a server from the [game panel](game-panel.md).

```bash
# Apply server, version or whitelist changes
./bin/runtime/ansible-run.sh playbooks/services/pterodactyl-servers.yml

# Deploy / reconfigure Wings on this VM only (without --limit it also targets Satisfactory's VM)
./bin/runtime/ansible-run.sh playbooks/services/pterodactyl-wings.yml --limit minecraft-server

# Wings status and logs
ssh ansible@minecraft-server.discus-moth.ts.net systemctl status wings
ssh ansible@minecraft-server.discus-moth.ts.net sudo journalctl -u wings -n 100

# Running game servers
ssh ansible@minecraft-server.discus-moth.ts.net sudo docker ps
```

### Copy the VM before a risky change

```bash
# 1. Dump the VM to the Proxmox host. Prints the archive path
./bin/runtime/ansible-run.sh playbooks/utility/vm-prechange.yml \
  -e vm_host=minecraft-server -e action=dump

# 2. Copy that archive to the NAS
./bin/runtime/ansible-run.sh playbooks/utility/vm-prechange.yml \
  -e vm_host=minecraft-server -e action=push \
  -e archive=/var/lib/vz/dump/vzdump-qemu-101-<stamp>.vma.zst
```

Rolling back overwrites the whole VM, so anything built since the copy is lost. The rollback and cleanup steps are in
[`roles/proxmox_vzdump_backup/`](https://github.com/SilverDFlame/jellybuntu/blob/main/roles/proxmox_vzdump_backup/README.md#pre-change-dump-and-rollback).

### Servers stay offline after a reboot

Wings does not start until the Nexus registry on the NAS answers. It waits 5 minutes, fails, and tries again until it
does. Check `systemctl status wings` and [Nexus](nexus.md) first. If Wings is running but a server is still offline,
start that server from the panel.
