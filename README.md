# rpiv — Technitium DNS + Tailscale + Caddy

Primary DNS Pi: replace **Pi-hole + Unbound** with **Technitium**, keep **Tailscale + Caddy** (Porkbun), same pattern as [`dxp480tp`](../dxp480tp). Monitoring UI: **[Resolvr](https://github.com/bassem-elsodany/resolvr-dns-dashboard)**.

| | |
|--|--|
| **Hostname** | `rpiv` |
| **OS** | Raspberry Pi OS Lite (64-bit) |
| **Hardware** | Pi 5 · 8 GB · 64 GB Endurance microSD — [`parts.md`](parts.md) |
| **UI** | `https://dns.lehaus.io` / `dns.lehaus.me` |
| **Dashboard** | `https://resolvr.lehaus.io` / `resolvr.lehaus.me` |
| **Pair** | [`rpib`](../rpib) (Technitium secondary + media backup) |

## Docs

| File | What |
|------|------|
| [`parts.md`](parts.md) | Hardware, stack, packages (needed vs optional), block lists |
| [`post_install.md`](post_install.md) | Flash → Technitium walkthrough → Caddy → Resolvr; expected outputs inline under commands |

## Setup path

```
1. Flash Pi OS Lite 64-bit     →  post_install § Installation
2. Update / packages / SD      →  post_install § 0
3. Free port 53                →  post_install § 1
4. Tailscale                   →  post_install § 2
5. Technitium install + UI     →  post_install § 3–4  ← main learning section
6. Point Pi at itself          →  post_install § 5
7. Caddy + Porkbun (short)     →  post_install § 6
8. Resolvr dashboard           →  post_install § 7
9. Cut over / decommission     →  post_install § 8
```

Technitium is expanded for Pi-hole migrants. Tailscale/Caddy stay short if you already know the NAS pattern.

## Agent quick reference

```yaml
machine: rpiv
role: dns-primary
os: Raspberry Pi OS Lite 64-bit
stack: [technitium, tailscale, caddy+porkbun, resolvr-native]
urls: [https://dns.lehaus.io, https://dns.lehaus.me, https://resolvr.lehaus.io, https://resolvr.lehaus.me]
pair: ../rpib
siblings: [../dxp480tp, ../mjolnir]
```
