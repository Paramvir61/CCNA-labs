# Router-on-a-Stick with Centralized DHCP

**CCNA 200-301 Domain:** 2.0 Network Access (2.1 VLANs, 2.2 trunking) · 4.0 IP Services (4.6 DHCP relay)
**Tool:** Cisco Packet Tracer · **Date:** 2026-09-30 · **File:** [`lab.pkt`](lab.pkt)

## Objective

Route between four user VLANs with a single router interface (router-on-a-stick). Every PC gets its address from one central DHCP server through `ip helper-address`, and each VLAN is a /26 carved out of 10.0.0.0/24.

## Topology

![Topology](topology.png)

| VLAN | Subnet | Gateway (Router subinterface) | PCs | Switch |
|---|---|---|---|---|
| 1 (native) | 172.16.0.0/16 | 172.16.0.2 (G0/0.1) | DHCP Server 172.16.0.1 | sw0 |
| 10 | 10.0.0.0/26 | 10.0.0.1 (G0/0.10) | PC6, PC7 | sw0 |
| 20 | 10.0.0.64/26 | 10.0.0.65 (G0/0.20) | PC0, PC1 · PC8, PC9 | sw0 · sw1 |
| 40 | 10.0.0.128/26 | 10.0.0.129 (G0/0.40) | PC4, PC5 | sw1 |
| 30 | 10.0.0.192/26 | 10.0.0.193 (G0/0.30) | PC2, PC3 | sw1 |

Devices: 1× Cisco 2911 router, 2× 2960-24TT switches, 10 PCs, 1 Server-PT.

VLAN 20 spans both switches. PC0/PC1 sit on sw0 and PC8/PC9 on sw1, so VLAN 20 traffic between them crosses the sw0–sw1 trunk without going through the router.

## Addressing (VLSM-style /26 split)

10.0.0.0/24 is cut into four /26 blocks of 64 addresses (62 usable hosts each):

| Block | Network | Usable range | Broadcast | VLAN |
|---|---|---|---|---|
| 1 | 10.0.0.0 | .1 – .62 | .63 | 10 |
| 2 | 10.0.0.64 | .65 – .126 | .127 | 20 |
| 3 | 10.0.0.128 | .129 – .190 | .191 | 40 |
| 4 | 10.0.0.192 | .193 – .254 | .255 | 30 |

## Configuration

### Router (router-on-a-stick)

```
interface GigabitEthernet0/0
 no ip address
 no shutdown
!
interface GigabitEthernet0/0.1
 encapsulation dot1Q 1 native
 ip address 172.16.0.2 255.255.0.0
!
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 10.0.0.1 255.255.255.192
 ip helper-address 172.16.0.1
!
interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 10.0.0.65 255.255.255.192
 ip helper-address 172.16.0.1
!
interface GigabitEthernet0/0.30
 encapsulation dot1Q 30
 ip address 10.0.0.193 255.255.255.192
 ip helper-address 172.16.0.1
!
interface GigabitEthernet0/0.40
 encapsulation dot1Q 40
 ip address 10.0.0.129 255.255.255.192
 ip helper-address 172.16.0.1
```

- The physical G0/0 has no IP. Each subinterface handles one VLAN tag, and its IP is that VLAN's gateway.
- `encapsulation dot1Q 1 native` matches the switch trunk's native VLAN (1). Frames on it travel untagged, and that's where the DHCP server lives.
- The **helper-address** on each user subinterface relays DHCP broadcasts to the server at 172.16.0.1. The native subinterface doesn't need one because the server is local to it.

### Switches

```
! sw0
interface FastEthernet0/1          ! to Router G0/0
 switchport mode trunk
interface range FastEthernet0/2 - 3  ! PC0, PC1
 switchport mode access
 switchport access vlan 20
interface range FastEthernet0/5 - 6  ! PC6, PC7
 switchport mode access
 switchport access vlan 10
interface FastEthernet0/4          ! trunk
 switchport mode trunk
interface FastEthernet0/7          ! trunk
 switchport mode trunk

! sw1
interface FastEthernet0/1          ! to sw0
 switchport mode trunk
interface range FastEthernet0/2 - 3  ! PC4, PC5
 switchport mode access
 switchport access vlan 40
interface range FastEthernet0/4 - 5  ! PC2, PC3
 switchport mode access
 switchport access vlan 30
interface range FastEthernet0/6 - 7  ! PC8, PC9
 switchport mode access
 switchport access vlan 20
```

sw0 has two further trunk ports (Fa0/4 and Fa0/7): one goes to sw1 and the other to the DHCP server. The server port works as a trunk because the server's untagged frames land in native VLAN 1. An **access port in the server's VLAN** is the cleaner choice.

sw0 must also have **VLANs 30 and 40 in its VLAN database**, even though it has no access ports in them. Otherwise it drops that tagged traffic between sw1 and the router. `show vlan brief` confirms this.

### DHCP server (172.16.0.1, Services → DHCP)

![Server DHCP pools](server-dhcp-pools.png)

| Pool | Default Gateway | Start IP | Mask | Max Users |
|---|---|---|---|---|
| serverPool10 | 10.0.0.1 | 10.0.0.5 | 255.255.255.192 | 59 |
| serverPool20 | 10.0.0.65 | 10.0.0.66 | 255.255.255.192 | 59 |
| serverPool40 | 10.0.0.129 | 10.0.0.130 | 255.255.255.192 | 59 |
| serverPool30 | 10.0.0.193 | 10.0.0.194 | 255.255.255.192 | 59 |
| serverPool (default) | 172.16.0.2 | 172.16.0.5 | 255.255.0.0 | 512 |

The server reads the **giaddr** set by the relaying subinterface (10.0.0.1, .65, .129 or .193) and hands out an address from the pool in that subnet. It sends the offer back to the router, which is directly connected to every VLAN, so no static routes are needed.

## Verification

- Each PC set to DHCP leased an address, /26 mask and gateway from its VLAN's pool.
- Inter-VLAN pings (e.g. PC7 in VLAN 10 → PC4 in VLAN 40, PC6 in VLAN 10 → PC9 in VLAN 20) succeed through the router's subinterfaces.
- Useful commands: `show ip interface brief` on the router (subinterfaces up/up), `show interfaces trunk` and `show vlan brief` on both switches.

## Key Takeaways

- **One physical link, many gateways:** 802.1Q subinterfaces let a single router port route between all VLANs.
- **The native VLAN must match** on the router (`encapsulation dot1Q 1 native`) and the switch trunks, or untagged traffic ends up in the wrong VLAN.
- **One helper-address per client VLAN.** Every subinterface that has DHCP clients needs it. The server's own VLAN doesn't.
- **Pool start addresses must stay inside the subnet.** serverPool10 starts at .5 with 59 users, which would run to .63, the VLAN 10 broadcast address. Packet Tracer limits it, but the right maximum for .5–.62 is 58.
- **Transit switches need every VLAN they carry.** A VLAN missing from a switch in the middle of the trunk path silently breaks that VLAN.

## Possible Improvements

- Put the server on an access port in a dedicated server VLAN instead of a trunk port on native VLAN 1.
- Change the native VLAN to an unused VLAN on all trunks (a VLAN-hopping defense).
- Limit trunks to the VLANs in use with `switchport trunk allowed vlan 1,10,20,30,40`.
- Rename the router from the default `Router` hostname.
- Set a DNS server on the pools (they currently use 0.0.0.0).
