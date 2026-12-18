# rpiv — post-install

Technitium + Tailscale + Caddy on a Raspberry Pi 5 (**hostname `rpiv`**). Hardware / packages: [`parts.md`](parts.md).

You’re already comfortable with **Tailscale + Caddy + Porkbun** (same idea as `dxp480tp`). This doc keeps those short and spends the detail on **Technitium** (new if you’re coming from Pi-hole).

Replace `<LAN_IP>` / `<TS_IP>` as you go. Where a command has a known-good result, it’s shown **inline** under the command (not in a table). Each code block starts with a short `#` comment so you see why before the commands.

---

## Installation — flash from macOS

**OS:** Raspberry Pi OS Lite (**64-bit**). Power: **5 V / 5 A** USB-C.

1. [Raspberry Pi Imager](https://www.raspberrypi.com/software/) → Pi 5 → **Lite (64-bit)**.
2. Settings: hostname `rpiv`, user `admin`, SSH + Mac public key, Ethernet, locale.
3. Write → seat SD → power on.

```bash
# First SSH in, confirm hostname, and capture the Ethernet IPv4 you’ll reserve
# on the router as `<LAN_IP>`.

ssh admin@rpiv.local
hostname
# rpiv

ip -br a | grep -vE 'lo|tailscale|wlan'
# eth0 UP 192.168.x.y/24 ...   ← that IPv4 is <LAN_IP>
```

DHCP-reserve `<LAN_IP>` on the router.

---

## 0. Update, packages, SD defaults

```bash
# Patch the OS, lock hostname `rpiv`, install ops tools (`git`, `curl`, `dig`,
# `ethtool`, `nano`), and start `earlyoom` / `irqbalance` so OOM and IRQ load stay sane
# under DNS.

sudo apt update && sudo apt full-upgrade -y
sudo raspi-config nonint do_hostname rpiv
sudo apt install -y git curl dnsutils ethtool nano earlyoom irqbalance
sudo systemctl enable --now earlyoom irqbalance
# reboot if kernel updated, then SSH back
```

```bash
# Cut microSD write wear. `Storage=volatile` keeps the systemd journal in RAM
# (capped at 64M; cleared on reboot). `noatime` stops updating file access times on
# every read. Neither is required for DNS to work; both help card endurance. The remount
# alone does not survive reboot unless you also put `noatime` on `/` in
# `/etc/fstab`. Bigger SD killer later: on-disk Technitium query logs (§4e).

sudo mkdir -p /etc/systemd/journald.conf.d
sudo tee /etc/systemd/journald.conf.d/volatile.conf >/dev/null <<'EOF'
[Journal]
Storage=volatile
RuntimeMaxUse=64M
SystemMaxUse=64M
EOF
sudo systemctl restart systemd-journald
sudo mount -o remount,noatime /
```

Ghostty: `[[ "$TERM" == xterm-ghostty ]] && export TERM=xterm-256color` in `~/.bashrc` if needed — fixes odd TERM so `nano`/colors behave over SSH from Ghostty.

---

## 1. Free port 53

Technitium must own **UDP/TCP 53**. Pi OS may run a `systemd-resolved` stub on `127.0.0.53:53` that blocks it.

```bash
# Check whether anything already owns port 53 before installing Technitium.

sudo ss -ulnp | grep ':53' || echo "OK: UDP/53 free"
sudo ss -tlnp | grep ':53' || echo "OK: TCP/53 free"
```

If you see `systemd-resolved`:

```bash
# Turn off the stub listener and point `resolv.conf` at public DNS temporarily
# so `apt`/downloads still work until Technitium is up (§5 switches the Pi to itself).

sudo mkdir -p /etc/systemd/resolved.conf.d
sudo tee /etc/systemd/resolved.conf.d/no-stub.conf >/dev/null <<'EOF'
[Resolve]
DNSStubListener=no
EOF
sudo systemctl restart systemd-resolved
echo -e 'nameserver 1.1.1.1\nnameserver 9.9.9.9' | sudo tee /etc/resolv.conf
```

```bash
# Confirm UDP/53 is free and the stub-disable drop-in stuck.

sudo ss -ulnp | grep ':53' || echo "OK: UDP/53 free"
# OK: UDP/53 free   (or no systemd-resolved line)
grep DNSStubListener /etc/systemd/resolved.conf.d/no-stub.conf
# DNSStubListener=no
```

---

## 2. Tailscale

Same role as on the NAS: admin path + Caddy bind. LAN clients still use `<LAN_IP>:53` for DNS.

```bash
# Install Tailscale, bring the node onto the tailnet, and record `<TS_IP>` for
# Caddy / Porkbun.

curl -fsSL https://tailscale.com/install.sh | sh
sudo systemctl enable --now tailscaled
sudo tailscale up
tailscale ip -4
# 100.x.y.z   ← <TS_IP>
```

```bash
# Map the MagicDNS/tailnet name `rpiv` to this box’s Tailscale IP in
# `/etc/hosts` (helps local resolution and Caddy-era habits).

sudo tee /etc/hosts >/dev/null <<EOF
127.0.0.1   localhost
127.0.1.1   rpiv.localdomain rpiv
::1         localhost ip6-localhost ip6-loopback
$(tailscale ip -4)     rpiv
EOF
```

---

## 3. Technitium — install & first login

### Pi-hole mental model → Technitium

| Pi-hole world | Technitium |
|---------------|------------|
| Pi-hole blocks ads; needs an upstream (or Unbound) | **One app**: blocking **and** recursive resolver |
| Unbound = recursive | Leave **Forwarders empty** = built-in recursion |
| Admin UI `:80` / lighttpd | Admin UI **`:5380`** (later behind Caddy) |
| Gravity / blocklists | **Settings → Blocking** (URLs or Quick Add) |
| Query log | **Apps → Query Logs (Sqlite)** (use in-memory on SD) |
| Local DNS records | **Zones** (optional; skip for basic ad-block) |

You do **not** install Unbound. Technitium talks to the internet’s root/TLD servers itself (like Unbound did).

### Install

```bash
# Official installer drops the `dns` systemd unit (Technitium DNS Server).

curl -sSL https://download.technitium.com/dns/install.sh | sudo bash
```

```bash
# Prove the service is up, listening on `:53` and admin `:5380`, and can
# resolve a real name via localhost.

systemctl is-active dns
# active

sudo ss -ulnp | grep ':53'
# ... :53 ... users:(("dotnet"...   (or similar dns process)

sudo ss -tlnp | grep ':5380'
# ... :5380 ...

dig +short example.com @127.0.0.1
# 93.184.216.34   (or other A records — not empty / not timeout)
```

If `dns` is failed or dig times out: `sudo journalctl -u dns -n 50 --no-pager` and re-check §1.

### First login

Browser: `http://<LAN_IP>:5380/`

- User `admin` / password `admin`
- **Change the password immediately** (stops auto-login)
- You’ll live in this UI for the rest of §3–4

---

## 4. Technitium — configure (walkthrough)

Do these in the web UI after login. Save where the UI asks; restart only when noted.

### 4a. What the main pages are

| UI area | Purpose |
|---------|---------|
| **Dashboard** | Live stats: queries/sec, cache hits, blocked % |
| **Zone** | Authoritative / local names (home.arpa, etc.) — optional |
| **Cached Zones** | What’s in the resolver cache right now |
| **DNS Client** | Built-in dig — test a name and see *which list* blocked it |
| **Settings** | Server identity, listeners, forwarders, cache, logging |
| **Blocking** / **Blocked** / **Allowed** | Lists + manual allow/deny |
| **Apps** | Plugins (Query Logs Sqlite is the important one on a Pi) |
| **Administration** | Users, cluster (later with `rpib`) |

### 4b. Settings → DNS Settings (listeners & recursion)

**Forwarders**
Leave **empty**.
- Empty = recursive (Unbound replacement).
- If you paste `1.1.1.1` here, you *stop* recursing and become “Pi-hole-style → public DNS” again.

**DNS Server Local End Points** (where queries are accepted on port 53)
Set at least:

- `127.0.0.1:53` — this Pi can resolve via localhost
- `<LAN_IP>:53` — phones/PCs/router can use this box

Optional later: `<TS_IP>:53` if tailnet devices should query DNS over Tailscale.

**Web Service Local End Points** (admin UI)
For now leave something reachable on the LAN (`0.0.0.0:5380` or `<LAN_IP>:5380`) so you can finish setup.
**After Caddy works (§6):** change this to **`127.0.0.1:5380` only** so the UI is only via `https://dns.lehaus.io`.

**Optional Protocols** (DoH / DoT / DoQ *server*)
Leave **off**. Those are for *hosting* encrypted DNS on 443/853. Caddy already uses Tailscale `:443` for the UI.

```bash
# Confirm LAN clients can query this box on `<LAN_IP>:53` (not only localhost).

dig +short example.com @<LAN_IP>
# same style of A records as @127.0.0.1
```

### 4c. Settings → Cache (make it feel fast)

Recursive mode already returns real TTLs (better than short forwarder TTLs). With 8 GB RAM, grow the cache:

| Setting | Suggested | Why |
|---------|-----------|-----|
| Cache Maximum Entries | `100000`–`250000` | Default 10k is tiny for a home LAN |
| Serve Stale | On | Answer from expired cache if refresh is slow |
| Serve Stale TTL | up to 7 days | How long stale answers may be reused |
| Serve Stale Max Wait | ~1800 ms (default) | Prefer fresh data; don’t set `0` unless you care about hit-rate vanity |
| Prefetch / Auto Prefetch | On | Refresh popular names before they expire |
| Auto Prefetch Eligibility | ~15–30 hits/hour | Too low = constant background refresh |

You should notice snappier first loads vs Pi-hole → public upstream once this settles.

### 4d. Blocking (replaces Pi-hole gravity)

**Settings → Blocking** (or the Blocking panel):

1. Enable blocking.
2. Paste list URLs (Hagezi **wildcard** / `*-onlydomains.txt` — best for Technitium). Start with:

```text
# Hagezi wildcard lists Technitium can ingest efficiently — `pro` for day-one
# blocking, plus DoH/VPN bypass kill so clients can’t skirt your DNS.

https://cdn.jsdelivr.net/gh/hagezi/dns-blocklists@latest/wildcard/pro-onlydomains.txt
https://cdn.jsdelivr.net/gh/hagezi/dns-blocklists@latest/wildcard/doh-vpn-proxy-bypass-onlydomains.txt
```

3. Save and wait for sync (Dashboard / Blocking shows counts & “last updated”).
4. Stronger later: swap `pro` → `ultimate`. Optional TIF is large (RAM spike on reload).

**Blocked** / **Allowed** = manual denylist / allowlist (like Pi-hole’s).
Import any customs you had on Pi-hole here.

**DNS Client** tool: query a name → see if it was blocked and by which list.

```bash
# Sanity-check: normal sites still resolve; a known tracker should be blocked
# (often `0.0.0.0` / NXDOMAIN).

dig +short google.com @127.0.0.1
# 142.x.x.x   (or similar — must still work)

# After lists sync, a tracker domain often returns 0.0.0.0 / NXDOMAIN instead of a real ad CDN:
dig +short doubleclick.net @127.0.0.1
# 0.0.0.0     (typical block answer — exact form can vary)
```

### 4e. Logging & Query Logs (protect the microSD)

Default **Query Logs (Sqlite) on disk** can write **tens of GB/day** and wear the card.

1. **Settings → Logging** — turn off or minimize *file* logs.
2. Enable **In-Memory Stats** (Dashboard still works; stats reset on reboot).
3. **Apps → Query Logs (Sqlite) → Config** — prefer RAM:

Paste into **Apps → Query Logs (Sqlite) → Config**. Keeps the Query Log UI without hammering the SD (history in RAM, clears on restart). Never enable `enableVacuum` on SD. (JSON has no comments — explanation is here, before the paste.)

```json
{
  "enableLogging": true,
  "maxQueueSize": 200000,
  "maxLogDays": 1,
  "maxLogRecords": 10000,
  "enableVacuum": false,
  "useInMemoryDb": true,
  "sqliteDbPath": "querylogs.db",
  "connectionString": "Data Source='{sqliteDbPath}'; Cache=Shared;"
}
```

- `useInMemoryDb: true` → Query Log UI still works; history **clears on restart**.
- Or `"enableLogging": false` if you never open Query Log.
- Never enable `enableVacuum` on SD.

```bash
# Apply the logging change and confirm DNS still answers after restart.

sudo systemctl restart dns
sleep 2
dig +short example.com @127.0.0.1
# A records again after restart
```

### 4f. Optional features (skip on day one)

| Feature | When you care |
|---------|----------------|
| **Zones** | Local names (`nas.home.arpa`) or split DNS |
| **DHCP** | Technitium as LAN DHCP (you’re using the router — skip) |
| **Cluster** | When [`rpib`](../rpib) joins as secondary |
| **Apps** (Block Page, etc.) | Nice-to-have; not required for Pi-hole replacement |

---

## 5. Point the Pi at itself

### Why

In §1 you temporarily set `1.1.1.1` in `resolv.conf` so `apt` worked.
Now Technitium is running — the Pi should use **itself** (`127.0.0.1`) as DNS so:

- This host gets the same blocking/cache as the rest of the LAN
- You’re not dependent on Cloudflare for local resolution
- `dig example.com` (no `@`) exercises the real path clients will use

This does **not** replace router DHCP DNS for phones/PCs — that’s §7. This is only **the Pi’s own** resolver setting.

### Do it (NetworkManager)

```bash
# Persist `127.0.0.1` as this Pi’s DNS on the active Ethernet connection
# (ignore DHCP-pushed DNS).

IFACE="$(ip -br link | awk '/UP/ && $1 !~ /lo|tailscale|wlan/ {print $1; exit}')"
echo "Using interface: $IFACE"

CONN="$(nmcli -t -f NAME,DEVICE connection show --active | grep ":${IFACE}$" | cut -d: -f1 | head -1)"
echo "Using connection: $CONN"

sudo nmcli connection modify "$CONN" ipv4.dns "127.0.0.1" ipv4.ignore-auto-dns yes
sudo nmcli connection up "$CONN"
```

If there’s no `nmcli`, set `static domain_name_servers=127.0.0.1` in `/etc/dhcpcd.conf` and restart `dhcpcd`.

```bash
# Verify NetworkManager, `resolv.conf`, and bare `dig` all go through
# Technitium.

nmcli -f IP4.DNS connection show "$CONN"
# IP4.DNS: 127.0.0.1

grep nameserver /etc/resolv.conf
# nameserver 127.0.0.1

dig +short example.com
# A records (system resolver → Technitium)

dig +short example.com @127.0.0.1
# same
```

---

## 6. Caddy + Porkbun (short — same pattern as NAS)

Arm64 binary + Porkbun module; bind Tailscale IP; proxy `127.0.0.1:5380`.

```bash
# Create a locked-down `caddy` system user and install the custom arm64 Caddy
# build that includes the Porkbun DNS module (stock apt Caddy lacks it).

sudo useradd --system --home-dir /var/lib/caddy --shell /usr/sbin/nologin caddy 2>/dev/null || true
sudo mkdir -p /var/lib/caddy && sudo chown caddy:caddy /var/lib/caddy && sudo chmod 750 /var/lib/caddy
sudo passwd --lock caddy

curl -fsSL -o /tmp/caddy \
  "https://caddyserver.com/api/download?os=linux&arch=arm64&p=github.com%2Fcaddy-dns%2Fporkbun"
sudo install -m 755 /tmp/caddy /usr/local/bin/caddy && rm /tmp/caddy
/usr/local/bin/caddy list-modules | grep -i porkbun
# dns.providers.porkbun   (or similar — must match)
```

```bash
# Store Porkbun API secrets and the Tailscale bind IP as env files Caddy’s unit
# will load (mode 600, owned by `caddy`).

sudo nano /var/lib/caddy/porkbun.env
# PORKBUN_API_KEY=...
# PORKBUN_SECRET_API_KEY=...
sudo chown caddy:caddy /var/lib/caddy/porkbun.env && sudo chmod 600 /var/lib/caddy/porkbun.env

echo "TS_IP=$(tailscale ip -4)" | sudo tee /var/lib/caddy/tailscale.env >/dev/null
sudo chown caddy:caddy /var/lib/caddy/tailscale.env && sudo chmod 600 /var/lib/caddy/tailscale.env
grep '^TS_IP=100\.' /var/lib/caddy/tailscale.env
# TS_IP=100.x.y.z
```

Porkbun (both TLDs): **A** `dns` → `<TS_IP>`.

```bash
# Confirm public DNS already answers `dns.lehaus.io` with this Pi’s Tailscale
# IP before requesting certs.

dig +short dns.lehaus.io
# 100.x.y.z
```

Caddy requires block braces on their own lines — do **not** write `tls { resolvers … }` or `reverse_proxy … { import … }` on one line.

```bash
# Install (1) a oneshot that waits until `$TS_IP` is up so Caddy doesn’t
# bind-fail at boot, (2) the hardened `caddy.service`, (3) the Caddyfile: ACME via
# Porkbun, bind only the Tailscale IP, allow only `100.64.0.0/10`, reverse-proxy
# Technitium (:5380) and Resolvr (:8787).

sudo tee /usr/local/bin/caddy-wait-tailscale-ip >/dev/null <<'EOF'
#!/bin/bash
set -euo pipefail
envf=/var/lib/caddy/tailscale.env
[[ -f "$envf" ]] || { echo "missing $envf" >&2; exit 1; }
ts_ip="$(grep -E '^TS_IP=' "$envf" | head -n1 | cut -d= -f2- | tr -d '[:space:]')"
[[ "$ts_ip" == 100.* ]] || { echo "bad TS_IP: $ts_ip" >&2; exit 1; }
deadline=$((SECONDS + 120))
while (( SECONDS < deadline )); do
  ip -4 -o addr show | awk '{print $4}' | cut -d/ -f1 | grep -Fxq "$ts_ip" && exit 0
  sleep 1
done
echo "$ts_ip not up within 120s" >&2; exit 1
EOF
sudo chmod 755 /usr/local/bin/caddy-wait-tailscale-ip

sudo tee /etc/systemd/system/caddy-wait-tailscale-ip.service >/dev/null <<'EOF'
[Unit]
Description=Wait for static Tailscale IP before Caddy bind
After=network-online.target tailscaled.service
Requires=tailscaled.service
Wants=network-online.target
[Service]
Type=oneshot
ExecStart=/usr/local/bin/caddy-wait-tailscale-ip
RemainAfterExit=yes
[Install]
WantedBy=multi-user.target
EOF

sudo tee /etc/systemd/system/caddy.service >/dev/null <<'EOF'
[Unit]
Description=Caddy
After=network-online.target caddy-wait-tailscale-ip.service
Wants=network-online.target
Requires=caddy-wait-tailscale-ip.service
[Service]
Type=notify
User=caddy
Group=caddy
Environment=HOME=/var/lib/caddy
Environment=XDG_CONFIG_HOME=/var/lib/caddy
EnvironmentFile=/var/lib/caddy/porkbun.env
EnvironmentFile=/var/lib/caddy/tailscale.env
ExecStartPre=/usr/local/bin/caddy validate --config /var/lib/caddy/Caddyfile
ExecStart=/usr/local/bin/caddy run --environ --config /var/lib/caddy/Caddyfile
ExecReload=/usr/local/bin/caddy reload --config /var/lib/caddy/Caddyfile --force
Restart=on-abnormal
AmbientCapabilities=CAP_NET_BIND_SERVICE
CapabilityBoundingSet=CAP_NET_BIND_SERVICE
ProtectHome=true
ProtectSystem=strict
ReadWritePaths=/var/lib/caddy
PrivateTmp=true
[Install]
WantedBy=multi-user.target
EOF

sudo tee /var/lib/caddy/Caddyfile >/dev/null <<'EOF'
{
	email admin@lehaus.io
	default_bind {$TS_IP}
	acme_dns porkbun {
		api_key {env.PORKBUN_API_KEY}
		api_secret_key {env.PORKBUN_SECRET_API_KEY}
	}
}

(tailnet) {
	@blocked not remote_ip 100.64.0.0/10
	respond @blocked "Unauthorized" 403

	tls {
		resolvers 1.1.1.1
	}
}

(proxy_headers) {
	header_up Host {host}
	header_up X-Real-IP {remote_host}
}

dns.lehaus.io, dns.lehaus.me {
	import tailnet
	reverse_proxy 127.0.0.1:5380 {
		import proxy_headers
	}
}

resolvr.lehaus.io, resolvr.lehaus.me {
	import tailnet
	reverse_proxy 127.0.0.1:8787 {
		import proxy_headers
	}
}
EOF
sudo chown caddy:caddy /var/lib/caddy/Caddyfile
```

In Technitium: **Web Service Local End Points** → **`127.0.0.1:5380` only** → save. That closes the LAN-open admin UI so only Caddy (on the tailnet) can reach it.

Porkbun (both TLDs): **A** `resolvr` → `<TS_IP>` (same IP as `dns`).

```bash
# Restart Technitium with localhost-only UI, enable Caddy units, and verify
# HTTPS on the tailnet.

sudo systemctl restart dns
sudo systemctl daemon-reload
sudo systemctl enable --now caddy-wait-tailscale-ip.service caddy.service

systemctl is-active caddy
# active

sudo ss -tlnp | grep caddy
# 100.x.y.z:443 ...caddy...

sudo ss -tlnp | grep ':5380'
# 127.0.0.1:5380

curl -sI https://dns.lehaus.io | head -3
# HTTP/2 200   (or 302)

dig +short resolvr.lehaus.io
# 100.x.y.z
```

Use `https://dns.lehaus.io` on the tailnet from now on (not bare `:5380`). Resolvr comes up in §7.

---

## 7. Resolvr (Technitium dashboard)

[Resolvr](https://github.com/bassem-elsodany/resolvr-dns-dashboard) is a mostly read-only monitoring UI for Technitium (traffic, clients, query logs, blocking, cache). Runs **natively** (Node.js + systemd), same pattern as Caddy: system user, files under `/var/lib/resolvr`, env file, unit. One Node process serves the API **and** the built SPA (`STATIC_DIR`) on `127.0.0.1:8787`; Caddy terminates TLS on the tailnet. Needs Technitium **Query Logs** enabled (§4e — in-memory is fine). After `rpib` joins the cluster, Overview can scope **Whole cluster** or a single node (Technitium v14+).

Requires **Node.js 24+** (Resolvr’s baseline). `better-sqlite3` needs a native compile → `build-essential` + `python3`.

```bash
# Install Node.js 24 (NodeSource) + toolchain for better-sqlite3.

curl -fsSL https://deb.nodesource.com/setup_24.x | sudo -E bash -
sudo apt install -y nodejs build-essential python3
node -v
# v24.x.x
npm -v
# 10.x or newer
```

```bash
# Locked-down resolvr system user + data dirs (same idea as the caddy user).

sudo useradd --system --home-dir /var/lib/resolvr --shell /usr/sbin/nologin resolvr 2>/dev/null || true
sudo mkdir -p /var/lib/resolvr/{data,dist,public,node_modules}
sudo chown -R resolvr:resolvr /var/lib/resolvr
sudo chmod 750 /var/lib/resolvr
sudo passwd --lock resolvr
```

```bash
# Clone a tagged release, build backend + frontend, install into /var/lib/resolvr
# (STATIC_DIR=public → same-origin UI+API, correct behind Caddy).

RESOLVR_VER=v1.3.2
sudo rm -rf /tmp/resolvr-src
git clone --depth 1 --branch "$RESOLVR_VER" \
  https://github.com/bassem-elsodany/resolvr-dns-dashboard.git /tmp/resolvr-src

cd /tmp/resolvr-src/backend
npm ci
npm run build
npm prune --omit=dev

cd /tmp/resolvr-src/frontend
npm ci
npm run build

sudo rm -rf /var/lib/resolvr/dist /var/lib/resolvr/node_modules /var/lib/resolvr/public
sudo mkdir -p /var/lib/resolvr/{dist,public,node_modules}
sudo cp -a /tmp/resolvr-src/backend/dist/. /var/lib/resolvr/dist/
sudo cp -a /tmp/resolvr-src/backend/node_modules/. /var/lib/resolvr/node_modules/
sudo install -m 644 /tmp/resolvr-src/backend/package.json /var/lib/resolvr/package.json
sudo cp -a /tmp/resolvr-src/frontend/dist/. /var/lib/resolvr/public/
sudo chown -R resolvr:resolvr /var/lib/resolvr
rm -rf /tmp/resolvr-src

test -f /var/lib/resolvr/dist/server.js && test -f /var/lib/resolvr/public/index.html && echo OK
# OK
```

```bash
# Seed passwords (first empty DB only) + COOKIE_SECURE for HTTPS behind Caddy.
# Edit ADMIN_PASSWORD / VIEWER_PASSWORD before first start.

sudo tee /var/lib/resolvr/resolvr.env >/dev/null <<'EOF'
PORT=8787
STATIC_DIR=/var/lib/resolvr/public
DB_PATH=/var/lib/resolvr/data/resolvr.db
ADMIN_USERNAME=admin
ADMIN_PASSWORD=change-me-on-first-login
VIEWER_USERNAME=viewer
VIEWER_PASSWORD=change-me-on-first-login
COOKIE_SECURE=true
NODE_ENV=production
EOF
sudo nano /var/lib/resolvr/resolvr.env
sudo chown resolvr:resolvr /var/lib/resolvr/resolvr.env
sudo chmod 600 /var/lib/resolvr/resolvr.env
```

```bash
# systemd unit — mirrors caddy.service shape (User=, EnvironmentFile=, Restart=).
# IPAddressAllow restricts peers to loopback so only Caddy on this host can reach :8787
# (Resolvr itself listens on all interfaces; it has no HOST bind knob).

sudo tee /etc/systemd/system/resolvr.service >/dev/null <<'EOF'
[Unit]
Description=Resolvr Technitium dashboard
After=network-online.target dns.service
Wants=network-online.target

[Service]
Type=simple
User=resolvr
Group=resolvr
WorkingDirectory=/var/lib/resolvr
Environment=HOME=/var/lib/resolvr
EnvironmentFile=/var/lib/resolvr/resolvr.env
ExecStart=/usr/bin/node /var/lib/resolvr/dist/server.js
Restart=on-failure
RestartSec=5
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/var/lib/resolvr/data
IPAddressDeny=any
IPAddressAllow=127.0.0.1/32 ::1/128

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now resolvr.service

systemctl is-active resolvr
# active

sudo ss -tlnp | grep ':8787'
# ...:8787 ...node...

curl -sI http://127.0.0.1:8787/healthz | head -3
# HTTP/1.1 200

sudo systemctl reload caddy
curl -sI https://resolvr.lehaus.io | head -3
# HTTP/2 200   (or 302)
```

### Connect to Technitium

1. Browser (tailnet): `https://resolvr.lehaus.io` — sign in as `admin` / the password you set.
2. **Users** — change admin (and viewer) passwords immediately.
3. Technitium → **Administration → Sessions → Create Token** — copy it.
4. Resolvr → **Connection Settings**:
   - **Base URL:** `http://127.0.0.1:5380`
   - **API token:** paste the Technitium token → save
5. Open **Overview** / **Query Logs** — if Query Logs complains, re-check §4e (`enableLogging` / `useInMemoryDb`).

Omit `VIEWER_*` from `resolvr.env` before first start if you don’t want a seeded viewer (only applies on an empty DB).

Upgrade later: re-run the clone/build/rsync block with a newer `RESOLVR_VER`, then `sudo systemctl restart resolvr`.

---

## 8. Cut over LAN + decommission Pi-hole

1. Router DHCP DNS → `<LAN_IP>` of `rpiv`.
2. Renew a client lease.

```bash
# From a LAN Mac, confirm DHCP handed out `rpiv` as DNS and queries work
# through it.

# on a LAN Mac after renew:
dig example.com @<LAN_IP>
# A records

scutil --dns 2>/dev/null | grep 'nameserver\[' | head -10
# should include <LAN_IP>
```

Technitium Dashboard should show rising query counts. When [`rpib`](../rpib) exists: **Administration → Cluster → New Cluster**, then join from `rpib`.

After that looks good: remove old DHCP DNS / stop Pi-hole on `rpcmiv` / drop old Tailscale node.

---

## Quick health paste

```bash
# One-shot status: services up, listeners correct, DNS + HTTPS + Resolvr OK.

systemctl is-active dns tailscaled caddy resolvr
# active active active active

sudo ss -ulnp | grep ':53'
sudo ss -tlnp | grep '127.0.0.1:5380'
sudo ss -tlnp | grep ':8787'
sudo ss -tlnp | grep caddy
dig +short example.com @127.0.0.1
curl -sI https://dns.lehaus.io | head -2
curl -sI https://resolvr.lehaus.io | head -2
curl -s http://127.0.0.1:8787/healthz
```
