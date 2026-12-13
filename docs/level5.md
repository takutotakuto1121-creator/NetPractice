**English** | [日本語](level5_ja.md) · [Back to README](../README.md)

# Level5
![image](../assets/level5.png)

## Routing tables
In Level5, hosts get a new **Routes** field. This is the **routing table**, which records "which destination's packets to hand to whom".

In NetPractice each line is written as:
```
destination network => gateway (next hop)
```

- **Destination network**: which network's packets the line applies to. Written as **network address/CIDR**, like `163.138.192.0/18`.
- **Gateway** (**next hop**): the IP address to hand the packet to next. Usually **the IP address of a router interface**.

### Traffic to the same network vs. another network
When a host sends a packet, it uses the subnet mask to decide whether the destination is in **its own network**.
- **Same network**: deliver **directly**, without the routing table (this is what Levels 1–4 did).
- **Another network**: look up the routing table and hand the packet to the **gateway** of the matching line. The gateway (router) relays it to the destination.

### Conditions for a gateway
Only **an IP address in the host's own network** can be used as a gateway.
Handing a packet to the gateway is itself "direct communication inside the same network", so a gateway the host can't reach directly is useless.
In other words, the gateway must be **the IP address of the router interface on the host's side**. The IP of the interface on the other side of the router won't work.

### Default route
A line with `default` as the destination is the **default route**. `0.0.0.0/0` means the same.
/0 has a 0-bit network part, so it matches **every destination**: "hand every destination that matches no other line to this gateway".
That gateway is called the **default gateway**.

In a network with only one exit router, one default route line covers every destination.

## Explanation
### Check the setup
```
Machine A ── (R1) The Mighty Router (R2) ── Machine B
```
Machine A and Machine B are connected to **different interfaces** of the router, so they belong to **different networks**.
So for A and B to communicate (Goal 3), traffic must **go through the router**, and each host needs a route.

| interface | IP | Mask |
| --- | --- | --- |
| A1 | **?** (editable) | **?** (editable) |
| B1 | **?** (editable) | **?** (editable) |
| R1 | 87.98.173.126 (fixed) | 255.255.255.128 (/25) (fixed) |
| R2 | 163.138.213.254 (fixed) | 255.255.192.0 (/18) (fixed) |

| host | Destination | Gateway |
| --- | --- | --- |
| A | **?** (editable) | **?** (editable) |
| B | default (fixed) | **?** (editable) |

All router settings are fixed, and the router has no route field.
A router knows from the start the networks its interfaces are connected to (**directly connected networks**), so it relays between the R1 side and the R2 side without any route.

### Machine A (R1 side)
**① Put A1 in the same network as R1**

R1 is /25, so the block size is 256 - 128 = 128. R1's last octet, 126, falls in **0–127**.

- Network address: 87.98.173.**0**
- Broadcast address: 87.98.173.**127**
- Usable host addresses: 87.98.173.**1** to 87.98.173.**126**

Set A1's mask to **255.255.255.128** and pick an address that doesn't overlap with R1 (.126).

**② Set A's route**

From A, every destination other than R1 (R2, Machine B) is in another network, and the only exit is R1.
So make **R1 the gateway of the default route**.

```
default => 87.98.173.126
```

### Machine B (R2 side)
**① Put B1 in the same network as R2**

R2's mask 255.255.192.0 (/18) splits the network and host parts in the **third octet**.
The block size in the third octet is 256 - 192 = **64**, so the third octet splits into 0–63, 64–127, 128–191 and **192–255**. R2's third octet, 213, falls in **192–255**.

```
IP address   163.138.213.254   ...10001010 . 11010101 . 11111110
Subnet mask  255.255.192.0     ...11111111 . 11000000 . 00000000
---------------------------------------------------------------- AND
Network      163.138.192.0     ...10001010 . 11000000 . 00000000
```

- Network address: 163.138.**192.0**
- Broadcast address: 163.138.**255.255**
- Usable host addresses: 163.138.**192.1** to 163.138.**255.254**

The fourth octet is entirely host part, so as long as the third octet is 192–255, the fourth octet can be anything.
Set B1's mask to **255.255.192.0 (/18)** and pick an address that doesn't overlap with R2 (163.138.213.254).

**② Set B's route**

The destination is fixed to `default`, so make **R2 the gateway**.

```
default => 163.138.213.254
```

### Example answer
| interface | IP | Mask |
| --- | --- | --- |
| A1 | 87.98.173.124 | 255.255.255.128 |
| B1 | 163.138.221.254 | /18 |

| host | Destination | Gateway |
| --- | --- | --- |
| A | default | 87.98.173.126 |
| B | default | 163.138.213.254 |

### Packet flow (Goal 3: A → B)
1. The destination 163.138.221.254 is not in A's network (87.98.173.0/25), so A looks up its routing table.
2. It matches `default`, so A hands the packet to the gateway 87.98.173.126 (R1).
3. The router knows the destination is in R2's network (163.138.192.0/18), so it delivers it to B through R2.
4. B's reply goes back to A the same way, through the gateway of B's `default`, 163.138.213.254 (R2).

Note that both the **outbound** (A → B) and **return** (B → A) paths are needed. Without a return path you get "No reverse way".

### Key points
- A **routing table** is a set of "destination network => gateway" pairs that decides where to hand packets for other networks.
- The gateway must be the IP address of a router interface **in the host's own network**.
- `default` (`0.0.0.0/0`) is the **default route**, matching **every destination**. If there's only one exit, it's all you need.
- Communication needs **both the outbound and the return path**.
- When the mask splits in an earlier octet (e.g. /18), just **compute the block size in that octet**.

Related: [Level4](level4.md), [TCP/IP (Internet layer)](internet.md)
