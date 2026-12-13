**English** | [日本語](internet_ja.md) · [Back to README](../README.md)

# TCP/IP (Internet Layer)
## OSI and TCP/IP
OSI is a theory-oriented protocol stack born at the ISO; partly because it is difficult, it did not spread much.
TCP/IP, on the other hand, is a practical protocol stack born in the United States. It spread together with the Internet and became the de facto standard.

## The TCP/IP protocol stack
![image](../assets/osi_tcpip.png)

Image taken from [here](https://kanda-it-school-kensyu.com/network-basic1-contents/network-basic1_ch02/network-basic1_0202/).

The **TCP/IP protocol stack** is the standard protocol of the Internet, a **de facto standard** (a standard in practice). It is standardized by **RFCs** (RFC 791).
It is built around two protocols, **TCP** and **IP**, and has 4 layers.
The figure shows how the layers of the OSI and TCP/IP protocol stacks correspond.

## RFC
An **RFC** (**Request For Comments**) is a document that publishes technical specifications, mainly about the Internet.
All RFC documents are published on the Internet.
They are issued by the IETF (Internet Engineering Task Force), which defines the technical standards of the Internet.

## Encapsulation / decapsulation
TCP/IP also has the concepts of encapsulation and decapsulation.
The name of a **PDU** depends on the protocol whose header was added (when the transport layer protocol is TCP).

| Layer | What is added | PDU name |
| --- | --- | --- |
| Application layer | HTTP header + data | Message |
| Transport layer | TCP header | **TCP segment** |
| Internet layer | IP header | **Packet** (IP datagram) |
| Link layer | Ethernet header + FCS (trailer) | **Frame** |

## Main protocols of the internet and transport layers
| Layer | Main protocols |
| --- | --- |
| Transport layer | **TCP** (provides reliable communication), **UDP** (provides fast communication) |
| Internet layer | **IP** (loosely provides a way to carry packets end to end), **ICMP** (helper for IP; reports communication status and errors), **ARP** (finds a MAC address from an IP address) |

## Layer 3: Network layer
The **network layer** is the group of protocols about end-to-end communication.
It defines the protocols needed for end-to-end communication across networks:
- Rules for identifying the source and destination of data (logical addresses)
- Rules for choosing a path
- Rules for sending data out

**End-to-end** means the whole path between the source and the destination of the data.

## IP
**IP** (**Internet Protocol**) is the central protocol of the network / internet layer. It enables end-to-end communication using **IP addresses**.
An IP address is like a postal address in the wide world of networks. It is assigned so that it does not overlap anywhere in the world.
Unlike a MAC address, the IP address given to a node can change depending on the situation (a logical address).

### Characteristics of IP
- **Connectionless**: send and forget. It does not care whether the data arrived correctly.
- **Best effort**: no guarantee, but it does its best. It provides simple mechanisms to improve reliability.
- **No data recovery**: discarded data stays discarded (it does not ask for retransmission).

⇒ When needed, other protocols (such as TCP) make up for this.

## Overview of IP addresses
IP has versions; the most widespread is **IPv4**. However, IPv4 is running out of addresses to assign (**IP address exhaustion**), so **IPv6** is now being deployed to solve this.
In IPv4 an IP address is 32 bits, made of a **network part** that identifies the network and a **host part** that identifies each node.

Example: `172.1.2.3` = `10101100 00000001 00000010 00000011`

## The IP header (IPv4) in detail
The IPv4 header contains not only the **source IP address** and **destination IP address**, which are key to end-to-end communication, but also many fields needed while sending the data.
The core fields of the IP header take **20 bytes** in total.
In special situations such as testing or debugging, up to 40 bytes can be added to the header as "options".

The main fields are:

| Field | Content |
| --- | --- |
| Version | IPv4 or IPv6 |
| Header length | Length of the IP header (in 32-bit units) |
| Type of service (ToS) | Priority of the data; mainly holds control information for **QoS** |
| Total length | Length of the whole packet |
| Identification / flags / fragment offset | Information used for fragmentation |
| TTL (time to live) | Lifetime of the packet |
| Protocol | Number identifying the upper-layer protocol |
| Header checksum | Error check for the IP header |
| Source IP address / destination IP address | IP addresses of the packet's source / destination |
| Options / padding | Variable length (0–40 bytes) |

### Fragmentation
If the data to send exceeds the **MTU** (the maximum size that can be sent at once), it is split into pieces that fit in the MTU before being sent.
This is called **fragmentation**.
For example, sending 2800 bytes with an MTU of 1200 bytes splits the data into 1200 + 1200 + 400 bytes, and each fragment gets an identification, flags and an offset. The destination reassembles them into the original 2800 bytes.

### TTL (Time To Live)
The lifetime of a packet; more precisely, **the number of routers it can pass through**.
Each router decrements the value by 1 when it forwards the packet, and when it reaches 0 the router stops forwarding and discards it.
This prevents problems such as data being forwarded around the network forever.

### Protocol (field)
A number identifying the upper-layer protocol. The numbers are defined by **IANA** (now under ICANN).
(e.g. ICMP is 1, TCP is 6, UDP is 17)

### IP address classes
| | Class A | Class B | Class C | Class D |
| --- | --- | --- | --- | --- |
| Use | Large networks | Medium networks | Small networks | IP multicast |
| Example | 10.0.0.1 | 172.16.0.1 | 192.168.0.1 | 224.0.0.3 |
| Max hosts | 16,777,214 | 65,534 | 254 | - |
| Max networks | 254 | 65,534 | 16,777,214 | - |

## Communication across networks (default gateway)
When a node communicates with another network, the data is first sent to a **router**.
A router has an IP address for each port connected to a network (e.g. 192.168.1.254 / 192.168.2.254 / 192.168.3.254). The IP address of the router that a node uses as its exit to other networks is called the **default gateway**.

## ARP
**ARP** (**Address Resolution Protocol**) is a protocol for finding the MAC address (layer 2 address) tied to an IP address.
This process of finding a MAC address from an IP address is called **address resolution**.
A node broadcasts "who has this IP address?" to every node in the network (an **ARP request**), and the node that recognizes itself replies with its MAC address. This is needed to decide the destination MAC address of a frame.
(The destination MAC address of a broadcast is `FFFF.FFFF.FFFF`.)

An **ARP table** is used to avoid broadcasting again and again.
The information saved in the ARP table is called the **ARP cache**, and it is removed after a certain time. If the destination IP address is in the ARP table, no ARP request is needed.

### ARP across networks
When the destination is in another network, the frame is sent to the **default gateway**.
So the source node uses ARP to find the MAC address of the default gateway (the router's port) and sends the frame there.

### ARP commands
| Operation | Windows | Cisco IOS |
| --- | --- | --- |
| Show the ARP table | `arp -a` | `show ip arp` |
| Clear the ARP table immediately | `arp -d` | `clear arp-cache` |

## ICMP
**ICMP** (**Internet Control Message Protocol**) is a protocol for carrying error reports and query information.
It makes up for IP, which as a best-effort protocol does not check communication status or errors, and is used together with IP.
ICMP is an internet layer protocol that sits on top of IP.

### ICMP format
After the IP header come the following fields and data:
- **Type** (8 bits): number giving the kind of message
- **Code** (8 bits): number giving the details of the message
- **Checksum** (16 bits): for error checking

| Type | Meaning | Kind |
| --- | --- | --- |
| 0 | Echo reply | Query |
| 3 | Destination unreachable (the code gives the actual cause) | Error |
| 5 | Redirect | Error |
| 8 | Echo request | Query |
| 11 | Time exceeded (TTL exceeded, or timeout while reassembling fragments) | Error |

### ping
**ping** is a command used to check whether you can communicate with a specific node.
It sends an **echo request** (type 8), and if the target node returns an **echo reply** (type 0), the connection is OK.
(A node that receives an echo request is required to return an echo reply.)
One ping usually sends several echo requests. (Windows sends 4 by default.)

### traceroute
**traceroute** is a command for getting the path to a specific node.
The command depends on the OS: `tracert` on Windows, `traceroute` on Cisco IOS.
Each router decrements the TTL by 1, and when it reaches 0 that router sends an error report (time exceeded) back to the source.
traceroute uses this: it sends with TTL=1 and records the node that reports the error, then sends with TTL=2 and records that node, and so on, increasing the TTL each time to get the path.
