# rpiv — performance packages

DNS-primary Pi (microSD boot). Full SSD / SATA HAT research lives in **[`../rpib/performance.md`](../rpib/performance.md)** — install the **shared apt set** here too; skip HAT/PCIe sections unless you add disks later.

## Install

**No `btrfs-progs` / SATA stack** — that belongs on [`../rpib`](../rpib) only. `util-linux` is already on Pi OS; you do not need to apt-install it just for DNS.

Optional niceties:

```bash
sudo apt update
sudo apt install -y earlyoom irqbalance
# only if debugging slowness:
# sudo apt install -y iotop sysstat fio
sudo systemctl enable --now earlyoom irqbalance
```

| Package | Why on `rpiv` |
|---------|----------------|
| **`earlyoom`** | Protect SSH/Tailscale if Technitium + updates spike RAM |
| **`irqbalance`** | Spread NIC/DNS IRQs across cores |
| **`iotop` / `sysstat` / `fio`** | Optional — diagnose SD vs CPU |
| **`fstrim.timer`** | Skip unless you confirm the Endurance SD benefits from TRIM |

SSD / RAID0 / `mbuffer` / `btrfs-progs` → **[`../rpib/performance.md`](../rpib/performance.md)** only.

Confirm stock **zram** (do **not** add `zram-tools` if `/dev/zram0` exists):

```bash
cat /proc/swaps
```

## Highest-impact DNS/SD items (already in post_install)

1. Technitium **in-memory** query logs / stats  
2. Volatile `journald` + `noatime`  
3. Recursive + raised cache (RAM, not disk)  
4. Hagezi **wildcard** lists (less RAM than hosts-format stacks)

See [`post_install.md`](post_install.md) §5 and [`../rpib/performance.md`](../rpib/performance.md) for the full research write-up (HAT Gen3, btrfs `discard=async`, `mbuffer` for backups).
