# Multi-Branch Network with OSPF and Link Failover (Cisco Packet Tracer)

A three-site company network simulated in Cisco Packet Tracer. A head office and two branch offices are connected in a triangle of routers running OSPF. When the direct link between two sites fails, OSPF automatically reroutes traffic through the third site, and returns to the direct path when the link is restored.

## Business scenario

A company has a head office (HQ) and two branch offices (Branch A and Branch B). The requirements are:

1. Every site can reach every other site
2. Routes are learned automatically, with no static routes to maintain
3. If one WAN link fails, traffic keeps flowing through another path

## Topology

![Topology](screenshots/topology.png)

| Device | Model | Hostname | Site |
|---|---|---|---|
| Router | Cisco 2911 | R1 | HQ |
| Router | Cisco 2911 | R2 | Branch A |
| Router | Cisco 2911 | R3 | Branch B |
| Switch | Cisco 2960-24TT | SW1, SW2, SW3 | One per site |
| PC | PC-PT | PC-HQ, PC-BranchA, PC-BranchB | One per site |

## Addressing plan

### LANs

| Site | Subnet | Gateway | Host |
|---|---|---|---|
| HQ | 192.168.1.0/24 | 192.168.1.1 (R1 Gig0/0) | PC-HQ 192.168.1.10 |
| Branch A | 192.168.2.0/24 | 192.168.2.1 (R2 Gig0/0) | PC-BranchA 192.168.2.10 |
| Branch B | 192.168.3.0/24 | 192.168.3.1 (R3 Gig0/0) | PC-BranchB 192.168.3.10 |

### WAN links (router to router)

| Link | Subnet | Side A | Side B |
|---|---|---|---|
| R1 - R2 | 10.0.12.0/30 | R1 Gig0/1 = 10.0.12.1 | R2 Gig0/1 = 10.0.12.2 |
| R2 - R3 | 10.0.23.0/30 | R2 Gig0/2 = 10.0.23.1 | R3 Gig0/1 = 10.0.23.2 |
| R1 - R3 | 10.0.13.0/30 | R1 Gig0/2 = 10.0.13.1 | R3 Gig0/2 = 10.0.13.2 |

## Configuration

All routers run OSPF process 1 with every network in area 0. The LAN-facing interface on each router is set to passive, so OSPF messages are not sent toward end users.

### R1 (HQ)

```
enable
configure terminal
hostname R1
interface gigabitEthernet 0/0
description LAN-HQ
ip address 192.168.1.1 255.255.255.0
no shutdown
exit
interface gigabitEthernet 0/1
description Link-to-R2
ip address 10.0.12.1 255.255.255.252
no shutdown
exit
interface gigabitEthernet 0/2
description Link-to-R3
ip address 10.0.13.1 255.255.255.252
no shutdown
exit
router ospf 1
router-id 1.1.1.1
network 192.168.1.0 0.0.0.255 area 0
network 10.0.12.0 0.0.0.3 area 0
network 10.0.13.0 0.0.0.3 area 0
passive-interface gigabitEthernet 0/0
end
write memory
```

### R2 (Branch A)

```
enable
configure terminal
hostname R2
interface gigabitEthernet 0/0
description LAN-BranchA
ip address 192.168.2.1 255.255.255.0
no shutdown
exit
interface gigabitEthernet 0/1
description Link-to-R1
ip address 10.0.12.2 255.255.255.252
no shutdown
exit
interface gigabitEthernet 0/2
description Link-to-R3
ip address 10.0.23.1 255.255.255.252
no shutdown
exit
router ospf 1
router-id 2.2.2.2
network 192.168.2.0 0.0.0.255 area 0
network 10.0.12.0 0.0.0.3 area 0
network 10.0.23.0 0.0.0.3 area 0
passive-interface gigabitEthernet 0/0
end
write memory
```

### R3 (Branch B)

```
enable
configure terminal
hostname R3
interface gigabitEthernet 0/0
description LAN-BranchB
ip address 192.168.3.1 255.255.255.0
no shutdown
exit
interface gigabitEthernet 0/1
description Link-to-R2
ip address 10.0.23.2 255.255.255.252
no shutdown
exit
interface gigabitEthernet 0/2
description Link-to-R1
ip address 10.0.13.2 255.255.255.252
no shutdown
exit
router ospf 1
router-id 3.3.3.3
network 192.168.3.0 0.0.0.255 area 0
network 10.0.13.0 0.0.0.3 area 0
network 10.0.23.0 0.0.0.3 area 0
passive-interface gigabitEthernet 0/0
end
write memory
```

### End devices

Each PC uses a static IP, a 255.255.255.0 mask, and its router's LAN address as the gateway (see the LAN table above). The switches use their default configuration.

## Verification

| Test | Where | Expected result |
|---|---|---|
| `show ip ospf neighbor` | Each router | Two neighbors in state FULL |
| `show ip route ospf` | Each router | OSPF (`O`) routes to the remote LANs and WAN links |
| `ping 192.168.2.10` and `ping 192.168.3.10` | PC-HQ | Replies from both branch PCs |
| `tracert 192.168.3.10` | PC-HQ | Direct path via R1 then R3 (10.0.13.2) |

> Note: the first ping in Packet Tracer can time out while ARP resolves. Repeat it to get the real result.

## Link failover test

1. On PC-HQ, start a continuous ping: `ping -t 192.168.3.10`
2. On R1, shut down the direct link to R3:

   ```
   configure terminal
   interface gigabitEthernet 0/2
   shutdown
   end
   ```

3. A few pings time out while OSPF recalculates, then replies resume.
4. Run `tracert 192.168.3.10` again. The path now goes through R2: 192.168.1.1, 10.0.12.2, 10.0.23.2, then the PC.
5. Run `show ip route ospf` on R1 to see the route to 192.168.3.0 now using the next hop 10.0.12.2.
6. Restore the link with `no shutdown` on R1 Gig0/2 (`interface gigabitEthernet 0/2`). After about 30 seconds, the `tracert` returns to the direct path.

| State | Path from PC-HQ to PC-BranchB |
|---|---|
| Normal | PC-HQ - R1 - R3 - PC-BranchB |
| R1-R3 link down | PC-HQ - R1 - R2 - R3 - PC-BranchB |
| Link restored | PC-HQ - R1 - R3 - PC-BranchB |

## What this project demonstrates

- Dynamic routing with OSPF (single area) across three routers
- /30 point-to-point WAN addressing and /24 LAN addressing
- Passive interfaces on LAN-facing ports
- Automatic failover and recovery after a link failure
- Verification and troubleshooting with `show ip ospf neighbor`, `show ip route`, `ping` and `tracert`

## Repository contents

```
.
├── README.md
├── OSPF_MultiBranch_Failover.pkt     # Packet Tracer file
└── screenshots/
    ├── topology.png
    ├── ospf-neighbors.png
    ├── ospf-routes.png
    ├── ping-all-sites.png
    ├── tracert-normal.png
    ├── tracert-after-failover.png
    └── route-after-failover.png
```

## Tools

Cisco Packet Tracer

## Author

Sahil Bhandari
