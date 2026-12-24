# Home Cybersecurity Lab — Infrastructure Overview

This is the rack, hardware, and network architecture behind the write-ups in this repo. The individual labs (WireGuard remote access, Active Directory/Group Policy, OSPF) all run on top of what's documented here.

Background: 10 years Army, 10 years NOC/telecommunications, now transitioning into cybersecurity. This lab is where I practice hands-on instead of just reading about it.

## Physical build

22U open-frame rack, built from the bottom up:

| U position | What's there | Status |
|---|---|---|
| U1 | APC Back-UPS Pro (BN1500M2), standing on the solid shelf | In place |
| U2 | Spare | — |
| U3 | Rack PDU (surge-protected, outlets to the rear) | In place |
| U4–U9 | Reserved for a 4-bay NAS (not yet installed) | Planned |
| U9–U10 | Dell OptiPlex SFF 7010 — the Proxmox host | In place |
| U11 | Spare | — |
| U12 | 24-port Cat6 patch panel | In place |
| U13 | Spare | — |
| U14 | Cisco SG350-10 managed switch (LAB-SW01) | In place |
| U15–U16 | Firewall shelf: Lenovo M720q (OPNsense), a SonicWall TZ400 W (side-project learning box), and a TP-Link TL-SG108PE PoE+ switch, all on the same shelf | In place |
| U17 | Cisco SG102-24 v2 (24-port unmanaged switch) | In place |
| U18 | Spare | — |
| U19–U22 | VESA bracket holding the rack status dashboard, with dual 120mm exhaust fans and an LED strip above it | In place |

**Patch panel wiring:** port 8 carries the ISP (Xfinity XB8) line in, port 9 is the Proxmox host, port 10 is the Wi-Fi access point run, and port 12 feeds the rack dashboard — keeping every run documented instead of guessing which cable goes where six months from now.

## Network architecture

```mermaid
graph TD
    ISP["Internet"] --> XB8["Xfinity XB8 gateway"]
    XB8 --> FW["OPNsense firewall<br/>(Lenovo M720q)"]
    FW -->|"LAN 192.168.1.0/24"| SW["SG350 managed switch"]
    SW --> Host["Proxmox host<br/>(Dell OptiPlex)"]
    SW --> AP["Linksys AP<br/>(Wi-Fi)"]
    SW --> Dash["Rack dashboard<br/>(Pi 5)"]
    FW -->|"WireGuard tunnel"| Remote["Phone / laptop<br/>(remote access)"]
    Host -->|"vmbr1 — isolated<br/>192.168.50.0/24"| Lab["Lab subnet"]
    Lab --> Kali["Kali (attacker)"]
    Lab --> Meta["Metasploitable 2 (target)"]
    Lab --> Ubu["Ubuntu Server (hardened)"]
    Lab --> DC["DC01 (AD domain controller)"]
    Lab --> Win["WIN11-CLIENT (domain-joined)"]
    Lab --> Wazuh["wazuh-manager (SIEM)"]
    Wazuh -.->|"dual-homed for mgmt"| Host
```

The home network and the lab are deliberately split: `vmbr0` carries ordinary management/internet traffic, and `vmbr1` is an isolated bridge with no physical uplink — so a compromised or vulnerable VM (Metasploitable, the Kerberoasting target) can't reach anything on the real home network. The same split-tunnel thinking carries into the WireGuard remote-access setup documented elsewhere in this repo.

## Virtual machines

| VM | Role | Network |
|---|---|---|
| Kali | Attacker / pentesting box | Dual-homed: vmbr0 (home) + vmbr1 (lab) |
| Metasploitable 2 | Deliberately vulnerable target | vmbr1 only (isolated) |
| Ubuntu Server | Hardened general-purpose box (UFW, SSH key-only, fail2ban, unattended-upgrades) | vmbr0 + vmbr1 |
| DC01 | Windows Server 2022 — Active Directory domain controller for `lab.internal` | vmbr1 only |
| WIN11-CLIENT | Domain-joined Windows 11 client | vmbr1 only |
| wazuh-manager | Ubuntu Server running Wazuh (SIEM) — collects logs/alerts from DC01 and WIN11-CLIENT | Dual-homed: vmbr0 (management) + vmbr1 (lab) |

## Power, cooling, and cable management

- **Power:** PDU at U3; an APC Back-UPS Pro (BN1500M2) currently rides on the solid shelf at U1. A rackmount UPS (CyberPower CP1500PFCRM2U, 1U) is planned to replace it and free up that shelf space.
- **Cooling:** dual 120mm USB exhaust fans (AC Infinity MULTIFAN S7) mounted under the top vent, confirmed pulling air up and out; an LED strip runs down one front rail for visibility inside the cabinet.
- **Temperature monitoring:** a pair of waterproof DS18B20 probes are on hand to feed rack-ambient readings (top and bottom) into the dashboard, as a phase-2 addition once the host CPU/RAM/disk tile is in place.
- **Cable management:** short, color-coded patch cables (blue = LAN, white = WAN) keep runs identifiable at a glance; a 1U horizontal cable manager is planned once more cables land between the patch panel and the switch.

## Why build it this way

None of this is for show — the physical layout, the patch panel labeling, the VLAN-style subnet split, and the UPS/cooling planning are the same discipline that keeps a NOC or a SOC running: know what's plugged into what, isolate what's risky, and have a plan before something fails instead of after.
