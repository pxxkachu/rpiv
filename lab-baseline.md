# Lab baseline packages — sync with `dxp480tp`

Cross-check against [`dxp480tp/install.sh`](../dxp480tp/install.sh) `pacstrap` and [`post_install.md`](../dxp480tp/post_install.md). Goal: same **ops vocabulary** on every box (SSH, dig, Tailscale, fail2ban) without installing NAS/SATA stacks on DNS-only `rpiv`.

Arch (`dxp480tp`) ↔ Debian/Pi OS (`rpiv` / `rpib`) names differ; table uses both.

## All lab nodes (`dxp480tp`, `rpiv`, `rpib`)

| Role | Arch (`pacman`) | Pi OS (`apt`) | Notes |
|------|-----------------|---------------|--------|
| VPN | `tailscale` | Tailscale install script | Already in each post_install |
| SSH harden companion | `fail2ban` | `fail2ban` | NAS §2 optional; enable on **both Pis** for parity |
| Clone runbooks | `git` | `git` | |
| DNS checks | `bind` (`dig`) | `dnsutils` | Docs use `dig` everywhere |
| HTTP checks | `curl` | `curl` (usually present) | |
| NIC debug | `ethtool` | `ethtool` | In NAS pacstrap; useful on GbE Pis too |
| Editor | `nano` | `nano` | Comfort / muscle memory |

### Pi install (both `rpiv` and `rpib`)

```bash
sudo apt update
sudo apt install -y git curl dnsutils ethtool nano fail2ban
sudo systemctl enable --now fail2ban
```

(`tailscale` stays on the official install script, matching how the Pis already do it.)

### NAS add-ons if missing

```bash
sudo pacman -S --needed git curl bind ethtool nano fail2ban
# dig comes from bind
```

## Storage / backup path only (`dxp480tp` + `rpib`)

From NAS pacstrap: **`btrfs-progs`**, **`zstd`**, **`smartmontools`**. Add send/receive helpers on **both ends** of the `/media` backup (not on `rpiv`):

| Role | Arch | Pi (`rpib`) |
|------|------|-------------|
| btrfs tools | `btrfs-progs` | `btrfs-progs` |
| compression | `zstd` | `zstd` |
| SMART | `smartmontools` | `smartmontools` |
| SATA probe | (optional `hdparm`) | `hdparm` |
| NVMe OS disk | `nvme-cli` | — (skip on Pi unless you add NVMe) |
| send/receive buffer | `mbuffer` `pv` | `mbuffer` `pv` |

```bash
# dxp480tp — align with rpib receive side
sudo pacman -S --needed btrfs-progs zstd smartmontools mbuffer pv hdparm

# rpib — already in performance.md / post_install §4b
sudo apt install -y btrfs-progs zstd smartmontools hdparm mbuffer pv
```

## Do **not** mirror onto the Pis

| NAS package | Why skip on Pi |
|-------------|----------------|
| `bolt` | Thunderbolt — N/A |
| `intel-ucode` | x86 only |
| `nvme-cli` | Only if a Pi gains NVMe |
| `i2c-tools` / LED stack | UGREEN DXP480T only |
| paru / *arr / Plex / Vaultwarden | NAS roles |
| `base-devel` / Go / xcaddy | Prefer Caddy download API on arm64 |

## Per-host extras (keep role-specific)

| Host | Extra |
|------|--------|
| **`rpiv`** | `earlyoom` `irqbalance` (optional); **no** `btrfs-progs` |
| **`rpib`** | Full SATA set + `fio` `pciutils` — [`performance.md`](../rpib/performance.md) |
| **`dxp480tp`** | Media stack, Caddy amd64, vaultwarden, scrub/snapshot timers |

## Quick sync checklist

```text
[ ] dig works on all three
[ ] fail2ban enabled on all three (or consciously off everywhere)
[ ] git + curl on all three
[ ] ethtool on all three
[ ] mbuffer + pv + btrfs-progs + zstd on dxp480tp AND rpib
[ ] smartmontools on dxp480tp AND rpib
[ ] rpiv has NO btrfs/SATA backup packages
```
