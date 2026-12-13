**English** | [日本語](network_basics_ja.md) · [Back to README](../README.md)

# Network Basics
## Computer networks
A **computer network** is a set of connected computers that send and receive data to and from each other.
### Benefits
- Data and resources can be shared.
- Information can be sent and received quickly and cheaply, over long distances and to many people.

## LAN and WAN
- A **LAN** (Local Area Network) is a network covering a small area such as a building or a campus. You build it yourself.
- A **WAN** (Wide Area Network) is a wide-area network built by connecting geographically separated LANs. The service is provided by **telecommunications carriers**.

## The Internet
The **Internet** is a worldwide network built through carriers called **ISPs** (**Internet Service Providers**).
It interconnects networks all over the world using a technology called **TCP/IP**.
It is a kind of WAN.

A company network built with Internet technology (TCP/IP) is called an **intranet**. It lets people share applications and information whose use is restricted.
Several intranets connected together are called an **extranet**.

## Servers and clients
- Software that provides a certain function is called an **application**.
- A computer that provides the services of its own applications to others is called a **server**.
- A computer that uses the services of applications owned by others is called a **client**.

## Network user applications
Applications that use the network are called **network user applications**.

Among them, those that run and finish automatically when the user starts them or at a preset time are called **batch applications**.
Those in which data is exchanged between a client and a server are called **interactive applications**.
Those in which data is exchanged between clients are called **real-time applications**.

## How data is sent
Computers convert any information into **binary** data. Binary data is also simply called **binary data**.
To send binary data, it is converted into **electrical signals**.
Information travels in this order: human-readable information → binary data → electrical signals → binary data → human-readable information.

Converting information into binary data is called **encoding**, and converting it back is called **decoding**. A table that assigns a number to each character in the world is called a **character encoding**. There are many character encodings, such as EUC, Shift_JIS and Unicode.

If the character encoding set on the sender differs from the one set on the receiver, decoding fails on the receiving side and the text becomes garbled (**mojibake**).

When binary data is sent, it is converted into an electrical signal where **0 = power OFF** and **1 = power ON**. When the electrical signal arrives, the receiver converts it back into binary data so the computer can handle it.

## Bandwidth
The amount of information that can be sent in one second is called **bandwidth**.
Since the amount of data that can be sent per second grows with the bandwidth, the word came to be used **in the same sense as communication speed**. The unit is usually **bps** (**bits per second**), the number of bits that can be sent per second.

## Communication problems
When the network becomes crowded, for example by large data transfers, and communication becomes difficult, this is called **congestion**. Signals may arrive at the destination earlier or later than expected; this is called **jitter**. Jitter degrades data and causes, for example, broken audio and video.

## Nodes and links
A **node** is a device on the network: a computer, a printer, a router, etc. A **link** is the path data takes between two nodes: a cable, a telephone line, etc.

## Topology
A **topology** is the way nodes are connected. Which topology to choose depends on the purpose, such as keeping costs down or improving fault tolerance.

![image](../assets/topology.png)
Image taken from [here](http://www.kogures.com/hitoshi/webtext/nw-lan-topology/index.html).

### Bus topology
A topology in which several nodes are connected to a single **coaxial cable** called a **bus** is a **bus topology**. **Terminators** (**terminating resistors**) are attached to the ends of the bus to prevent noise from reflected electrical signals. A single break makes the whole network stop working, and it is hard to extend, so it is rarely used today.

### Star topology
A topology in which nodes are connected around a single **concentrator** (**hub**) is a **star topology** (or **hub and spoke**). It is easy to handle, fault-tolerant and easy to extend, so it is the most common topology for building LANs today.

To support many nodes, hubs are sometimes connected to each other to extend the star topology; this is called an **extended star topology**.

### Ring topology
A topology in which nodes are connected in a ring is a **ring topology**. A signal called a **token** circulates, and only the node that receives it can send data. Since nodes send in turn, no data collisions occur inside the topology.

### Mesh topology
A topology in which nodes are connected like a net is a **mesh topology**. Connecting all nodes is a **full mesh**; connecting only important nodes is a **partial mesh**. It is costly but has high **redundancy** (other paths can cover for a failure).

## Types of communication
There are three main ways to send data inside a network: **unicast** (one to one), **broadcast** (one to all) and **multicast** (one to a specific group).
