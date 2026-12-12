# Wireless LAN Controller (WLC) with Lightweight APs

**CCNA 200-301 Domains:** 2.0 Network Access (2.6 Cisco wireless architectures and AP modes; 2.7 WLAN component connections; 2.8 AP and WLC management access; 2.9 WLC GUI configuration) · 5.0 Security Fundamentals (5.9 WPA2 PSK)
**Tool:** Cisco Packet Tracer · **Completed:** September 6, 2026

## Objective

Build a controller-based wireless network. Four lightweight access points (LAPs) join a WLC-3504 over **CAPWAP**, the controller pushes two WPA2-PSK WLANs to all of them, and wireless clients roam between APs when one fails.

## Topology

![Topology](topology.png)

| Device | Role | Address |
| --- | --- | --- |
| WLC-3504 (Wireless LAN Controller0) | controller: manages every LAP and WLAN | management interface **10.0.0.3/24** (via Gi1) |
| 2960-24TT (Switch0) | connects the WLC, server, LAPs and laptop | — |
| DHCP Server (Server0) | leases addresses on 10.0.0.0/24 | **10.0.0.2/24**, gateway 10.0.0.1 |
| Laptop0 | wired management PC, opens the WLC GUI | 10.0.0.6/24 (DHCP) |
| Light Weight Access Point0–3 (LAP-PT) | radios, managed by the WLC | DHCP |
| Tablet PC0, Tablet PC1, Smartphone0 | wireless clients | DHCP |

Everything sits in one flat subnet, **10.0.0.0/24**. The server's DHCP pool starts at **10.0.0.5**, keeping .1–.4 free for infrastructure: .2 server, .3 WLC, and .1 for a future gateway.

## Autonomous vs Lightweight APs

| | Autonomous AP | Lightweight AP + WLC |
| --- | --- | --- |
| Configuration | each AP configured on its own | configured once, centrally on the WLC |
| SSIDs and security | set per AP | pushed to every AP by the controller |
| Roaming, RF tuning | limited | coordinated by the WLC |
| Scales to | a few APs | hundreds of APs |

With lightweight APs the work is split (**split-MAC**): the AP handles real-time radio work (beacons, acknowledgements, encryption), and the WLC handles management, security, roaming and RF decisions.

### CAPWAP

Each LAP builds a **CAPWAP** tunnel to the controller:

- **UDP 5246:** control channel, always encrypted with DTLS
- **UDP 5247:** data channel; in **local mode**, client traffic is tunnelled to the WLC

**How the LAPs find the WLC here:** a LAP boots, gets an IP address from DHCP, then sends a CAPWAP discovery **broadcast**. The WLC is in the same subnet, so it hears the broadcast and the APs join. When the WLC is on a different subnet, the AP needs **DHCP option 43** or a DNS entry (`CISCO-CAPWAP-CONTROLLER`) to find it.

## Configuration

### WLC interfaces

| Interface | State | Address |
| --- | --- | --- |
| GigabitEthernet1 | **Up** (uplink to Switch0) | — |
| GigabitEthernet2–5 | down (unused) | — |
| management | **Up** | **10.0.0.3/24** |

The **management interface** is the WLC's own IP address: the APs join it over CAPWAP, and administrators reach its GUI at `https://10.0.0.3`.

### WLANs (WLC GUI → WLANs)

| WLAN ID | Profile name | SSID | Admin status | Security |
| --- | --- | --- | --- | --- |
| 1 | network 1 | network 1 | Enabled | WPA2, Auth (PSK) |
| 2 | network 2 | network 2 | Enabled | WPA2, Auth (PSK) |

Each WLAN is created once on the controller and broadcast by all four LAPs.

### DHCP server

The pool on Server0 starts at **10.0.0.5**, with gateway 10.0.0.1.

## Verification

- **CAPWAP:** every LAP shows *Connected to 10.0.0.3*, so all four discovered and joined the controller.
- **Management access:** Laptop0 (10.0.0.6, from DHCP) opened the WLC GUI at `https://10.0.0.3`, which shows both WLANs enabled.
- **DHCP:** Laptop0's 10.0.0.6 lease comes from the pool starting at .5.
- **WLAN coverage:** both SSIDs are broadcast by all four LAPs.

### Failover test

One LAP was powered down in Packet Tracer. A client associated with it **re-associated to a neighbouring LAP automatically**, with no manual change. Every AP broadcasts the same SSIDs and security settings from the same controller, so to the client the APs look like one network.

## Review Notes

- **The dashed WLC–switch link is a crossover cable, not a trunk.** In Packet Tracer, a dashed line means the cable type is crossover; it says nothing about the switchport mode. Here the WLC management traffic is untagged in the flat 10.0.0.0/24 network, so an access port is enough. In production, the WLC uplink is usually an **802.1Q trunk** (often a LAG), because each WLAN maps to its own VLAN.
- **Both WLANs land in the same subnet.** With only the management interface, both SSIDs put clients into 10.0.0.0/24, so "network 1" and "network 2" are not separated. Real separation means creating a **dynamic interface** per WLAN on the WLC (for example VLAN 20 for staff, VLAN 30 for guests), each mapped to its own VLAN and subnet, with a trunk to the switch.
- **There is no router.** The gateway 10.0.0.1 is reserved but nothing uses it, so wireless clients can only reach devices inside 10.0.0.0/24. That's fine for this lab; internet or inter-VLAN access would need a router or Layer 3 switch at .1.

## Key Takeaways

- A WLC configures many lightweight APs centrally; the APs just carry out its instructions.
- CAPWAP (UDP 5246/5247) links each AP to the controller. Same-subnet discovery uses broadcast; otherwise use DHCP option 43 or DNS.
- The management interface is the WLC's address for both the APs and the admin GUI.
- WLANs map to interfaces and VLANs on the WLC, which is how controller-based networks separate staff, guest and IoT traffic.
- Same SSID on many APs gives clients seamless roaming and AP failover.
