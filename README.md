# SECURE-NETWORK-ARCHITECTURE
# Enterprise Network Segmentation & Firewall Policy Architecture

##  Executive Summary
This project demonstrates the design, deployment, and testing of a secure three-tier network architecture. The objective was to implement a strict **Zero Trust** and **Default-Deny** security posture to protect internal corporate resources while hosting public-facing web services. 

Through strict network segmentation, I isolated user departments, established a secure Demilitarized Zone (DMZ), and engineered custom state-aware Access Control Lists (ACLs) to completely stop lateral movement.

---

##  Tech Stack & Real-World Hardware Mapping
* **Simulation Environment:** Cisco Packet Tracer
* **Enterprise Gateway:** Palo Alto Networks PA-3410 Next-Gen Firewall (NGFW Cluster)
* **Core Distribution Routing:** Stacks of Cisco Catalyst 9300 Layer 3 Switches
* **Compute Layer Hosting:** Dell PowerEdge R760 Servers running virtualized Linux OS environments

---

##  Network Topology Map
Here is the logical flow and zone mapping of the architecture, maintaining absolute isolation between corporate boundaries:

  <em> Comprehensive Three-Tier Enterprise Security Architecture with Green Link Verification.</em>

---

##  Security Access Control Policies (Cisco CLI Implementation)
The core router handles all traffic checking using an explicit, state-aware rule structure designed to discard overlapping permission requests automatically.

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
 verification of the screenshots confirms that the configuration allows legitimate inbound application traffic while systematically dropping unauthorized lateral migration requests:

<table>
  <tr>
    <td align="center"><b>Test 1: Allowed Inbound Web Traffic (Passed)</b></td>
    <td align="center"><b>Test 2: Blocked Lateral Movement (Passed)</b></td>
  </tr>
  
  <tr>
    <td><em>The Staff PC successfully hits the hosted web server over Port 80/443.</em></td>
    <td><em>The Staff PC tries to ping the Admin PC but is instantly blocked by the router boundary policy.</em></td>
  </tr>
</table>

---

## 🏁 Project Conclusion
By transitioning this project from simulated structures to an understanding of physical rack deployments, out-of-band management nets, and hardware RAID controllers, I have successfully demonstrated the competency required to provision and secure enterprise-scale infrastructure.

