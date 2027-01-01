# CCNA 200-301 Labs

Hands-on Cisco Packet Tracer labs completed while preparing for the **Cisco CCNA 200-301** exam, organized by exam domain. Each lab folder contains a README (objective, topology, addressing, configuration, verification, takeaways), a topology image, and the `.pkt` file.

**Author:** Paramvir · **Tool:** Cisco Packet Tracer · **Progress:** 30 of 49 labs documented

## 2.0 Network Access

| # | Lab | Topics | Completed |
| --- | --- | --- | --- |
| 01 | [EtherChannel (LACP)](02-network-access/01-etherchannel/) | LACP active/passive, port-channel, STP and bundling | 2026-08-15 |
| 02 | [VLANs, ROAS, DHCP Relay & ACL](02-network-access/02-vlan-roas-dhcp-acl/) | 802.1Q trunks, router-on-a-stick, ip helper-address, inter-VLAN ACL | 2026-08-16 |
| 03 | [STP Port Election, PortFast & BPDU Guard](02-network-access/03-stp-port-election/) | Root bridge, root/designated/blocked ports, tie-breakers, PortFast, BPDU guard | 2026-09-02 |
| 04 | [Wireless AP Setup (SOHO)](02-network-access/04-wireless-ap-soho/) | WPA2-Personal, SOHO router roles, NAT, EIGRP ISP, DNS test | 2026-09-04 |
| 05 | [Wireless LAN Controller (WLC)](02-network-access/05-wlc-lightweight-aps/) | WLC-3504, 4 lightweight APs, CAPWAP, WPA2-PSK WLANs, AP failover | 2026-09-06 |
| 06 | [SVIs, Local DHCP, Static Routing & Server ACL](02-network-access/06-svi-l3-switch-server-acl/) | Multilayer switches, ip routing, routed ports, local DHCP, ACL troubleshooting | 2026-09-20 |
| 07 | [Router-on-a-Stick with Central DHCP](02-network-access/07-roas-central-dhcp/) | 4 VLANs on /26 subnets, 802.1Q subinterfaces, native VLAN, ip helper-address to one server | 2026-09-30 |
| 08 | [Inter-VLAN Routing with a Layer 3 Switch](02-network-access/08-intervlan-l3-switch/) | 3560 SVIs, ip routing, routed port, /30 uplink, default and summary routes, DTP | 2026-10-06 |
| 09 | [RSTP Port Roles & Link Types](02-network-access/09-rstp-port-roles/) | Rapid PVST+, root/designated/alternate/backup roles, cost and bridge-ID tie-breaks, P2p/shared/edge | 2026-10-17 |
| 10 | [EtherChannel: LACP, PAgP, Layer 3 & Load-Balancing](02-network-access/10-etherchannel-l3-load-balance/) | LACP/PAgP/static modes, L2 trunk and L3 routed channels, static routes, src-dst-ip load-balance | 2026-10-18 |

## 3.0 IP Connectivity

| # | Lab | Topics | Completed |
| --- | --- | --- | --- |
| 01 | [RIP Configuration](03-ip-connectivity/01-rip-configuration/) | RIPv1, hop count, 3-router chain, DHCP per LAN | 2026-06-28 |
| 02 | [EIGRP Configuration](03-ip-connectivity/02-eigrp-configuration/) | EIGRP AS 1, diamond topology, equal-cost load balancing, FD/RD | 2026-07-04 |
| 03 | [HSRP](03-ip-connectivity/03-hsrp/) | Virtual gateway, active/standby election, failover | 2026-08-06 |
| 04 | [OSPF Multi-Area](03-ip-connectivity/04-ospf-multi-area/) | Areas 0/1/2, ABRs, router IDs, neighbor states, DR/BDR | 2026-08-11 |
| 05 | [Static Routing](03-ip-connectivity/05-static-routing/) | Next-hop static routes, 3 sites, default route alternative | 2026-08-13 |
| 06 | [Static Routing & DHCP Relay](03-ip-connectivity/06-static-routing-dhcp-relay/) | 4-router ring, 3 LANs, full static routing, ECMP, central DHCP via ip helper-address | 2026-09-21 |

## 4.0 IP Services

| # | Lab | Topics | Completed |
| --- | --- | --- | --- |
| 01 | [DHCP on a Router](04-ip-services/01-dhcp-on-router/) | DHCP pool, excluded addresses | 2026-06-27 |
| 02 | [DHCP on a Server](04-ip-services/02-dhcp-on-server/) | Server-based DHCP, /28 subnetting | 2026-06-27 |
| 03 | [Static NAT](04-ip-services/03-static-nat/) | One-to-one NAT, inside/outside interfaces, default routes | 2026-07-08 |
| 04 | [Dynamic NAT](04-ip-services/04-dynamic-nat/) | NAT pool, ACL, dynamic translations, NAT statistics | 2026-07-09 |
| 05 | [PAT (NAT Overload)](04-ip-services/05-pat/) | Overload, port-based translation, NAT types compared | 2026-07-09 |
| 06 | [NTP & Syslog](04-ip-services/06-ntp-syslog/) | NTP client, central syslog, severity levels, timestamps | 2026-07-12 |
| 07 | [NTP Server on a Router](04-ip-services/07-ntp-server-router/) | ntp master, stratum, NTP authentication, serve-only ACL, Packet Tracer limits | 2026-08-11 |

## 5.0 Security Fundamentals

| # | Lab | Topics | Completed |
| --- | --- | --- | --- |
| 01 | [Console, Enable & SSH Password Security](05-security-fundamentals/01-console-enable-ssh-passwords/) | Console/enable passwords, type 7 encryption, SSH, local users | 2026-06-27 |
| 02 | [SSH Remote Access on a Router](05-security-fundamentals/02-ssh-remote-access/) | RSA keys, local users, VTY SSH-only access | 2026-06-27 |
| 03 | [Telnet Remote Access on a Router](05-security-fundamentals/03-telnet-remote-access/) | VTY lines, login vs no login, Telnet vs SSH | 2026-06-28 |
| 04 | [Standard ACL](05-security-fundamentals/04-standard-acl/) | Numbered ACL, implicit deny, ACL placement | 2026-07-11 |
| 05 | [Extended ACL](05-security-fundamentals/05-extended-acl/) | Protocol/port filtering, DHCP blocked by implicit deny (troubleshooting) | 2026-07-12 |
| 06 | [DHCP Snooping](05-security-fundamentals/06-dhcp-snooping/) | Trusted/untrusted ports, rogue DHCP protection | 2026-08-11 |
| 07 | [Port Security](05-security-fundamentals/07-port-security/) | Sticky MACs, maximum, violation modes, err-disabled recovery | 2026-08-21 |

## How to open the labs

Install [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer) (free with a Cisco Networking Academy account), then open `lab.pkt` in any lab folder.

## Credits

Some labs are based on exercises from [Jeremy's IT Lab](https://www.youtube.com/@JeremysITLab) free CCNA 200-301 course, credited in each lab's README. All configurations, answers and write-ups are my own.
