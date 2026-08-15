# SECURE-NETWORK-ARCHITECTURE
This project demonstrates how to set-up and configure network devices in an enterprise,secure and simulate the network with cisco packet tracer.
# Enterprise Network Segmentation & Firewall Policy Architecture

##  Executive Summary
This project demonstrates the design, deployment, and testing of a secure three-tier network architecture using Cisco Packet Tracer. The objective was to implement a strict **Zero Trust** and **Default-Deny** security posture to protect internal corporate resources while hosting public-facing web services. 

Through strict network segmentation, I isolated user departments, established a secure Demilitarized Zone (DMZ), and engineered custom state-aware Access Control Lists (ACLs) to completely stop lateral movement.

---

##  Tech Stack & Concepts
* **Simulation Tool:** Cisco Packet Tracer
* **Architecture:** Core Routing, Layer 2 Switching, Inter-VLAN Routing (Router-on-a-Stick)
* **Security Frameworks:** Network Segmentation, DMZ Isolation, Default-Deny Access Control Lists (ACLs), TCP State Awareness (`established`), Device Hardening

---

##  Network Topology & IP Scheme

| Security Zone | Device Type | IP Address | Subnet Mask | Default Gateway | Purpose |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **WAN** | Remote Laptop | `203.0.113.50` | `255.255.255.0` | `203.0.113.1` | Untrusted Internet traffic |
| **DMZ** | Web Server | `192.168.30.10` | `255.255.255.0` | `192.168.30.1` | Publicly accessible services |
| **LAN (VLAN 10)** | Staff PC | `192.168.10.50` | `255.255.255.0` | `192.168.10.1` | Regular internal employees |
| **LAN (VLAN 20)** | Admin PC | `192.168.20.50` | `255.255.255.0` | `192.168.20.1` | Network administrators |

*📸 [INSERT A SCREENSHOT OF YOUR PACKET TRACER GRID HERE]*

---

## 🔒 Implemented Security Policies (Cisco CLI)

### 1. Extended Access Control List (ACL) Configuration
The core router uses a strict default-deny policy. It explicitly blocks lateral movement between internal zones and safely handles return TCP traffic.

```text
ip access-list extended DMZ_AND_LAN_POLICY
 permit tcp any any established
 permit tcp 192.168.10.0 0.0.0.255 host 192.168.30.10 eq 80
 permit tcp 192.168.10.0 0.0.0.255 host 192.168.30.10 eq 443
 permit tcp 192.168.20.0 0.0.0.255 host 192.168.30.10 eq 22
 deny ip 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255
 deny ip any any
```

---

##  Security Validation & Testing Proof

### Test 1: Allowed Inbound Service Access (Passed)
* **Action:** Opened Web Browser on **Staff PC (VLAN 10)** and navigated to `192.168.30.10`.
* **Result:** The web server home page loaded successfully. This proves the firewall successfully allows legitimate, business-justified HTTP/HTTPS traffic.


### Test 2: Lateral Movement Restriction (Passed)
* **Action:** Attempted to `ping 192.168.20.50` (Admin PC) from **Staff PC (VLAN 10)**.
* **Result:** Output showed `Request timed out`. This proves that even if an attacker compromises a regular staff workstation, they are completely blocked from traversing into sensitive administrative zones.

