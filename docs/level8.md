**English** | [日本語](level8_ja.md) · [Back to README](../README.md)

# Level8
![image](../assets/level8.png)

## A router connected in three directions
In Level8, router R2 has **three interfaces** (R21, R22, R23) and is connected in three directions: R1, host C and host D.

```
Internet ─(R12) R1 (R13)─── (R21) R2 ┬(R22)─ C
                                     └(R23)─ D
```

Even with three interfaces, what a router does doesn't change. When it receives a packet, it just decides "**which interface to send it out of**" (see [Level6](level6.md)).

1. The destination is in a network next to one of its interfaces (a directly connected network) → send it out that interface
2. It is in none of them → look up the routing table and send it out the interface on the gateway's side

| Device | Knows from the start | Doesn't know (write in the table) |
| --- | --- | --- |
| R1 | Internet side, R1-R2 link | **C side, D side** → hand to R2 |
| R2 | R1-R2 link, C side, D side | **Internet** → hand to R1 |
| C, D | The neighboring router interface | Everything → `default` |

## Take the goals one at a time, as straight lines
With three goals and a branching path, trying to think about everything at once is confusing.
But **within one communication, a router only uses two interfaces: the one in and the one out**. Taking the goals one at a time, each becomes a **straight line**, just like Level7.

**Goal 1: C ↔ D**
```
C ─ R2 ─ D
```
**Goal 2: C ↔ Internet**
```
C ─ R2 ─ R1 ─ Internet
```
**Goal 3: D ↔ Internet**
```
D ─ R2 ─ R1 ─ Internet
```

How to proceed:
1. **Check the fixed values (fields you can't edit) first** to know the conditions you must meet
2. Pick one goal and write it out as a straight line
3. For **both the outbound and return** directions, check "who each device hands the packet to next"
4. Move on to the next goal

If you skip step 1, a later goal won't fit the conditions and you'll have to redo your settings.

## The hierarchy of IP addresses
### Networks nest
IP networks form a **hierarchy**. The smaller the CIDR number, the larger the range (higher level); the larger the number, the smaller the range (lower level). A lower-level network fits entirely inside a higher-level one.

```
0.0.0.0/0 (everything)
 └ 150.17.54.0/26 (0–63)
    ├ 150.17.54.0/28  (0–15)   C side
    ├ 150.17.54.32/28 (32–47)  D side
    └ 150.17.54.60/30 (60–63)  R1-R2 link
```
It's like a postal address: prefecture → city → town → street number.

Even if the first three octets are the same, if the mask is finer than /24, they are **different networks**. The network part is decided **by the mask**, not by the dots.

```
            after 150.17.54.   network part | host part (/28)
C1  .2   →                       0000 | 0010
D1  .34  →                       0010 | 0010
                                   ↑ different here, so different networks
```

### Route aggregation
Distant devices **only need to know the higher level**.
With the single line "150.17.54.0/26 is beyond R1", the Internet can deliver packets to all of the C side, D side and R1-R2 link inside it. The fine division inside is sorted out at the end by R2, which is nearby.

| Who | What it knows | Decision |
| --- | --- | --- |
| Internet | 0–63 is all beyond R1 | Hand to R1 (/26) |
| R1 | 0–63 is all beyond R2 | Hand to R2 (/26) |
| R2 | 0–15 is right (R22), 32–47 is left (R23) | **Splits finely only here** (/28) |

Writing a route that groups several networks into one larger range like this is called **route aggregation** (route summarization).

**A note on overlaps**
- **NG**: ranges overlap between **interfaces** of the same router ([Level4](level4.md)). The router can't decide which interface to use.
- **OK**: a routing table destination **contains several smaller networks**. It just means "everything around here is that way".

### Longest match
R1's table has two lines: `150.17.54.0/26` and `0.0.0.0/0`. A packet for C matches both, but **the line with the narrower range (larger CIDR number) wins**. This is called **longest match**: "trust whoever knows in more detail".

## Explanation
### Check the setup
| interface | IP | Mask |
| --- | --- | --- |
| R12 | 163.239.250.12 (fixed) | 255.255.255.240 (/28) (fixed) |
| R13 | **?** (editable) | **?** (editable) |
| R21 | **?** (editable) | **?** (editable) |
| R22 | **?** (editable) | **?** (editable) |
| R23 | **?** (editable) | **?** (editable) |
| C1 | **?** (editable) | **?** (editable) |
| D1 | **?** (editable) | 255.255.255.240 (/28) (fixed) |

| Device | Destination | Gateway |
| --- | --- | --- |
| C | **?** (editable) | **?** (editable) |
| D | **?** (editable) | **?** (editable) |
| R1 (line 1) | **?** (editable) | **?** (editable) |
| R1 (line 2) | 0.0.0.0/0 (fixed) | 163.239.250.1 (fixed) |
| R2 | **?** (editable) | 150.17.54.62 (fixed) |
| Internet | 150.17.54.0/26 (fixed) | **?** (editable) |

### Read the conditions from the fixed values
**① The destination of the Internet's route is fixed at 150.17.54.0/26**

The Internet returns **only packets for 150.17.54.0–63** to R1.
So the C side, D side and R1-R2 link networks must **all be inside 150.17.54.0–63**. Outside that range there's no return path.

**② R2's gateway is fixed at 150.17.54.62**

R2 hands packets for the Internet to R1's R13. So **R13 = 150.17.54.62**.

**③ D1's mask is fixed at /28**

The D side network is /28 (block size 16).

### Split the range
Make three non-overlapping networks inside 0–63. The R1-R2 link, which contains R13 (.62), has only two interfaces, so make it **/30**.

```
0 ── 15   16 ── 31   32 ── 47   48 ── 59   60 ── 63
 C side/28  (free)    D side/28  (free)   R1-R2 link/30
```

| Network | Network address/CIDR | Usable host addresses |
| --- | --- | --- |
| C side | 150.17.54.0/28 | .1–.14 |
| D side | 150.17.54.32/28 | .33–.46 |
| R1-R2 link | 150.17.54.60/30 | .61–.62 |

### Goal 1: C ↔ D
```
C ─(R22) R2 (R23)─ D
```
1. **C**: D is not next to it → `default => R22` → hand to R2
2. **R2**: D is next to R23 → deliver to D without the table
3. The return (D → C) is the same: `default => R23` → R2 → deliver to C, next to R22

R2's table isn't used in this goal, because both C and D are next to R2.

### Goal 2: C ↔ Internet
```
C ─(R22) R2 (R21)─(R13) R1 (R12)─ Internet
```
**Outbound**
1. **C**: `default => R22` → hand to R2
2. **R2**: the Internet is not next to any interface → `default => 150.17.54.62` (R13) → hand to R1
3. **R1**: the Internet is not next to R12 → line 2 `0.0.0.0/0 => 163.239.250.1` (fixed) → send out the R12 side

**Return**
1. **Internet**: `150.17.54.0/26 => 163.239.250.12` (R12) → hand to R1
2. **R1**: C (150.17.54.2) is not next to any interface → line 1 `150.17.54.0/26 => 150.17.54.61` (R21) → hand to R2 (line 1 wins by longest match)
3. **R2**: C is next to R22 → deliver to C

### Goal 3: D ↔ Internet
```
D ─(R23) R2 (R21)─(R13) R1 (R12)─ Internet
```
Only the first link differs from Goal 2.
The destination `150.17.54.0/26` in R1's and the Internet's tables contains all of 0–63, so D (150.17.54.34) is already included. **The router and Internet tables don't need to change**; just build the D side inside 0–63 (the effect of route aggregation).

### Example answer
| interface | IP | Mask |
| --- | --- | --- |
| R13 | 150.17.54.62 | 255.255.255.252 |
| R21 | 150.17.54.61 | 255.255.255.252 |
| R22 | 150.17.54.1 | 255.255.255.240 |
| C1 | 150.17.54.2 | 255.255.255.240 |
| R23 | 150.17.54.33 | /28 |
| D1 | 150.17.54.34 | 255.255.255.240 |

| Device | Destination | Gateway |
| --- | --- | --- |
| C | 0.0.0.0/0 | 150.17.54.1 (R22) |
| D | default | 150.17.54.33 (R23) |
| R1 (line 1) | 150.17.54.0/26 | 150.17.54.61 (R21) |
| R1 (line 2) | 0.0.0.0/0 | 163.239.250.1 |
| R2 | default | 150.17.54.62 (R13) |
| Internet | 150.17.54.0/26 | 163.239.250.12 (R12) |

### Common mistakes
- **Building the C or D side outside 150.17.54.0–63** (e.g. .128 and up, .192 and up, 192.168.0.x): Goal 1 passes, but there's no return path from the Internet, so Goals 2 and 3 fail.
- **Putting R13 and R21 in different networks** (e.g. R21 = 165.239.250.61): R2's gateway 150.17.54.62 is no longer next to any interface, and you get "No forward way".
- **Using a network address on an interface** (e.g. R22 = .16 in the 16–31 block): network and broadcast addresses can't be used on devices.
- **Duplicate IP addresses** (e.g. both R23 and D1 = .33): don't duplicate IP addresses in the same network.
- **Forgetting to update a host's gateway**: when you rebuild a network, update the gateway to **the new IP of the neighboring router interface** too.

### Key points
- Even with three or more interfaces, a router just repeats "if it's next to me, send it out that interface; if not, look up the table".
- With several goals, **check the fixed values first, then take the goals one at a time as straight lines**, checking both directions.
- IP networks form a **hierarchy**. Lower levels are contained in higher levels. The network part is decided by the mask.
- Distant devices only need to know the large range (**route aggregation**). The nearby router sorts out the details at the end.
- When several lines match, **the narrower range wins** (**longest match**).

Related: [Level7](level7.md), [Level6](level6.md), [Level4](level4.md), [TCP/IP (Internet layer)](internet.md)
