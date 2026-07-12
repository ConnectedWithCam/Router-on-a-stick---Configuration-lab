# Router-on-a-Stick (RoaS) VLAN Segmentation Lab

A Cisco Packet Tracer lab demonstrating VLAN segmentation on a Layer 2 switch with inter-VLAN routing handled by a single router using 802.1Q sub-interfaces (Router-on-a-Stick).

## Project Overview

**Topology:** 1 router (R1), 1 switch (SW1), 6 PCs (PC1–PC6)

**Goal:** Segment end devices into two VLANs (Sales and HR), trunk them to a router over a single physical link, and configure the router to route traffic between the VLANs.

| VLAN | Name  | Network        | Gateway   | Hosts             |
|------|-------|----------------|-----------|-------------------|
| 10   | Sales | 10.0.0.0/28    | 10.0.0.1  | PC1–PC3 (.2–.4)   |
| 20   | HR    | 10.0.0.16/28   | 10.0.0.17 | PC4–PC6 (.18–.20) |

---

## Build Walkthrough

### 1. VLAN Creation & Access Port Assignment (VLAN 10)
Created VLAN 10 (Sales) and VLAN 20 (HR) on the switch, then assigned Fa0/1–3 to VLAN 10 as access ports. PortFast was enabled on these ports so end-user devices skip the STP listening/learning states and come online immediately instead of waiting through the standard STP convergence delay.

![VLAN creation and access port assignment](images/01-vlan-creation-access-ports.png)

### 2. VLAN 20 Access Port Assignment
Repeated the process for Fa0/4–6, assigning them to VLAN 20 (HR) with PortFast enabled.

![VLAN 20 access ports](images/02-vlan20-access-ports.png)

### 3. Verification — `show vlan brief`
Confirmed VLAN 10 owns Fa0/1–3 and VLAN 20 owns Fa0/4–6, both showing as active, before moving forward with the trunk configuration.

![show vlan brief output](images/03-show-vlan-brief.png)

### 4. Initial Topology
Base topology: R1 → SW1 → PC1–PC6. The red arrows on the R1–SW1 link indicate the connection wasn't yet fully configured/passing traffic.

![Initial topology](images/04-initial-topology.png)

### 5. Trunk Configuration on SW1
Configured the switch's uplink to the router as an 802.1Q trunk, restricted it to only carry VLANs 10 and 20, and set the native VLAN to an unused ID (1001) rather than leaving it as the default VLAN 1 — a security best practice that prevents untagged traffic from landing in a live VLAN.

![Trunk configuration](images/05-trunk-config-sw1.png)

### 6. Router Sub-Interface Configuration
This is the core of the Router-on-a-Stick design: the router's single physical interface (g0/0) was split into logical sub-interfaces, one per VLAN, each tagged with 802.1Q encapsulation and assigned the gateway IP for its VLAN.

![Router sub-interface configuration](images/06-router-subinterfaces.png)

### 7. Router Verification — `show ip interface brief`
Confirmed both sub-interfaces (g0/0.10 and g0/0.20) came up with the correct IP addresses, while the unused physical interface (g0/1) and Vlan1 remained administratively down as expected.

![show ip int brief](images/07-show-ip-int-brief.png)

### 8. Trunk Comes Up + Verification on SW1
The link log shows Gig0/1 transitioning to up/up. `show int trunk` then confirms the port is trunking 802.1Q, using native VLAN 1001, and carrying VLANs 10 and 20 — matching the intended configuration.

![Trunk verification](images/08-trunk-up-verification.png)

### 9. Topology With Active Links
Same topology as before, but now every link — including the previously-down R1–SW1 connection — shows green, confirming end-to-end link status is up.

![Topology with active links](images/09-topology-active-links.png)

### 10. PC1 Static IP Configuration
PC1 configured with a static IP of 10.0.0.2/28, placing it inside the VLAN 10 (Sales) address range.

![PC1 static IP](images/10-pc1-static-ip.png)

### 11. PC1 Default Gateway
PC1's default gateway set to 10.0.0.1, matching R1's g0/0.10 sub-interface — the gateway for VLAN 10.

![PC1 gateway configuration](images/11-pc1-gateway.png)

### 12. PC4 Default Gateway
PC4's default gateway set to 10.0.0.17, matching R1's g0/0.20 sub-interface — the gateway for VLAN 20 — confirming PC4 sits in the HR VLAN.

![PC4 gateway configuration](images/12-pc4-gateway.png)

### 13. Final Addressing Summary
A labeled diagram summarizing the final design: VLAN 10 (Sales, 10.0.0.0/28) with PC1–PC3, and VLAN 20 (HR, 10.0.0.16/28) with PC4–PC6, each with their assigned gateway.

![Addressing summary diagram](images/13-addressing-diagram.png)

### 14. Cross-VLAN Connectivity Test — PC1 → PC4
Pinged 10.0.0.18 (PC4, VLAN 20) from PC1 (VLAN 10). The first packet timed out due to normal ARP resolution delay, then 3 of 4 packets succeeded — confirming inter-VLAN routing through R1 is functioning.

![Ping PC1 to PC4](images/14-ping-pc1-to-pc4.png)

### 15. Cross-VLAN Connectivity Test — PC4 → PC1
Pinged 10.0.0.2 (PC1, VLAN 10) from PC4 (VLAN 20), with a full 4/4 success rate — confirming bidirectional routing between VLANs through the Router-on-a-Stick.

![Ping PC4 to PC1](images/15-ping-pc4-to-pc1.png)

---

## What I Learned

- **VLAN segmentation** — how to create VLANs on a switch and assign access ports to logically separate broadcast domains (Sales vs. HR) even though all devices share the same physical switch.
- **PortFast** — why access ports connected to end devices (not other switches) should have PortFast enabled, and how it skips STP's listening/learning states to avoid unnecessary connection delay.
- **802.1Q trunking** — how to configure a trunk port between a switch and router, restrict it to only the VLANs that need to cross it, and why setting a non-default native VLAN (instead of VLAN 1) is a security best practice.
- **Router-on-a-Stick (RoaS)** — how a single physical router interface can be divided into tagged sub-interfaces to act as the default gateway for multiple VLANs, enabling inter-VLAN routing without a Layer 3 switch.
- **Subnetting with /28 blocks** — allocating small, appropriately sized subnets (10.0.0.0/28 and 10.0.0.16/28) for each VLAN and assigning gateway/host addresses within them.
- **Verification workflow** — using `show vlan brief`, `show ip interface brief`, and `show interface trunk` at each stage to confirm the configuration matched intent *before* moving to the next step, rather than troubleshooting blind at the end.
- **End-to-end testing** — validating the design with `ping` tests in both directions between VLANs to prove the routing (not just the Layer 2 switching) was actually working.

## Tools Used
- Cisco Packet Tracer
