---
title: "Secure Network Architecture Report"
subtitle: "Acme AeroTech | Group 8 | 28 August 2026 (revised 29 December 2026)"
---

# 1. Proposed Network Design

![Figure 1. Proposed segmented, monitored and redundant network architecture.](../diagrams/redesigned-network.jpeg){width=6.5in}

The redesign replaces the flat network with three trust zones and nine VLANs, supported by active/standby infrastructure and a SIEM + EDR monitoring layer.

| Zone | Trust level | Contents |
|---|---|---|
| External | Untrusted | ISP A (primary) and ISP B (secondary) |
| DMZ | Partially trusted | Public web server on a dedicated firewall interface |
| Internal | Trusted, segmented | IoT, Management, Server, Wireless, End-User, Engineering, HR and Accounting VLANs |

# 2. Perimeter and Core Infrastructure

| Device | Address | Role |
|---|---|---|
| ISP A | 192.51.100.1 | Primary internet link |
| ISP B | 192.60.100.2 | Secondary internet link |
| Router 1 | 192.168.1.1 | Active zone, terminates ISP A |
| Router 2 | 192.168.1.2 | Standby zone, terminates ISP B |
| Firewall 1 | 192.168.1.3 | Active, with IDS/IPS |
| Firewall 2 | 192.168.1.4 | Passive, with IDS/IPS |
| Core Switch 1 | 192.168.1.5 | Active |
| Core Switch 2 | 192.168.1.6 | Standby |

Firewall state and switch state are synchronised over HA links, and a failover link joins the two routers. Both zones have UPS power.

# 3. VLAN and Subnet Plan

| VLAN | Subnet | Hosts |
|---|---|---|
| DMZ | 192.168.10.0/24 | Web server .10 |
| Server | 192.168.20.0/24 | Database .20, SFTP .30 |
| Management | 192.168.30.0/24 | Firewall .4, switch .5 and server .6 management |
| IoT | 192.168.40.0/24 | Camera .200, smart printer .201 |
| Wireless | 192.168.50.0/24 | Access points .100 and .101 (WPA3-Enterprise) |
| Engineering | 192.168.60.0/24 | Engineering workstations |
| HR | 192.168.61.0/24 | HR workstations |
| Accounting | 192.168.62.0/24 | Accounting workstations |
| End-User | 192.168.100.0/24 | Laptop .60, phone .70 |

The DMZ appears on both the active and standby sides of the diagram. It represents the same web server, reachable through either firewall.

# 4. Segmentation and Traffic Control

The DMZ sits on its own firewall interface (leg 3), so traffic from the web server to internal VLANs must pass the firewall's default-deny inter-zone policy. Department VLANs limit lateral movement. SFTP replaces FTP.

Rules are processed top to bottom. They are a proposed policy and have not been configured or tested. The full list is in config/firewall-rules.csv.

| Rule | Source | Destination | Service | Action |
|---|---|---|---|---|
| INET-DMZ-HTTPS | Internet | 192.168.10.10 | TCP 443 | Accept |
| DMZ-DB | 192.168.10.10 | 192.168.20.20 | TCP 3306 | Accept |
| ENG-SFTP | 192.168.60.0/24 | 192.168.20.30 | TCP 22 | Accept |
| MGMT-ADMIN | 192.168.30.0/24 | Network devices, servers | TCP 22, 443; UDP 161 | Accept |
| DEPT-ISOLATE | 192.168.60-62.0/24 | Other department VLANs | Any | Drop |
| IOT-DENY | 192.168.40.0/24 | Internal VLANs | Any | Drop |
| USER-MGMT-DENY | 192.168.100.0/24 | 192.168.30.0/24 | Any | Drop |
| DEFAULT-DENY | Any | Any | Any | Drop |

# 5. Monitoring

A SIEM and EDR console provides central network and endpoint visibility across the VLANs. IDS/IPS runs on both firewalls.

# 6. Validation Targets

| Test | Expected result |
|---|---|
| Internet to web server on HTTPS | Allowed |
| Web server to database on TCP 3306 | Allowed |
| HR to Engineering | Blocked |
| End-User to Management | Blocked |
| IoT to internal VLANs | Blocked |
| Primary firewall or ISP failure | Traffic continues through standby path |

# 7. Limitations and Recommended Improvements

These items are not shown in the diagram and are not part of the current design:

- Cross-connections from each firewall to both routers and switches, needed for dependable failover.
- A RADIUS or identity server for WPA3-Enterprise, and MFA for administrators.
- VPN remote access, tested isolated backups, patch management and vulnerability scanning.
- A separate OT VLAN for legacy production systems.
- Public or documentation addresses for the ISP links should be verified (for example 198.51.100.1 and 203.0.113.1).

# 8. Conclusion

The design provides VLAN isolation, a dedicated DMZ, redundant device pairs, dual ISPs and central monitoring. It supports several NIST SP 800-171 objectives behind CMMC Level 2, but it does not by itself demonstrate compliance.
