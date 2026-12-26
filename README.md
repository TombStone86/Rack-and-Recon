# Rack-and-Recon

Hands-on documentation from my home cybersecurity lab — a 22U rack running Proxmox, OPNsense, Active Directory, Wazuh, and a growing set of practice projects. Each write-up documents not just what I built, but what broke, how I diagnosed it, and how I fixed it.

Background: 10 years Army, 10 years NOC/telecommunications, now transitioning into cybersecurity.

## Write-ups

- **[Lab Infrastructure Overview](lab-infrastructure.md)** — The rack build, hardware, network architecture, and VM inventory everything else runs on. Start here.

- **[WireGuard Remote Access](wireguard-remote-access.md)** — Secure remote access into the lab over WireGuard/OPNsense, including a four-layer firewall misconfiguration that had to be diagnosed one layer at a time, plus Dynamic DNS and on-demand VPN activation.

- **[Active Directory / Group Policy — Password Policy](ad-gpo-password-policy.md)** — Building and verifying a domain-wide password policy GPO, including the OU-vs-domain-root linking gotcha for Account Policies, a Kerberos time-skew issue, and local-vs-domain admin privilege confusion along the way.

- **[OSPF Build, Break, and Fix](ospf-lab/README.md)** — A three-router single-area OSPF lab in Cisco Packet Tracer: built from scratch, then deliberately broken four different ways (hello mismatch, area mismatch, passive interface, subnet mismatch) to practice systematic adjacency troubleshooting. Includes a reusable adjacency checklist and troubleshooting method.

- - **[Rack Dashboard Alerting](rack-dashboard-alerting.md)** — Turning a passive status dashboard into an active alerting system: pulsing critical-state animation, phone push notifications, and hardware-spec-based threshold tuning.

## Tools & Technologies

Proxmox VE, OPNsense, WireGuard, Active Directory / Group Policy, Wazuh (SIEM), Cisco IOS / Packet Tracer, Kali Linux, Windows Server

More write-ups get added as the lab grows.
