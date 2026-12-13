**English** | [日本語](ethernet_ja.md) · [Back to README](../README.md)

# Ethernet
## Ethernet
Ethernet is a computer network technology that defines the physical layer and the data link layer.
Almost all LANs use Ethernet for their physical and data link layers. Today it is also used in WANs, and it keeps evolving as networks develop.

## Ethernet specifications
There are two Ethernet standards: **DIX Ethernet** and **IEEE 802.3**.
The IEEE (Institute of Electrical and Electronics Engineers) promotes LAN standardization and keeps contributing to the evolution of Ethernet as network technology develops.

## IEEE specification
The IEEE further split the data link layer into the **MAC sublayer** (Media Access Control) and the **LLC sublayer** (Logical Link Control).
The MAC sublayer defines rules for transmitting frames that depend on the medium, such as cables or wireless. Standards are defined per medium: Ethernet is IEEE 802.3, Token Ring is IEEE 802.5, and so on.
The LLC sublayer defines a common, medium-independent standard, **IEEE 802.2**.

## Ethernet frames
![iamge](../assets/frame.png)

Image taken from [here](https://ascii.jp/elem/000/000/427/427324/).

There are two kinds of Ethernet frames: the **DIX format** and the **IEEE 802.3 format**. **The DIX format is the most common**, because it is used by TCP/IP, which supports the Internet.
Both formats have a similar structure, and every node running Ethernet supports both.
Each element of a frame is called a **field**.

## MAC addresses
A **MAC address** is a number (address) given without duplicates at manufacturing time to a computer's NIC or to each port of a network device. It is used at the data link layer (layer 2) to identify the source and destination of a frame.
It is also called a physical address or hardware address.
It is 48 bits (6 bytes), written as 12 hexadecimal digits separated by `-`, `:` or `.`.

## Structure of a MAC address
Example: 00-00-0A-11-F4-5C
The first 24 bits of a MAC address are the **OUI** (Organizationally Unique Identifier), a number the IEEE assigns to each manufacturer. The OUI is also called the vendor code.
The last 24 bits are a number the manufacturer assigns to the product, also called the serial number.

## Special MAC addresses
To send by unicast, set the other node's MAC address as the destination.
To send by broadcast, set the **broadcast MAC address** (**FFFF.FFFF.FFFF**) as the destination. The frame sent is called a **broadcast frame**.
To send by multicast, set the **multicast MAC address** configured for the multicast group.

## Naming of Ethernet standards
Example: 100BASE-TX
IEEE 802.3 offers many standards depending on the medium.
A name has three parts: **speed** (100), **transmission method** (BASE) and **cable type** (TX).

## Auto-negotiation
A function that detects the difference in standards between nodes and automatically chooses the best one is called **auto-negotiation**.
Devices with auto-negotiation enabled send each other **FLP** (**Fast Link Pulse**) signals announcing their own standards, and agree on one.
Devices without auto-negotiation emit signals called NLP (Normal Link Pulse) or idle.

## Ethernet media access control (CSMA/CD)
**CSMA/CD** is a media access control method used by Ethernet.

- CS: **Carrier Sense**. Check whether data can be sent. If there is no **carrier** (signal on the network) — the idle state — for a certain time (the **IFG**: Interframe Gap), the node decides it can send.
- MA: **Multiple Access**. Every host on the network has an equal right to send.
- CD: **Collision Detection**. Detect collisions and resend after a **backoff**.
When the sending host detects a collision it stops sending, and a signal announcing the collision (a **jam signal**) is immediately sent to all hosts.

## Full duplex / half duplex
**Full duplex** communication can send and receive at the same time. **Half duplex** cannot.
Full duplex is faster and more efficient, and no collisions occur. Full duplex is the norm today.
CSMA/CD is used in half-duplex Ethernet. It is not needed in full duplex, where collisions do not occur.

## Conditions for full duplex
Full duplex works only when these three conditions are met:
- The nodes support full duplex.
- The concentrator is a switch. (With a hub, communication is half duplex.)
- The connection is point-to-point (1:1).

## Repeater
A **repeater** is a layer 1 device with only the repeater function (amplifying and regenerating the waveform). It is a hub without the concentrator function.

## Characteristics of layer 2 devices
Unlike L1 devices, L2 devices such as bridges and switches read frames, so they can handle MAC addresses — information that identifies nodes.
By learning them, they can avoid sending to nodes that don't need the frame.

## Filtering
Both switches and bridges determine which port the destination MAC address is connected to and forward the frame only to that port. This is called **filtering**.
Rather than picking the right port, think of filtering as a hub's "send out of every port" with an added function that closes the wrong ports.

Both switches and bridges remember which device MAC address is on which port in a **MAC address table**.
Filtering is done by looking up the MAC address table.
Cisco calls it the **CAM table** (Content Addressable Memory table).

There are two ways to build it: **dynamic** (created automatically by the device) and **static** (registered manually by an administrator).
In dynamic mode, every time a frame comes in, the **source MAC address** is registered with the **receiving port**.
Dynamically created entries have an expiry called the **aging time**.

If the frame's destination address is not in the MAC address table, switches and bridges send it to every connected port, like a hub. This is called **flooding**.

## Switches vs. bridges
A switch identifies the port to forward to, but a bridge only identifies "whether the destination is on the receiving port's side".
A bridge decides in software (its own CPU), so it is slow. A switch decides in hardware (ASICs, chips built for switching tasks such as MAC learning and forwarding), so it is fast.
A bridge usually has only 2 ports. A switch can have 3 to several hundred ports (high port density).

## Collision domains
![image](../assets/domain.png)

Image taken from [here](https://kanda-it-school-kensyu.com/network-basic1-contents/network-basic1_ch07/network-basic1_0702/).

The area a collision spreads to is called a **collision domain** (sometimes also called a segment).
Layer 1 devices (hubs, repeaters) are all half duplex, so **all the links connected to them form one collision domain**. **Cascading** (connecting hub to hub) enlarges the collision domain further.
A larger collision domain means more collisions, more retransmissions and lower performance.

Since layer 2 devices (and layer 3 devices) send data only to the right port based on the MAC address, they **split the collision domain per port**. (Bridges were originally made for this purpose.)
Connecting one host per switch port to split collision domains as finely as possible is called **microsegmentation**.

## Characteristics of layer 3 devices
Layer 3 devices enable communication with non-adjacent nodes and interconnect different networks.
They choose the best path among several and forward packets efficiently (routing).
Layer 3 devices **split the broadcast domain (the area a broadcast reaches) per port**. Layer 2 devices, on the other hand, relay broadcasts.

## Routers vs. layer 3 switches
Think of an L3 switch as an L2 switch improved to handle the network layer (packet processing). So it is mainly used with Ethernet.
A router is an all-round network device that supports not only Ethernet but also various WAN services.
With further development, the weaknesses of both have become small and the difference is now blurry.
