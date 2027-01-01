# EtherChannel: LACP, PAgP, Layer 3 & Load-Balancing

**CCNA 200-301 Domain:** 2.0 Network Access (2.4 EtherChannel, LACP) · 3.0 IP Connectivity (3.3 static routing)
**Tool:** Cisco Packet Tracer · **Date:** 2026-10-18 · **File:** [`lab.pkt`](lab.pkt)

> **Credit:** This lab is based on the Day 23 Lab (Configuring EtherChannel) exercise from [Jeremy's IT Lab](https://www.youtube.com/@JeremysITLab) free CCNA 200-301 course. Lecture video: [EtherChannel, Day 23](https://www.youtube.com/watch?v=xuo69Joy_Nc). The topology and questions are his; the configuration, answers and write-up are my own. Lab files are available from [jeremysitlab.com](https://jeremysitlab.com/flashcards-labs).

## Objective

Build three EtherChannels, one of each kind: a Layer 2 LACP trunk, a Layer 2 PAgP trunk and a Layer 3 static channel between two distribution switches. Route between the two LANs over the Layer 3 channel, and change the load-balancing method from the default to source/destination IP.

## Topology

![Topology](topology.png)

| Device | Model | Role |
|---|---|---|
| ASW1 | 2960-24TT | Access switch, LAN 172.16.1.0/24 (PC1 .1, PC2 .2) |
| ASW2 | 2960-24TT | Access switch, LAN 172.16.2.0/24 (SRV1 .1) |
| DSW1 | 3650-24PS | Distribution / L3 switch, VLAN 1 SVI 172.16.1.254 |
| DSW2 | 3650-24PS | Distribution / L3 switch, VLAN 1 SVI 172.16.2.254 |

| EtherChannel | Between | Ports | Protocol / Mode | Type |
|---|---|---|---|---|
| Po1 | ASW1 ↔ DSW1 | G0/1–2 ↔ G1/0/3–4 | **LACP**: active ↔ passive | Layer 2 trunk |
| Po1 | ASW2 ↔ DSW2 | G0/1–2 ↔ G1/0/3–4 | **PAgP**: auto ↔ desirable | Layer 2 trunk |
| Po2 | DSW1 ↔ DSW2 | G1/0/1–2 ↔ G1/0/1–2 | **Static**: on ↔ on | Layer 3, 10.0.0.0/30 (.1 / .2) |

End host and SVI addresses were pre-configured.

## Configuration

### Q1 — Layer 2 EtherChannel with LACP (ASW1 ↔ DSW1)

```
! ASW1
interface range GigabitEthernet0/1 - 2
 switchport mode trunk
 channel-group 1 mode active

! DSW1
interface range GigabitEthernet1/0/3 - 4
 switchport mode trunk
 channel-group 1 mode passive
interface Port-channel1
 switchport mode trunk
```

LACP **active** starts the negotiation and **passive** only responds, so active + passive forms a channel. Passive + passive would not.

### Q2 — Layer 2 EtherChannel with PAgP (ASW2 ↔ DSW2)

```
! ASW2
interface range GigabitEthernet0/1 - 2
 switchport mode trunk
 channel-group 1 mode auto

! DSW2
interface range GigabitEthernet1/0/3 - 4
 switchport mode trunk
 channel-group 1 mode desirable
interface Port-channel1
 switchport mode trunk
```

PAgP **desirable** starts the negotiation and **auto** only responds. Desirable + auto forms a channel. Auto + auto would not.

### Q3 — Layer 3 static EtherChannel (DSW1 ↔ DSW2)

```
! DSW1
ip routing
interface range GigabitEthernet1/0/1 - 2
 no switchport
 channel-group 2 mode on
interface Port-channel2
 no switchport
 ip address 10.0.0.1 255.255.255.252

! DSW2
ip routing
interface range GigabitEthernet1/0/1 - 2
 no switchport
 channel-group 2 mode on
interface Port-channel2
 no switchport
 ip address 10.0.0.2 255.255.255.252
```

- `no switchport` goes on the member ports **before** `channel-group`, so the port-channel is created as a routed (Layer 3) interface. The IP address goes on the **Port-channel**, not the member ports.
- `mode on` forces the channel without any negotiation protocol, so both ends must be `on`. `on` paired with an LACP or PAgP mode never forms a channel.

```
DSW1#show etherchannel summary
Po2(RU)    -    Gig1/0/1(P) Gig1/0/2(P)
```

`R` = Layer 3 (routed), `U` = in use, `P` = port bundled in the channel.

### Q4 — Routing between the LANs

```
! DSW1
ip route 172.16.2.0 255.255.255.0 10.0.0.2
! DSW2
ip route 172.16.1.0 255.255.255.0 10.0.0.1
```

Each distribution switch points the remote LAN at the other's Po2 address. The PCs use their local SVI (.254) as the gateway.

### Q5 — Default load-balancing method

```
DSW1#show etherchannel load-balance
EtherChannel Load-Balancing Configuration:
        src-mac
  IPv4: Source MAC address
```

The default on these switches is **src-mac**, so every frame from one host takes the same link. With only a few hosts, or with all traffic routed through one gateway MAC, the load can end up very uneven.

### Q6 — Load-balance on source and destination IP

```
! all four switches (global config)
port-channel load-balance src-dst-ip
```

```
DSW1#show etherchannel load-balance
EtherChannel Load-Balancing Configuration:
        src-dst-ip
  IPv4: Source XOR Destination IP address
```

Load-balancing is a **per-switch, global** setting. It only affects how *that* switch picks an outgoing link, so each switch needs it. The two ends of a channel don't have to match.

## EtherChannel Mode Reference

| Protocol | Modes | Forms a channel with |
|---|---|---|
| LACP (IEEE 802.3ad, open standard) | active / passive | active–active, active–passive |
| PAgP (Cisco proprietary) | desirable / auto | desirable–desirable, desirable–auto |
| Static | on | on–on only |

## Key Takeaways

- **One side has to start the negotiation:** active (LACP) or desirable (PAgP). Two "listening" modes (passive–passive, auto–auto) never bundle.
- **Static `on` doesn't negotiate.** Use it only when both ends are known to match, because a misconfiguration can cause loops instead of failing safe.
- **Layer 3 EtherChannel:** `no switchport` on the members, and the IP on the port-channel. The routed link also puts DSW1 and DSW2 in separate Layer 2 (STP) domains.
- **Load-balancing is per switch** and is set globally with `port-channel load-balance`. A flow always stays on one link. EtherChannel never splits a single flow across links.
- **Typing a command at the wrong prompt** (`#` instead of `(config)#`) fails without any warning. `show etherchannel load-balance` showed the change hadn't taken effect until it was re-entered in global config.

## Possible Improvements

- Set `switchport nonegotiate` and an explicit allowed-VLAN list on the trunk port-channels.
- Use LACP on all channels in a multi-vendor network, since PAgP is Cisco-only.
- Replace the static routes with OSPF on Po2 so new subnets are learned automatically.
