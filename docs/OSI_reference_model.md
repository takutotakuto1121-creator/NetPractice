**English** | [日本語](OSI_reference_model_ja.md) · [Back to README](../README.md)

# The OSI Reference Model
## Protocols
A rule for communication is called a **protocol**. Unless the sender and the receiver use the same protocol, data cannot get through.

## Protocol stacks
A set of communication protocols grouped by role is called a **protocol stack**, **network architecture** or **protocol suite**.

In the past, each manufacturer built its own protocol stack that only worked between its own products. These stacks were not compatible, so to build a network you had to use PCs from a single manufacturer.

To solve this, the **OSI reference model** was created as a worldwide standard protocol stack that lets different machines communicate. OSI stands for **Open Systems Interconnection**.
It was defined by the **ISO** (International Organization for Standardization).

## The OSI reference model
The OSI reference model splits the functions a network needs into **7 layers** and defines the protocols needed in each layer. The layers are also called layer 1, layer 2, ... or L1, L2, ...
Separating protocols by layer (**layering**) makes the role of each protocol clear, and when something changes, only a minimal part has to change.

![image](../assets/osi.png)
Image taken from [here](https://www.qsfptek.com/ja/qt-news/tcp-ip-vs-osi-what-is-the-difference.html?srsltid=AYCX9vLYuH_5hG0LvtGuZa6tvCbz3h1a8ZNc-mAMFPQNAjWPffGbo83o).

### Layer 1: Physical layer
The **physical layer** is the group of protocols about devices and electrical signals. It defines the protocols needed to carry signals reliably between two nodes.

### Layer 2: Data link layer
The **data link layer** is the group of protocols about communication between adjacent nodes.
It defines the protocols needed for reliable communication between two nodes.

### Layer 3: Network layer
The **network layer** is the group of protocols about end-to-end communication.
It defines the protocols needed for end-to-end communication across networks.
**End-to-end** means the whole path between the source and the destination of the data.

### Layer 4: Transport layer
The **transport layer** is the group of protocols about the reliability of communication.
It defines how to communicate, how to check the state of the connection, how to handle errors, and so on, so that communication works as expected.

### Layer 5: Session layer
The **session layer** is the group of protocols about connections between applications.
It defines the protocols for logical connections between applications.

### Layer 6: Presentation layer
The **presentation layer** is the group of protocols about the data users see and touch.
It defines the protocols for converting the data users handle, such as text, images and video.

### Layer 7: Application layer
The **application layer** is the group of protocols specific to applications.
It defines the protocols that support the applications users operate, such as e-mail, web browsing and file transfer.

## Encapsulation and decapsulation
As the data to send is processed in each layer, control information called a **header** is added.
In the data link layer, a **trailer** used for error checking is added as well as the header.
Adding a header (and trailer) in each layer to build the data to send is called **encapsulation**.

As received data is processed in each layer, the header (and trailer) added on the sending side is removed.
This is called **decapsulation**.

A unit of data + header (+ trailer) is called a **PDU** (**Protocol Data Unit**).
A PDU has a different name depending on which layer's header it carries.
The most common names are **frame** (**L2: data link layer**), **packet** (**L3: network layer**) and **segment** (**L4: transport layer**).
