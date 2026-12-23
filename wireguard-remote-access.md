# Secure Remote Access to a Home Lab with WireGuard on OPNsense

## Objective

Set up secure, authenticated remote access into a home lab environment from a mobile device over cellular data, without exposing any lab services directly to the internet. The goal: reach an internal dashboard and a Proxmox hypervisor's management interface from anywhere, as if physically on the home network.

## Architecture

- **Firewall/router:** OPNsense (running on a repurposed mini PC)
- **VPN protocol:** WireGuard (built into modern OPNsense releases — no separate plugin required)
- **ISP gateway:** Consumer cable modem/router in bridge-adjacent mode, with the firewall handling routing
- **Networks involved:**
  - Management/LAN subnet (e.g. `192.168.1.0/24`)
  - Isolated lab subnet (e.g. `192.168.50.0/24`) — kept separate from the management network for security
  - New WireGuard tunnel subnet (`10.10.10.0/24`) — dedicated address space for VPN clients
- **Client:** iOS WireGuard app

## Setup Steps

### 1. Create the WireGuard Server Instance

In OPNsense under **VPN → WireGuard → Instances**, created a new instance:
- Listen port: `51820` (UDP)
- Tunnel address: `10.10.10.1/24`
- Generated keypair (public key shared with clients; private key never leaves the firewall)

### 2. Create a Peer

Under **VPN → WireGuard → Peers**, added a peer representing the phone:
- Allowed IPs: `10.10.10.2/32`
- Persistent keepalive: `25` seconds (needed since a mobile client roams between networks and sits behind NAT)

**Gotcha:** OPNsense's Peer screen has no generator for the peer's own asymmetric keypair — the "gear" icon next to the Peer form only generates an optional *pre-shared key*, not the public/private keypair. The actual client keypair has to be generated on the client itself (in this case, via "Create from scratch" inside the iOS WireGuard app), and only the resulting **public** key gets pasted into the Peer's Public Key field.

### 3. Configure the Client Tunnel

In the WireGuard iOS app, created a tunnel with:
- Address: `10.10.10.2/24`
- Peer (server) public key: from step 1
- Endpoint: home's public IP (later replaced with a DDNS hostname — see below)
- Allowed IPs: `192.168.1.0/24, 192.168.50.0/24, 10.10.10.0/24` (routes only home/lab traffic through the tunnel; everything else stays on cellular/Wi-Fi directly)
- Persistent keepalive: `25`

### 4. Port Forward on the ISP Gateway

Forwarded UDP `51820` from the ISP gateway to the firewall's WAN-facing address.

### 5. Firewall Rules (the real troubleshooting)

Getting a working tunnel required finding **four separate layers** that each needed a pass rule or toggle, discovered one at a time via systematic diagnosis rather than guessing:

1. **WAN firewall rule on OPNsense** — Pass, UDP, destination port 51820. OPNsense blocks all inbound WAN traffic by default, even after the ISP gateway forwards it. First attempt silently failed to apply; confirmed via **Firewall → Log Files → Live View**, which showed a "default deny" hit. Re-editing and re-saving the rule resolved it.
2. **A master "Enable WireGuard" toggle** — separate from each instance's individual enabled checkbox, located at the top of the Instances page. Even with a passing WAN rule, no handshake occurred at all until this master switch was turned on. This was the least discoverable issue, since nothing in the UI flagged it as the problem.
3. **WireGuard-group firewall rule** — a Pass rule was also needed under the firewall rules tab for the WireGuard interface group itself (source: the tunnel subnet, destination: any), separate from the WAN rule. Without it, the tunnel connected (handshake succeeded) but no traffic reached internal hosts.
4. **Host-level firewall on the hypervisor** — even with the network-level rules in place, the Proxmox host's own built-in firewall was scoped only to the original LAN subnet and silently dropped traffic from the new VPN subnet. Diagnosed via `pve-firewall status` and fixed by appending matching ACCEPT rules for the VPN subnet directly to the host's firewall config.

Each layer produced a different symptom (no handshake vs. handshake-but-no-traffic vs. one service reachable but not another), which made isolating the actual cause more useful than any single fix.

### 6. Dynamic DNS

Since the home ISP connection uses a dynamic public IP, a static IP in the client config would eventually break silently. Installed OPNsense's dynamic DNS client plugin, registered a free DDNS hostname, and pointed the client's Endpoint at the hostname instead of a raw IP. OPNsense now pushes IP updates automatically whenever the public IP changes.

### 7. On-Demand Activation

Configured the iOS WireGuard app to auto-activate the tunnel whenever off the home Wi-Fi network (covering both cellular and any other Wi-Fi), with the home network's own SSID excluded so the tunnel doesn't needlessly activate while already on the LAN.

## What I Learned

- WireGuard's config is deceptively simple (a handful of keys and IPs), but a real deployment behind a firewall touches far more systems than the VPN software itself — NAT traversal, multiple independent firewall layers, and host-level filtering all had to agree.
- Diagnosing "it doesn't work" methodically — checking live firewall logs, the tunnel's own handshake status, and the destination host's firewall state, in that order — isolates which layer is actually at fault far faster than guessing and changing things at random.
- Treating remote access as defense-in-depth (network segmentation into separate subnets, a dedicated VPN subnet rather than bridging directly into the LAN, narrow allowed-IP scoping) keeps a home lab's exposure minimal even with the firewall's WAN port open.

## Tools & Technologies

OPNsense, WireGuard, DDNS (dynamic DNS client), Proxmox VE host-based firewall (`pve-firewall`), iOS WireGuard client
