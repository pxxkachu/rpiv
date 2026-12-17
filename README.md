# rpiv — Technitium DNS + Tailscale + Caddy

Raspberry Pi 5 runbook: replace **Pi-hole + Unbound + Tailscale + Caddy** with **Technitium DNS Server + Tailscale + Caddy** (Porkbun DNS-01), in the same style as [`dxp480tp`](../dxp480tp).

**Hostname:** `rpiv` · **Role:** network-wide recursive DNS, ad/malware blocking, HTTPS admin UI on the tailnet · **OS:** Raspberry Pi OS Lite (64-bit)

| Hardware | Spec |
|----------|------|
| Board | Raspberry Pi **5** |
| RAM | **8 GB** |
| Storage | **64 GB** Samsung High / PRO **Endurance** microSD |

Sibling machines: [`rpib`](../rpib) (Technitium **secondary** + `/media` btrfs backup) · [`dxp480tp`](../dxp480tp) (NAS / media) · [`mjolnir`](../mjolnir) (workstation). Older hostname **`rpcmiv`** (Pi-hole era) is retired; Porkbun/UI names move from `pihole.*` → `dns.*`.

BOM / list baseline → [`parts.md`](parts.md). SD-wear + cache/blocklist tuning → [`post_install.md`](post_install.md) §5. Cluster primary init → same doc (pair with [`rpib`](../rpib)).

---

## Why this stack

| Before (`rpcmiv`) | After (`rpiv`) |
|-------------------|----------------|
| Pi-hole (blocking + UI) | **Technitium** blocking + UI + zones |
| Unbound (recursive) | **Technitium** built-in recursive resolver |
| Tailscale | Tailscale (unchanged) |
| Caddy + Porkbun | Caddy + Porkbun (arm64; same pattern as NAS) |

Technitium collapses Pi-hole + Unbound into one daemon, keeps recursive resolution on-box (no third-party forwarder required), and exposes a single web console behind Caddy.

---

## Setup path

```
1. Image Pi OS Lite 64-bit   →  README / post_install § Installation
2. First boot + SSH          →  post_install § 0–2
3. Tailscale + harden SSH    →  post_install § 3–4
4. Technitium                →  post_install § 5–6
5. Caddy (Porkbun)           →  post_install § 7
6. Cut over clients / DNS    →  post_install § 8–9
7. Decommission Pi-hole box  →  post_install § 10
```

| Doc | Purpose |
|-----|---------|
| **[`post_install.md`](post_install.md)** | Full copy-paste guide (flash → stack → cutover + SD/perf) |
| **[`performance.md`](performance.md)** | DNS-box extras; SSD deep-dive → [`../rpib/performance.md`](../rpib/performance.md) |
| **[`lab-baseline.md`](lab-baseline.md)** | Packages to keep in sync with `dxp480tp` / `rpib` |
| **[`parts.md`](parts.md)** | Hardware + Hagezi list baseline |

---

## Agent quick reference

```yaml
machine: rpiv
role: dns
os: Raspberry Pi OS Lite 64-bit (Debian)
hostname: rpiv
hardware:
  board: Raspberry Pi 5
  ram_gb: 8
  storage: 64GB Samsung High Endurance microSD
replaces: rpcmiv (pihole + unbound)
stack:
  dns: Technitium DNS Server (recursive + block lists)
  vpn: Tailscale
  https: Caddy + caddy-dns/porkbun (arm64), bind Tailscale IP only
sd_wear:
  - disable Settings→Logging file logs
  - enable in-memory stats
  - Query Logs Sqlite useInMemoryDb: true (or disable)
  - journald volatile; avoid enableVacuum
cache:
  - empty forwarders (recursive)
  - raise Cache Maximum Entries
  - Serve Stale on; prefetch/auto-prefetch on
blocklists: Hagezi wildcard *-onlydomains (pro or ultimate + doh-vpn-proxy-bypass)
urls:
  - https://dns.lehaus.io
  - https://dns.lehaus.me
ports:
  dns: "53/udp+tcp (LAN + optional Tailscale)"
  console: "127.0.0.1:5380 (Caddy reverse_proxy)"
cluster_role: primary
pair: ../rpib
siblings:
  - ../rpib
  - ../dxp480tp
  - ../mjolnir
```

---

## Naming

| Host | Role |
|------|------|
| **`rpiv`** | Primary Technitium + Tailscale + Caddy (`dns.lehaus.io`) |
| **`rpib`** | Secondary Technitium node + SATA HAT btrfs RAID0 backup of NAS `/media` |
