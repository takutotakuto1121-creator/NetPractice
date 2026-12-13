**English** | [日本語](level1_ja.md) · [Back to README](../README.md)

# Level1
![image](../assets/level1.png)

## IP addresses
An **IP address** is a 32-bit number that identifies a node (its interface) on a network.
It is split into four 8-bit parts, each written in decimal (0–255).

Example: 104.94.23.12
```
104      . 94       . 23       . 12
01101000 . 01011110 . 00010111 . 00001100
```

An IP address has two parts: the **network part** (which network it belongs to) and the **host part** (which node in that network).
The **subnet mask** below shows where the network part ends.

## Subnet masks
A **subnet mask** is a 32-bit value with **1s for the network part and 0s for the host part** of an IP address.
**CIDR notation**, which writes the number of 1s after a `/`, is also common.

| Subnet mask | CIDR | Network part | Host part |
| --- | --- | --- | --- |
| 255.0.0.0 | /8 | First 8 bits | Remaining 24 bits |
| 255.255.0.0 | /16 | First 16 bits | Remaining 16 bits |
| 255.255.255.0 | /24 | First 24 bits | Remaining 8 bits |

A **bitwise AND** of the IP address and the subnet mask gives the **network address**.

```
IP address   104.94.23.12   01101000.01011110.00010111.00001100
Subnet mask  255.255.255.0  11111111.11111111.11111111.00000000
---------------------------------------------------------------- AND
Network      104.94.23.0    01101000.01011110.00010111.00000000
```

### Addresses that can't be used for hosts
Addresses whose host part is **all 0s** or **all 1s** have special meanings, so they can't be assigned to hosts.
- Host part all 0s: the **network address** (represents the network itself)
- Host part all 1s: the **broadcast address** (addressed to every node in the network)

## Explanation
### Conditions for communication
For nodes connected directly, without a router, to communicate, these conditions must be met:
1. **They belong to the same network** (their network addresses match)
2. **Their IP addresses don't overlap**
3. **They don't use the network address or the broadcast address**

Communicating with a node in another network needs a router (default gateway), but Level1 has no router.
So the task of this level is to **set the IP address so it is in the same network as the other host**.

### Goal 1: host A ⇔ host B
| interface | IP | Mask |
| --- | --- | --- |
| B1 (fixed) | 104.94.23.12 | 255.255.255.0 (/24) |
| A1 (editable) | **?** | 255.255.255.0 (/24) |

The mask is /24, so **the first 3 octets (104.94.23) are the network part** and the last octet is the host part.

- Network address: 104.94.23.**0**
- Broadcast address: 104.94.23.**255**
- Usable host addresses: 104.94.23.**1** to 104.94.23.**254**

Pick an address in this range that doesn't overlap with B1 (anything but .12).

**Example answer: A1 = 104.94.23.13**

### Goal 2: host C ⇔ host D
| interface | IP | Mask |
| --- | --- | --- |
| C1 (fixed) | 211.191.232.75 | 255.255.0.0 (/16) |
| D1 (editable) | **?** | 255.255.0.0 (/16) |

The mask is /16, so **the first 2 octets (211.191) are the network part** and the last 2 octets are the host part.

- Network address: 211.191.**0.0**
- Broadcast address: 211.191.**255.255**
- Usable host addresses: 211.191.**0.1** to 211.191.**255.254**

The host part is wider than in Goal 1, so the third octet can be changed freely too (e.g. 211.191.0.1 or 211.191.100.100 also work).
Pick an address that doesn't overlap with C1 (anything but 211.191.232.75).

**Example answer: D1 = 211.191.232.76**

### Key points
- Directly connected hosts must belong to **the same network**.
- The range of the network part is decided by the **subnet mask**.
- A host part of **all 0s (network address)** or **all 1s (broadcast address)** can't be used.
- **Don't duplicate IP addresses** in the same network.

Related: [TCP/IP (Internet layer)](internet.md)
