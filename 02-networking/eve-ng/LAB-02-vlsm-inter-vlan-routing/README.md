# LAB 02 Segmented Corporate Network Implementation (VLSM & Inter-VLAN Routing)

**EDWIN.SN / NETWORKING LAB** · Historical evidence — revalidation required


**Status:** Historical lab — review and reproduction pending.

Configuration excerpts are incomplete, not production-ready. Replace `<LAB_SECRET>` locally; never commit real credentials. VLANs separate broadcast domains but do not enforce inter-VLAN access policy without ACLs or firewall rules.


## Project Overview
This project demonstrates the design and deployment of a scalable corporate network infrastructure. Utilizing a **$172.16.0.0/16$** base network, I implemented a **Variable Length Subnet Masking (VLSM)** scheme to optimize IP address allocation. The environment was emulated using **EVE-NG Professional** with authentic **Cisco IOL (IOS on Linux)** images to ensure Cisco IOS behavior.

## Key Objectives
* **Efficient Addressing**: Minimize IP waste using VLSM calculations based on host requirements.
* **Network Segmentation**: Deploy VLANs to isolate broadcast domains and separate broadcast domains.
* **Inter-VLAN Routing**: Implement a "Router-on-a-Stick" configuration via IEEE 802.1Q trunking.
* **Secure Management**: Enforce SSHv2 and encrypted credentials for secure remote device administration.

---

## Network Topology
The topology follows a hierarchical design consisting of a Core Router, a Distribution Switch, and multiple departmental Virtual PCs (VPCS).









---

## VLSM Addressing Plan
The network was segmented based on specific host requirements, prioritizing the largest subnets to maintain contiguous addressing and efficiency.

| Department | VLAN | Required Hosts | Subnet ID | CIDR / Mask | Default Gateway |
| :--- | :---: | :---: | :--- | :--- | :--- |
| **Operations** | 10 | 500 | `172.16.0.0` | `/23` (255.255.254.0) | `172.16.0.1` |
| **Guest WiFi** | 20 | 100 | `172.16.2.0` | `/25` (255.255.255.128) | `172.16.2.1` |
| **Administration** | 30 | 50 | `172.16.2.128` | `/26` (255.255.255.192) | `172.16.2.129` |
| **IT Management** | 99 | 10 | `172.16.2.192` | `/28` (255.255.255.240) | `172.16.2.193` |

---

## Configuration Highlights

### 1. R1-CORE (Gateway & SSH Security)
Configured with logical sub-interfaces for routing and hardened with RSA-2048 host keys for secure SSH access.

```cisco
! Management Security & SSHv2
hostname R1-CORE
ip domain-name enterprise.local
username admin privilege 15 secret <LAB_SECRET>
crypto key generate rsa modulus 2048
ip ssh version 2

! Inter-VLAN Routing (Router-on-a-Stick)
interface Ethernet0/0.10
 description GW_OPERATIONS
 encapsulation dot1Q 10
 ip address 172.16.0.1 255.255.254.0

interface Ethernet0/0.30
 description GW_ADMINISTRATION
 encapsulation dot1Q 30
 ip address 172.16.2.129 255.255.255.192

```

### 2. SW1-DIST (VLANs & Trunking) 
Configured to manage broadcast domains and bridge departmental traffic to the Core Router using the 802.1Q standard.
```cisco
! VLAN Database Creation
vlan 10
 name Operations
vlan 30
 name Administration

! Access Port Assignments
interface Ethernet0/1
 switchport mode access
 switchport access vlan 10

! 802.1Q Trunk Link
interface Ethernet0/0
 switchport trunk encapsulation dot1q
 switchport mode trunk
 description TRUNK_TO_CORE
```

### Verification & Proof of Concept
Historical notes report the following checks (not independently revalidated):

- Inter-VLAN Connectivity: Confirmed via ICMP Echo Requests (ping) between PC-Operations ($172.16.0.10$) and PC-Administration ($172.16.2.140$).

- Routing Table Integrity: Verified using show ip route, confirming all VLSM subnets are correctly learned and reachable.
- Switchport Status: Verified via show vlan brief to ensure correct port-to-VLAN mapping.

## Visual Evidence

Historical lab captures; not a new validation run. Browser chrome and desktop details are omitted where practical.

### Network Topology

EVE-NG topology with core router, distribution switch and three endpoints.

![01-network-topology](evidence/01-network-topology.png)

### Router Subinterfaces

Router subinterfaces for VLANs 10, 20, 30 and 99 shown up/up.

![02-router-subinterfaces](evidence/02-router-subinterfaces.png)

### Operations Gateway Test

Operations endpoint addressing and successful gateway ping.

![03-operations-gateway-test](evidence/03-operations-gateway-test.png)

### Guest Gateway Test

Guest endpoint console and gateway connectivity test.

![04-guest-gateway-test](evidence/04-guest-gateway-test.png)

### Administration Gateway Test

Administration endpoint addressing and successful gateway ping.

![05-administration-gateway-test](evidence/05-administration-gateway-test.png)

One historical screenshot remains unavailable in the supplied archive. These captures do not establish inter-VLAN connectivity or isolation.

## Review checkpoint

Verify all four VLANs, missing gateway subinterfaces, trunk membership and endpoint masks. Reproduce routing and test access policies.

[Networking lab index](../README.md) · [Repository home](../../../README.md)
