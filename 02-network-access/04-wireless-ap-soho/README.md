# Wireless Access Point Setup (SOHO)

**CCNA 200-301 Domains:** 1.0 Network Fundamentals (1.11 Describe wireless principles) · 5.0 Security Fundamentals (5.9 Configure WLAN using WPA2 PSK in the GUI) · 3.0 IP Connectivity (EIGRP between ISP routers)
**Tool:** Cisco Packet Tracer · **Completed:** September 4, 2026

## Objective

Build a small-office/home-office (SOHO) wireless network on a home wireless router. Secure it with WPA2-Personal, and prove that wireless clients can reach a DNS server and a web server across a simulated ISP network, including resolving a domain name (`google.com`).

## Topology

![Topology](topology.png)

| Segment | Devices | Purpose |
| --- | --- | --- |
| SOHO network | HomeRouter-PT-AC (Wireless Router0), Laptop0, Laptop1, Tablet PC0, Tablet PC1 | wireless LAN for the clients |
| ISP network | ISP-R0 (Router0, 2901), ISP-R1 (Router1, 2911) | transit between the SOHO and public services |
| Public network | DNS Server, Web Server | hosted services |

### Addressing

| Device | Interface | IP address | Connects to |
| --- | --- | --- | --- |
| HomeRouter-PT-AC | Internet (WAN) | 11.0.0.2/24 | ISP-R0 |
| HomeRouter-PT-AC | LAN | 192.168.0.1/24 | wireless clients (their gateway) |
| ISP-R0 (2901) | G0/1 | 11.0.0.1/24 | HomeRouter WAN |
| ISP-R0 | G0/0 | 10.0.10.1/24 | ISP-R1 |
| ISP-R1 (2911) | G0/0 | 10.0.10.2/24 | ISP-R0 |
| ISP-R1 | G0/1 | 20.0.0.1/24 | DNS Server |
| ISP-R1 | G0/2 | 192.168.10.1/24 | Web Server |
| DNS Server | NIC | 20.0.0.2/24, gw 20.0.0.1 | — |
| Web Server | NIC | 192.168.10.2/24, gw 192.168.10.1, DNS 20.0.0.2 | — |

### Wireless clients

| Client | IP address | Gateway | DNS | Data rate | Signal |
| --- | --- | --- | --- | --- | --- |
| Laptop0 | 192.168.0.104/24 | 192.168.0.1 | 20.0.0.2 | 300 Mbps | 88% |
| Laptop1 | 192.168.0.102/24 | 192.168.0.1 | 20.0.0.2 | 1300 Mbps | 98% |
| Tablet PC0 | 192.168.0.105/24 | 192.168.0.1 | 20.0.0.2 | — | — |
| Tablet PC1 | 192.168.0.103/24 | 192.168.0.1 | 20.0.0.2 | — | — |

All four clients are set to **DHCP** on their Wireless0 interface and get their addresses from the home router's built-in DHCP server, which hands out 192.168.0.100 upward by default. That's why the clients sit at .102–.105. The different data rates come from the different wireless standards and bands each laptop connected on.

**Path:** wireless client → HomeRouter (192.168.0.1 / 11.0.0.2) → ISP-R0 (11.0.0.1 / 10.0.10.1) → ISP-R1 (10.0.10.2) → DNS Server (20.0.0.2) or Web Server (192.168.10.2)

## How a SOHO Wireless Router Works

A home "wireless router" is several devices in one box:

| Role | What it does here |
| --- | --- |
| **Access point** | radios that clients associate with, using SSIDs and WPA2 |
| **Switch** | joins wireless and wired LAN clients in 192.168.0.0/24 |
| **Router** | routes between the LAN (192.168.0.1) and the WAN (11.0.0.2) |
| **DHCP server** | gives the clients their IP, gateway and DNS settings |
| **NAT/PAT** | translates every client to the single WAN address, 11.0.0.2 |

Because of NAT, the ISP routers never see 192.168.0.x addresses. They only need a route back to **11.0.0.0/24**, just as a real ISP never sees your home network.

## Wireless Security

| SSID | Security |
| --- | --- |
| Network1 | WPA2-Personal |
| Network2 | WPA2-Personal |
| Network3 | WPA2-Personal |

- **WPA2-Personal (PSK):** everyone uses the same pre-shared key (passphrase), and traffic is encrypted with **AES (CCMP)**. It's the standard choice for homes and small offices.
- **WPA2-Enterprise** replaces the shared key with individual logins checked by a RADIUS server (802.1X), so one leaked password doesn't expose the whole network.
- **WPA3** adds SAE (stronger protection for the PSK against offline guessing) and is the newer standard where devices support it.

The HomeRouter-PT-AC has three radios: one 2.4 GHz and two 5 GHz. The three SSIDs are one per radio. All three bridge onto the same 192.168.0.0/24 LAN, so they **don't separate traffic** from each other. A true guest or IoT network needs its own VLAN or subnet.

## ISP Routing: EIGRP AS 101

ISP-R0 and ISP-R1 exchange routes with **EIGRP AS 101** over the 10.0.10.0/24 link, so neither needs static routes.

`show ip route` on ISP-R0, the routes learned from ISP-R1:

```
D    20.0.0.0/24 [90/28416] via 10.0.10.2, GigabitEthernet0/0
D    192.168.10.0/24 [90/28416] via 10.0.10.2, GigabitEthernet0/0
```

`show ip eigrp neighbors` on ISP-R0:

```
IP-EIGRP neighbors for process 101
H   Address        Interface   Hold  Uptime      SRTT(ms)  RTO   Q  Seq
0   10.0.10.2      Gig0/0      13    02:00:55    40        1000  0  16
```

`show ip eigrp topology` on ISP-R1:

```
IP-EIGRP Topology Table for AS 101/ID(192.168.10.1)

P 10.0.10.0/24, 1 successors, FD is 2816
        via Connected, GigabitEthernet0/0
P 11.0.0.0/24, 1 successors, FD is 3072
        via 10.0.10.1 (3072/2816), GigabitEthernet0/0
P 20.0.0.0/24, 1 successors, FD is 28160
        via Connected, GigabitEthernet0/1
P 192.168.10.0/24, 1 successors, FD is 28160
        via Connected, GigabitEthernet0/2
```

- `D` = learned by EIGRP. `[90/28416]` = AD 90, metric 28416.
- ISP-R1 learned **11.0.0.0/24** from ISP-R0. That route is what lets replies get back to the home router's WAN address.
- Every route is `P` (passive): EIGRP has converged.
- Router ID 192.168.10.1 is ISP-R1's highest interface IP, picked automatically.

## Verification

### From Laptop0

First round (the very first pings to each destination):

```
ping 20.0.0.2     → Sent = 4, Received = 2, Lost = 2 (50% loss)
ping google.com   → Sent = 4, Received = 3, Lost = 1 (25% loss)
```

The first requests timed out while each hop resolved the next one's MAC address with **ARP**. That's normal on first contact.

Second round:

```
C:\>ping google.com
Pinging 192.168.10.2 with 32 bytes of data:
Reply from 192.168.10.2: bytes=32 time=6ms TTL=125
Reply from 192.168.10.2: bytes=32 time=29ms TTL=125
Reply from 192.168.10.2: bytes=32 time=13ms TTL=125
Reply from 192.168.10.2: bytes=32 time=13ms TTL=125
Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)

C:\>ping 20.0.0.2
Reply from 20.0.0.2: bytes=32 time=17ms TTL=125
Reply from 20.0.0.2: bytes=32 time=8ms TTL=125
Reply from 20.0.0.2: bytes=32 time=39ms TTL=125
Reply from 20.0.0.2: bytes=32 time=14ms TTL=125
Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```

- **`ping google.com` → 192.168.10.2:** the DNS server resolved the name to the web server's address, so DNS works end to end.
- **TTL=125:** the servers reply with TTL 128, and three routers on the way back (ISP-R1, ISP-R0, HomeRouter) each subtract 1.
- **0% loss** on the second round: the whole wireless → NAT → EIGRP → server path is working.

## Key Takeaways

- A SOHO wireless router combines an AP, switch, router, DHCP server and NAT in one device.
- WPA2-Personal (PSK with AES) secures a small WLAN. Enterprise and WPA3 are the stronger options.
- Multiple SSIDs on the same LAN don't isolate traffic. Separation needs separate VLANs or subnets.
- NAT means the ISP only routes to the WAN address. EIGRP carries that route between the ISP routers.
- Losing the first pings on a new path is usually ARP, not a fault. Confirm with a second round.
