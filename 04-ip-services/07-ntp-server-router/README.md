# NTP Server on a Router (Authentication & Stratum)

**CCNA 200-301 Domain:** 4.0 IP Services (4.2 NTP client/server mode) · 5.0 Security Fundamentals (device hardening)
**Tool:** Cisco Packet Tracer · **Date:** 2026-08-11 · **File:** [`lab.pkt`](lab.pkt)

## Objective

Make a router the network's NTP server with the following settings:

- NTP authentication enabled
- NTP packets sourced from Loopback0
- Advertised as stratum 2
- Time served only to one permitted client, 209.165.200.225

## Topology

![Topology](topology.png)

| Device | Interface | IP Address |
|---|---|---|
| R1 (2911) | G0/0 | 209.165.200.1/24 |
| R1 | Loopback0 | 10.1.1.1/32 |
| PC0 | NIC | 209.165.200.225/24, GW 209.165.200.1 |
| PC1 | NIC | 209.165.200.226/24, GW 209.165.200.1 |

R1 connects to both PCs through Switch0 (2960-24TT).

## Configuration

```
hostname R1
!
interface Loopback0
 ip address 10.1.1.1 255.255.255.255
!
interface GigabitEthernet0/0
 ip address 209.165.200.1 255.255.255.0
 no shutdown
!
ntp authentication-key 2 md5 <key>
ntp authenticate
ntp trusted-key 2
ntp master 2
!
access-list 10 permit host 209.165.200.225
```

| Command | What it does |
|---|---|
| `ntp master 2` | Makes the router an authoritative NTP server that uses its own clock and advertises **stratum 2** |
| `ntp authentication-key 2 md5 <key>` | Defines key 2. The `show run` output shows it encrypted (`7`) |
| `ntp authenticate` | Turns on NTP authentication |
| `ntp trusted-key 2` | Marks key 2 as trusted for authenticating NTP peers |

## Verification

```
R1#show ntp status
Clock is synchronized, stratum 2, reference is 127.127.1.1
nominal freq is 250.0000 Hz, actual freq is 249.9990 Hz, precision is 2**24
reference time is AF1ED2DE.00000398 (0:14:22.920 UTC Mon Mar 1 1993)
clock offset is 0.00 msec, root delay is 0.00  msec
root dispersion is 0.00 msec, peer dispersion is 0.12 msec.
loopfilter state is 'CTRL' (Normal Controlled Loop), drift is - 0.000001193 s/s
system poll interval is 5, last update was 2 sec ago.
```

- **Stratum 2** matches `ntp master 2`.
- **Reference 127.127.1.1** is the router's own internal clock. That's how `ntp master` appears: the router trusts itself as the time source.
- **Clock is synchronized**, so the router is ready to serve time.

## Goals vs. Result

| Goal | Result |
|---|---|
| R1 as an NTP server | ✅ `ntp master 2` |
| NTP authentication enabled | ✅ `authentication-key`, `authenticate`, `trusted-key` |
| Stratum 2 | ✅ Confirmed in `show ntp status` |
| Source NTP from Loopback0 | ⚠️ Not supported in Packet Tracer (`ntp source` is rejected) |
| Serve only 209.165.200.225 | ⚠️ ACL 10 permits the client (fixed from a **.255** typo), but `ntp access-group` isn't supported in Packet Tracer, so it can't be applied |

### Real-IOS commands for the two missing goals

```
ntp source Loopback0
ntp access-group serve-only 10
```

- `ntp source Loopback0` uses the loopback's IP (10.1.1.1) as the source of NTP packets. A loopback never goes down, so clients keep a stable server address even if a physical link fails.
- `ntp access-group serve-only 10` allows the router to answer time requests only from hosts permitted by ACL 10. The other options are `peer`, `serve` and `query-only`.

## Key Takeaways

- **`ntp master [stratum]`** makes a router an NTP server that uses its own clock. Clients sit one stratum lower (a router at stratum 2 serves clients at stratum 3).
- **Authentication needs three commands**: define the key, enable authentication, and trust the key. Clients need the same key number and string.
- **A wrong host in an ACL fails silently.** The first version permitted 209.165.200.255, the subnet's broadcast address, so the intended client would never have matched. Fixed to .225.
- **Packet Tracer doesn't support every IOS command.** `ntp source` and `ntp access-group` are real, exam-relevant commands even though Packet Tracer rejects them.

## Possible Improvements

- Add a second router as an NTP client (`ntp server 209.165.200.1 key 2`) to show authenticated synchronization end to end, since Packet Tracer PCs can't act as NTP clients.
