# Static Routing & DHCP Relay

**CCNA 200-301 Domain:** 3.0 IP Connectivity (3.3 static routing) · 4.0 IP Services (4.6 DHCP relay)
**Tool:** Cisco Packet Tracer · **Date:** 2026-09-21 (extended 2026-12-15) · **File:** [`lab.pkt`](lab.pkt)

## Objective

Build a four-router ring with three client LANs and a single central DHCP server. Static routes give every router a path to every network. `ip helper-address` (DHCP relay) lets PCs on remote subnets lease addresses from that one server.

## Topology

![Topology](topology.png)

| Device | Interface | IP Address | Connects To |
|---|---|---|---|
| R1 | G0/0 | 10.0.0.1/8 | Switch0 (LAN A: PC0, PC1) — **helper-address** |
| R1 | G0/1 | 20.0.0.1/8 | R2 G0/0 |
| R1 | G0/2 | 30.0.0.1/8 | R3 G0/0 |
| R2 | G0/0 | 20.0.0.2/8 | R1 G0/1 |
| R2 | G0/1 | 40.0.0.1/8 | R4 G0/0 |
| R2 | G0/2 | 192.168.20.1/24 | DHCP Server |
| R3 | G0/0 | 30.0.0.2/8 | R1 G0/2 |
| R3 | G0/1 | 50.0.0.1/8 | R4 G0/2 |
| R3 | G0/2 | 70.0.0.1/24 | Switch3 (LAN C: PC5) — **helper-address** |
| R4 | G0/0 | 40.0.0.2/8 | R2 G0/1 |
| R4 | G0/1 | 60.0.0.1/8 | Switch1 (LAN B: PC2, PC3) — **helper-address** |
| R4 | G0/2 | 50.0.0.2/8 | R3 G0/1 |
| DHCP Server | Fa0 | 192.168.20.2/24, GW 192.168.20.1 | R2 G0/2 |

Devices: 4× Cisco 2911 routers, 3× 2960-24TT switches, 5 PCs, 1 Server-PT.

> **Note:** 20–70.0.0.0 are public address ranges, used here only because this is an isolated lab. A real network would use private ranges, and the router-to-router links would normally be /30 or /31.

## Configuration

### Static routes

Each router has a static route for every network it isn't directly connected to, so any PC can reach any other PC and the server.

```
! R1 (connected: 10, 20, 30)
ip route 40.0.0.0 255.0.0.0 20.0.0.2
ip route 60.0.0.0 255.0.0.0 20.0.0.2
ip route 192.168.20.0 255.255.255.0 20.0.0.2
ip route 50.0.0.0 255.0.0.0 30.0.0.2
ip route 70.0.0.0 255.255.255.0 30.0.0.2

! R2 (connected: 20, 40, 192.168.20)
ip route 10.0.0.0 255.0.0.0 20.0.0.1
ip route 30.0.0.0 255.0.0.0 20.0.0.1
ip route 70.0.0.0 255.255.255.0 20.0.0.1
ip route 50.0.0.0 255.0.0.0 40.0.0.2
ip route 60.0.0.0 255.0.0.0 40.0.0.2

! R3 (connected: 30, 50, 70)
ip route 10.0.0.0 255.0.0.0 30.0.0.1
ip route 20.0.0.0 255.0.0.0 30.0.0.1
ip route 40.0.0.0 255.0.0.0 50.0.0.2
ip route 60.0.0.0 255.0.0.0 50.0.0.2
ip route 192.168.20.0 255.255.255.0 30.0.0.1
ip route 192.168.20.0 255.255.255.0 50.0.0.2

! R4 (connected: 40, 50, 60)
ip route 10.0.0.0 255.0.0.0 40.0.0.1
ip route 20.0.0.0 255.0.0.0 40.0.0.1
ip route 192.168.20.0 255.255.255.0 40.0.0.1
ip route 30.0.0.0 255.0.0.0 50.0.0.1
ip route 70.0.0.0 255.255.255.0 50.0.0.1
```

R3 sits two hops from the server either way: through R1 → R2, or through R4 → R2. Both routes have the default administrative distance (1), so R3 installs both and **load-balances** server traffic across the two paths.

### DHCP relay (`ip helper-address`)

A DHCPDISCOVER is a broadcast (255.255.255.255), and routers don't forward broadcasts. The helper-address on the client-facing interface turns the broadcast into a **unicast to the server**. It also fills in the **giaddr** field with the interface's IP, which the server uses to choose the right pool.

```
! R1
interface GigabitEthernet0/0
 ip helper-address 192.168.20.2
! R3
interface GigabitEthernet0/2
 ip helper-address 192.168.20.2
! R4
interface GigabitEthernet0/1
 ip helper-address 192.168.20.2
```

R2 doesn't need a helper-address because no DHCP clients are on its server segment.

### DHCP server (Services → DHCP)

| Pool | Default Gateway | Start IP | Mask |
|---|---|---|---|
| serverPool10 (LAN A) | 10.0.0.1 | 10.0.0.2 | 255.0.0.0 |
| serverPool20 (LAN B) | 60.0.0.1 | 60.0.0.5 | 255.0.0.0 |
| LAN C pool | 70.0.0.1 | 70.0.0.5 | 255.255.255.0 |
| serverPool (default, unused) | 192.168.20.0 | 192.168.20.0 | 255.255.255.0 |

![Server DHCP pools (LAN A and LAN B)](server-dhcp-pools.png)

The server matches each relay's **giaddr** (10.0.0.1, 60.0.0.1 or 70.0.0.1) to the pool in that subnet. It sends the offer back as a unicast to the giaddr, so it also needs a **route back to every client subnet**. That's why R2 has return routes to 10, 60 and 70.

## Verification

```
r4#show ip route
S    10.0.0.0/8 [1/0] via 40.0.0.1
S    20.0.0.0/8 [1/0] via 40.0.0.1
S    30.0.0.0/8 [1/0] via 50.0.0.1
C       40.0.0.0/8 is directly connected, GigabitEthernet0/0
C       50.0.0.0/8 is directly connected, GigabitEthernet0/2
C       60.0.0.0/8 is directly connected, GigabitEthernet0/1
S       70.0.0.0/24 [1/0] via 50.0.0.1
S    192.168.20.0/24 [1/0] via 40.0.0.1

r3#show ip route
S    10.0.0.0/8 [1/0] via 30.0.0.1
S    20.0.0.0/8 [1/0] via 30.0.0.1
C       30.0.0.0/8 is directly connected, GigabitEthernet0/0
S    40.0.0.0/8 [1/0] via 50.0.0.2
C       50.0.0.0/8 is directly connected, GigabitEthernet0/1
S    60.0.0.0/8 [1/0] via 50.0.0.2
C       70.0.0.0/24 is directly connected, GigabitEthernet0/2
S    192.168.20.0/24 [1/0] via 50.0.0.2
                     [1/0] via 30.0.0.1
```

- R3 and R4 have a route to every network in the lab. R3 shows two equal-cost paths to the server.
- In the original two-LAN build, PC0–PC3 were set to DHCP and all received an address, mask and gateway from the pool for their subnet. Pings between LANs and to the server (192.168.20.2) succeeded.
- LAN C (PC5) was added later. Its routing is confirmed by the tables above. No PC5 lease or ping output was captured.

## Key Takeaways

- **Relay needs routing in both directions.** The helper-address gets the request to the server, but the server's reply goes to the giaddr. Without a return route on R2, DHCP fails even though the relay is configured correctly.
- **The helper-address goes on the interface facing the clients** (where the broadcast arrives), not on the interface facing the server.
- **The server chooses the pool by giaddr.** Each pool's subnet must contain the relay interface's IP.
- **Static routes only know what you configure.** The first version of this lab had no routes on R3, so the R1–R3–R4 link carried no traffic. Every new LAN means a new route on every router that has to reach it.
- **Two static routes with the same AD = load balancing, not backup.** To make one path a backup only, give it a higher distance (a floating static route), e.g. `ip route 192.168.20.0 255.255.255.0 50.0.0.2 5`.

## Possible Improvements

- Make the R4 path on R3 a floating static route if failover is wanted rather than load balancing.
- Set a DNS server on the pools (they currently use 0.0.0.0).
- Fix or turn off the default `serverPool`: its gateway and start IP are the network address 192.168.20.0.
