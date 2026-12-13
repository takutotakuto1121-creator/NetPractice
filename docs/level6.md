**English** | [日本語](level6_ja.md) · [Back to README](../README.md)

# Level6
![image](../assets/level6.png)

## The Internet
In Level6, the **Internet** (the globe icon) is connected beyond the network.
The peer in the goal, "Somewhere on the Net", is a node **somewhere** on the Internet; it has no specific IP address.

In NetPractice the Internet has a **Routes** field (routing table), just like hosts and routers.
The Internet, too, can't deliver packets unless it knows "which destination's packets to hand to whom".

### Outbound path: send traffic with no fixed destination with `default`
A peer on the Internet can't be narrowed down to a single destination network.
So hosts and routers use `default` (`0.0.0.0/0`) to say "hand **every** destination I don't know to the Internet side".

### Return path: tell the Internet about your network
The Internet is a collection of a huge number of networks, and it **doesn't know where your network is from the start**.
So that replies from the Internet come back, the Internet's routing table needs a route saying "**hand packets for this network to this router**".

```
your network => your router's Internet-side interface
```

Don't use `default` as the destination of the Internet's route.
From the Internet's point of view, this router is just one of many network gateways. "Hand every destination to this router" is impossible in reality, so specify **only your own network** as the destination.

## Which way does a router's routing table point?
A router has several interfaces, but its routing table is **one per router, not one per interface**.
So a line of the table doesn't say "which interface side this route is on".

### A router is a fork in the road
```
Internet ─── (R2) router (R1) ─── A
```
When a router receives a packet, it decides "**send it out the R1 side or the R2 side**".

### What a router knows from the start
A router knows from the start the routes to **the networks next to its own interfaces** (directly connected networks):
- Next to R1: 113.86.102.128 to 113.86.102.255 (where A is)
- Next to R2: 163.172.250.0 to 163.172.250.15

If the destination is in one of these ranges, it can send it out that interface without anything in the table.

### What a router doesn't know
It doesn't know routes to **distant networks that are not next to it** (beyond the Internet). Only those go in the table.
```
default => 163.172.250.1
```
Meaning: "**hand any destination I don't know to 163.172.250.1**"

### How to tell the direction
Which way a line points is decided by **which interface's neighboring network contains the address on the right of `=>` (the gateway)**.

| interface | Neighboring network range | Contains 163.172.250.1? |
| --- | --- | --- |
| R1 | 113.86.102.128 to 113.86.102.255 | No |
| R2 | 163.172.250.0 to 163.172.250.15 | **Yes** |

163.172.250.1 is next to R2, so this line is a route that "**sends out the R2 side (Internet side)**".

The gateway must be inside the neighboring network of one of the interfaces. A gateway that isn't in any of them can't be reached directly, so it is useless.
If the router's table has several lines, look at each line's gateway and decide "this line goes out the R◯ side".

## Explanation
### Check the setup
```
Internet ── (R2) gate.non-real.com (R1) ── switch S ── (A1) webserv.non-real.com
```

| interface | IP | Mask |
| --- | --- | --- |
| A1 | 113.86.102.227 (fixed) | **?** (editable) |
| R1 | **?** (editable) | 255.255.255.128 (/25) (fixed) |
| R2 | 163.172.250.12 (fixed) | 255.255.255.240 (/28) (fixed) |

| Device | Destination | Gateway |
| --- | --- | --- |
| host A | **?** (editable) | **?** (editable) |
| router R | **?** (editable) | 163.172.250.1 (fixed) |
| Internet | **?** (editable) | 163.172.250.12 (fixed) |

Unlike Level5, **the router has a Routes field too**.
The router knows the routes to its directly connected networks (R1 side, R2 side) from the start, but **doesn't know routes to networks on the Internet**, so they must be set.

### ① Put A1 and R1 in the same network
R1 is fixed at /25, so the block size is 256 - 128 = 128. A1's last octet, 227, falls in **128–255**.

```
IP address   113.86.102.227   ...01100110 . 11100011
Subnet mask  255.255.255.128  ...11111111 . 10000000
------------------------------------------------------ AND
Network      113.86.102.128   ...01100110 . 10000000
```

- Network address: 113.86.102.**128**
- Broadcast address: 113.86.102.**255**
- Usable host addresses: 113.86.102.**129** to 113.86.102.**254**

Set A1's mask to **255.255.255.128**, and give R1 an address in this range that doesn't overlap with A1 (.227).

### ② Set host A's route
From A, the peer on the Internet is in another network, and the only exit is R1.
So make **R1 the gateway of the default route**.

```
default => 113.86.102.195 (R1's IP)
```

### ③ Set the router's route
The gateway is fixed at 163.172.250.1. This is the address of the next router on the Internet side, in the same network as R2.

R2 is /28, so the block size is 256 - 240 = 16. R2's last octet, 12, falls in **0–15**, and 163.172.250.1 is in the same block, so it can be the gateway.

The destination on the Internet isn't fixed, so the destination is **default**.

```
default => 163.172.250.1
```

### ④ Set the Internet's route (return path)
The gateway is fixed at 163.172.250.12 (R2). Set the destination to **the network A1 belongs to**.

```
113.86.102.128/25 => 163.172.250.12
```

Write the destination as network address/CIDR: combine the network found in ①, 113.86.102.128, with R1's and A1's mask, /25.

### Example answer
| interface | IP | Mask |
| --- | --- | --- |
| A1 | 113.86.102.227 | 255.255.255.128 |
| R1 | 113.86.102.195 | /25 |

| Device | Destination | Gateway |
| --- | --- | --- |
| host A | 0.0.0.0/0 | 113.86.102.195 |
| router R | default | 163.172.250.1 |
| Internet | 113.86.102.128/25 | 163.172.250.12 |

### Packet flow (A → Somewhere on the Net)
1. The destination is not in A's network (113.86.102.128/25), so A looks up its routing table. It matches `0.0.0.0/0`, so A hands the packet to R1 (113.86.102.195).
2. The destination is not in a directly connected network, so the router looks up its table. It matches `default`, so the router hands it to 163.172.250.1.
3. The Internet delivers it to the destination.
4. The reply matches the Internet's route `113.86.102.128/25`, so it is handed to R2 (163.172.250.12).
5. The router knows the destination is in the R1-side network, so it delivers it to A through R1.

### Common mistakes
- **Misspelling `default`** (e.g. `defualt`): it isn't treated as a valid destination, so there is no route. You get "No forward way".
- **Setting the Internet's route to `default`**: tell the Internet only your own network as the destination.
- **The network in the Internet's route is off**: e.g. `113.86.102.0/31` only contains .0 to .1, so it doesn't reach A1 (.227). Compute A1's network correctly.
- **Using an address outside the network as the host's gateway**: e.g. 113.86.102.1 is outside A1's network (128–255), so it can't be reached directly.

### Key points
- Traffic with no fixed destination, like a peer on the Internet, is handed to the exit router with **`default`**.
- Routers, too, need **routes set in Routes** for networks that aren't directly connected.
- Which interface side a line of a router's table points to is decided by **which interface's neighboring network contains the gateway**.
- Set a **return path** on the Internet too (your network => your router's Internet-side interface).
- The destination of the Internet's route is **your network's network address/CIDR**, not `default`.

Related: [Level5](level5.md), [TCP/IP (Internet layer)](internet.md)
