**English** | [日本語](level4_ja.md) · [Back to README](../README.md)

# Level4
![image](../assets/level4.png)

## Routers
In Level4, a **router** is connected to the switch in addition to two hosts.

A **router** is a network device that works at **layer 3 (network layer)**.
It looks at the destination **IP address** of a packet and decides which interface to send it out of (**routing**).
Unlike a switch, it can **connect different networks**.

Characteristics of a router:
- A router has **several interfaces**, and **each interface gets its own IP address and subnet mask**.
- **Each interface belongs to a different network.** One interface is the gateway of one network.
- Seen from the nodes of the network it is connected to, each router interface is treated **just like an ordinary node in the same network**.

## Overlapping networks
A router decides which interface to send a packet out of by checking which interface's network contains the destination IP address.
So **if the networks of several interfaces of the same router overlap, it can't tell which interface to use**.
**The network ranges of a router's interfaces must not overlap.**

To check for overlap, compare the range of each interface's network (from the network address to the broadcast address).
Ranges are always split into blocks **starting from 0**, so include the network address (host part all 0s) and the broadcast address (host part all 1s) in the range.

Example: 120.80.115.1 / 255.255.255.128 (/25)
- Network range: 120.80.115.**0** to 120.80.115.**127**
- Of these, usable for hosts: 120.80.115.**1** to 120.80.115.**126**

## Explanation
### Check the setup
Host A, host B and the router interface **R1** are connected by a switch.
A switch doesn't split networks, so **A1, B1 and R1 must all be in the same network**.

| interface | IP | Mask |
| --- | --- | --- |
| A1 | 120.80.115.132 (fixed) | **?** (editable) |
| B1 | **?** (editable) | **?** (editable) |
| R1 | **?** (editable) | **?** (editable) |
| R2 | 120.80.115.1 (fixed) | 255.255.255.128 (/25) (fixed) |
| R3 | 120.80.115.244 (fixed) | 255.255.255.192 (/26) (fixed) |

The other end of Goals 2 and 3 is the router (My_Gate), but from A and B the actual peer is **R1 on the switch side**.
If R1 is in the same network, packets reach it directly, so **no routes are needed**.

### Find the ranges used by R2 and R3
R1 must not overlap with R2 and R3 of the same router. First, find the ranges of R2 and R3.

| interface | Mask | Block size | Range (last octet) |
| --- | --- | --- | --- |
| R2 | /25 | 256 - 128 = 128 | **0–127** |
| R3 | /26 | 256 - 192 = 64 | **192–255** |

```
0               127 128          191 192        255
|------ R2 ------|  |--- free ---|  |--- R3 ---|
```

Only **128–191** is free. A1's IP (.132) falls right in this range, so **the network of A1, B1 and R1 must fit inside 128–191**.

### Decide the mask
Masks that can make a network inside 128–191:

| Mask | Range of the network containing A1 (.132) | Result |
| --- | --- | --- |
| /25 (255.255.255.128) | 128–255 | NG: overlaps R3 (192–255) |
| /26 (255.255.255.192) | 128–191 | OK |
| /27 (255.255.255.224) | 128–159 | OK |
| /28 (255.255.255.240) | 128–143 | OK |

Here we use /26 (**255.255.255.192**), which uses exactly the free range (128–191). Set the masks of A1, B1 and R1 all to 255.255.255.192.
R1's `/26` and A1/B1's `255.255.255.192` are written differently but are the same mask.

```
IP address   120.80.115.132   ...01110011 . 10000100
Subnet mask  255.255.255.192  ...11111111 . 11000000
------------------------------------------------------ AND
Network      120.80.115.128   ...01110011 . 10000000
```

- Network address: 120.80.115.**128**
- Broadcast address: 120.80.115.**191**
- Usable host addresses: 120.80.115.**129** to 120.80.115.**190**

Give B1 and R1 addresses in this range that don't overlap with A1 (.132) or with each other.

**Example answer**
| interface | IP | Mask |
| --- | --- | --- |
| A1 | 120.80.115.132 | 255.255.255.192 |
| B1 | 120.80.115.133 | 255.255.255.192 |
| R1 | 120.80.115.134 | /26 |

/27 or /28 also fit in the free range, so they are correct too (e.g. with /28 the range is 128–143 and usable addresses are 129–142).

### Key points
- A router is a **layer 3** device, and **each interface belongs to a different network**.
- **Network ranges must not overlap** between interfaces of the same router. Find ranges by splitting into blocks **from 0**.
- First find the ranges of the fixed interfaces, then build your network inside the **free range**.
- Even if the peer is a router, **no routes are needed** when the peer is an interface in the same network.

Related: [Level3](level3.md), [TCP/IP (Internet layer)](internet.md), [Cables and network equipment](cables_and_network_equipment.md)
