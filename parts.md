# rpiv — parts / stack

## Hardware

| Component | Spec |
|-----------|------|
| Board | Raspberry Pi **5** |
| RAM | **8 GB** |
| Storage | **64 GB** Samsung **PRO Endurance** / High Endurance microSD |
| Network | Ethernet preferred (Gigabit on Pi 5) |

High Endurance media is the right class for always-on DNS, but Technitium query logs can still write **tens of GB/day** to disk if SQLite logging stays on-disk — see [`post_install.md`](post_install.md) §5 (SD wear) and § OS write reduction.

## Software roles

| Layer | Choice |
|-------|--------|
| OS | Raspberry Pi OS Lite **64-bit** |
| DNS | **Technitium** (recursive + blocking) |
| VPN / admin path | **Tailscale** |
| HTTPS UI | **Caddy** + `caddy-dns/porkbun` (arm64) → `dns.lehaus.io` / `.me` |

## Block-list baseline (Hagezi wildcard)

Prefer **Wildcard Domains / `*-onlydomains.txt`** (Technitium’s efficient format per [Hagezi](https://github.com/hagezi/dns-blocklists) + [r/technitium](https://www.reddit.com/r/technitium/)).

| Tier | URL | Notes |
|------|-----|-------|
| Start (Pi-hole-like) | `…/wildcard/pro-onlydomains.txt` | Good default |
| Stronger | `…/wildcard/ultimate-onlydomains.txt` | More FPs possible |
| Bypass kill | `…/wildcard/doh-vpn-proxy-bypass-onlydomains.txt` | Stops DoH/VPN escape |
| Optional TIF | `…/wildcard/tif-onlydomains.txt` | Large; reload spikes RAM — OK on 8 GB with headroom |

Full paste-ready URLs live in [`post_install.md`](post_install.md).
