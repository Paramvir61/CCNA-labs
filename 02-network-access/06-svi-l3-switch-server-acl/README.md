# SVIs, Local DHCP, Static Routing & Server VLAN ACL

**CCNA 200-301 Domains:** 2.0 Network Access (VLANs, inter-VLAN routing with SVIs) · 3.0 IP Connectivity (3.3 static and default routing) · 4.0 IP Services (4.6 DHCP) · 5.0 Security Fundamentals (5.6 ACLs)
**Tool:** Cisco Packet Tracer · **Completed:** September 20, 2026

## Objective

Build a network around two **multilayer (Layer 3) switches**:

1. Each switch routes between its own VLANs with **SVIs**, so there's no router-on-a-stick
2. Each switch hands out addresses with its own **local DHCP** pools
3. **Routed point-to-point uplinks** connect both switches to a central router, with static and default routes
4. A **web server VLAN** is protected by an extended ACL that blocks HTTP and HTTPS from VLAN 20

## Topology

![Topology](topology.png)

| Device | Role | Addressing |
| --- | --- | --- |
| Router0 (2911) | central router, static routes to every switch subnet | G0/0 192.168.10.2/30 · G0/1 192.168.20.2/30 |
| sw0 (3560-24PS, Multilayer Switch0) | SVIs for VLANs 10/20/30, local DHCP, ACL | Fa0/1 routed 192.168.10.1/30 |
| sw1 (3560-24PS, Multilayer Switch1) | SVIs for VLANs 10/20, local DHCP | Fa0/1 routed 192.168.20.1/30 |
| Web Server | static IP in VLAN 30 | 10.0.50.2/24, gateway 10.0.50.1 |

| Switch | VLAN | Subnet | SVI (gateway) | Ports | Hosts |
| --- | --- | --- | --- | --- | --- |
| sw0 | 10 | 10.0.10.0/24 | 10.0.10.1 | Fa0/2–3 | PC0, PC1 |
| sw0 | 20 | 10.0.20.0/24 | 10.0.20.1 | Fa0/4–5 | PC2, PC5 |
| sw0 | 30 (Servers) | 10.0.50.0/24 | 10.0.50.1 | Fa0/6 | Web Server |
| sw1 | 10 | 10.0.30.0/24 | 10.0.30.1 | Fa0/2–3 | PC3, PC4 |
| sw1 | 20 | 10.0.40.0/24 | 10.0.40.1 | Fa0/4–5 | PC6, Printer0 |

VLAN numbers are local to each switch here: VLAN 10 on sw0 and VLAN 10 on sw1 are **different subnets**, because the switches are joined by routed links, not trunks.

## Configuration

### 1. SVIs and inter-VLAN routing (sw0 shown)

```
ip routing
!
interface range fastEthernet 0/2 - 3
 switchport mode access
 switchport access vlan 10
interface range fastEthernet 0/4 - 5
 switchport mode access
 switchport access vlan 20
interface fastEthernet 0/6
 switchport mode access
 switchport access vlan 30
!
interface vlan 10
 ip address 10.0.10.1 255.255.255.0
interface vlan 20
 ip address 10.0.20.1 255.255.255.0
interface vlan 30
 ip address 10.0.50.1 255.255.255.0
```

- **`ip routing`** turns the switch into a router. Without it, SVIs only provide management access and don't route between VLANs.
- Each **SVI** (`interface vlan X`) is a virtual routed interface and the default gateway for its VLAN.
- An SVI comes up only when its VLAN exists and at least one port in that VLAN is up.

### 2. Routed uplinks

```
sw0:
interface fastEthernet 0/1
 no switchport
 ip address 192.168.10.1 255.255.255.252

sw1:
interface fastEthernet 0/1
 no switchport
 ip address 192.168.20.1 255.255.255.252

Router0:
interface gigabitEthernet 0/0
 ip address 192.168.10.2 255.255.255.252
interface gigabitEthernet 0/1
 ip address 192.168.20.2 255.255.255.252
```

`no switchport` turns a switch port into a **routed port** with its own IP, like a router interface. /30 subnets give exactly two usable addresses, one for each end.

### 3. Static and default routing

```
sw0:    ip route 0.0.0.0 0.0.0.0 192.168.10.2
sw1:    ip route 0.0.0.0 0.0.0.0 192.168.20.2

Router0:
ip route 10.0.10.0 255.255.255.0 192.168.10.1
ip route 10.0.20.0 255.255.255.0 192.168.10.1
ip route 10.0.50.0 255.255.255.0 192.168.10.1
ip route 10.0.30.0 255.255.255.0 192.168.20.1
ip route 10.0.40.0 255.255.255.0 192.168.20.1
```

Each switch has one way out, so a **default route** to Router0 is enough. Router0 needs a **specific route back** to every VLAN subnet behind each switch.

### 4. Local DHCP (sw0 shown)

```
ip dhcp excluded-address 10.0.10.1
ip dhcp excluded-address 10.0.20.1
ip dhcp pool vlan10
 network 10.0.10.0 255.255.255.0
 default-router 10.0.10.1
ip dhcp pool vlan20
 network 10.0.20.0 255.255.255.0
 default-router 10.0.20.1
```

The SVI sits inside each VLAN, so the switch answers DHCP broadcasts itself, with **no `ip helper-address` needed**. sw1 has matching pools for 10.0.30.0/24 and 10.0.40.0/24, with 10.0.30.1 and 10.0.40.1 excluded. VLAN 30 has no pool, because the web server is static. The server's own DHCP service is **Off**, so it can't hand out addresses by mistake.

### 5. Web server ACL

```
ip access-list extended block_http_vlan20
 10 deny tcp 10.0.20.0 0.0.0.255 host 10.0.50.2 eq www
 40 deny tcp 10.0.20.0 0.0.0.255 host 10.0.50.2 eq 443
 50 permit ip any any
!
interface vlan 20
 ip access-group block_http_vlan20 in
```

- Blocks **HTTP (80)** and **HTTPS (443)** from VLAN 20 to the web server only.
- `permit ip any any` keeps everything else working: ping, DHCP, and VLAN 20 to every other network.
- VLAN 10 is not filtered and can reach the server normally.

## Troubleshooting

The ACL was reviewed against the live `show running-config` and needed three fixes.

**1. Wrong order (from the original build).** `permit ip any any` sat above a deny, so the deny could never match: IOS stops at the first match. It was fixed by inserting the denies ahead of the permit using **sequence numbers**.

**2. Typo: port 433 instead of 443.**
```
deny tcp 10.0.20.0 0.0.0.255 host 10.0.50.2 eq 433
```
Port 433 is unrelated to HTTPS, so HTTPS was never blocked. The line was removed and re-added by sequence number, **40**, so it landed between the HTTP deny (10) and the permit (50). That's why the sequence numbers are 10, 40, 50.

**3. The ACL wasn't applied.** It existed, but no interface referenced it, and an unapplied ACL filters nothing. It was applied to the VLAN 20 SVI with `ip access-group block_http_vlan20 in`.

*Packet Tracer quirk:* on this 3560 image, `show running-config` doesn't list the `ip access-group` line under the SVI, even though the ACL is active. The **match counters** below are the proof that it's filtering.

**Also fixed:** DHCP exclusions for every SVI gateway (10.0.20.1 on sw0; 10.0.30.1 and 10.0.40.1 on sw1), so no pool offers a gateway address. sw0 was also renamed from the default `Switch`.

## Verification

`show ip access-lists` on sw0, after testing from a VLAN 20 PC:

```
Extended IP access list block_http_vlan20
    10 deny tcp 10.0.20.0 0.0.0.255 host 10.0.50.2 eq www (51 match(es))
    40 deny tcp 10.0.20.0 0.0.0.255 host 10.0.50.2 eq 443
    50 permit ip any any (14 match(es))
```

- **51 matches** on the HTTP deny: VLAN 20's web requests to the server are being dropped.
- **14 matches** on the permit: other traffic, such as pings, still passes.
- No HTTPS attempts were made yet, so line 40 has no matches.

| Test | Result |
| --- | --- |
| VLAN 10 / VLAN 20 PCs request DHCP (both switches) | ✅ get addresses from the local switch pools |
| Ping VLAN 10 → VLAN 20 on the same switch | ✅ routed locally by the SVIs |
| Ping sw0 hosts → sw1 hosts | ✅ routed through Router0's static routes |
| Ping sw1 PC → web server 10.0.50.2 | ✅ end-to-end path works |
| Ping VLAN 20 PC → web server | ✅ ICMP is allowed |
| Browse `http://10.0.50.2` from a VLAN 20 PC (PC2) | ✅ **Request Timeout**: blocked by the ACL |

## Key Takeaways

- A multilayer switch with `ip routing` and SVIs replaces router-on-a-stick, routing between VLANs at switch speed.
- `no switchport` makes a routed port: a point-to-point Layer 3 link instead of a trunk.
- Local DHCP on the switch needs no relay, because the gateway sits inside each VLAN.
- An ACL does nothing until it's applied with `ip access-group`. Check that it's applied, and check the counters.
- Use sequence numbers to insert or replace ACL lines without retyping the whole list.
- One wrong digit (433) silently breaks a rule, so `show ip access-lists` counters are the fastest way to see whether each line is doing its job.
