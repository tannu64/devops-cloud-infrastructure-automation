# Self-Hosted & Homelab Infrastructure

**Proxmox | VPS Optimization | NAS Management | Raspberry Pi | Mac Mini Server | Home Assistant | Docker Swarm**

---

## Overview

Self-hosted infrastructure setups for **homelabs**, **small businesses**, and **cost-efficient AI deployments**. This covers **Proxmox** virtualization, **VPS hardening and optimization**, **NAS management**, **Raspberry Pi** servers, **Mac Mini** AI hosting, **Home Assistant** smart home, **Docker Swarm** for homelab orchestration, and self-hosted services like **Paperless-NGX**, **FreshRSS**, **Node-RED**, and **n8n**.

Built by **Tanveer Hussain** -- self-hosted infrastructure specialist.

**Hire Me:** [https://www.upwork.com/freelancers/~01a14d825a9bd8689d](https://www.upwork.com/freelancers/~01a14d825a9bd8689d)

---

## Self-Hosted Stack

```
+------------------------------------------------------------------+
|                 SELF-HOSTED INFRASTRUCTURE                         |
|                                                                    |
|  HYPERVISORS               SERVICES               NETWORKING      |
|  +----------------+       +----------------+     +-------------+  |
|  | Proxmox VE     |       | n8n Automation |     | OPNsense FW|  |
|  | ESXi           |       | Node-RED       |     | UniFi       |  |
|  | Docker Swarm   |       | Paperless-NGX  |     | WireGuard   |  |
|  | LXC Containers |       | FreshRSS       |     | Cloudflare  |  |
|  +----------------+       | Home Assistant  |     | Traefik     |  |
|                            | Grafana/Prom   |     +-------------+  |
|  HARDWARE                  | Plex/Jellyfin  |                      |
|  +----------------+       | Duplicati      |                      |
|  | Mac Mini M-series|     | Gotify         |                      |
|  | Raspberry Pi 5  |     +----------------+                      |
|  | NAS (ASUSTOR)   |                                              |
|  | VPS (Hetzner)   |                                              |
|  +----------------+                                                |
+------------------------------------------------------------------+
```

---

## Hardware Comparison for Self-Hosting

| Hardware | CPU | RAM | Storage | Power | Best For | Cost |
|---|---|---|---|---|---|---|
| **Raspberry Pi 5** | 4-core ARM | 8 GB | microSD/NVMe | 5W | DNS, Pi-hole, small services | $80 |
| **Mac Mini M4** | 10-core | 16-64 GB | 256GB-2TB | 15W | AI inference, dev server | $600-2000 |
| **Intel NUC** | 4-8 core | 16-64 GB | NVMe | 25W | General homelab | $300-800 |
| **Hetzner VPS** | 2-16 vCPU | 4-64 GB | SSD | N/A | Cloud services | $5-50/mo |
| **NAS (ASUSTOR)** | 4-core | 4-16 GB | Multi-bay HDD | 30W | Storage, backups, media | $300-800 |
| **Custom Server** | 8-64 core | 32-256 GB | NVMe RAID | 100W+ | Enterprise homelab | $500-3000 |

---

## Subdirectories

| Directory | Description |
|---|---|
| [network-security-firewall/](network-security-firewall/) | OPNsense, UniFi, Cloudflare, VPN, firewall rules |

---

**Hire me on Upwork:** [https://www.upwork.com/freelancers/~01a14d825a9bd8689d](https://www.upwork.com/freelancers/~01a14d825a9bd8689d)

---

### Keywords
`Self-Hosted Infrastructure` `Proxmox Homelab` `VPS Optimization` `Mac Mini Server` `Raspberry Pi Server` `Docker Swarm Homelab` `NAS Management` `Home Assistant Setup` `n8n Self-Hosted` `Homelab DevOps` `Self-Hosted Automation` `Paperless-NGX Setup`
