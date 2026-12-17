# rpiv — post-install

Technitium + Tailscale + Caddy on a Raspberry Pi 5 (**hostname `rpiv`**). Hardware / packages: [`parts.md`](parts.md).

**How to use this doc:** run each **Install** block, then the **Confirm** block under it. Do not continue until the greps/`systemctl` checks match the **Expect** lines. Replace `<LAN_IP>` and `<TS_IP>` with your real addresses as you record them.

---

## Installation — flash from macOS

**OS:** Raspberry Pi OS Lite (**64-bit**) only. Power: **5 V / 5 A** USB-C (not ~4.2 V).

1. [Raspberry Pi Imager](https://www.raspberrypi.com/software/) (macOS).
2. Device → **Raspberry Pi 5** · OS → **Raspberry Pi OS (other)** → **Lite (64-bit)**.
3. Edit settings: hostname `rpiv`, user `admin`, SSH + your Mac public key, Ethernet preferred, locale e.g. `America/Chicago`.
4. Write → eject → seat SD → power on with Ethernet.

### Confirm — first SSH

On your Mac:

```bash
ping -c 3 rpiv.local
# or: ping -c 3 <LAN_IP from router>

ssh admin@rpiv.local
hostname
```

| Check | Expect |
|-------|--------|
| `ping` | replies (0% packet loss) |
| `ssh` | login **without** password if key was in Imager |
| `hostname` | `rpiv` |

Record Ethernet IP:

```bash
ip -br a | grep -vE 'lo|tailscale|wlan'
# Expect a line like:  eth0  UP  192.168.x.y/24  ...
```

Write that address down as `<LAN_IP>`. Prefer a **DHCP reservation** on the router for this MAC.

---

## 0. Update, packages, SD-friendly defaults

### Install

```bash
sudo apt update && sudo apt full-upgrade -y
sudo raspi-config nonint do_hostname rpiv
sudo apt install -y git curl dnsutils ethtool nano fail2ban earlyoom irqbalance
sudo systemctl enable --now fail2ban earlyoom irqbalance
```

If the upgrade pulled a new kernel, reboot then SSH back in:

```bash
sudo reboot
# wait ~30s, then: ssh admin@rpiv.local
```

SD write reduction:

```bash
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

Package meanings → [`parts.md`](parts.md).

**Ghostty:** if `sudo` errors on `TERM=xterm-ghostty`, add to `~/.bashrc` then `source ~/.bashrc`:

```bash
[[ "$TERM" == xterm-ghostty ]] && export TERM=xterm-256color
```

### Confirm — packages & services

```bash
hostname
dpkg -l git curl dnsutils ethtool nano fail2ban earlyoom irqbalance | grep '^ii'
systemctl is-active fail2ban earlyoom irqbalance
systemctl is-enabled fail2ban earlyoom irqbalance
dig -v 2>&1 | head -1
command -v dig curl git
grep -E 'Storage=volatile' /etc/systemd/journald.conf.d/volatile.conf
findmnt -no OPTIONS / | tr ',' '\n' | grep noatime
```

| Command | Expect |
|---------|--------|
| `hostname` | `rpiv` |
| `dpkg … \| grep '^ii'` | **8 lines**, each starting with `ii` (installed) |
| `systemctl is-active …` | three lines: `active` `active` `active` |
| `systemctl is-enabled …` | three lines: `enabled` (or `enabled-runtime`) |
| `dig -v` | version string (proves `dnsutils` works) |
| `command -v dig curl git` | three paths under `/usr/bin/…` |
| `grep Storage=volatile` | `Storage=volatile` |
| `findmnt … \| grep noatime` | `noatime` |

If `dpkg` shows fewer than 8 `ii` lines, re-run the `apt install` line and check for errors.

---

## 1. Free port 53

### What this means

DNS uses **port 53**. Only one process can own it. Pi OS’s `systemd-resolved` stub on `127.0.0.53:53` blocks Technitium — free the port first.

### Install (disable stub)

**Before** — see what holds :53 (often empty after a fresh Lite image, or `systemd-resolved`):

```bash
sudo ss -ulnp | grep ':53' || echo "OK: nothing on UDP/53 yet"
sudo ss -tlnp | grep ':53' || echo "OK: nothing on TCP/53 yet"
```

If you see `systemd-resolved` or `127.0.0.53`:

```bash
sudo mkdir -p /etc/systemd/resolved.conf.d
sudo tee /etc/systemd/resolved.conf.d/no-stub.conf >/dev/null <<'EOF'
[Resolve]
DNSStubListener=no
EOF
sudo systemctl restart systemd-resolved

# Temporary public DNS until Technitium is up:
echo -e 'nameserver 1.1.1.1\nnameserver 9.9.9.9' | sudo tee /etc/resolv.conf
```

Remove leftovers from an old Pi-hole box (harmless if missing):

```bash
sudo systemctl disable --now pihole-FTL unbound named dnsmasq 2>/dev/null || true
sudo apt purge -y pihole unbound 2>/dev/null || true
```

### Confirm — port 53 is free

```bash
sudo ss -ulnp | grep ':53' || echo "OK: UDP/53 free"
sudo ss -tlnp | grep ':53' || echo "OK: TCP/53 free"
grep -n DNSStubListener /etc/systemd/resolved.conf.d/no-stub.conf
resolvectl status 2>/dev/null | grep -i 'DNS Stub' || true
ping -c 2 1.1.1.1
```

| Check | Expect |
|-------|--------|
| `ss … \| grep ':53'` | **no output**, or your `OK: … free` echo — **not** `systemd-resolved` |
| `grep DNSStubListener` | `DNSStubListener=no` |
| `ping 1.1.1.1` | replies (internet still works via temporary resolv.conf) |

**Fail:** still see `users:(("systemd-resolved"…` on `:53` → stub not disabled; re-check the drop-in and `systemctl restart systemd-resolved`.

---

## 2. Harden SSH

### Why

Key-only login, no root SSH — this host is always on and reachable over Tailscale. Keep your **current** SSH session open until a **second** login works.

### Install

```bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh
# confirm your key is present:
wc -l ~/.ssh/authorized_keys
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

sudo sshd -t && echo "sshd config OK"
sudo systemctl reload ssh
```

### Confirm — hardening applied + second login

**On the Pi** (existing session):

```bash
grep -E '^(PermitRootLogin|PasswordAuthentication|PubkeyAuthentication)' /etc/ssh/sshd_config.d/99-hardening.conf
sudo sshd -T | grep -E '^(permitrootlogin|passwordauthentication|pubkeyauthentication|kbdinteractiveauthentication) '
```

| Check | Expect |
|-------|--------|
| `grep` file | `PermitRootLogin no` · `PasswordAuthentication no` · `PubkeyAuthentication yes` |
| `sshd -T \| grep …` | `permitrootlogin no` · `passwordauthentication no` · `pubkeyauthentication yes` · `kbdinteractiveauthentication no` |

**On your Mac** (new terminal — do not close the first SSH yet):

```bash
ssh -o PreferredAuthentications=publickey -o PasswordAuthentication=no admin@rpiv.local 'echo KEY_LOGIN_OK && hostname'
```

| Check | Expect |
|-------|--------|
| Second SSH | prints `KEY_LOGIN_OK` and `rpiv` |
| Password prompt | **must not** appear |

**Fail:** `Permission denied (publickey)` → fix `authorized_keys` / Imager key before closing the first session. Only then is it safe to rely on hardening.

```bash
systemctl is-active fail2ban
sudo fail2ban-client status sshd 2>/dev/null || sudo fail2ban-client status
```

Expect `fail2ban` → `active`, and a jail list that includes `sshd` (exact jail name can vary).

---

## 3. Tailscale

LAN DNS stays on `<LAN_IP>:53`. Tailscale is for admin UI + Caddy bind.

### Install

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo systemctl enable --now tailscaled
sudo tailscale up
# complete the URL/login in the browser if prompted
tailscale ip -4
tailscale status | head -20
```

Save the printed `100.x.y.z` as `<TS_IP>`.

Update hosts:

```bash
# show MagicDNS name if present:
tailscale status --json 2>/dev/null | grep -i 'DNSName' | head -5 || true

sudo tee /etc/hosts >/dev/null <<EOF
127.0.0.1   localhost
127.0.1.1   rpiv.localdomain rpiv

::1         localhost ip6-localhost ip6-loopback

$(tailscale ip -4)     rpiv
EOF
# Optionally add the full Tailscale DNS name on the last line too.
cat /etc/hosts
```

### Confirm — Tailscale up

```bash
systemctl is-active tailscaled
tailscale status | grep -E 'rpiv|linux' | head -5
tailscale ip -4 | grep -E '^100\.'
ip -4 -o addr show | awk '{print $4}' | grep '^100\.'
# From Mac on the same tailnet:
#   ssh admin@$(tailscale ip -4)   # run that IP from the Pi output
```

| Check | Expect |
|-------|--------|
| `is-active tailscaled` | `active` |
| `tailscale ip -4 \| grep '^100\.'` | one line like `100.x.y.z` |
| `ip … \| grep '^100\.'` | same `100.x…` with `/32` or similar |
| `tailscale status` | this node listed, not `offline` |
| SSH from Mac via `<TS_IP>` | login works |

**Fail:** `tailscale ip -4` empty → finish `tailscale up` login; check `journalctl -u tailscaled -n 30`.

---

## 4. Technitium DNS Server

### Install

```bash
curl -sSL https://download.technitium.com/dns/install.sh | sudo bash
```

Wait until the script finishes without error, then:

```bash
systemctl status dns --no-pager
sudo ss -ulnp | grep ':53'
sudo ss -tlnp | grep ':5380'
```

Open on your Mac/LAN browser: `http://<LAN_IP>:5380/`  
Login `admin` / `admin` → **change password immediately**.

### Confirm — service + ports after install

```bash
systemctl is-active dns
systemctl is-enabled dns
sudo ss -ulnp | grep -E ':53\b'
sudo ss -tlnp | grep -E ':5380\b'
dig +short example.com @127.0.0.1
dig +short example.com @<LAN_IP>
```

| Check | Expect |
|-------|--------|
| `is-active dns` | `active` |
| `is-enabled dns` | `enabled` |
| `ss` UDP `:53` | line containing `:53` and a process (often `dotnet` / dns) — **not** empty |
| `ss` TCP `:5380` | listening (may be `*:5380` until you lock to localhost in UI) |
| `dig @127.0.0.1` | one or more IPs for `example.com` (not blank, not `connection timed out`) |
| `dig @<LAN_IP>` | same |

**Fail:** `dig` times out but `dns` is active → still something wrong with bind addresses; check Technitium **Settings → DNS Server Local End Points** includes `0.0.0.0:53` or `<LAN_IP>:53` and `127.0.0.1:53`.  
**Fail:** `dns` failed / port 53 in use → go back to §1; `sudo journalctl -u dns -n 50 --no-pager`.

### UI settings (then re-confirm)

In the web console:

| Area | Set |
|------|-----|
| Forwarders | **Empty** (recursive) |
| DNS Local End Points | `<LAN_IP>:53` + `127.0.0.1:53` |
| Web Service Local End Points | leave reachable for now; later **`127.0.0.1:5380` only** after Caddy |
| Cache Maximum Entries | 100000–250000 |
| Serve Stale / Prefetch | On |
| Logging | minimize file logs; **In-Memory Stats** on |
| Query Logs (Sqlite) | `useInMemoryDb: true` (see JSON below) |
| Blocking | Hagezi URLs from [`parts.md`](parts.md) |

Query Logs config (Apps → Query Logs Sqlite → Config):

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

```bash
sudo systemctl restart dns
sleep 2
dig +short example.com @127.0.0.1
# Blocking smoke test — pick a domain your list should sinkhole (after lists sync):
# dig +short doubleclick.net @127.0.0.1
# Expect 0.0.0.0 or NXDOMAIN / empty A depending on block type — not a real CDN IP
```

Confirm lists loaded (UI Dashboard / Blocking shows domain counts & last updated). From CLI after sync:

```bash
# Should still resolve normally:
dig +short google.com @127.0.0.1 | grep -E '^[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+$'
```

Expect at least one IPv4 line for `google.com`.

---

## 5. Point the Pi at itself

### Install

```bash
IFACE="$(ip -br link | awk '/UP/ && $1 !~ /lo|tailscale|wlan/ {print $1; exit}')"
echo "Using interface: $IFACE"
# NetworkManager path (Bookworm+ Lite usually):
sudo nmcli connection show
sudo nmcli -g NAME,DEVICE connection show --active
CONN="$(nmcli -t -f NAME,DEVICE connection show --active | grep ":${IFACE}$" | cut -d: -f1 | head -1)"
echo "Using connection: $CONN"
sudo nmcli connection modify "$CONN" ipv4.dns "127.0.0.1" ipv4.ignore-auto-dns yes
sudo nmcli connection up "$CONN"
```

If `nmcli` is missing, use `dhcpcd` instead (`static domain_name_servers=127.0.0.1` in `/etc/dhcpcd.conf`).

### Confirm — host uses Technitium

```bash
nmcli -f IP4.DNS connection show "$CONN" 2>/dev/null || true
grep -E 'nameserver' /etc/resolv.conf
dig +short example.com          # no @ — uses system resolver
dig +short example.com @127.0.0.1
```

| Check | Expect |
|-------|--------|
| `IP4.DNS` / resolv.conf | `127.0.0.1` (not only `1.1.1.1`) |
| `dig example.com` (no @) | returns IPs |
| Same as `@127.0.0.1` | yes |

---

## 6. Caddy HTTPS (`dns.lehaus.io` / `.me`)

### Install Caddy binary

```bash
sudo useradd --system --home-dir /var/lib/caddy --shell /usr/sbin/nologin caddy 2>/dev/null || true
sudo mkdir -p /var/lib/caddy && sudo chown caddy:caddy /var/lib/caddy && sudo chmod 750 /var/lib/caddy
sudo passwd --lock caddy

curl -fsSL -o /tmp/caddy \
  "https://caddyserver.com/api/download?os=linux&arch=arm64&p=github.com%2Fcaddy-dns%2Fporkbun"
chmod +x /tmp/caddy
sudo install -m 755 /tmp/caddy /usr/local/bin/caddy
rm /tmp/caddy
/usr/local/bin/caddy version
/usr/local/bin/caddy list-modules | grep -i porkbun
```

| Check | Expect |
|-------|--------|
| `caddy version` | version string, arch `arm64` / `linux` |
| `list-modules \| grep -i porkbun` | a line containing `porkbun` (module present) |

**Fail:** no porkbun line → wrong binary; re-download the URL above.

### Secrets + Tailscale env

```bash
sudo nano /var/lib/caddy/porkbun.env
# PORKBUN_API_KEY=pk1_...
# PORKBUN_SECRET_API_KEY=sk1_...
sudo chown caddy:caddy /var/lib/caddy/porkbun.env
sudo chmod 600 /var/lib/caddy/porkbun.env

echo "TS_IP=$(tailscale ip -4)" | sudo tee /var/lib/caddy/tailscale.env >/dev/null
sudo chown caddy:caddy /var/lib/caddy/tailscale.env
sudo chmod 600 /var/lib/caddy/tailscale.env
```

Porkbun (both `lehaus.io` and `lehaus.me`): create **A** `dns` → `<TS_IP>`.

```bash
grep -E '^PORKBUN_' /var/lib/caddy/porkbun.env | sed 's/=.*/=***hid***/'
grep -E '^TS_IP=100\.' /var/lib/caddy/tailscale.env
# From a tailnet device:
dig +short dns.lehaus.io
dig +short dns.lehaus.me
```

| Check | Expect |
|-------|--------|
| `grep TS_IP` | `TS_IP=100.x.y.z` |
| `dig +short dns.lehaus.io` | your `<TS_IP>` (may take a minute to propagate) |

### Units + Caddyfile

```bash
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
    tls { resolvers 1.1.1.1 }
}

(proxy_headers) {
    header_up Host {host}
    header_up X-Real-IP {remote_host}
}

dns.lehaus.io, dns.lehaus.me {
    import tailnet
    reverse_proxy 127.0.0.1:5380 { import proxy_headers }
}
EOF
sudo chown caddy:caddy /var/lib/caddy/Caddyfile
```

In Technitium UI set **Web Service Local End Points** to **`127.0.0.1:5380` only**, save, then:

```bash
sudo systemctl restart dns
sudo systemctl daemon-reload
sudo systemctl enable --now caddy-wait-tailscale-ip.service caddy.service
```

### Confirm — Caddy + HTTPS

```bash
systemctl is-active caddy-wait-tailscale-ip caddy
systemctl is-enabled caddy
sudo ss -tlnp | grep caddy
# Expect 100.x.y.z:443 — not 0.0.0.0:443

sudo ss -tlnp | grep ':5380'
# Expect 127.0.0.1:5380 only (after UI lock-down)

/usr/local/bin/caddy validate --config /var/lib/caddy/Caddyfile
curl -sI https://dns.lehaus.io | head -5
curl -sI https://dns.lehaus.me | head -5
```

| Check | Expect |
|-------|--------|
| `is-active caddy…` | `active` / `active` |
| `ss … grep caddy` | listen on **`100.…:443`** |
| `ss … :5380` | **`127.0.0.1:5380`** (not `*:5380`) |
| `caddy validate` | `Valid configuration` |
| `curl -sI https://dns.lehaus.io` | `HTTP/2 200` (or `302`/`307` into the app) — **not** `000` / TLS error |
| Browser on tailnet | Technitium login at `https://dns.lehaus.io` |

**Fail:** cert errors → Porkbun API key/domain API access; `journalctl -u caddy -n 50 --no-pager` and look for `porkbun` / ACME.  
**Fail:** `502` → Technitium not on `127.0.0.1:5380`; fix Web Service Local End Points.  
**Fail:** Caddy listens on `*:443` → `TS_IP` env missing; re-check `tailscale.env`.

---

## 7. Cut over LAN clients

### Install (router)

1. Router DHCP → DNS server = `<LAN_IP>` of `rpiv`.
2. Renew a client lease (or reboot phone/laptop).

### Confirm — from a LAN client (not the Pi)

```bash
# On Mac after renewing DHCP:
dig example.com
dig example.com @<LAN_IP>
scutil --dns 2>/dev/null | grep -A2 'nameserver\[[0-9]*\]' | head -20
# Expect your <LAN_IP> among DNS servers
```

| Check | Expect |
|-------|--------|
| Client DNS | `<LAN_IP>` |
| Browse | pages load; ads reduced if block lists synced |
| Technitium Dashboard | query count rising |

When [`rpib`](../rpib) exists: Admin → **Cluster → New Cluster**, then join from `rpib`. DHCP DNS = `rpiv` then `rpib`.

---

## 8. Decommission `rpcmiv`

Only after §7 looks good: remove old DHCP DNS, stop Pi-hole/Unbound on the old Pi, delete temporary `pihole.*` DNS if you added them, remove old Tailscale node.

---

## Final greps — whole stack healthy

Run on `rpiv` anytime:

```bash
echo "=== hostname ===" && hostname
echo "=== services ===" && systemctl is-active dns tailscaled caddy fail2ban
echo "=== DNS :53 ===" && sudo ss -ulnp | grep ':53'
echo "=== console localhost ===" && sudo ss -tlnp | grep '127.0.0.1:5380'
echo "=== Caddy :443 on TS ===" && sudo ss -tlnp | grep caddy
echo "=== dig local ===" && dig +short example.com @127.0.0.1
echo "=== dig LAN ===" && dig +short example.com @"$(ip -4 -o addr show scope global | awk '!/tailscale/ {print $4; exit}' | cut -d/ -f1)"
echo "=== HTTPS ===" && curl -sI https://dns.lehaus.io | head -3
echo "=== SSH harden ===" && sudo sshd -T | grep -E '^(passwordauthentication|permitrootlogin) '
echo "=== packages ===" && dpkg -l git curl dnsutils fail2ban | grep '^ii'
```

**All green looks like:**

```text
rpiv
active / active / active / active
…:53… (dns process)
127.0.0.1:5380
100.x.x.x:443 …caddy…
(one or more A records)
(one or more A records)
HTTP/2 200   (or 302)
passwordauthentication no
permitrootlogin no
ii  curl …
ii  dnsutils …
ii  fail2ban …
ii  git …
```

**Updates later:** `sudo apt full-upgrade -y` · re-run Technitium `install.sh` · re-download Caddy arm64+porkbun when bumping.
