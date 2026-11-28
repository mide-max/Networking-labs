# Lab 5 — Single-Area OSPFv2 with Passive Interfaces

## Overview
This lab implements a redundant 5-router Single-Area OSPFv2 ring topology in Cisco Packet Tracer with local DHCP pools per branch LAN, explicit router IDs, point-to-point OSPF interface tuning, passive LAN interfaces, and tuned Hello/Dead timers for rapid failover.

## Objectives
- Design a redundant 5-router partial-mesh/ring topology using `/30` point-to-point transit subnets and `/24` branch LANs
- Configure Single-Area OSPFv2 (Area 0) with explicit static Router IDs (`1.1.1.1` – `5.5.5.5`) and exact wildcard masks
- Harden LAN-facing interfaces using `passive-interface` to prevent unauthorized OSPF adjacencies
- Optimize convergence speed by configuring `point-to-point` OSPF network types (eliminating DR/BDR elections) and tuning Hello/Dead intervals (`1s / 3s`)
- Configure local Cisco IOS DHCP servers on each router with reserved gateway/infrastructure exclusions
- Verify neighbor adjacencies, routing table installation, DHCP bindings, and link failover convergence

## Topology

```text
  [PC1] --- [SW1] --- (G0/0) R1 (G0/1) ========== (G0/1) R2 (G0/0) --- [SW2] --- [PC2]
                            (G0/2)                      (G0/2)
                              ||                          ||
                              || 10.0.15.0/30             || 10.0.23.0/30
                              ||                          ||
  [PC5] --- [SW5] --- (G0/0) R5 (G0/2)          (G0/1) R3 (G0/0) --- [SW3] --- [PC3]
                            (G0/1)                      (G0/2)
                              ||                          ||
                              ++=== (G0/1) R4 (G0/2) ===++
                                           (G0/0)
                                             |
                                           [SW4] --- [PC4]
```

## Addressing Plan

### Branch LAN Subnets (Area 0)

| Router | LAN Interface | Subnet | Gateway IP | DHCP Excluded Range | DHCP Pool Name |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **R1** | `GigabitEthernet0/0` | `192.168.1.0/24` | `192.168.1.1` | `.1` – `.10` | `LAN1_POOL` |
| **R2** | `GigabitEthernet0/0` | `192.168.2.0/24` | `192.168.2.1` | `.1` – `.10` | `LAN2_POOL` |
| **R3** | `GigabitEthernet0/0` | `192.168.3.0/24` | `192.168.3.1` | `.1` – `.10` | `LAN3_POOL` |
| **R4** | `GigabitEthernet0/0` | `192.168.4.0/24` | `192.168.4.1` | `.1` – `.10` | `LAN4_POOL` |
| **R5** | `GigabitEthernet0/0` | `192.168.5.0/24` | `192.168.5.1` | `.1` – `.10` | `LAN5_POOL` |

### Transit WAN Links (Area 0)

| Link | Subnet | Wildcard Mask | Local Interface & IP | Remote Interface & IP |
| :--- | :--- | :--- | :--- | :--- |
| **R1 — R2** | `10.0.12.0/30` | `0.0.0.3` | R1 `G0/1` (`10.0.12.1`) | R2 `G0/1` (`10.0.12.2`) |
| **R2 — R3** | `10.0.23.0/30` | `0.0.0.3` | R2 `G0/2` (`10.0.23.1`) | R3 `G0/1` (`10.0.23.2`) |
| **R3 — R4** | `10.0.34.0/30` | `0.0.0.3` | R3 `G0/2` (`10.0.34.1`) | R4 `G0/2` (`10.0.34.2`) |
| **R4 — R5** | `10.0.45.0/30` | `0.0.0.3` | R4 `G0/1` (`10.0.45.1`) | R5 `G0/1` (`10.0.45.2`) |
| **R1 — R5** | `10.0.15.0/30` | `0.0.0.3` | R1 `G0/2` (`10.0.15.1`) | R5 `G0/2` (`10.0.15.2`) |

## Key Configuration
- **OSPF Process & Router IDs:** Enabled `router ospf 1` across all five routers with deterministic Router IDs (`1.1.1.1` to `5.5.5.5`) and exact wildcard masks (`0.0.0.255` for `/24` LANs, `0.0.0.3` for `/30` transit links) inside `area 0`.
- **Passive Interfaces:** Configured `passive-interface GigabitEthernet0/0` on every router so LAN prefixes are advertised into OSPF while suppressing OSPF Hello packets toward end-user switches.
- **Point-to-Point & Fast Convergence Tuning:** Applied `ip ospf network point-to-point` on all `/30` Ethernet links to bypass DR/BDR elections, paired with `ip ospf hello-interval 1` and `ip ospf dead-interval 3` for rapid failure detection.
- **Local DHCP Services:** Configured per-router DHCP pools (`LAN1_POOL` – `LAN5_POOL`) with `ip dhcp excluded-address` reserving `.1`–`.10` on each subnet.

## Verification

| Check | Result |
| :--- | :--- |
| `show ip ospf neighbor` | Each router establishes two `FULL/ -` adjacencies (confirming no DR/BDR election) with Dead timers counting down from `00:00:03`. |
| `show ip route ospf` | All remote `/24` LANs and `/30` transit subnets dynamically installed with code `O` and accurate cumulative link costs. |
| `show ip protocols` | Confirms `ospf 1`, static Router IDs, and `GigabitEthernet0/0` listed under `Passive Interface(s)`. |
| `show ip dhcp binding` | Each branch PC (`PC1`–`PC5`) dynamically leases `.11` from its local router pool. |
| `ping` & `tracert` (PC1 → PC3) | End-to-end reachability verified across the primary path (`192.168.1.1` → `10.0.12.2` → `10.0.23.2` → `192.168.3.11`). |
| Link Failover (`R1 G0/1 shutdown`) | Continuous ping from PC1 to PC3 recovers within ~1–3 seconds; `tracert` confirms automatic rerouting via `R1 → R5 → R4 → R3`. |

## Screenshots

### 1. Network Topology
![Network Topology](./screenshots/01-topology-diagram.png)

### 2. OSPF Neighbor Adjacencies & Routing Table
![OSPF Neighbors and Routes](./screenshots/02-ospf-neighbors-and-routes.png)

### 3. OSPF Passive Interface Hardening
![OSPF Passive Interface](./screenshots/03-ospf-security-hardening.png)

### 4. Local DHCP Server Leases
![DHCP Verification](./screenshots/04-dhcp-leases.png)

### 5. Primary Path Reachability (`ping` & `tracert`)
![Primary Path Ping and Traceroute](./screenshots/05-normal-path-traceroute.png)

### 6. Failover Convergence (`ping -t` Recovery & TTL Shift)
![Failover Continuous Ping](./screenshots/06-failover-convergence 2.png)

### 7. Backup Path Verification (`tracert` via R5 → R4 → R3)
![Failover Backup Path Traceroute](./screenshots/06-failover-convergence.png)


## Design Notes / Known Trade-offs
- **Packet Tracer Timer Limitation vs. Sub-Second Fast Hellos:** Cisco IOS on physical hardware supports sub-second OSPF failure detection via `ip ospf dead-interval minimal hello-multiplier 4` (250ms Hellos / 1s Dead). Because Packet Tracer's simulated IOS parser restricts OSPF timers to whole-second integers, `hello-interval 1` and `dead-interval 3` were implemented as the fastest supported convergence timers.
- **Single-Area Scalability Trade-off:** Placing all 5 routers in Area 0 keeps LSDB synchronization simple and enables optimal shortest-path routing across the ring, though scaling beyond ~50 routers in production would require migrating to Multi-Area OSPF to bound SPF recalculations.
- **Distributed vs. Centralized DHCP:** Running local DHCP pools on each router eliminates WAN DHCP relay overhead (`ip helper-address`) and keeps branch address assignment resilient during WAN outages, at the trade-off of managing 5 separate pools instead of a central DHCP server.

## Skills Demonstrated
Single-Area OSPFv2 design and implementation, OSPF passive interface security hardening, point-to-point network type and timer optimization, Cisco IOS DHCP server administration, wildcard mask calculation, and dynamic failover verification.
