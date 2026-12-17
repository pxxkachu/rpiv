# rpiv — Technitium DNS + Tailscale + Caddy

Primary DNS Pi: replace **Pi-hole + Unbound** with **Technitium**, keep **Tailscale + Caddy** (Porkbun), same pattern as [`dxp480tp`](../dxp480tp).

| | |
|--|--|
| **Hostname** | `rpiv` |
| **OS** | Raspberry Pi OS Lite (64-bit) |
| **Hardware** | Pi 5 · 8 GB · 64 GB Endurance microSD — [`parts.md`](parts.md) |
| **UI** | `https://dns.lehaus.io` / `dns.lehaus.me` |
| **Pair** | [`rpib`](../rpib) (Technitium secondary + media backup) |

## Docs

| File | What |
|------|------|
| [`parts.md`](parts.md) | Hardware, stack, packages (needed vs optional), block lists |
| [`post_install.md`](post_install.md) | Flash → configure → cutover; each step has **Install** + **Confirm** (`grep` / expected output) |

## Setup path

```
1. Flash Pi OS Lite 64-bit     →  post_install § Installation
2. Update, packages, SD tweaks →  post_install § 0
3. Free port 53                →  post_install § 1
4. Harden SSH + Tailscale      →  post_install § 2–3
5. Technitium                  →  post_install § 4–5
6. Caddy (Porkbun)             →  post_install § 6
7. Cut over LAN / decommission →  post_install § 7–8
```

## Agent quick reference

```yaml
machine: rpiv
role: dns-primary
os: Raspberry Pi OS Lite 64-bit
stack: [technitium, tailscale, caddy+porkbun]
urls: [https://dns.lehaus.io, https://dns.lehaus.me]
pair: ../rpib
siblings: [../dxp480tp, ../mjolnir]
```
