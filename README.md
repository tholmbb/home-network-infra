# Home Network Infrastructure

This repository documents the architecture and configuration of a segmented home network utilizing a **GL.iNet Flint 2 (OpenWrt)** router. The project goal was to replace ISP-supplied hardware limitations with a secure, granular network architecture that isolates trusted assets from exposed services and untrusted devices.

## Architecture Overview

The network follows a **Strict Zone-Based Security** model. The ISP gateway operates solely as a modem, delegating all routing, firewalling, and DNS responsibilities to the OpenWrt edge device.

* **WAN Uplink:** ISP Cable Modem configured in **Bridge Mode**. This eliminates Double NAT and assigns the Public IP directly to the router's WAN interface (`eth1`).
* **Edge Device:** GL.iNet Flint 2 (GL-MT6000) running OpenWrt.
* **Segmentation:** The network is logically divided into three isolated zones using VLAN tagging.

---

### Logical Topology

![Logical Network Topology](assets/topology.png)

---

## Network Segmentation

| Zone | VLAN ID | Subnet | Interface | Description |
| :--- | :--- | :--- | :--- | :--- |
| **HOME** | 1 | `10.0.10.0/24` | `br-lan.1` | **Trusted Zone.** Admin workstations and personal devices. Full outbound access to all zones and WAN. |
| **SERVERS** | 20 | `10.0.20.0/24` | `br-lan.20` | **DMZ / Service Zone.** Self-hosted services. Inbound access restricted to specific service ports only. |
| **IOT** | 99 | `10.0.99.0/24` | `br-lan.99` | **Untrusted / Isolated.** Smart home devices and temporary test environments. Strictly isolated from the rest of the network. |

<details>
<summary>Click to view VLAN Configuration (Screenshot)</summary>

![Bridge VLAN Filtering](assets/vlan_filtering.png)
</details>

## Security Policies

The firewall configuration enforces a **Default Deny** policy. Inter-zone traffic is blocked unless explicitly allowed by traffic rules.

### Zone Forwarding Rules (nftables)

##### 1.HOME (Trusted):
* `Input: ACCEPT` (Management access via SSH/LuCI allowed).
* `Output: ACCEPT`
* `Forward: ACCEPT` $\rightarrow$ WAN, SERVERS, IOT.
    

##### 2.  SERVERS (DMZ):

* `Input: REJECT` (Router management interfaces blocked).
* `Forward: ACCEPT` $\rightarrow$ WAN.
* `Forward: REJECT` $\rightarrow$ HOME, IOT.

##### 3.  IOT (Untrusted):
* `Input: REJECT`
* `Forward: ACCEPT` $\rightarrow$ WAN (Internet access allowed for updates/cloud).
* **Lateral Movement Protection:** Traffic to `HOME` and `SERVERS` is **DROPPED** to prevent compromised IoT devices from accessing the internal network.

<details>
<summary>Click to view Firewall Zones & Rules (Screenshots)</summary>

### Zone Configuration
![Firewall Zones](assets/zones.png)

### Inter-Zone Traffic Rules
![Traffic Rules](assets/traffic_rules.png)

</details>

### Hardening Measures
* **DNS Hijacking:** Port 53 (UDP/TCP) from `IOT` and `SERVERS` zones is intercepted and forced to the local resolver. This prevents devices from bypassing DNS filtering or using unapproved resolvers.


* **Management Isolation:** The router's SSH and LuCI web interfaces are only accessible from the `HOME` zone or via WireGuard VPN.

<details>
<summary>Click to view DNS Hardening (Screenshot)</summary>

![DNS Hijacking](assets/dns_hardening.png)

*NAT Port Forwarding rules intercepting all DNS traffic.*
</details>

## Disaster Recovery

To mitigate the risk of configuration lockouts (e.g., VLAN misconfiguration), the following recovery protocol is established:

1.  **Fail-safe Port:** Ethernet Port 1 is statically mapped to the native VLAN 1 (Untagged).
2.  **Static IP Fallback:** In the event of DHCP failure, a workstation configured with static IP `10.0.10.5` can reach the gateway at `10.0.10.1`.
3.  **Physical Reset:** Hard reset (holding the reset button for 10s) reverts OpenWrt to the default squashfs state.
