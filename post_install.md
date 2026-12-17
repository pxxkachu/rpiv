# Raspberry Pi 5 — Technitium + Tailscale + Caddy

Post-install configuration for a Raspberry Pi 5 DNS box (**hostname `rpiv`**).

Replaces the old **`rpcmiv`** stack (**Pi-hole + Unbound + Tailscale + Caddy**) with **Technitium + Tailscale + Caddy**. Caddy / Porkbun / Tailscale-bind patterns match [`dxp480tp/post_install.md`](../dxp480tp/post_install.md) §15 (arm64 instead of amd64).

### Hardware

| Component | Spec |
|-----------|------|
| Board | Raspberry Pi **5** |
| RAM | **8 GB** |
| Storage | **64 GB** Samsung High / PRO **Endurance** microSD |
| Network | Gigabit Ethernet preferred |

8 GB is enough for recursive + Hagezi Ultimate (+ optional TIF) with headroom. The Endurance card helps, but **on-disk Query Logs (Sqlite) can still write tens of GB/day** — treat log/stats settings below as required on SD, not optional. BOM notes: [`parts.md`](parts.md).

---

## Goals

- Recursive DNS on-box (Technitium replaces Unbound).
- Network-wide blocking via Technitium block lists (replaces Pi-hole).
- Admin UI only over Tailscale HTTPS: `https://dns.lehaus.io` / `https://dns.lehaus.me`.
- DNS `:53` on the LAN (and optionally Tailscale) for routers / clients; **do not** expose `:5380` off-localhost.
- Minimize microSD writes (in-memory query logs / stats, volatile journald).

---

## Installation — flash Raspberry Pi OS

**Recommended OS:** **Raspberry Pi OS Lite (64-bit)** — Debian-based, official Pi 5 image, no desktop (DNS appliance). Technitium’s installer targets this path; do **not** use the 32-bit Lite image on a Pi 5 / 8 GB box.

There is no Arch-style wipe installer. On a **Mac**, use [Raspberry Pi Imager](https://www.raspberrypi.com/software/) (download the macOS build from that page).

### Flash from macOS (Raspberry Pi Imager)

1. Insert the **64 GB Samsung Endurance** microSD (USB reader).
2. Open **Raspberry Pi Imager**.
3. **Raspberry Pi Device** → **Raspberry Pi 5**.
4. **Operating System** → **Raspberry Pi OS (other)** → **Raspberry Pi OS Lite (64-bit)**.
5. **Storage** → select the microSD (double-check the device name).
6. Click the gear / **Edit settings** (or Next → Edit settings):

| Setting | Value |
|---------|--------|
| Hostname | `rpiv` |
| User | your admin user (examples below use `admin`) + password |
| SSH | Enable · **Allow public-key authentication** (paste your Mac `~/.ssh/id_*.pub`) |
| Wi-Fi | Optional — prefer Ethernet for a DNS box |
| Locale / timezone | Match the lab (e.g. `America/Chicago`) |

7. Write the image, eject the card, seat it in the Pi, power on with Ethernet.

Boot, then SSH from the Mac:

```bash
ssh admin@rpiv.local
# or LAN IP from the router
```

Clone this runbook onto the Pi (optional; you can paste from another machine):

```bash
sudo apt update
sudo apt install -y git
git clone <this-repo-url> ~/rpiv
cd ~/rpiv
```

Then continue with **Post-install** below.

---

## Post-install

**SSH from Ghostty (macOS):** if `sudo` fails with `TERM=xterm-ghostty`, add to `~/.bashrc`:

```bash
[[ "$TERM" == xterm-ghostty ]] && export TERM=xterm-256color
```

## 0. System update and hostname

```bash
sudo apt update && sudo apt full-upgrade -y
sudo raspi-config nonint do_hostname rpiv
hostnamectl
```

Reboot if the kernel or firmware updated:

```bash
sudo reboot
```

### Static LAN IP (recommended)

Give the Pi a fixed address on the LAN so DHCP/router “DNS server” settings stay stable. Prefer a **DHCP reservation** on the router for the Pi’s MAC. If you must set it on the Pi, use NetworkManager / `nmcli` or `/etc/dhcpcd.conf` depending on the image generation — verify with:

```bash
ip -br a
networkctl status 2>/dev/null || true
systemctl is-active NetworkManager dhcpcd systemd-networkd
```

Record:

| Placeholder | Meaning |
|-------------|---------|
| `<LAN_IP>` | Pi Ethernet IPv4 on the home LAN |
| `<TS_IP>` | `tailscale ip -4` on this Pi (after §3) |
| `<NAS_TS_IP>` | Tailscale IPv4 of `dxp480tp` |

### Lab baseline + performance packages

Match shared ops tools with [`dxp480tp`](../dxp480tp) (git, dig, fail2ban, ethtool): **[`lab-baseline.md`](lab-baseline.md)**. DNS-only extras: **[`performance.md`](performance.md)**. Do **not** install `btrfs-progs` here — RAID0 / send-receive are **`rpib` + NAS only**.

```bash
sudo apt install -y git curl dnsutils ethtool nano fail2ban earlyoom irqbalance
sudo systemctl enable --now fail2ban earlyoom irqbalance
```

### OS: reduce SD writes (do this early)

Endurance cards still wear under constant SQLite / journal traffic. Apply host-level limits before turning on Technitium query logging.

**1. Volatile `journald`** (logs in RAM; lost on reboot — fine for a DNS appliance):

```bash
sudo mkdir -p /etc/systemd/journald.conf.d
sudo tee /etc/systemd/journald.conf.d/volatile.conf >/dev/null <<'EOF'
[Journal]
Storage=volatile
RuntimeMaxUse=64M
SystemMaxUse=64M
EOF
sudo systemctl restart systemd-journald
```

**2. `noatime` on root** (skip if already present in `/etc/fstab`):

```bash
grep -E '^[^#].*\s/\s' /etc/fstab
# ensure mount options include noatime, e.g. defaults,noatime
sudo mount -o remount,noatime /
```

**3. Optional later upgrades** (not required day one): USB / NVMe boot so the SD is only firmware — community consensus on [r/technitium SD wear](https://www.reddit.com/r/technitium/comments/1f8oi5g/sd_card_wear/) when you want heavy persistent logs.

## 1. Free port 53 (disable stub resolvers)

Technitium needs `:53`. Raspberry Pi OS often runs `systemd-resolved` with a stub on `127.0.0.53:53`.

```bash
sudo ss -ulnp | grep ':53 ' || true
sudo ss -tlnp | grep ':53 ' || true
```

If `systemd-resolved` owns the stub:

```bash
sudo mkdir -p /etc/systemd/resolved.conf.d
sudo tee /etc/systemd/resolved.conf.d/no-stub.conf >/dev/null <<'EOF'
[Resolve]
DNSStubListener=no
EOF

sudo systemctl restart systemd-resolved
# Point the host itself at Technitium after §5; temporary public DNS so apt keeps working:
echo -e 'nameserver 1.1.1.1\nnameserver 9.9.9.9' | sudo tee /etc/resolv.conf
```

If `resolvconf` / NetworkManager rewrites `resolv.conf`, set DNS in the active connection instead of a manual file. After Technitium is up (§5), set the Pi’s own DNS to `127.0.0.1`.

Stop / disable anything else on `:53` left from a prior Pi-hole / Unbound install:

```bash
sudo systemctl disable --now pihole-FTL unbound named dnsmasq 2>/dev/null || true
sudo apt purge -y pihole unbound 2>/dev/null || true
```

## 2. Harden SSH

Keep a console or verified session open until key auth works.

```bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh
# ensure ~/.ssh/authorized_keys has your key
chmod 600 ~/.ssh/authorized_keys

sudo mkdir -p /etc/ssh/sshd_config.d
sudo tee /etc/ssh/sshd_config.d/99-hardening.conf >/dev/null <<'EOF'
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
X11Forwarding no
AllowTcpForwarding no
EOF

sudo sshd -t
sudo systemctl reload ssh
```

Optional:

```bash
sudo apt install -y fail2ban
sudo systemctl enable --now fail2ban
```

## 3. Install and authenticate Tailscale

Same role as on the NAS: management plane + Caddy HTTPS bind. DNS for LAN clients still uses `<LAN_IP>:53`; Tailscale is for admin UI and remote DNS if you choose to advertise it.

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo systemctl enable --now tailscaled
sudo tailscale up
tailscale ip -4
```

Confirm SSH over Tailscale before relying on it:

```bash
ssh admin@<TS_IP>
```

Optional — advertise this node as a tailnet DNS server later (MagicDNS / split DNS in the admin console). LAN DHCP can keep using `<LAN_IP>` regardless.

## 4. Update `/etc/hosts`

```bash
sudo nano /etc/hosts
```

```
127.0.0.1   localhost
127.0.1.1   rpiv.localdomain rpiv

::1         localhost ip6-localhost ip6-loopback

<TS_IP>     <Tailscale_full_name> rpiv
```

## 5. Install Technitium DNS Server

Official installer (install **or** update):

```bash
curl -sSL https://download.technitium.com/dns/install.sh | sudo bash
```

Docs: [Technitium Linux install](https://blog.technitium.com/2017/11/running-dns-server-on-ubuntu-linux.html) · [product page](https://technitium.com/dns/).

Verify the service and console port:

```bash
systemctl status dns --no-pager
sudo ss -ulnp | grep ':53 '
sudo ss -tlnp | grep ':5380 '
```

First login (temporary; lock down after Caddy):

```text
http://<LAN_IP>:5380/
```

Default user/password is `admin` / `admin` — **change the password immediately** (web console prompts / Settings). Auto-login disables after the password change.

### Recursion (replaces Unbound)

Author guidance on [r/technitium](https://www.reddit.com/r/technitium/): leave **Forwarders empty** — Technitium recurses like Unbound by default; forwarders *replace* recursion when set. Do **not** enable Optional Protocols (DoH/DoT/DoQ **server**) unless you intentionally host encrypted DNS; Caddy already owns Tailscale `:443` for the UI.

In **Settings → DNS Settings** (labels may vary slightly by version):

| Setting | Recommendation |
|---------|----------------|
| Forwarders | **Empty** — recursive (Unbound replacement) |
| Concurrent / retries | Defaults; raise only if you see timeouts under load |
| DNS Server Local End Points | `<LAN_IP>:53` + `127.0.0.1:53`. Add `<TS_IP>:53` only for tailnet clients |
| Web Service Local End Points | **`127.0.0.1:5380` only** after Caddy works |
| Optional Protocols (DoH/DoT/DoQ) | Off for this layout |
| QPM / rate limits | Defaults OK on LAN; raise only if legitimate clients hit limits (private net, not internet-facing) |

### Cache / latency (beat or match Pi-hole + Unbound)

Recursive mode already helps vs Pi-hole→public forwarder (you get real TTLs). With **8 GB RAM**, spend memory on cache + block lists, not disk logs.

**Settings → Cache** (community + [author replies](https://www.reddit.com/r/technitium/comments/1ju69r2/optimizing_caching/)):

| Setting | Recommendation | Why |
|---------|----------------|-----|
| Cache Maximum Entries | Raise from default **10 000** → start **100 000–250 000** | More hits in RAM; tiny MB cost vs 8 GB |
| Serve Stale | **On** | Answer when refresh is slow |
| Serve Stale TTL | Up to **7 days** (max) | Resilience; author-recommended ceiling |
| Serve Stale Max Wait | Keep **~1800 ms** (default) | Prefer fresh answers; set `0` only if you want max “cache hit %” and accept rare stale IPs / CDN geo |
| Prefetch | **On** | Refresh popular names before expiry |
| Auto Prefetch | **On** | Same |
| Auto Prefetch Eligibility | Keep **~15–30** hits/hour | Lower than ~15 → constant background refresh with little gain |

Migrators on r/technitium often report **noticeably snappier** first loads vs Pi-hole once recursive + cache/prefetch are in play — don’t chase hit-rate vanity metrics if page loads already feel instant.

### SD wear: logging & Query Logs (required on microSD)

Default **Query Logs (Sqlite)** on disk is the main write amplifier (reports of **~25–34 GB/day** before `useInMemoryDb`). Author + [r/technitium SD wear](https://www.reddit.com/r/technitium/comments/1f8oi5g/sd_card_wear/) / [in-memory flag](https://www.reddit.com/r/technitium/comments/1j6m77r/what_does_this_setting_in_the_sqlite_app_do/):

1. **Settings → Logging** — disable file logging (or keep minimal).
2. Enable **In-Memory Stats** (Dashboard still works; stats don’t survive restart).
3. **Apps → Query Logs (Sqlite) → Config** — prefer in-memory DB:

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

Notes:

- `useInMemoryDb: true` keeps the Query Log UI; history **clears on restart** — correct trade for a Pi SD.
- Cap with `maxLogRecords` (e.g. 10 000) so RAM stays bounded on 8 GB.
- **`enableVacuum: false`** — vacuum adds full-file rewrite spikes; never enable on SD.
- Cutting `maxLogDays` alone does **not** reduce write rate (retention ≠ insert rate).
- If you never open Query Log, set `"enableLogging": false` instead.
- Need multi-week history later → move `sqliteDbPath` to USB/NVMe, don’t put it back on the SD.

Restart after config changes:

```bash
sudo systemctl restart dns
```

Rough check that the on-disk DB stopped growing:

```bash
# path may vary slightly by installer version
sudo find /etc/dns /opt/technitium -name 'querylogs.db' 2>/dev/null -exec ls -l {} \;
# with useInMemoryDb=true, file should be absent or not growing
```

### Block lists (replaces Pi-hole — Hagezi wildcard)

Use **Hagezi Wildcard Domains / `*-onlydomains.txt`** — Technitium’s recommended format ([compact, less RAM](https://www.reddit.com/r/technitium/comments/1cw2f6v/coming_from_adguard_home_some_questions/); listed under Technitium on [hagezi/dns-blocklists](https://github.com/hagezi/dns-blocklists)). Avoid stacking many overlapping StevenBlack + OISD + Hagezi hosts copies; Technitium **dedupes** domains but still pays load/update cost.

**Settings → Blocking** — enable blocking, paste URLs, wait for sync.

**Recommended start (Pi-hole-class, low drama):**

```text
https://cdn.jsdelivr.net/gh/hagezi/dns-blocklists@latest/wildcard/pro-onlydomains.txt
https://cdn.jsdelivr.net/gh/hagezi/dns-blocklists@latest/wildcard/doh-vpn-proxy-bypass-onlydomains.txt
```

**Stronger home set** (common Pi-hole→Technitium migration choice on Reddit — try Pro first if you hit false positives):

```text
https://cdn.jsdelivr.net/gh/hagezi/dns-blocklists@latest/wildcard/ultimate-onlydomains.txt
https://cdn.jsdelivr.net/gh/hagezi/dns-blocklists@latest/wildcard/doh-vpn-proxy-bypass-onlydomains.txt
```

**Optional threat intel** (large; Ultimate already includes *partial* TIF):

```text
https://cdn.jsdelivr.net/gh/hagezi/dns-blocklists@latest/wildcard/tif-onlydomains.txt
```

TIF reload can spike toward **multi-GB RAM** briefly; on an **8 GB** Pi 5 it is usable if you leave headroom (don’t also pin a huge on-disk query log). Author rule of thumb: ~**1M domains ≈ ~300 MB** resident, and updates load a second copy while swapping lists.

Import Pi-hole **Allowlist / Denylist** customs into Technitium Allowed / Blocked. Use **DNS Client** in the UI to see which list blocked a name.

### Save / restart

```bash
sudo systemctl restart dns
systemctl status dns --no-pager
free -h
```

## 6. Point the Pi at itself

Once `:53` answers locally:

```bash
# NetworkManager example — adjust interface name (eth0 / end0)
IFACE="$(ip -br link | awk '/UP/ && $1 !~ /lo|tailscale|wlan/ {print $1; exit}')"
echo "Using interface: $IFACE"
sudo nmcli connection modify "$IFACE" ipv4.dns "127.0.0.1" ipv4.ignore-auto-dns yes
sudo nmcli connection up "$IFACE"

resolvectl status 2>/dev/null || cat /etc/resolv.conf
dig +short example.com @127.0.0.1
```

If the image uses `dhcpcd` instead of NetworkManager, set `static domain_name_servers=127.0.0.1` in `/etc/dhcpcd.conf` and restart `dhcpcd`.

## 7. Set up Caddy for HTTPS (`lehaus.io` + `lehaus.me`)

Mirror the NAS layout: custom Caddy with Porkbun module, secrets under `/var/lib/caddy`, bind **only** the Tailscale IPv4, wait-gate before start, reverse-proxy Technitium on localhost.

### Pre-create `caddy` user and dirs

```bash
sudo useradd --system --home-dir /var/lib/caddy --shell /usr/sbin/nologin caddy 2>/dev/null || true
sudo mkdir -p /var/lib/caddy
sudo chown caddy:caddy /var/lib/caddy
sudo chmod 750 /var/lib/caddy
sudo passwd --lock caddy
```

### Install Caddy with the Porkbun DNS module (Pi — arm64)

Prefer Caddy’s download API (no Go / xcaddy on the Pi). **Do not** install distro `caddy` if it would conflict with `/usr/local/bin/caddy`.

```bash
curl -fsSL -o /tmp/caddy \
  "https://caddyserver.com/api/download?os=linux&arch=arm64&p=github.com%2Fcaddy-dns%2Fporkbun"
chmod +x /tmp/caddy
sudo install -m 755 /tmp/caddy /usr/local/bin/caddy
rm /tmp/caddy
/usr/local/bin/caddy version
/usr/local/bin/caddy list-modules | grep -i porkbun
```

**Alternative — xcaddy on the Pi** (slow; needs RAM / disk; only if the download API is unavailable):

```bash
sudo apt install -y golang-go
go install github.com/caddyserver/xcaddy/cmd/xcaddy@latest
# ensure ~/go/bin is on PATH
xcaddy build --with github.com/caddy-dns/porkbun --output /tmp/caddy
sudo install -m 755 /tmp/caddy /usr/local/bin/caddy
rm /tmp/caddy
```

If a bleeding-edge Caddy build fails, pin:

```bash
xcaddy build v2.9.1 --with github.com/caddy-dns/porkbun --output /tmp/caddy
sudo install -m 755 /tmp/caddy /usr/local/bin/caddy
```

### Porkbun API credentials

Reuse the same Porkbun API key as the NAS if it already has access to `lehaus.io` / `lehaus.me` ([Porkbun](https://porkbun.com/) → Account → API Access). Enable **API Access** on both domains.

```bash
sudo nano /var/lib/caddy/porkbun.env
```

```
PORKBUN_API_KEY=pk1_...
PORKBUN_SECRET_API_KEY=sk1_...
```

```bash
sudo chown caddy:caddy /var/lib/caddy/porkbun.env
sudo chmod 600 /var/lib/caddy/porkbun.env
```

### Porkbun DNS records (cutover from `pihole`)

On **both** `lehaus.io` and `lehaus.me`, add (or rename) records:

| Type | Host | Answer | TTL | Notes |
|------|------|--------|-----|-------|
| A | `dns` | `<TS_IP>` | 600 | New Technitium UI |
| A | `pihole` | `<TS_IP>` | 600 | **Optional temporary alias** during cutover; remove after clients move |

On the NAS (`dxp480tp`), the old table pointed `pihole` at **`rpcmiv`**. After cutover, either:

- change that row to `dns` → this Pi’s `<TS_IP>`, or
- leave NAS wildcards alone (they target the NAS) and only maintain `dns` / `pihole` here.

Verify from a tailnet device:

```bash
dig +short dns.lehaus.io
dig +short dns.lehaus.me
# during transition:
dig +short pihole.lehaus.io
```

### Static Tailscale bind + wait gate

Same pattern as [`dxp480tp`](../dxp480tp/post_install.md):

```bash
echo "TS_IP=$(tailscale ip -4)" | sudo tee /var/lib/caddy/tailscale.env >/dev/null
sudo chown caddy:caddy /var/lib/caddy/tailscale.env
sudo chmod 600 /var/lib/caddy/tailscale.env
cat /var/lib/caddy/tailscale.env
```

```bash
sudo tee /usr/local/bin/caddy-wait-tailscale-ip >/dev/null <<'EOF'
#!/bin/bash
set -euo pipefail
envf=/var/lib/caddy/tailscale.env
if [[ ! -f "$envf" ]]; then
  echo "ERROR: missing $envf — write TS_IP=100.x.y.z once before enabling Caddy" >&2
  exit 1
fi
ts_ip="$(grep -E '^TS_IP=' "$envf" | head -n1 | cut -d= -f2- | tr -d '[:space:]')"
if [[ "$ts_ip" != 100.* ]]; then
  echo "ERROR: TS_IP in $envf must be a Tailscale CGNAT address (100.x), got: '${ts_ip:-empty}'" >&2
  exit 1
fi
deadline=$((SECONDS + 120))
while (( SECONDS < deadline )); do
  if ip -4 -o addr show | awk '{print $4}' | cut -d/ -f1 | grep -Fxq "$ts_ip"; then
    echo "Tailscale IP $ts_ip is present — Caddy may bind"
    exit 0
  fi
  sleep 1
done
echo "ERROR: $ts_ip not assigned to any interface within 120s" >&2
exit 1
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
```

### Caddy systemd unit

```bash
sudo tee /etc/systemd/system/caddy.service >/dev/null <<'EOF'
[Unit]
Description=Caddy
Documentation=https://caddyserver.com/docs/
After=network-online.target caddy-wait-tailscale-ip.service
Wants=network-online.target
Requires=caddy-wait-tailscale-ip.service
StartLimitIntervalSec=14400
StartLimitBurst=10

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
TimeoutStopSec=5s
LimitNOFILE=1048576
AmbientCapabilities=CAP_NET_BIND_SERVICE
CapabilityBoundingSet=CAP_NET_BIND_SERVICE
ProtectHome=true
ProtectSystem=strict
ReadWritePaths=/var/lib/caddy
PrivateTmp=true

[Install]
WantedBy=multi-user.target
EOF
```

Do **not** set `NoNewPrivileges=true` — it breaks `:443` with this capability layout (same note as the NAS).

### Caddyfile

```bash
sudo nano /var/lib/caddy/Caddyfile
```

```caddyfile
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

# Technitium web console (HTTP on localhost only)
dns.lehaus.io, dns.lehaus.me {
    import tailnet
    reverse_proxy 127.0.0.1:5380 {
        import proxy_headers
    }
}

# Temporary alias while bookmarks / docs still say pihole.*
pihole.lehaus.io, pihole.lehaus.me {
    import tailnet
    reverse_proxy 127.0.0.1:5380 {
        import proxy_headers
    }
}
```

```bash
sudo chown caddy:caddy /var/lib/caddy/Caddyfile
```

### Bind Technitium console to localhost

In Technitium **Settings**, set **Web Service Local End Points** to `127.0.0.1:5380` only, save, restart:

```bash
sudo systemctl restart dns
sudo ss -tlnp | grep 5380   # expect 127.0.0.1:5380 only
```

### Start Caddy

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now caddy-wait-tailscale-ip.service caddy.service
systemctl status caddy-wait-tailscale-ip caddy --no-pager
```

Verify from any tailnet device:

```bash
ss -tlnp | grep caddy          # on the Pi: 100.x:443 — not *:443
curl -sI https://dns.lehaus.io | head -5
curl -sI https://dns.lehaus.me | head -5
```

| UI | URL |
|----|-----|
| Technitium (canonical) | `https://dns.lehaus.io` / `https://dns.lehaus.me` |
| Temporary alias | `https://pihole.lehaus.io` / `https://pihole.lehaus.me` |

## 8. Cut over LAN / DHCP clients

1. On the **router**, set DHCP DNS (and WAN DNS override if present) to `<LAN_IP>` of `rpiv`.
2. Renew leases on a test client: `dig example.com` and browse; confirm blocks in Technitium Dashboard / Query Logs.
3. Update Tailscale admin **DNS** if MagicDNS previously pointed at `rpcmiv` / Pi-hole — use this node’s `<TS_IP>` or `<LAN_IP>` per your split-DNS design.
4. Update any hardcoded DNS on phones / IoT / `mjolnir` / NAS.

Keep the old Pi-hole host running in parallel only until dig/browse checks pass — then proceed to §10.

## 9. Cross-links for `dxp480tp`

In [`dxp480tp/post_install.md`](../dxp480tp/post_install.md) Porkbun table, replace the `pihole` row documentation with:

| Type | Host | Answer | TTL |
|------|------|--------|-----|
| A | `dns` | `<PI_TS_IP>` | 600 |

Where `<PI_TS_IP>` is `tailscale ip -4` on **`rpiv`** (not `rpcmiv`). Wildcard `*` on the NAS domains still points at the NAS Tailscale IP; only the DNS UI override changes. Secondary UI / backup Pi: [`../rpib/post_install.md`](../rpib/post_install.md) (`dns2` → `rpib`).

## 9b. Initialize Technitium cluster (primary)

After block lists and cache settings are stable, make this node the **cluster primary** so [`rpib`](../rpib) can join and sync config ([clustering docs](https://blog.technitium.com/2025/11/understanding-clustering-and-how-to.html)):

1. Admin UI → **Administration → Cluster → Initialize → New Cluster**
2. **Cluster Domain:** e.g. `dns.lehaus.lan`
3. **Primary Node IP Addresses:** this host’s static LAN IP (add Tailscale IP if `rpib` syncs over the tailnet)
4. On `rpib`, **Join Cluster** (see [`../rpib/post_install.md`](../rpib/post_install.md) §7)
5. DHCP DNS: both Pi LAN IPs (`rpiv` then `rpib`)

## 10. Decommission Pi-hole + Unbound (`rpcmiv`)

Only after clients resolve and block correctly via Technitium:

1. Remove router DHCP DNS entries that still point at the old Pi.
2. Stop services on the old box: `pihole-FTL`, `unbound`, old Caddy if any.
3. Remove temporary `pihole.*` Caddy site blocks and Porkbun `pihole` A records once bookmarks are updated.
4. Power down / repurpose `rpcmiv`.
5. In Tailscale admin, remove or rename the old node.

## 11. Ops checklist

```bash
# DNS answers
dig +short example.com @127.0.0.1
dig +short example.com @<LAN_IP>

# Blocking (pick a domain on your block list)
dig +short <known-blocked-domain> @127.0.0.1

# Services
systemctl is-active dns tailscaled caddy caddy-wait-tailscale-ip
sudo journalctl -u dns -u caddy -n 50 --no-pager

# Listeners
sudo ss -ulnp | grep ':53 '
sudo ss -tlnp | grep -E ':5380|:443 '
```

### Updates

```bash
# OS
sudo apt update && sudo apt full-upgrade -y

# Technitium (same installer = updater)
curl -sSL https://download.technitium.com/dns/install.sh | sudo bash

# Caddy — re-download arm64+porkbun binary when you want a bump
curl -fsSL -o /tmp/caddy \
  "https://caddyserver.com/api/download?os=linux&arch=arm64&p=github.com%2Fcaddy-dns%2Fporkbun"
sudo install -m 755 /tmp/caddy /usr/local/bin/caddy
rm /tmp/caddy
sudo systemctl restart caddy
```

### Backup

Back up Technitium config / block-list state (typically under `/etc/dns` and related paths created by the installer — confirm on your version from the web console or `/opt/technitium/dns`). Also back up `/var/lib/caddy/{Caddyfile,porkbun.env,tailscale.env}`. Prefer copying off-box (NAS `/media` or similar) on a schedule.

---

## Quick reference

| Item | Value |
|------|--------|
| Hostname | `rpiv` |
| Hardware | Pi 5 · 8 GB · 64 GB Samsung Endurance microSD |
| Pair | [`rpib`](../rpib) — Technitium secondary + `/media` backup |
| Replaces | `rpcmiv` (Pi-hole + Unbound) |
| DNS | Technitium recursive + Hagezi wildcard · cluster **primary** · `:53` |
| SD wear | In-memory stats + Query Logs `useInMemoryDb: true`; journald volatile |
| Cache | Raised max entries · Serve Stale · Prefetch / Auto Prefetch |
| Console | `127.0.0.1:5380` → Caddy |
| HTTPS | `https://dns.lehaus.io` · `https://dns.lehaus.me` |
| VPN | Tailscale · Caddy `default_bind {$TS_IP}` |
| Sibling NAS docs | [`../dxp480tp/post_install.md`](../dxp480tp/post_install.md) |

### Sources (community)

- [r/technitium — SD card wear](https://www.reddit.com/r/technitium/comments/1f8oi5g/sd_card_wear/)
- [r/technitium — `useInMemoryDb`](https://www.reddit.com/r/technitium/comments/1j6m77r/what_does_this_setting_in_the_sqlite_app_do/)
- [r/technitium — Hagezi wildcard / recursive defaults](https://www.reddit.com/r/technitium/comments/1cw2f6v/coming_from_adguard_home_some_questions/)
- [r/technitium — Pi-hole migration + Ultimate / DoH-bypass](https://www.reddit.com/r/technitium/comments/1shvyw9/pihole_to_technitium_migration_plus_hagezi_block/)
- [r/technitium — cache / Serve Stale / prefetch](https://www.reddit.com/r/technitium/comments/1ju69r2/optimizing_caching/)
- [Hagezi DNS blocklists](https://github.com/hagezi/dns-blocklists) · [Query Logs Sqlite README](https://github.com/TechnitiumSoftware/DnsServer/blob/master/Apps/QueryLogsSqliteApp/README.md)
