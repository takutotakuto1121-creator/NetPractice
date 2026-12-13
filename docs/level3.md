**English** | [日本語](level3_ja.md) · [Back to README](../README.md)

# Level3
![image](../assets/level3.png)

## Switches
In Level1 and Level2 hosts were connected directly with a single cable, but in Level3 three hosts are connected through a **switch**.

A **switch** (switching hub) is a network device that works at **layer 2 (data link layer)**.
It looks at the destination **MAC address** of a frame and forwards the frame only to the port where the destination node is connected.
It learns which MAC address is on which port from the source MAC addresses of received frames and records them in a **MAC address table**.

Characteristics of a switch:
- The switch itself **has no IP address** (NetPractice doesn't show any interface for it).
- **It doesn't look at IP addresses, so it can't connect different networks.** Connecting different networks is the job of a router, which works at layer 3.
- All nodes connected to a switch must be configured to belong to **the same network**.

In other words, with a switch, IP addressing works **the same as with a direct cable**.

## Explanation
### Conditions for communication
In Goals 1 to 3, the three hosts must be able to communicate in **every combination**.
A switch doesn't split networks, so A, B and C just need to meet these conditions:
1. **All subnet masks are the same**
2. **All network addresses are the same**
3. **No IP addresses overlap**
4. **No one uses the network address or the broadcast address**

### Check the fixed values
| interface | IP | Mask |
| --- | --- | --- |
| A1 | 104.198.160.125 (fixed) | **?** (editable) |
| B1 | **?** (editable) | **?** (editable) |
| C1 | **?** (editable) | 255.255.255.128 (/25) (fixed) |

The fixed values are A1's IP and C1's mask. Use these two to decide the network.

### Decide the mask
C1's mask is fixed at **255.255.255.128**, so everyone's mask must be **255.255.255.128**.
Set A1's and B1's masks to 255.255.255.128 too.

### Find the network range
A1's IP is fixed, so put everyone in A1's network.
/25 has a block size of 256 - 128 = **128**, so the last octet splits into two networks: **0–127** and **128–255**.
A1's last octet is 125, which falls in **0–127**.

```
IP address   104.198.160.125   ...10100000 . 01111101
Subnet mask  255.255.255.128   ...11111111 . 10000000
------------------------------------------------------ AND
Network      104.198.160.0     ...10100000 . 00000000
```

- Network address: 104.198.160.**0**
- Broadcast address: 104.198.160.**127**
- Usable host addresses: 104.198.160.**1** to 104.198.160.**126**

Give B1 and C1 addresses in this range that don't overlap with A1 (.125) or with each other.
Note that 104.198.160.**128** and above belong to another network (128–255).

**Example answer**
| interface | IP | Mask |
| --- | --- | --- |
| A1 | 104.198.160.125 | 255.255.255.128 |
| B1 | 104.198.160.123 | 255.255.255.128 |
| C1 | 104.198.160.124 | 255.255.255.128 |

### Key points
- A switch is a **layer 2** device; it has no IP address and **can't connect different networks**.
- Hosts connected to a switch must all be in **the same network** (same mask, same network address).
- Use the fixed values (IP and mask) to find **a network range that fits everyone**.

Related: [Level2](level2.md), [Cables and network equipment](cables_and_network_equipment.md), [Ethernet](ethernet.md)
