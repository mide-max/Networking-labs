# Lab 6 — Static and Floating Static Routing

## Overview
This lab demonstrates a 3-router enterprise hub-and-spoke WAN topology with centralized default routing and automated link redundancy using **Floating Static Routes** (Administrative Distance manipulation).

In this design, Headquarters (**R1**) serves as the central WAN hub for a remote Branch office (**R2**) over a primary dedicated link, while a secondary transit router (**R3**) provides an automated backup path upon primary link failure.

## Objectives
* Design a redundant 3-router WAN topology connecting HQ (`192.168.10.0/24`) and Branch (`192.168.20.0/24`) LANs.
* Configure specific static routing on the HQ router (`R1`) and centralized default routing (`0.0.0.0/0`) on the Branch router (`R2`).
* Implement **Floating Static Routes** (`AD = 5`) on both `R1` and `R2` to provide automatic failover via `R3`.
* Validate normal path selection, simulated link failure (`shutdown`), and automatic failback (`no shutdown`).

## Topology

```text
                 [ PC-HQ ]
              192.168.10.10/24
                     │
                  Gig0/0 (.1)
                 [  R1 (HQ)  ]
               /               \
     Gig0/1 (.1)               Gig0/2 (.1)
   10.1.12.0/30                 10.1.13.0/30
   (Primary AD=1)              (Backup AD=5)
       │                             │
     Gig0/1 (.2)               Gig0/1 (.2)
 [ R2 (Branch) ]               [ R3 (Transit) ]
       │                             │
     Gig0/2 (.2)               Gig0/2 (.1)
               \               /
                 10.1.32.0/30
                 (Backup AD=5)
                     │
                  Gig0/0 (.1)
              192.168.20.10/24
               [ PC-Branch ]
```

## Addressing Plan

### LAN Subnets

| Device | Interface | IP Address | Subnet Mask | Default Gateway | Role |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **PC-HQ** | NIC | `192.168.10.10` | `255.255.255.0` | `192.168.10.1` | HQ End Host |
| **R1 (HQ)** | `GigabitEthernet0/0` | `192.168.10.1` | `255.255.255.0` | N/A | HQ LAN Gateway |
| **R2 (Branch)** | `GigabitEthernet0/0` | `192.168.20.1` | `255.255.255.0` | N/A | Branch LAN Gateway |
| **PC-Branch** | NIC | `192.168.20.10` | `255.255.255.0` | `192.168.20.1` | Branch End Host |

### Point-to-Point WAN Links (`/30`)

| Link | Subnet | Subnet Mask | Local Interface & IP | Remote Interface & IP |
| :--- | :--- | :--- | :--- | :--- |
| **R1 ↔ R2 (Primary)** | `10.1.12.0/30` | `255.255.255.252` | `R1 Gig0/1` (`10.1.12.1`) | `R2 Gig0/1` (`10.1.12.2`) |
| **R1 ↔ R3 (Backup)** | `10.1.13.0/30` | `255.255.255.252` | `R1 Gig0/2` (`10.1.13.1`) | `R3 Gig0/1` (`10.1.13.2`) |
| **R3 ↔ R2 (Backup)** | `10.1.32.0/30` | `255.255.255.252` | `R3 Gig0/2` (`10.1.32.1`) | `R2 Gig0/2` (`10.1.32.2`) |

## Key Configuration
* **HQ Static & Floating Routing (`R1`):** Configured a primary static route (`AD = 1`) toward `192.168.20.0/24` via `10.1.12.2` and a floating static backup route (`AD = 5`) via `10.1.13.2`.
* **Branch Default & Floating Routing (`R2`):** Configured a primary gateway of last resort (`0.0.0.0/0`, `AD = 1`) via `10.1.12.1` to backhaul all non-local traffic to HQ, paired with a floating default route (`AD = 5`) via `10.1.32.1`.
* **Transit Routing (`R3`):** Configured bidirectional static routes for both `192.168.10.0/24` and `192.168.20.0/24` so transit traffic passes seamlessly during failover events.

*(Full device configurations available in the [`configs/`](./configs) directory).*

## Verification

| Check | Result |
| :--- | :--- |
| **Primary RIB State** | `show ip route` on `R1` displays only the primary static route (`[1/0] via 10.1.12.2`); the floating route remains hidden from the RIB. |
| **Normal Path Trace** | `tracert 192.168.20.10` from `PC-HQ` completes in 3 hops (`192.168.10.1` → `10.1.12.2` → `192.168.20.10`). |
| **Failover Injection** | Shutting down `R1 Gig0/1` withdraws the primary route and immediately installs the floating static route (`[5/0] via 10.1.13.2`). |
| **Failover Path Trace** | `tracert 192.168.20.10` reroutes across 4 hops via `R3` (`192.168.10.1` → `10.1.13.2` → `10.1.32.2` → `192.168.20.10`). |
| **Automatic Recovery** | Re-enabling `R1 Gig0/1` (`no shutdown`) restores the lower-AD primary path (`10.1.12.2`) without manual intervention. |

## Screenshots

### 1. Network Topology
![Topology Diagram](screenshots/01-topology-overview..png)

### 2. R1 Primary Routing Table (`AD = 1`)
![R1 Primary Routing Table](screenshots/02-r1-routing-table-primary.png)

### 3. Normal Path Verification (`tracert` via Primary Link)
![Primary Path Traceroute](screenshots/03-pc-hq-tracert-primary.png)

### 4. Simulated Failure & Floating Route Injection (`AD = 5`)
![R1 Failover Routing Table](screenshots/04-r1-failover-routing-table.png)

### 5. Failover Path Verification (`tracert` via R3 Transit)
![Failover Path Traceroute](screenshots/05-pc-hq-tracert-failover.png)

### 6. Automatic Failback Verification
![Recovery Path Traceroute](screenshots/06-pc-hq-tracert-recovery.png)

## Design Notes / Known Trade-offs
* **RIB Efficiency vs. Convergence Speed:** Floating static routes keep the active routing table clean because backup entries reside strictly in the running configuration until the primary route fails. However, unlike dynamic protocols (e.g., OSPF), static routes do not detect upstream failures if an intermediate Layer 2 switch keeps the local Ethernet interface `up/up`.
* **Production Enhancement (IP SLA):** In production environments where WAN circuits terminate via Ethernet handoffs, floating static routes are paired with **IP SLA** and object tracking (`track`) to verify end-to-end reachability before maintaining the primary route in the RIB.

## Skills Demonstrated
Static routing, default routing (`0.0.0.0/0`), Administrative Distance (AD) manipulation, floating static route failover/failback design, Cisco IOS CLI verification (`show ip route`, `tracert`), and hub-and-spoke WAN architecture.
