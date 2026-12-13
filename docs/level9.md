**English** | [日本語](level9_ja.md) · [Back to README](../README.md)

# Level9
![image](../assets/level9.png)

Level9 is a **comprehensive exercise** that combines everything so far. The only new concept is **private IP addresses**; the rest can be solved with what you learned up to Level8.

## Private IP addresses
Some IP address ranges are **reserved for use only inside home or company networks**. These are **private IP addresses**.

| Range | CIDR |
| --- | --- |
| 10.0.0.0 to 10.255.255.255 | 10.0.0.0/8 |
| 172.16.0.0 to 172.31.255.255 | 172.16.0.0/12 |
| 192.168.0.0 to 192.168.255.255 | 192.168.0.0/16 |

Private IP addresses are **reused by homes and companies all over the world**. So when the Internet is told "to 192.168.87.3", it **can't tell which 192.168.87.3 is meant**.
Therefore **the Internet does not forward packets addressed to private IP addresses**.

Networks of hosts that talk to the Internet must use non-private addresses (**public / global IP addresses**).
If you leave them private, the log shows the following and no return path can be made:
```
Reverse way: I -> A (192.168.87.3)
on I: packet accepted
private subnets not routed over internet
```

**Watch out for look-alikes**: 193.168.x.x is outside 192.168.0.0/16, so it can be used as a public IP address.

## Why the Internet's routes can't use `default`
Every gateway in the Internet's table is 163.172.250.12 (R12), so it's tempting to merge them into one `default` line. But that doesn't work.

**① The simulator rejects it**
It is judged as:
```
invalid default route on internet I
```

**② It's impossible in reality**
For the Internet, R1 is just **one of many gateways**. `default => R12` would mean "every destination in the world is beyond R1". Tell the Internet a specific range: "**only this network goes that way**" (see [Level6](level6.md)).

**③ It creates a loop**
R1 hands packets to the Internet with `0.0.0.0/0 => 163.172.250.1`. If the Internet also had `default => R1`, a packet for a nonexistent destination (e.g. 99.99.99.99) would
1. R1: unknown destination → to the Internet
2. Internet: unknown destination → to R1
3. R1: unknown destination → to the Internet ...

and **bounce back and forth forever**.

To reduce the number of lines, use **route aggregation** (see [Level8](level8.md)) instead of `default`, writing a specific range that contains your networks.

## Reading the logs
On the right (or bottom right) of the screen, the packet movement for each goal is shown as a **log**. When looking for the cause of a KO, check here **which device the packet stopped at**.

| Log message | Meaning |
| --- | --- |
| `destination IP reached` | Reached the destination |
| `route match 0.0.0.0/0` | Matched that line of the table |
| `destination does not match any route` | Matched no line of the table (no route) |
| `route match but no interface for gateway ...` | Matched a line, but the gateway isn't next to any interface |
| `private subnets not routed over internet` | Packets for private IP addresses aren't forwarded over the Internet |
| `invalid default route on internet I` | `default` can't be used in the Internet's table |

## How to proceed
As in Level8, **don't think about everything at once; solve one at a time**. But if you change IP addresses and masks later, every gateway and table line pointing to them must be fixed too. To reduce rework, **make a map of the networks before solving the goals**.

1. Write out all **fixed values** (fields you can't edit) and read the conditions from them
2. Make a **network map** (decide the network address/CIDR of each section)
3. Take **the goals one at a time, easiest first**, as straight lines; check both directions and add table lines

| Setting | Impact of changing it later |
| --- | --- |
| IP address / mask | Large (gateways and tables must be fixed too) |
| Table lines | Small (often just adding a line or widening a destination) |

## Explanation
### Check the setup
```
                   Internet
                      │
                    (R12)
A ─┐               │
   ├ switch S ─ (R11) R1 (R13)
B ─┘                      │
                        (R21)
                  C ─ (R22) R2
                          (R23)
                            │
                            D
```

### ① Read the conditions from the fixed values
| Where | Fixed value | What it tells us |
| --- | --- | --- |
| **D's gateway** | **113.105.19.57** | **R23 = 113.105.19.57** |
| R23's mask | /18 | The D side network is **113.105.0.0/18** (third octet 0–63). D1 goes in this range too |
| R11's mask | /25 | The A / B / R11 network is /25 |
| R21's mask | /30 | The R1-R2 link is /30. Set R13 to /30 too |
| R12, R1's line 3 | 163.172.250.12/28, `0.0.0.0/0 => 163.172.250.1` | The Internet side is already done |
| The Internet's gateways | 163.172.250.12 | Only the destinations need deciding |
| Destinations of R2's and C's tables | 0.0.0.0/0 | Only the gateways need deciding |

### ② Make the network map
| Section | Network | Note |
| --- | --- | --- |
| A, B, R11 | 193.168.87.0/25 | Talks to the Internet, so a **public IP address** |
| R13-R21 | 98.156.18.252/30 | Usable: .253 and .254 |
| R22-C | 113.105.192.0/18 | Talks to the Internet, so a **public IP address** |
| R23-D | 113.105.0.0/18 | Decided by the fixed values |

The C side and D side are interfaces of the same router R2, so their ranges must not overlap ([Level4](level4.md)). The block size of /18 in the third octet is 256 - 192 = 64, so the D side is 0–63 and the C side is 192–255, with no overlap.

Also, the C and D sides both **fit inside 113.105.0.0/16**. This lets R1's and the Internet's tables **cover both in one line** (route aggregation).

```
113.105.0.0/16
 ├ 113.105.0.0/18   (third octet 0–63)     D side
 └ 113.105.192.0/18 (third octet 192–255)  C side
```

### ③ Solve the goals one at a time
**Goal 1: A ↔ B**
```
A ─ switch S ─ B
```
A and B are in the same network, so packets arrive directly **without the table**. Just put them in the same network.

**Goal 2: C ↔ D**
```
C ─(R22) R2 (R23)─ D
```
C and D both hand packets to the neighboring R2 interface with `default`. Both are next to R2, so R2 delivers without the table (same as Goal 1 of [Level8](level8.md)).

**Goal 4: A ↔ D, Goal 5: B ↔ C**
```
A ─(R11) R1 (R13)─(R21) R2 (R23)─ D
B ─(R11) R1 (R13)─(R21) R2 (R22)─ C
```
These go through two routers (same as [Level7](level7.md)).
- **R1**: doesn't know the C and D sides → `113.105.0.0/16 => 98.156.18.253` (R21). Route aggregation puts them in one line
- **R2**: doesn't know the A/B side → `0.0.0.0/0 => 98.156.18.254` (R13). From R2, the A/B side and the Internet are all beyond R1, so `default` is fine

**Goal 3: A ↔ Internet, Goal 6: C ↔ Internet**
```
A ─(R11) R1 (R12)─ Internet
C ─(R22) R2 (R21)─(R13) R1 (R12)─ Internet
```
- **Outbound**: A and C use `default`, R2 uses `default => R13`, and R1 uses line 3 `0.0.0.0/0 => 163.172.250.1` (fixed) to reach the Internet
- **Return**: write routes for the A/B side and the C side in the Internet's table
  - `193.168.87.0/25 => 163.172.250.12`
  - `113.105.0.0/16 => 163.172.250.12` (contains the C side)

### Example answer
| interface | IP | Mask |
| --- | --- | --- |
| R11 | 193.168.87.1 | /25 |
| B1 | 193.168.87.2 | 255.255.255.128 |
| A1 | 193.168.87.3 | 255.255.255.128 |
| R13 | 98.156.18.254 | 255.255.255.252 |
| R21 | 98.156.18.253 | /30 |
| R22 | 113.105.193.1 | 255.255.192.0 |
| C1 | 113.105.193.2 | 255.255.192.0 |
| R23 | 113.105.19.57 | /18 |
| D1 | 113.105.19.58 | 255.255.192.0 |

| Device | Destination | Gateway |
| --- | --- | --- |
| A | 0.0.0.0/0 | 193.168.87.1 (R11) |
| B | default | 193.168.87.1 (R11) |
| C | 0.0.0.0/0 | 113.105.193.1 (R22) |
| D | default | 113.105.19.57 (R23) |
| R1 (line 2) | 113.105.0.0/16 | 98.156.18.253 (R21) |
| R1 (line 3) | 0.0.0.0/0 | 163.172.250.1 |
| R2 | 0.0.0.0/0 | 98.156.18.254 (R13) |
| Internet (line 2) | 193.168.87.0/25 | 163.172.250.12 |
| Internet (line 3) | 113.105.0.0/16 | 163.172.250.12 |

In the image, R1's line 1 (`192.168.87.0/25 => 193.168.87.1`) and the Internet's line 1 (`22.198.29.0/22`) still have values, but no goal uses those lines, so they don't affect the result.

### Common mistakes
- **Using private IP addresses for hosts that talk to the Internet** (e.g. A and B on 192.168.87.x, C on 10.0.0.x): internal traffic like Goals 1 and 2 passes, but there's no return path from the Internet, so Goals 3 and 6 fail.
- **Using `default` in the Internet's table**: judged invalid.
- **Putting R13 and R21 in different networks** (e.g. R13 = 98.156.17.254/24, R21 = 98.156.18.253/30): the routers can no longer reach each other directly.
- **R2's gateway doesn't match R13**: you get `route match but no interface for gateway`.
- **Changing an IP address but forgetting to fix gateways and tables**: when you rebuild a network, check every setting that points to it.

### Key points
- **Private IP addresses** (10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16) aren't forwarded over the Internet. Use **public IP addresses** for networks that talk to the Internet.
- `default` can't be used in the Internet's table. Write **only your own networks** as destinations.
- With many goals, going **fixed values → network map → one goal at a time** minimizes rework.
- Building the map so several networks fit in a larger range keeps tables short (**route aggregation**).
- Use the **log** to find the cause of a KO: check which device the packet stopped at.

Related: [Level8](level8.md), [Level7](level7.md), [Level6](level6.md), [Level4](level4.md), [TCP/IP (Internet layer)](internet.md)
