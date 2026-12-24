# OSPF Lab: Build, Break, and Fix (Cisco Packet Tracer)

A hands-on lab that builds a three-router single-area OSPF network, then introduces four common misconfigurations one at a time to practice identifying and fixing OSPF adjacency failures.

**Tools:** Cisco Packet Tracer, Cisco IOS CLI
**Skills practiced:** OSPF configuration, neighbor-state analysis, DR/BDR election, adjacency troubleshooting, documenting symptom → cause → fix

---

## Objectives

- Configure OSPF (process 1, Area 0) across three routers
- Verify neighbors, routes, and end-to-end connectivity
- Break OSPF in four controlled ways and diagnose each with `show` commands
- Document a repeatable troubleshooting method

## Topology

```mermaid
graph LR
    R1["R1<br/>Lo0 1.1.1.1/32"] ---|"10.0.12.0/30<br/>.1 / .2"| R2["R2<br/>Lo0 2.2.2.2/32"]
    R2 ---|"10.0.23.0/30<br/>.1 / .2"| R3["R3<br/>Lo0 3.3.3.3/32"]
```

All routers are in **Area 0**.

## Addressing

| Device | Interface | Address |
|---|---|---|
| R1 | g0/0 | 10.0.12.1/30 |
| R1 | Loopback0 | 1.1.1.1/32 |
| R2 | g0/0 | 10.0.12.2/30 |
| R2 | g0/1 | 10.0.23.1/30 |
| R2 | Loopback0 | 2.2.2.2/32 |
| R3 | g0/0 | 10.0.23.2/30 |
| R3 | Loopback0 | 3.3.3.3/32 |

---

## Part 1: Build

OSPF `network` statements use a **wildcard mask** (the inverse of the subnet mask): `/30` = `0.0.0.3`, `/32` = `0.0.0.0`.

### R1

```
enable
configure terminal
hostname R1
interface g0/0
 ip address 10.0.12.1 255.255.255.252
 no shutdown
interface loopback0
 ip address 1.1.1.1 255.255.255.255
router ospf 1
 router-id 1.1.1.1
 network 10.0.12.0 0.0.0.3 area 0
 network 1.1.1.1 0.0.0.0 area 0
end
```

### R2

```
enable
configure terminal
hostname R2
interface g0/0
 ip address 10.0.12.2 255.255.255.252
 no shutdown
interface g0/1
 ip address 10.0.23.1 255.255.255.252
 no shutdown
interface loopback0
 ip address 2.2.2.2 255.255.255.255
router ospf 1
 router-id 2.2.2.2
 network 10.0.12.0 0.0.0.3 area 0
 network 10.0.23.0 0.0.0.3 area 0
 network 2.2.2.2 0.0.0.0 area 0
end
```

### R3

```
enable
configure terminal
hostname R3
interface g0/0
 ip address 10.0.23.2 255.255.255.252
 no shutdown
interface loopback0
 ip address 3.3.3.3 255.255.255.255
router ospf 1
 router-id 3.3.3.3
 network 10.0.23.0 0.0.0.3 area 0
 network 3.3.3.3 0.0.0.0 area 0
end
```

Full running configs for each router are in [`configs/`](configs/).

## Verification

```
show ip ospf neighbor
show ip route ospf
show ip ospf interface brief
ping 3.3.3.3
```

**Result:** all neighbors reached **FULL**, OSPF (`O`) routes appeared for the remote loopbacks, and `ping 3.3.3.3` from R1 succeeded.

**DR/BDR observation:** on the R1–R2 link, R2 (2.2.2.2) was elected **DR**. Both routers had the default priority of 1, so the higher router ID won. DR/BDR roles are per segment, not per router.

---

## Part 2: Break and Fix

Each failure was applied alone, diagnosed, fixed, and confirmed back to FULL before the next one.

### Break 1: Hello interval mismatch

**Change (R2):**
```
interface g0/0
 ip ospf hello-interval 5
```

| | |
|---|---|
| **Symptom** | `show ip ospf neighbor` on R1 became empty after the dead timer expired |
| **Diagnostic** | `show ip ospf interface g0/0` on both routers: R2 showed Hello 5, R1 showed the default 10 |
| **Cause** | Hello intervals must match between neighbors |
| **Fix** | `no ip ospf hello-interval` on R2 g0/0 |

> Note: in Packet Tracer, the dead interval stayed at 40 after changing the hello interval. On real IOS it typically changes to 4× the hello. Reading the actual values with `show ip ospf interface` is more reliable than assuming.

### Break 2: Area mismatch

**Change (R2):**
```
router ospf 1
 no network 10.0.12.0 0.0.0.3 area 0
 network 10.0.12.0 0.0.0.3 area 1
```

| | |
|---|---|
| **Symptom** | R2 disappeared from R1's neighbor table |
| **Diagnostic** | `show ip ospf interface g0/0` on both routers: R1 in Area 0, R2 in Area 1 |
| **Cause** | Both ends of a link must be in the same area |
| **Side effect** | `show ip ospf` on R2 showed it as an **Area Border Router (ABR)**, since it now had interfaces in two areas |
| **Fix** | Restore the `network 10.0.12.0 0.0.0.3 area 0` statement |

### Break 3: Passive interface

**Change (R1):**
```
router ospf 1
 passive-interface g0/0
```

| | |
|---|---|
| **Symptom** | R1 lost the neighbor; `show ip protocols` listed g0/0 as passive |
| **Diagnostic** | `show ip protocols` |
| **Cause** | A passive interface is advertised but sends and accepts no hellos, so no adjacency forms |
| **Observation** | R2 still listed R1 at first. It kept the stale entry until its 40-second dead timer expired, so the two ends can briefly disagree |
| **Fix** | `no passive-interface g0/0` |

The two screenshots below are from this break: R2's neighbor table with R1 missing, and the adjacency coming back up (`%OSPF-5-ADJCHG ... from LOADING to FULL`) once fixed.

![R2 neighbor table with R1 down](screenshots/r2-neighbor-r1-down.jpg)
*R2's neighbor table after R1's g0/0 was made passive — R1 (1.1.1.1) is missing, only R3 (3.3.3.3) remains.*

![R2 neighbor table with R1 back up](screenshots/r2-neighbor-r1-up.jpg)
*After removing the passive-interface command — R2 logs the adjacency change back to FULL, and both neighbors (1.1.1.1 and 3.3.3.3) are listed again.*

### Break 4: Subnet mask mismatch

**Change (R2):**
```
interface g0/0
 ip address 10.0.12.2 255.255.255.248
```

| | |
|---|---|
| **Symptom** | No OSPF neighbor on R1, **but `ping 10.0.12.2` still worked** |
| **Diagnostic** | `show ip ospf interface g0/0` on both routers, comparing the Internet Address line (/30 on R1 vs /29 on R2) |
| **Cause** | Each router still sees the other's address as on-link, so ping works, but OSPF rejects hellos with a mismatched subnet mask on broadcast links |
| **Lesson** | A successful ping proves Layers 1–3 only. It does not prove OSPF can form an adjacency |
| **Fix** | Restore `255.255.255.252` on R2 g0/0 |

---

## OSPF Adjacency Checklist

Settings that must match (or be true) for two routers to become neighbors:

- Layer 1/2 up (interface up/up, correct cabling and VLAN)
- Same **area ID** on both interfaces
- Matching **hello and dead** intervals
- Same **subnet and mask** (broadcast links)
- Matching **authentication**
- Matching **MTU** (a mismatch typically sticks in ExStart/Exchange)
- Interface **not passive**
- No ACL or firewall blocking OSPF (IP protocol 89; 224.0.0.5 and 224.0.0.6)
- Unique **router IDs**

## Stuck-State Clues

| State seen | Likely cause |
|---|---|
| No neighbor | Layer 1/2, passive interface, area/subnet mismatch, interface not in OSPF |
| Init | One-way communication (hellos received but not returned) |
| 2-Way | Normal between DROthers on a broadcast segment |
| ExStart/Exchange | MTU mismatch |
| Loading | Corrupted LSA or packet loss |

## Troubleshooting Method Used

1. Check Layer 1/2 and basic reachability
2. Confirm OSPF is enabled on the interface and it is not passive
3. Compare area, timers, subnet/mask, and authentication on both ends
4. Use the neighbor state as a clue
5. Fix, wait for FULL, verify routes, and document

## Key Commands

| Purpose | Cisco IOS | Junos |
|---|---|---|
| Neighbors and state | `show ip ospf neighbor` | `show ospf neighbor` |
| Interface OSPF details | `show ip ospf interface` | `show ospf interface` |
| OSPF-learned routes | `show ip route ospf` | `show route protocol ospf` |
| Enabled networks, passive interfaces | `show ip protocols` | n/a |
| Live adjacency events | `debug ip ospf adj` (use carefully) | n/a |

## Takeaways

- Most adjacency failures come from a short list of mismatches, so compare both ends before changing anything.
- Both ends can disagree for up to the dead interval, so check both routers and let timers expire before concluding.
- Ping working does not mean OSPF will form.
- DR/BDR election is per segment, highest priority first, then highest router ID, and it is non-preemptive.

## Repository Layout

```
ospf-lab/
├── README.md
├── configs/
│   ├── R1.txt
│   ├── R2.txt
│   └── R3.txt
├── screenshots/
│   ├── r2-neighbor-r1-down.jpg
│   └── r2-neighbor-r1-up.jpg
└── OSPF_Lab.pkt
```
