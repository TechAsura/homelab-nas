# homelab-nas

Second Proxmox node built as a dedicated NAS and storage server. Handles all storage for the homelab, with applications running on the primary node (pve01).

---

## Hardware

| Component | Model |
|-----------|-------|
| Case | AUDHEID K7 8-Bay NAS Case |
| Motherboard | ASUS Prime B450M-A |
| CPU | AMD Ryzen 5 2600 (6-core, no iGPU) |
| RAM | 2x 16GB G.Skill DDR4 2666MHz (32GB total) |
| Boot Drive | Kingston NV3 500GB M.2 NVMe |
| Storage | Seagate 2TB HDD (temp — ZFS pool `tank`) |
| PSU | FSP FlexGURU Flex-ATX |
| GPU | MSI GT 710 1GB *(temporary — used for Proxmox install only, removed after)* |

---

## Network

| Property | Value |
|----------|-------|
| Hostname | pve02 |
| IP Address | 10.0.0.235 |
| Tailscale IP | 100.74.171.99 |
| Gateway | 10.0.0.1 |
| DNS | 10.0.0.137 (AdGuard Home) |

Web UI accessible at `https://10.0.0.235:8006` (local) or `https://100.74.171.99:8006` (Tailscale).

---

## OS

- **Proxmox VE 9.1**
- Installed via USB with `nomodeset` boot parameter required due to GT 710 compatibility issue with the graphical installer
- Enterprise repos disabled, no-subscription repo enabled post-install

### Repo Fix

```bash
rm /etc/apt/sources.list.d/ceph.sources
rm /etc/apt/sources.list.d/pve-enterprise.sources
echo "deb http://download.proxmox.com/debian/pve trixie pve-no-subscription" > /etc/apt/sources.list.d/pve-no-subscription.list
apt update && apt dist-upgrade -y
```

---

## Storage

### Current Pools

| Pool | Drive | Type | Usable | Purpose |
|------|-------|------|--------|---------|
| `tank` | Seagate 2TB HDD | Single disk | ~1.8TB | Temporary media storage |

### Planned Expansion

| Pool | Drives | Type | Usable | Purpose |
|------|--------|------|--------|---------|
| `data` | 8x 16TB HDD | RAIDZ2 | ~96TB | Primary permanent storage |

When the 16TB drives arrive, a new RAIDZ2 pool called `data` will be created. All data will be migrated from `tank` to `data` and the 2TB drive will be retired.

### ZFS Pool Setup

```bash
# Create single disk pool (current)
zpool create -f tank /dev/sda

# Add as Proxmox storage
pvesm add zfspool tank --pool tank --sparse 1

# Future RAIDZ2 pool (8x 16TB)
zpool create -f data raidz2 /dev/sdb /dev/sdc /dev/sdd /dev/sde /dev/sdf /dev/sdg /dev/sdh /dev/sdi
pvesm add zfspool data --pool data --sparse 1
```

---

## NFS Export

The `tank` pool is shared via NFS to the rest of the homelab network.

```bash
# Install NFS server
apt install nfs-kernel-server -y

# Create media directory
mkdir /tank/media

# Add export
echo "/tank/media 10.0.0.0/24(rw,sync,no_subtree_check,no_root_squash)" >> /etc/exports
exportfs -a
systemctl enable nfs-kernel-server
systemctl start nfs-kernel-server
```

### Mounting on pve01

```bash
mkdir /mnt/nas
mount 10.0.0.235:/tank/media /mnt/nas

# Make permanent
echo "10.0.0.235:/tank/media /mnt/nas nfs defaults 0 0" >> /etc/fstab
```

---

## Tailscale

```bash
curl -fsSL https://tailscale.com/install.sh | sh
tailscale up
```

---

## Install Notes

The Ryzen 5 2600 has no integrated graphics. A dedicated GPU (GT 710) was required to get video output during installation. The GT 710 was removed after Proxmox was installed since the node runs headless.

The Proxmox graphical installer hung on driver loading. Fixed by adding `nomodeset` to the GRUB boot parameters before booting the installer:

1. At the Proxmox boot menu, highlight the install option and press `E`
2. Find the `linux` line and append `nomodeset` to the end
3. Press `Ctrl+X` to boot

---

## Related Repos

- [homelab-infrastructure](https://github.com/TechAsura/homelab-infrastructure) — primary Proxmox node and LXC stack
- [network-infrastructure](https://github.com/TechAsura/network-infrastructure) — network topology, DNS, VLANs
