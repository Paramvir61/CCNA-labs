# RSTP Port Roles & Link Types

**CCNA 200-301 Domain:** 2.0 Network Access (2.5 Rapid PVST+ spanning tree)
**Tool:** Cisco Packet Tracer · **Date:** 2026-10-17 · **File:** [`lab.pkt`](lab.pkt)

> **Credit:** This lab is based on the Day 22 Lab (Rapid STP) exercise from [Jeremy's IT Lab](https://www.youtube.com/@JeremysITLab) free CCNA 200-301 course. Lecture video: [Rapid Spanning Tree Protocol, Day 22](https://www.youtube.com/watch?v=EpazNsLlPps). The topology and questions are his; the configuration, answers and write-up are my own. Lab files are available from [jeremysitlab.com](https://jeremysitlab.com/flashcards-labs).

## Objective

Work out every RSTP port role in a four-switch topology by hand, then confirm with the CLI. The lab includes two hubs, which create the RSTP **backup** port role and **shared** link type that don't appear on switch-only links.

## Topology

![Topology](topology.png)

| Switch | Bridge Priority | MAC | Rank |
|---|---|---|---|
| SW1 | 32769 | 0005.5E4E.714B | **1 — Root bridge** |
| SW3 | 32769 | 000C.8519.6EBA | 2 |
| SW2 | 32769 | 00D0.5882.4834 | 3 |
| SW4 | 32769 | 00E0.A381.AD46 | 4 |

All switches use the default priority (32768 + VLAN 1 = 32769), so the lowest MAC decides the bridge ID order.

| Link | Media | Cost |
|---|---|---|
| SW1 F0/1 – SW2 F0/1 | FastEthernet | 19 |
| SW1 F0/2 + F0/3 – Hub1 – SW3 F0/2 | Hub (shared) | 19 |
| SW2 G0/1 – SW3 G0/1 | Gigabit | 4 |
| SW2 F0/2 – SW4 F0/2 | FastEthernet | 19 |
| SW3 F0/1 – SW4 F0/1 | FastEthernet | 19 |
| SW1 F0/24 – Hub0 – PC1, PC2 | Hub (shared) | 19 |
| SW2 F0/23 PC4 · SW2 F0/24 PC5 · SW3 F0/24 PC3 · SW4 F0/24 PC6 | Access | 19 |

## Configuration

The switches have no configuration beyond hostnames and the spanning-tree mode. Every role and link type below comes from RSTP's own election and auto-detection.

```
spanning-tree mode rapid-pvst
```

## Q1 — Root bridge and its ports

SW1 has the lowest bridge ID, so it's the root.

```
SW1#show spanning-tree
  Spanning tree enabled protocol rstp
  Root ID    Priority    32769
             Address     0005.5E4E.714B
             This bridge is the root

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------
Fa0/1            Desg FWD 19        128.1    P2p
Fa0/2            Desg FWD 19        128.2    Shr
Fa0/3            Back BLK 19        128.3    Shr
Fa0/24           Desg FWD 19        128.24   Shr
```

**What's different from the rule "all ports on the root bridge are designated":** SW1 F0/3 is a **backup port** (`Back BLK`).

F0/2 and F0/3 both connect to Hub1, so each receives the BPDUs the other sends. Two ports of the same switch on one shared segment can't both be designated, so the tie goes to the lower **port ID**. Both have port priority 128, so the port number decides: **128.2 beats 128.3**. F0/3 becomes a backup for F0/2, a role that only exists on shared (hub) media.

## Q2 — Remaining port roles (worked out by hand, then confirmed)

### Root ports (lowest root cost to SW1)

| Switch | Root Port | Root Cost | Other options |
|---|---|---|---|
| SW2 | F0/1 | 19 | G0/1: 19 + 4 = 23 · F0/2: 38 + 19 = 57 |
| SW3 | F0/2 (via Hub1) | 19 | G0/1: 19 + 4 = 23 · F0/1: 38 + 19 = 57 |
| SW4 | F0/1 | 38 | F0/2: also 38. **Tie broken by the lower neighbor bridge ID:** SW3 (000C…) beats SW2 (00D0…) |

### Designated and alternate ports (per link)

On each link, the designated port is on the switch with the **lower root cost**. Bridge ID only breaks a tie.

| Link | Designated | Reason | Other End |
|---|---|---|---|
| SW1 – SW2 | SW1 F0/1 | Root bridge | SW2 F0/1 Root |
| SW1 – Hub1 – SW3 | SW1 F0/2 | Root bridge, lower port ID | SW1 F0/3 Backup · SW3 F0/2 Root |
| SW2 G0/1 – SW3 G0/1 | **SW3 G0/1** | Root costs tie (19 = 19), so the lower bridge ID wins (SW3) | SW2 G0/1 **Alternate** |
| SW2 F0/2 – SW4 F0/2 | **SW2 F0/2** | Lower root cost (19 vs 38) | SW4 F0/2 **Alternate** |
| SW3 F0/1 – SW4 F0/1 | **SW3 F0/1** | Lower root cost (19 vs 38) | SW4 F0/1 Root |
| PC / Hub0 ports | All designated | No other switch on the segment | — |

The topology labels "ND" (non-designated). In RSTP these are **alternate ports** (`Altn BLK`): discarding, but ready to take over as root port immediately if the current root port fails.

## Q3 — RSTP link types

RSTP sets the link type automatically from duplex: full duplex → point-to-point, half duplex (hub) → shared.

| Link Type | Ports | Why |
|---|---|---|
| **Point-to-point** (`P2p`) | SW1 F0/1, SW2 F0/1, F0/2, G0/1, SW3 G0/1, F0/1, SW4 F0/1, F0/2 | Switch-to-switch, full duplex. Fast proposal/agreement sync |
| **Shared** (`Shr`) | SW1 F0/2, F0/3, F0/24 · SW3 F0/2 | Connected to a hub, half duplex. Falls back to slower 802.1D-style timers |
| **Edge** | SW2 F0/23, F0/24 · SW3 F0/24 · SW4 F0/24 | End hosts only. Set with `spanning-tree portfast` |

**SW1 F0/24:** it connects to Hub0, so it's **shared**. Only PCs sit behind that hub, though, so it can also be an **edge** port. With `spanning-tree portfast` on the interface it would show as `Shr Edge`. In this lab it shows `Shr`, because portfast isn't configured.

Manual commands, if needed:

```
interface FastEthernet0/1
 spanning-tree link-type point-to-point
interface FastEthernet0/2
 spanning-tree link-type shared
interface FastEthernet0/24
 spanning-tree portfast
```

## Key Takeaways

- **Root bridge:** lowest bridge ID (priority first, then MAC). Here it's decided by MAC because every switch uses the default priority.
- **Root port:** lowest root cost. Ties go to the lowest neighbor bridge ID, then the lowest neighbor port ID.
- **Designated port:** the end of the link with the lower root cost. Bridge ID only matters when costs tie.
- **RSTP adds two roles:** **alternate** (a backup path to the root through another switch) and **backup** (a second port on the same shared segment as a designated port of the same switch).
- **Backup ports need hubs.** A modern switched network doesn't have them.
- **Link type matters for speed.** RSTP's fast transition only works on point-to-point and edge ports. Shared links converge slowly.

## Possible Improvements

- Configure `spanning-tree portfast` on all PC-facing ports (SW2 F0/23–24, SW3 F0/24, SW4 F0/24) and on SW1 F0/24, plus `spanning-tree bpduguard enable`.
- Lower SW1's priority (`spanning-tree vlan 1 root primary`) so its root role doesn't depend on having the lowest MAC.
- Replace the hubs with switches to remove the shared segments and the backup port.
