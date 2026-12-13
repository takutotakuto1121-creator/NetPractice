**English** | [日本語](level10_ja.md) · [Back to README](../README.md)

# Level10
![image](../assets/level10.png)

Level10 has almost the same layout as [Level9](level9.md) (two routers, a switch, the Internet, four hosts), but it is solved differently.

| | Level9 | Level10 |
| --- | --- | --- |
| Fixed values | Few | **Very many** |
| Address freedom | Free to choose a network for each section | **Everything packed into 130.102.149.0–255** |
| Internet's table | 3 lines | **Only 1 line** |

Level9 was about "making the network map yourself"; Level10 is a puzzle about "**finding the free space on a map that the fixed values have mostly filled**".

No new concepts appear. It uses everything so far: "**don't overlap ranges**", "**network and broadcast addresses can't be used**", "**route aggregation**" and "**work backwards from the fixed values**".

## Why fixing one place breaks another
All networks are packed into the narrow range 130.102.149.0/24, so widening one network's range **easily overlaps a neighboring network**.
If you fix the goals one by one, a change that makes one goal pass can easily break another.

So in Level10 it is especially important to **complete the map before solving the goals**. If the map is right, adding table lines is all it takes for every goal to pass.

## Explanation
### Check the setup
```
                 Internet
                    │
                  (R12)
      H1 ─┐
          ├ switch S1 ─ (R11) R1 (R13)
      H2 ─┘                     │
                              (R21)
                    H4 ─ (R23) R2 (R22) ─ H3
```

### ① Write out the fixed values
| Where | Fixed value |
| --- | --- |
| R11 | 130.102.149.1 / 255.255.255.128 (/25) |
| H11 | 130.102.149.2 (mask editable) |
| H1's and H2's tables | `default => 130.102.149.1` (R11) |
| R13 | 130.102.149.254 (mask editable) |
| R21 | 130.102.149.253 / 255.255.255.252 (/30) |
| R1 line 2 | `130.102.149.128/26 => 130.102.149.253` |
| R1 line 1 | Gateway 130.102.149.253 (destination editable) |
| R1 line 3 | `0.0.0.0/0 => 163.172.250.1` |
| R2 | `0.0.0.0/0 => 130.102.149.254` (R13) |
| H41 | 130.102.149.131 / 255.255.255.192 (/26) |
| H4's table | `default => 130.102.149.129` |
| H3's table | Destination 0.0.0.0/0 (gateway editable) |
| Internet | Gateway 163.172.250.12 (destination editable) |

### ② Fill in the map from the fixed values
| Section | Deciding fixed value | Range (last octet) |
| --- | --- | --- |
| H1, H2, R11 | R11 = .1 /25 | **0–127** |
| H4 side | H41 = .131 /26, H4's gateway = .129 | **128–191**. So R23 = .129 /26 |
| R1-R2 link | R21 = .253 /30, R13 = .254 | **252–255**. So R13's mask is /30 too |
| H3 side | None | **Must go in the remaining free space (192–251)** |

```
0 ──────── 127 │ 128 ──── 191 │ 192 ────────── 251 │ 252 ─ 255
 H1/H2 side /25 │  H4 side /26  │      free          │ R1-R2 link /30
```

### ③ Decide the H3 side network
Make a network that fits inside 192–251. Blocks are **always split starting from 0**, so the possible networks are:

| Mask | Example | Result |
| --- | --- | --- |
| /26 | 192–255 | NG: overlaps the R1-R2 link (252–255) |
| /27 | 192–223 | OK |
| /27 | 224–255 | NG: overlaps the R1-R2 link (252–255) |
| /28 | 224–239 | OK |
| /28 | 240–255 | NG: overlaps the R1-R2 link (252–255) |

Here we use **130.102.149.224/28** (224–239).

- Network address: 130.102.149.**224**
- Broadcast address: 130.102.149.**239**
- Usable host addresses: 130.102.149.**225** to 130.102.149.**238**

Give R22 and H31 non-overlapping addresses in this range, and make R22 H3's gateway.

### ④ Set the tables
**R1's line 1**

Sort out how R1 handles each destination.

| Destination | R1's decision |
| --- | --- |
| H1/H2 side (0–127) | Next to R11 → **no table needed** |
| R1-R2 link (252–255) | Next to R13 → no table needed |
| H4 side (128–191) | Line 2 (fixed) → to R2 |
| **H3 side (224–239)** | **No line yet** → use line 1 |
| Anything else | Line 3 (fixed) → to the Internet |

A router knows the networks next to its interfaces from the start, so R1 needs no table to send to the R11 side ([Level6](level6.md)).
Line 1's gateway is fixed to .253 (R2), so line 1 is for "**a network beyond R2 that R1 doesn't know yet**" = the H3 side.

```
130.102.149.224/28 => 130.102.149.253
```

Without line 1, packets for H3 match R1's `0.0.0.0/0` and are sent to the Internet.

**Note: two lines would be enough for R1**

If line 1 is `130.102.149.128/25` (128–255), the H4 side (128–191) and the H3 side (224–239) **fit in one line by route aggregation**.

```
130.102.149.128/25 => 130.102.149.253   ← one line for both H4 and H3 sides
0.0.0.0/0          => 163.172.250.1
```

This range also contains the R1-R2 link (252–255), but for R1 that link is the network next to R13, which takes priority over the table, so it's not a problem.

Why there are still three lines isn't stated by the author, but they can be seen as **both a hint and a constraint**. The fixed line 2, `130.102.149.128/26 => 130.102.149.253`, tells us:
- The H4 side network is 128–191 (/26)
- .253 is an address on the R2 side

In other words, the fixed values reveal part of the map, and the puzzle is to fill in the rest to match.
Also, line 1 is left free for the H3 side, so you can solve it without noticing route aggregation.

**Internet**

H1 (0–127), H3 (224–239) and H4 (128–191) talk to the Internet. The table has only one line, so write a range that contains everything using **route aggregation** ([Level8](level8.md)).

```
130.102.149.0/24 => 163.172.250.12
```

An even larger range such as 130.102.0.0/16 also contains everything, so it works too.

### Example answer
| interface | IP | Mask |
| --- | --- | --- |
| H11 | 130.102.149.2 | 255.255.255.128 |
| H21 | 130.102.149.3 | 255.255.255.128 |
| R13 | 130.102.149.254 | 255.255.255.252 |
| R23 | 130.102.149.129 | /26 |
| R22 | 130.102.149.238 | 255.255.255.240 |
| H31 | 130.102.149.225 | 255.255.255.240 |

| Device | Destination | Gateway |
| --- | --- | --- |
| H3 | 0.0.0.0/0 | 130.102.149.238 (R22) |
| R1 (line 1) | 130.102.149.224/28 | 130.102.149.253 |
| Internet | 130.102.0.0/16 | 163.172.250.12 |

Everything else stays at the fixed values.

In the image, R1's line 1 is `130.102.149.238/27`. Its host part isn't 0, but the simulator treats it as the /27 network **130.102.149.224/27** (224–255). This range also contains the R1-R2 link (252–255), but for R1 that link is **the network next to R13**, which takes priority over the table, so it passes. Still, the correct form for a destination is **network address/CIDR**, so it's better to write something like `130.102.149.224/28`.

### Common mistakes and logs
| Log | Cause | Fix |
| --- | --- | --- |
| `on R1: error on destination ip - multiple interface match` | R13's mask is still /24, so R13's range contains R11's range (0–127) | Make R13 /30 |
| `on R2: error on gate ip - multiple interface match` | R22 was set to .193 /26, making its range 192–255, so the gateway .254 is in both the R21 side and the R22 side | Make the R22/H31 range a /27 or /28 that doesn't overlap the R1-R2 link |
| `on interface H31: invalid IP address` | H31 was set to .239 with /28 (224–239). .239 is the **broadcast address** | Use .225–.238 |
| `on R1: route match 0.0.0.0/0` → sent to the Internet | R1's line 1 doesn't point to the H3 side (e.g. `128/26`, the same as line 2, or `0/25` on the R11 side) | Make line 1 the H3 side network |
| `private subnets not routed over internet` | H3 uses a private IP address such as 192.168.0.1 ([Level9](level9.md)) | Put it in the free space of 130.102.149.x |

`multiple interface match` is the error "**ranges overlap between interfaces of the same router**" ([Level4](level4.md)). The router can't decide which interface to send out of.

### Key points
- When there are many fixed values, **fill in the map from them and look for the free range**.
- Everything is packed into a narrow range, so one change easily breaks another. **Complete the map before solving the goals.**
- For the network in the free range, choose a **block split from 0** that doesn't overlap anything else.
- **Network and broadcast addresses** can't be used on interfaces.
- A router can send to networks next to its interfaces without a table. Use the table for "**distant networks it doesn't know yet**".
- When the Internet's table has only one line, use **route aggregation** to write a range that contains every network.

Related: [Level9](level9.md), [Level8](level8.md), [Level6](level6.md), [Level4](level4.md), [TCP/IP (Internet layer)](internet.md)
