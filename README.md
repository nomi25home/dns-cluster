# Technitium DNS Cluster — Operations Guide

A 4-node HA Technitium DNS cluster with 2 floating VRRP VIPs, ad-blocking, Cloudflare DoH forwarding, and split-horizon DNS for `mihirfamily.com`. Deployed August 2025.

---

## Architecture

### Nodes & VIPs

| Node  | IP             | OS                      | Technitium Role |
|-------|----------------|-------------------------|-----------------|
| DNS-A | 192.168.74.29 | Debian 12 (DietPi)      | Primary         |
| DNS-B | 192.168.74.30  | Debian 12 (DietPi)      | Secondary       |
| DNS-C | 192.168.74.31  | Debian 13 (Proxmox LXC) | Secondary       |
| DNS-D | 192.168.74.32  | Debian 13 (Proxmox LXC) | Secondary       |

| VIP   | IP             | VRRP router_id | Normal master | Failover order |
|-------|----------------|----------------|---------------|----------------|
| VIP-A | 192.168.74.28  | 28             | DNS-A         | A > C > B > D  |
| VIP-B | 192.168.74.33  | 33             | DNS-B         | B > D > A > C  |

Both VIPs run on the `eth0` interface in unicast mode (no multicast — works across VLANs and inside Proxmox LXC containers). All 4 nodes run two VRRP instances; failover is automatic when keepalived detects a node down.

### keepalived Overview

Each node's `/etc/keepalived/keepalived.conf` declares two `vrrp_instance` blocks — one for VIP-A (router_id 240) and one for VIP-B (router_id 245) — with different priorities:

| Node  | VIP-A priority | VIP-B priority |
|-------|---------------|----------------|
| DNS-A | 110 (master)  | 90             |
| DNS-B | 90            | 110 (master)   |
| DNS-C | 100           | 80             |
| DNS-D | 80            | 100            |

Unicast peers list all other 3 nodes so VRRP advertisements bypass the LAN's multicast restrictions.

### Technitium Cluster Sync

Zones are managed on **DNS-A only** (the Primary). Changes replicate to B/C/D automatically via the catalog zone `cluster-catalog.dnscluster.home.arpa`. Zone transfer uses Technitium's native DNS Cluster feature (not BIND-style AXFR). Secondary nodes pull from primary within ~2–10 seconds.

**Exception**: server-level settings (block lists, forwarders, logging) are NOT replicated. Apply those to all 4 nodes separately (see scripts below).

### Upstream Forwarding

All recursive queries fall through to **Cloudflare DoH** (`https://cloudflare-dns.com/dns-query`). DNS-over-HTTPS is configured in Technitium's Forwarders settings on each node. No plain-UDP upstream queries leave the network.

### Ad-Blocking

Block lists loaded on all 4 nodes, auto-updated every 24 hours:
- StevenBlack consolidated hosts: `https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts`
- OISD Small: `https://small.oisd.nl`

### Router Integration (Orbi RBR750)

The Netgear Orbi (192.168.74.1) acts as a DNS proxy: its WAN DNS is set to VIP-A (primary) and VIP-B (secondary). DHCP clients receive the Orbi's IP as their DNS server; the Orbi forwards all queries to the VIPs.

- **Primary DNS (Orbi WAN):** 192.168.74.28
- **Secondary DNS (Orbi WAN):** 192.168.74.33
- DHCP clients cannot be pushed VIP addresses directly — the Orbi RBR750 firmware doesn't expose DHCP DNS server configuration in its UI, and the backup config is encrypted binary. The proxy approach is the supported workaround for this hardware.

---

## DNS Zones

### `lan` — LAN device A records

Primary authoritative zone for internal hostnames. Replicated to all nodes.

| Hostname                      | IP              |
|-------------------------------|-----------------|
| brother-printer.lan           | 192.168.74.12   |
| sonoff.lan                    | 192.168.74.20   |
| appolo-42.lan                 | 192.168.74.42   |
| appolo-43.lan                 | 192.168.74.43   |
| appolo-68.lan                 | 192.168.74.68   |
| amcrest-familyroom.lan        | 192.168.74.72   |
| amcrest-masterbedroom.lan     | 192.168.74.111  |
| camera-garage-up.lan          | 192.168.74.61   |  <!-- misnamed: .61 is the family-room-side camera; garage-up is .62 -->
| camera-LR-up.lan              | 192.168.74.63   |
| camera-LR-side.lan            | 192.168.74.65   |
| camera-DR-up.lan              | 192.168.74.66   |
| camera-FR-up.lan              | 192.168.74.67   |
| esp32c3.lan                   | 192.168.74.159  |
| a1mini.lan                    | 192.168.74.189  |
| bambuddy.lan                  | 192.168.74.14    |
| dozzle.lan                    | 192.168.74.14    |
| n8n.lan                       | 192.168.74.18   |

### `74.168.192.in-addr.arpa` — Reverse DNS (PTR records)

PTR records exist for all `.lan` hostnames above plus any other statically registered hosts. Replicated to all nodes.

To check: `dig -x 192.168.74.12 @192.168.74.28`

### `mihirfamily.com` — Split-horizon overrides

**Forwarder zone** (not authoritative). Any record defined here overrides the public answer for LAN clients; everything else falls through to Cloudflare DoH and returns the real public record. Only add overrides here if you actually want LAN traffic to hit a local IP instead of the public one.

Current overrides:

| Name                              | Local IP       |
|-----------------------------------|----------------|
| unraid.mihirfamily.com            | 192.168.74.14   |
| proxmox.mihirfamily.com           | 192.168.74.13  |
| homeassistant.mihirfamily.com     | 192.168.74.11  |

### `home.mihirfamily.com` — Internal reverse-proxy services

Primary authoritative zone for all services behind the Caddy reverse proxy. Caddy itself runs as `caddy-ha` on
all 4 DNS-cluster nodes (`--network host`, VRRP), fronted by the `192.168.74.90` VIP — not a single LXC at `.45`
(decommissioned; see git history). A wildcard record covers every subdomain; explicit records are redundant but
can be added for clarity.

Zone: **Primary on DNS-A**, replicated to B/C/D via catalog zone.

| Record | Type | IP | Notes |
|--------|------|----|-------|
| `@` | A | 192.168.74.90 | apex — the Caddy VIP |
| `*` | A | 192.168.74.90 | wildcard — covers all subdomains |

**Services behind the wildcard** (Caddy, at the `.90` VIP, routes by `Host:` header to each backend below —
verified against the live Caddyfile):

| Subdomain | Backend | Notes |
|-----------|---------|-------|
| `auth` | 192.168.74.18:9000 | Authentik |
| `proxmox` | 192.168.74.13:8006 | self-signed TLS |
| `netbox` | 192.168.74.18:8000 | strips `X-Forwarded-Host` (Django quirk) |
| `dns1` | 192.168.74.28:5380 | Technitium VIP-A |
| `dns2` | 192.168.74.33:5380 | Technitium VIP-B |
| `pdm` | 192.168.74.10:8443 | Proxmox DC Manager, self-signed TLS |
| `printer` | 192.168.74.12:80 | HTTP only (old TLS cipher incompatible with Go) |
| `guac` | 192.168.74.18:8090 | Guacamole |
| `unraid` | 192.168.74.14:2433 | self-signed TLS; `Location` header rewritten |
| `pbs` | 192.168.74.14:8007 | Proxmox Backup Server, self-signed TLS |
| `homepage` | 192.168.74.18:3010 | gethomepage.dev |
| `n8n` | 192.168.74.18:5678 | n8n workflow automation |
| `ha` | 192.168.74.11:8123 | Home Assistant |
| `familyhub` | 192.168.74.18:3003 | photo frame, frame's own IP bypasses Authentik |
| `uptime` | 192.168.74.29:3001 | Uptime Kuma |
| `frigate` | 192.168.74.14:8971 | Frigate NVR (authenticated port), self-signed TLS |
| `nvr` | 192.168.74.15:8088 | NVR frontend for Frigate (ALP4); Caddy `basic_auth` |
| `dozzle` | 192.168.74.14:8082 | Docker log viewer (Unraid) |
| `bambuddy` | 192.168.74.14:6060 | Bambu Lab printer monitor (Unraid), host network |
| `ipam` | 192.168.74.18:8095 | self-signed TLS, `X-Proxy-Secret` header |
| `todo` | 192.168.74.18:8098 | self-signed TLS, `X-Proxy-Secret` header |
| `sprinkler` | 192.168.74.18:8097 | self-signed TLS, `X-Proxy-Secret` header |
| `myra` | 192.168.74.18:8100 | |
| `immich` | 192.168.74.14:8080 | own login + Authentik OIDC, no forward-auth |
| `pxe` | 192.168.74.49:26000 | |
| `kapaat` / `bins` | 192.168.74.18:8099 | same backend, two hostnames (own login vs Authentik) |
| `freellmapi` | 192.168.74.18:3002 | |
| `dockhand` | 192.168.74.18:3000 | |
| `a1mini` | **192.168.74.189** (direct, no Caddy) | Bambu Lab A1 Mini — explicit A record overrides wildcard |

TLS is handled by Caddy via Cloudflare DNS-01 (`*.home.mihirfamily.com` wildcard cert). All backends are HTTP except those marked self-signed TLS, which use `tls_insecure_skip_verify`.

To add a new service: add a Caddy route to `/opt/caddy-ha/Caddyfile` on **all 4 DNS-cluster nodes** (not a single
host) and reload each (`docker exec caddy-ha caddy reload --config /etc/caddy/Caddyfile`). No new DNS record
needed — the wildcard covers it.

### `dnscluster.home.arpa` — Cluster internal zone

Used for cluster node naming and TSIG. Don't touch this by hand.

---

## Common Tasks

**Make changes on DNS-A only.** Changes replicate automatically.

SSH aliases: `ssh DNS-A`, `ssh DNS-B`, `ssh DNS-C`, `ssh DNS-D` (root, key-based).

### Add a DNS record (A + PTR together)

```bash
ssh DNS-A bash -s <<'EOF'
TOKEN=$(curl -s "http://127.0.0.1:5380/api/user/login?user=admin&pass=TechDNS%23Cluster2025&includeInfo=true" | jq -r .token)
HOST=mydevice
IP=192.168.74.X
OCTET=$(echo $IP | cut -d. -f4)

curl -s "http://127.0.0.1:5380/api/zones/records/add?token=$TOKEN&zone=lan&domain=${HOST}.lan&type=A&ttl=3600&ipAddress=$IP"
curl -s "http://127.0.0.1:5380/api/zones/records/add?token=$TOKEN&zone=74.168.192.in-addr.arpa&domain=${OCTET}.74.168.192.in-addr.arpa&type=PTR&ttl=3600&ptrName=${HOST}.lan"
EOF
```

### Add a record to `home.mihirfamily.com`

Usually not needed — the wildcard `* → 192.168.74.90` (the Caddy VIP) covers everything. Only add an explicit record if a service needs a different IP.

```bash
ssh DNS-A bash -s <<'EOF'
TOKEN=$(curl -s "http://127.0.0.1:5380/api/user/login?user=admin&pass=TechDNS%23Cluster2025&includeInfo=true" | jq -r .token)
curl -s -G "http://127.0.0.1:5380/api/zones/records/add" \
  --data-urlencode "token=$TOKEN" \
  --data-urlencode "domain=NEWNAME.home.mihirfamily.com" \
  --data-urlencode "zone=home.mihirfamily.com" \
  --data-urlencode "type=A" \
  --data-urlencode "ipAddress=192.168.74.90" \
  --data-urlencode "ttl=300"
EOF
```

### Add a split-horizon override (mihirfamily.com)

```bash
ssh DNS-A bash -s <<'EOF'
TOKEN=$(curl -s "http://127.0.0.1:5380/api/user/login?user=admin&pass=TechDNS%23Cluster2025&includeInfo=true" | jq -r .token)
curl -s -G "http://127.0.0.1:5380/api/zones/records/add" \
  --data-urlencode "token=$TOKEN" \
  --data-urlencode "domain=NEWNAME.mihirfamily.com" \
  --data-urlencode "zone=mihirfamily.com" \
  --data-urlencode "type=A" \
  --data-urlencode "ipAddress=192.168.74.X" \
  --data-urlencode "ttl=300"
EOF
```

### Allow-list a domain (override a blocked site)

Uses the bundled script — handles all 4 nodes and flushes cache:

```bash
export TECH_PASS='TechDNS#Cluster2025'
./technitium-allow-sync.sh add somedomain.com      # whitelist
./technitium-allow-sync.sh remove somedomain.com   # re-block
./technitium-allow-sync.sh list                    # show current allow list on all nodes
```

### Update block lists across all nodes

```bash
for h in DNS-A DNS-B DNS-C DNS-D; do
  ssh "$h" bash -s <<'EOF'
TOKEN=$(curl -s "http://127.0.0.1:5380/api/user/login?user=admin&pass=TechDNS%23Cluster2025&includeInfo=true" | jq -r .token)
curl -s -G "http://127.0.0.1:5380/api/settings/set" \
  --data-urlencode "token=$TOKEN" \
  --data-urlencode "blockListUrls=https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts,https://small.oisd.nl" \
  --data-urlencode "blockListUpdateIntervalHours=24"
curl -s "http://127.0.0.1:5380/api/settings/forceUpdateBlockLists?token=$TOKEN" > /dev/null
EOF
done
```

Note: `blockListUrls` is the full replacement list — include every URL you want, not just new ones.

---

## Home Assistant Monitoring

Two `ping` binary sensors in Home Assistant poll each VIP every 5 seconds:

| Entity | Host | Friendly Name |
|--------|------|---------------|
| `binary_sensor.192_168_74_28` | 192.168.74.28 | DNS VIP-A |
| `binary_sensor.192_168_74_33` | 192.168.74.33 | DNS VIP-B |

Two automations handle alerting:

- **`automation.dns_vip_down_alert`** — fires after a VIP has been unreachable for **30 consecutive seconds**. Pushes `🔴 DNS VIP-x is DOWN` to all phones with a deep-link to the surviving VIP's Technitium UI (.28:5380 or .33:5380). The 30-second debounce means a clean VRRP failover (~3–5 s) never pages.
- **`automation.dns_vip_up_alert`** — fires immediately when a VIP recovers (`off → on`). Pushes `✅ DNS VIP-x is back UP`.

Both run in `parallel` mode (max 2) so simultaneous loss of both VIPs generates two independent alerts.

Full YAML and test results: [`homelab-iac/docs/ha-dns-vip-monitoring.md`](https://github.com/nomi25home/homelab-iac/blob/main/docs/ha-dns-vip-monitoring.md).

---

## Netbox

Web UI: `https://netbox.home.mihirfamily.com`. Full inventory runbook: [`homelab-iac/docs/netbox.md`](https://github.com/nomi25home/homelab-iac/blob/main/docs/netbox.md). Seed playbook: [`homelab-iac/ansible/playbooks/netbox_seed.yml`](https://github.com/nomi25home/homelab-iac/blob/main/ansible/playbooks/netbox_seed.yml).

### DNS Cluster

| Netbox record | Type | IP | Notes |
|---|---|---|---|
| dns-a | `dcim.device` (DietPi) | 192.168.74.29/24 | primary_ip4 set |
| dns-b | `dcim.device` (DietPi) | 192.168.74.30/24 | primary_ip4 set |
| dns-c | `virtualization.vm` (Proxmox) | 192.168.74.31/24 | primary_ip4 set |
| dns-d | `virtualization.vm` (Proxmox) | 192.168.74.32/24 | primary_ip4 set |
| VIP-A | IP address (anycast) | 192.168.74.28/24 | dns1.lan |
| VIP-B | IP address (anycast) | 192.168.74.33/24 | dns2.lan |

All nodes carry the `DNS Server` device role.

### Full Homelab Inventory (as of 2026-08-26)

**Network**

| Record | Type | IP |
|---|---|---|
| root (Orbi RBR750) | `dcim.device` | 192.168.74.1/24 |
| satellite-downstairs | `dcim.device` | 192.168.74.2/24 |
| satellite-upstairs | `dcim.device` | 192.168.74.3/24 |
| modem | `dcim.device` | 192.168.100.1/24 |

**Servers & Hypervisors**

| Record | Type | IP |
|---|---|---|
| proxmox | `dcim.device` | 192.168.74.13/24 |
| unraid | `dcim.device` | 192.168.74.14/24 |

**Proxmox VMs / LXCs**

| Record | Type | IP |
|---|---|---|
| home-assistant | `virtualization.vm` | 192.168.74.11/24 |
| netbox | `virtualization.vm` | 192.168.74.186/24 |
| proxmox-datacenter-manager | `virtualization.vm` | 192.168.74.10/24 |
| nginxproxymanager | `virtualization.vm` | 192.168.74.99/24 |
| apache-guacamole | `virtualization.vm` | 192.168.74.124/24 |
| tailscale | `virtualization.vm` | 192.168.74.6/24 |
| twingate | `virtualization.vm` | 192.168.74.54/24 |
| ollama-vibecoded | `virtualization.vm` | 192.168.74.102/24 |
| bamburun | `virtualization.vm` | 192.168.74.101/24 |

**IoT & Peripherals**

| Record | Type | IP | Role |
|---|---|---|---|
| printer | `dcim.device` | 192.168.74.12/24 | Printer |
| sonoff-rf-bridge | `dcim.device` | 192.168.74.20/24 | Home Automation |
| hue-hub | `dcim.device` | 192.168.74.150/24 | Home Automation |
| wled-niji | `dcim.device` | 192.168.74.32/24 | Home Automation |
| sprinkler-pi | `dcim.device` | 192.168.74.178/24 | Irrigation Controller |
| appolo-42 | `dcim.device` | 192.168.74.42/24 | Air Quality Sensor |
| appolo-43 | `dcim.device` | 192.168.74.43/24 | Air Quality Sensor |
| appolo-68 | `dcim.device` | 192.168.74.68/24 | Air Quality Sensor |
| amcrest-familyroom | `dcim.device` | 192.168.74.72/24 | IP Camera |
| amcrest-masterbedroom | `dcim.device` | 192.168.74.111/24 | IP Camera |
| camera-familyroom-side | `dcim.device` | 192.168.74.61/24 | IP Camera (Reolink) |
| camera-garage-up | `dcim.device` | 192.168.74.62/24 | IP Camera (Reolink) |
| camera-LR-up | `dcim.device` | 192.168.74.63/24 | IP Camera (Reolink) |
| camera-LR-side | `dcim.device` | 192.168.74.65/24 | IP Camera (Reolink) |
| camera-DR-up | `dcim.device` | 192.168.74.66/24 | IP Camera (Reolink) |
| camera-FR-up | `dcim.device` | 192.168.74.67/24 | IP Camera (Reolink) |
| a1mini | `dcim.device` | 192.168.74.189/24 | 3D Printer |
| esp32c3 | `dcim.device` | 192.168.74.159/24 | IoT Device |
| jetkvm | `dcim.device` | 192.168.74.148/24 | KVM Remote Console |
| alp4 | `dcim.device` | 192.168.74.15/24 | AAEON PICO-APL4 (DietPi): NVR frontend + NFS storage (was .217; replaced retired Lorex NVR) |
| stapal-6e-1 | `dcim.device` | 192.168.74.162/24 | AI Compute |

---

## Health Checks

```bash
# Which node holds each VIP right now?
for h in DNS-A DNS-B DNS-C DNS-D; do echo -n "$h: "; ssh "$h" "ip -4 -br addr show eth0"; done

# End-to-end resolution test
dig @192.168.74.28 homeassistant.mihirfamily.com A   # should return 192.168.74.11
dig @192.168.74.33 doubleclick.net A                 # should be NXDOMAIN (blocked)
dig @192.168.74.28 google.com A                      # should resolve via Cloudflare DoH
dig -x 192.168.74.72 @192.168.74.28                  # PTR for amcrest-familyroom

# keepalived status on a node
ssh DNS-A systemctl status keepalived

# Technitium service health
ssh DNS-A systemctl status technitium-dnsserver
```

Web console: `http://192.168.74.240:5380` or `http://192.168.74.245:5380` (login: `admin`).

---

## Known Quirks

- **Propagation lag**: Zone changes take 2–10 s to fully replicate and take effect. Retry a `dig` if the first result looks stale.
- **Cached answers linger**: Re-blocking a recently-allowed domain requires a cache flush. The allow-sync script does this automatically; manual API changes don't.
- **OISD Small flakiness**: `oisd.nl` has had occasional outages where the block list fails to download. Technitium keeps the last good copy and retries. Check the Blocking page in the console if you suspect it.
- **Kernel updates (DNS-A/B)**: `apt-get upgrade` holds back `linux-image-amd64`. To apply: `apt-get install linux-image-amd64` then reboot. DNS-C/D are LXC containers and share the Proxmox host kernel.
- **openssh upgrades in LXC (DNS-C/D)**: You may see `Could not execute systemctl` — this is cosmetic. SSH restarts fine; verify with `systemctl status ssh` before assuming you're locked out.
- **Rolling changes**: For changes touching all 4 nodes (keepalived config, OS upgrades), do one node at a time and verify VIP failover before continuing.
- **Orbi DNS proxy**: LAN clients always query the Orbi (192.168.74.1); the Orbi forwards to the VIPs. DNS traffic is Orbi → VIP, not client → VIP directly. DHCP DNS field is not configurable on the RBR750 firmware.
- **AXFR does not work between VIPs**: Standard `dig AXFR @VIP` always fails. Zone replication uses Technitium's native catalog zone (`cluster-catalog.dnscluster.home.arpa`), not BIND-style AXFR. Always make changes via DNS-A's localhost API (or `ssh DNS-A`) — never try to add zones directly to VIP-B/C/D.
- **`home.mihirfamily.com` zone transfer policy**: Set to `AllowAll` on DNS-A (was `AllowOnlyZoneNameServers`). This is fine since it's an internal zone. If you need to tighten it, the zone name servers must resolve to actual node IPs (not VIPs) for AXFR to be permitted.

---

## Access Reference

| Resource               | URL / Address                         | Credential          |
|------------------------|---------------------------------------|---------------------|
| Technitium web console | http://192.168.74.28:5380 (VIP-A)     | admin / (see vault) |
| Technitium web console | http://192.168.74.33:5380 (VIP-B)     | admin / (see vault) |
| Technitium API login   | `GET /api/user/login?user=admin&pass=` | URL-encode password |
| SSH into any node      | `ssh DNS-A` / `DNS-B` / `DNS-C` / `DNS-D` | root, key-based |
| Orbi router            | http://192.168.74.1                    | (see vault)         |
