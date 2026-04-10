# Network Security & Firewall Management

**OPNsense | UniFi Networking | Cloudflare | WireGuard VPN | Firewall Rules | DNS Filtering | VLAN Segmentation**

---

## Overview

Network security infrastructure using **OPNsense** firewall, **UniFi** networking gear, **Cloudflare** DNS/WAF, **WireGuard** VPN, and **AdGuard Home** DNS filtering. Covers VLAN segmentation, firewall rule management, IDS/IPS configuration, VPN tunnels, and DDoS protection.

---

## Network Architecture

```
INTERNET
    |
    v
+------------------+
| Cloudflare CDN   |  DDoS protection, WAF, SSL termination
| + DNS            |  DNS management, page rules
+--------+---------+
         |
+--------v---------+
| OPNsense         |  Firewall, IDS/IPS, VPN gateway
| Firewall         |  VLAN routing, traffic shaping
+--------+---------+
         |
    +----+----+----+
    |         |    |
  VLAN 10   VLAN 20  VLAN 30
  Trusted   IoT      Guest
    |         |    |
  +---+     +--+  +--+
  |UniFi   |IoT| |Guest|
  |Switch  |Dev| |WiFi |
  +---+    +--+  +--+
```

---

## Firewall Rules Summary

| Rule | Source | Destination | Action | Purpose |
|---|---|---|---|---|
| Allow DNS | All VLANs | AdGuard Home | Allow | DNS resolution |
| Block IoT-to-LAN | VLAN 20 | VLAN 10 | Block | Isolate IoT devices |
| Allow WireGuard | WAN | UDP 51820 | Allow | VPN access |
| Block Guest-to-LAN | VLAN 30 | VLAN 10/20 | Block | Guest isolation |
| Allow NAS access | VLAN 10 | NAS IP | Allow | File access |
| Block all default | Any | Any | Block | Default deny |

---

**Hire me on Upwork:** [https://www.upwork.com/freelancers/~01a14d825a9bd8689d](https://www.upwork.com/freelancers/~01a14d825a9bd8689d)

---

### Keywords
`OPNsense Firewall` `UniFi Network Setup` `Cloudflare DNS WAF` `WireGuard VPN` `VLAN Segmentation` `Firewall Rules` `Network Security Engineer` `AdGuard DNS Filtering` `IDS IPS Configuration` `Homelab Network Security`
