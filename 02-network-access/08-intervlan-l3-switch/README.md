# Inter-VLAN Routing with a Layer 3 Switch

**CCNA 200-301 Domain:** 2.0 Network Access (2.1 VLANs, 2.2 trunking) · 3.0 IP Connectivity (3.3 static/default routing)
**Tool:** Cisco Packet Tracer · **Date:** 2026-10-06 · **File:** [`lab.pkt`](lab.pkt)

## Objective

Route between VLANs 10, 20 and 30 on a Cisco 3560 multilayer switch using SVIs instead of a router-on-a-stick. The switch connects to an edge router over a /30 routed link and sends everything else there with a default route.

## Topology

![Topology](topology.png)

| Device | Interface | IP Address | Connects To |
|---|---|---|---|
| R1 (2901) | G0/0 | 192.168.0.193/30 | L3SW Fa0/1 |
| R1 (2901) | G0/1 | — (shutdown) | Cloud0 (not configured yet) |
| L3SW (3560-24PS) | Fa0/1 (routed) | 192.168.0.194/30 | R1 G0/0 |
| L3SW | Fa0/2 (trunk) | — | SW0 Fa0/1 |
| L3SW | Vlan10 | 10.0.0.1/26 | Gateway for VLAN 10 |
| L3SW | Vlan20 | 10.0.0.65/26 | Gateway for VLAN 20 |
| L3SW | Vlan30 | 10.0.0.129/26 | Gateway for VLAN 30 |
| SW0 (2960-24TT) | Fa0/1 (trunk) | — | L3SW Fa0/2 |

| VLAN | Subnet | Gateway | Hosts | Ports |
|---|---|---|---|---|
| 10 | 10.0.0.0/26 | 10.0.0.1 | PC0 10.0.0.2, PC1 · PC6, PC7 10.0.0.11 | SW0 Fa0/2–3 · L3SW Fa0/5–6 |
| 20 | 10.0.0.64/26 | 10.0.0.65 | PC2 10.0.0.66, PC3 10.0.0.67 | SW0 Fa0/4–5 |
| 30 | 10.0.0.128/26 | 10.0.0.129 | PC4 10.0.0.130, PC5 | L3SW Fa0/3–4 |
| Router link | 192.168.0.192/30 | — | .193 R1, .194 L3SW | L3SW Fa0/1 |

VLAN 10 spans both switches. The /30 has exactly two usable addresses: .192 is the network address and .195 the broadcast.

## Configuration

### L3SW (3560)

```
hostname L3SW
ip routing
!
interface FastEthernet0/1
 no switchport
 ip address 192.168.0.194 255.255.255.252
!
interface FastEthernet0/2
 switchport trunk encapsulation dot1q
 switchport mode trunk
!
interface range FastEthernet0/3 - 4
 switchport mode access
 switchport access vlan 30
interface range FastEthernet0/5 - 6
 switchport mode access
 switchport access vlan 10
!
interface Vlan10
 ip address 10.0.0.1 255.255.255.192
interface Vlan20
 ip address 10.0.0.65 255.255.255.192
interface Vlan30
 ip address 10.0.0.129 255.255.255.192
!
ip route 0.0.0.0 0.0.0.0 192.168.0.193
```

- `ip routing` turns the switch into a router. Without it, SVIs work only as management IPs.
- `no switchport` turns Fa0/1 into a **routed port** that can hold an IP, like a router interface.
- The default route sends anything that isn't a local VLAN to the router.

### SW0 (2960)

```
hostname SW0
interface FastEthernet0/1
 switchport mode trunk
interface range FastEthernet0/2 - 3
 switchport mode access
 switchport access vlan 10
interface range FastEthernet0/4 - 5
 switchport mode access
 switchport access vlan 20
```

### R1 (2901)

```
hostname R1
interface GigabitEthernet0/0
 ip address 192.168.0.193 255.255.255.252
!
ip route 10.0.0.0 255.255.255.0 192.168.0.194
```

One summary route (10.0.0.0/24) covers all three /26 VLANs.

## The trunk was negotiated, then configured

At first, L3SW **Fa0/2 had no configuration**. The trunk to the 2960 still came up through **DTP**: the 2960 end was `switchport mode trunk` (it sends DTP) and the 3560 defaulted to `dynamic auto` (it answers), so the link negotiated to a trunk. That works, but it depends on defaults. Fa0/2 is now set explicitly. On a 3560 the encapsulation must be set first, because the switch supports ISL as well as 802.1Q:

```
interface FastEthernet0/2
 switchport trunk encapsulation dot1q
 switchport mode trunk
```

## Verification

Pings from PC6 (VLAN 10):

| Destination | Result | What it proves |
|---|---|---|
| 10.0.0.66 (PC2, VLAN 20) | 3/4 replies, TTL 127 | Inter-VLAN routing through the 3560 works. The first loss is ARP. |
| 192.168.0.194 (L3SW Fa0/1) | 4/4 replies, TTL 255 | The routed port is up. The switch itself replies. |
| 192.168.0.193 (R1 G0/0) | 4/4 replies, TTL 254 | Traffic reaches the router and the reply finds its way back (one routed hop). |

On L3SW, `show ip route` lists the three VLAN subnets and the /30 as connected (C), plus the default route (S*) via 192.168.0.193.

## Troubleshooting

| Issue | Cause | Fix |
|---|---|---|
| L3SW Fa0/2 had no trunk configuration | The trunk only worked through DTP negotiation (`dynamic auto` on the 3560) | `switchport trunk encapsulation dot1q` + `switchport mode trunk` |
| The uplink's IP didn't show under `show interfaces fa0/1` | A switchport can't hold an IP address | `no switchport`, then the IP. Checked with `show ip interface brief` |
| PCs couldn't reach the router at first | The switch's default route only covers the outbound direction. The router had no path back to 10.0.0.0/24 | Return route on R1: `ip route 10.0.0.0 255.255.255.0 192.168.0.194` |

## Key Takeaways

- **A Layer 3 switch routes between VLANs with SVIs** once `ip routing` is on, with no router-on-a-stick and no trunk bottleneck to a router.
- **An SVI only comes up if its VLAN exists** and has at least one active port (access or trunk) in that VLAN. VLAN 20 has no access ports on L3SW, so its SVI relies on the trunk.
- **A link to a router should be a routed port.** Native VLAN only applies to trunks, so it plays no part on this link.
- **Routing has to work in both directions.** The default route on the switch sends traffic out, but the router still needs a route back.
- **TTL tells you how many routers were crossed.** PCs start at 128 (127 after one hop), and IOS devices at 255 (254 after one hop).

## Possible Improvements

- Limit the trunk to VLANs 10, 20 and 30 and add `switchport nonegotiate` to turn off DTP.
- Configure G0/1 toward Cloud0 with NAT and a default route, so the VLANs can reach an outside network.
- Add DHCP pools for each VLAN (see the [SVI + Local DHCP lab](../06-svi-l3-switch-server-acl/)).
