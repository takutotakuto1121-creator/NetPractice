**English** | [日本語](level2_ja.md) · [Back to README](../README.md)

# Level2
![image](../assets/level2.png)

## Subnet masks not on octet boundaries
Level1 only used masks such as 255.255.255.0 (/24) and 255.255.0.0 (/16), where **the network and host parts split at an octet boundary**.
In reality, **the split can be at any bit**.

| Subnet mask | CIDR | Last octet (binary) | Addresses | Usable hosts |
| --- | --- | --- | --- | --- |
| 255.255.255.0 | /24 | 00000000 | 256 | 254 |
| 255.255.255.128 | /25 | 10000000 | 128 | 126 |
| 255.255.255.192 | /26 | 11000000 | 64 | 62 |
| 255.255.255.224 | /27 | 11100000 | 32 | 30 |
| 255.255.255.240 | /28 | 11110000 | 16 | 14 |
| 255.255.255.248 | /29 | 11111000 | 8 | 6 |
| 255.255.255.252 | /30 | 11111100 | 4 | 2 |

The number of addresses is **2^(number of host bits)**, and the number of usable hosts is that minus 2 (the network address and the broadcast address).

## Addresses you must not use
Besides network and broadcast addresses, there are **reserved addresses** that can't be assigned to hosts:
- **127.0.0.0/8**: **loopback addresses**. They mean "myself"; traffic to 127.x.x.x never leaves the host and comes back to it, so they can't be used to talk to other hosts.
- **0.0.0.0/8**: a special address meaning "this network".
- **224.0.0.0 to 255.255.255.255**: multicast (class D) and experimental (class E) addresses.

## Explanation
### Goal 1: host A ⇔ host B
| interface | IP | Mask |
| --- | --- | --- |
| A1 | **?** (editable) | 255.255.255.224 (/27) (fixed) |
| B1 | 192.168.139.222 (fixed) | **?** (editable) |

Unlike Level1, **the mask can be edited too**.
To be in the same network, **the masks must match** first. A1's mask is fixed, so set B1's mask to **255.255.255.224** as well.

With /27 the block size is 256 - 224 = **32**. 222 falls in the block **192–223**.

- Network address: 192.168.139.**192**
- Broadcast address: 192.168.139.**223**
- Usable host addresses: 192.168.139.**193** to 192.168.139.**222**

Give A1 an address in this range that doesn't overlap with B1 (anything but .222).
Note that 192.168.139.**224** and above belong to another network.

**Example answer: A1 = 192.168.139.220, B1 mask = 255.255.255.224**

### Goal 2: host C ⇔ host D
| interface | IP | Mask |
| --- | --- | --- |
| C1 | **?** (editable) | 255.255.255.252 (/30) (fixed) |
| D1 | **?** (editable) | /30 (fixed) |

C1's mask is `255.255.255.252` and D1's is `/30`: **written differently, but the same mask**.
255.255.255.252 in binary starts with thirty 1s, so it is /30.

Both IPs are editable, so **choose one /30 network yourself** and assign two addresses from it.
A /30 has a block size of 256 - 252 = **4** and **only 2** usable hosts. It is often used to connect two devices directly (point-to-point).

For example, if you choose 200.2.1.0/30:

- Network address: 200.2.1.**0**
- Broadcast address: 200.2.1.**3**
- Usable host addresses: 200.2.1.**1**, 200.2.1.**2**

There are only two usable addresses, so give one to C1 and one to D1.

**Example answer: C1 = 200.2.1.2, D1 = 200.2.1.1**

Watch out:
- The last octet must not be **a multiple of 4 (network address)** or **a multiple of 4 minus 1 (broadcast address)**.
  - e.g. 200.2.1.3 and 200.2.1.4 are the broadcast address and network address of different networks (0–3 and 4–7), so they don't work.
- **127.x.x.x (loopback addresses) can't be used.** The initial value may start with 127, so always change it.

### Key points
- Subnet masks can split at **any bit**, not only at octets.
- To be in the same network, **the masks must match too**. Masks written differently, like `255.255.255.252` and `/30`, can be the same.
- Reserved addresses such as **127.0.0.0/8 (loopback)** can't be used for hosts.

Related: [Level1](level1.md), [TCP/IP (Internet layer)](internet.md)
