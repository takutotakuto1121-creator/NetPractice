**English** | [日本語](level7_ja.md) · [Back to README](../README.md)

# Level7
![image](../assets/level7.png)

## Two routers
In Level7, there are **two routers** in a row between host A and host C.

```
A ─ (R11) R1 (R12) ─── (R21) R2 (R22) ─ C
```

Each section connected directly by a cable is one network, so **three networks** are needed.

| Network | Connected interfaces |
| --- | --- |
| ① A side | A1, R11 |
| ② Between routers | R12, R21 |
| ③ C side | R22, C1 |

### The network between routers
A network that only connects routers, like ②, has **only two interfaces**.
Only two host addresses are needed, so **/30** (255.255.255.252) is just the right size.

```
/30: block size 256 - 252 = 4
  e.g. 252–255
    252 network address
    253 host  ← usable
    254 host  ← usable
    255 broadcast address
```

## Routing tables are needed at relay points too
A packet only carries **the IP address of its final destination**; it doesn't say "which path to take".
So every device that receives the packet **decides on its own, one at a time, "who to hand it to next"**. This is the same for end hosts and for routers in between.

- A host's table decides "the first step"
- A router's table decides "the next step"

If even one device on the way doesn't know the "next", the packet stops there (No forward way).

### Networks each router doesn't know
A router only knows from the start the networks next to its interfaces (directly connected networks) (see [Level6](level6.md)).

| Router | Knows from the start | Doesn't know (write in the table) |
| --- | --- | --- |
| R1 | ① A side, ② between routers | **③ C side** |
| R2 | ② between routers, ③ C side | **① A side** |

Each router must write **the distant network on the opposite side** in its table.

### R1 and R2 both handling the same network is not a duplicate
R1's table has a route to ③, and R2 also knows ③ (as a neighbor). This is not a duplicate; **their roles differ**.

Flow of a packet A → C:
1. **A**: C is not next to it → table `default => R11` → **hand to R1**
2. **R1**: ③ is not next to it → table `③ => R21` → **hand to R2**
3. **R2**: ③ is next to R22 → without the table → **hand to C**

R1's line means "**leave** packets for ③ **to R2**". R1 only decides the next step; delivering to C is R2's job.
A router **can only see its own table**, so even though R2 knows ③, without the line in R1's table R1 would drop the packet.

## Explanation
### Check the setup
| interface | IP | Mask |
| --- | --- | --- |
| A1 | **?** (editable) | **?** (editable) |
| R11 | 120.198.14.1 (fixed) | **?** (editable) |
| R12 | 120.198.14.254 (fixed) | **?** (editable) |
| R21 | **?** (editable) | **?** (editable) |
| R22 | **?** (editable) | **?** (editable) |
| C1 | **?** (editable) | **?** (editable) |

The routing tables of A, C, R1 and R2 are all editable.

### ① Decide the network ranges
R11 (.1) and R12 (.254) are **interfaces of the same router R1**, so they must be in different networks whose ranges don't overlap (see [Level4](level4.md)).
③ must not overlap ① or ② either, so split 120.198.14.0–255 into three.

```
0 ──────────── 127   128 ──── 191   192 ...   252 ── 255
     ① A side (/25)      ③ C side (/26)         ② between routers (/30)
```

| Network | Network address/CIDR | Range | Usable host addresses |
| --- | --- | --- | --- |
| ① A side | 120.198.14.0/25 | 0–127 | .1–.126 |
| ② Between routers | 120.198.14.252/30 | 252–255 | .253–.254 |
| ③ C side | 120.198.14.128/26 | 128–191 | .129–.190 |

R11 (.1) is in ①, and R12 (.254) is in ②.

### ② Set the IP addresses and masks
| interface | IP | Mask |
| --- | --- | --- |
| A1 | 120.198.14.2 | 255.255.255.128 |
| R11 | 120.198.14.1 | 255.255.255.128 |
| R12 | 120.198.14.254 | 255.255.255.252 |
| R21 | 120.198.14.253 | 255.255.255.252 |
| R22 | 120.198.14.129 | 255.255.255.192 |
| C1 | 120.198.14.130 | 255.255.255.192 |

**Watch out for duplicate IP addresses.** For example, if C1 is 120.198.14.1, the same as R11, a packet A meant for C reaches R11 instead, and you get "Correct IP reached but wrong host".

### ③ Set the hosts' routes
Each host has only one exit, so use a **default route** to the neighboring router interface.

```
A: default => 120.198.14.1    (R11)
C: default => 120.198.14.129  (R22)
```

### ④ Set the routers' routes
Write a route to the network each router doesn't know. The gateway is **the other router's interface on its own side** (inside network ②).

```
R1: 120.198.14.128/26 => 120.198.14.253  (R21)
R2: 120.198.14.0/25   => 120.198.14.254  (R12)
```

Check the direction of each gateway (which interface's neighboring network contains it):
- R1's gateway 120.198.14.253 is in ② (252–255) → **goes out the R12 side**
- R2's gateway 120.198.14.254 is in ② (252–255) → **goes out the R21 side**

Each router has only one unknown network, so using `default` as the destination also works.

### Packet flow (A → C)
1. The destination 120.198.14.130 is not in A's network (①), so A hands it to R11 (120.198.14.1) via `default`.
2. The destination is in neither ① nor ②, so R1 matches `120.198.14.128/26` in its table → hands it to R21 (120.198.14.253).
3. The destination is in ③ (next to R22), so R2 delivers it to C through R22.
4. The reply (C → A) goes the same way: C → R22 → R2's table to R12 → R1 delivers it to A through R11.

### Alternative (the settings in the image)
In the image, R11 and R12 are both /25.

| interface | IP | Mask | Network |
| --- | --- | --- | --- |
| R11 | 120.198.14.1 | /25 | 120.198.14.0–127 |
| R12 | 120.198.14.254 | /25 | 120.198.14.128–255 |

Here ① and ② **use up all** of 120.198.14.0–255, so there is no room for ③ inside 120.198.14.x.
So, since R22 and C1 are freely editable, ③ uses **another network, 122.198.14.0/24**.

| Device | Destination | Gateway |
| --- | --- | --- |
| A | 0.0.0.0/0 | 120.198.14.1 (R11) |
| R1 | 0.0.0.0/0 | 120.198.14.252 (R21) |
| R2 | 0.0.0.0/0 | 120.198.14.254 (R12) |
| C | 0.0.0.0/0 | 122.198.14.252 (R22) |

Both solutions respect the rules: **ranges of interfaces on the same router don't overlap**, and **connected interfaces are in the same network**.

### Key points
- Make **one network per section** connected directly by a cable. With two routers, that's three.
- A network between routers has only two interfaces, so **/30** is just right.
- **Don't overlap network ranges** between interfaces of the same router. **Don't duplicate IP addresses** either.
- A packet only carries its destination, so **each device on the way decides the next hop, one at a time**. Relaying routers need routing tables too.
- Each router needs a route to **the distant network on its opposite side**, with **the other router's interface on its side** as the gateway.

Related: [Level6](level6.md), [Level4](level4.md), [TCP/IP (Internet layer)](internet.md)
