**English** | [日本語](transport_ja.md) · [Back to README](../README.md)

# Transport Layer
## Transport layer (layer 4)
The **transport layer** is the layer that defines the **protocols about the reliability of communication**:
- Whether to prioritize reliable delivery or speed
- Rules for handling errors
- Rules for adjusting the amount of data sent

and other protocols that make communication work as expected.
It is also the transport layer in the TCP/IP model, and its best-known protocols are **TCP** and **UDP**.

## Port numbers
An IP address is like a "postal code (delivery area)": it identifies communication between hosts (computers).
Since several applications run inside one computer, we also need an "address" that identifies **which application sends to which application**. This is the **port number**.

- A number that identifies an application is called a **port number**.
- Port numbers let one computer (one IP address) use several applications at the same time. This is called **session multiplexing**, one of the services the transport layer provides.
- The transport layer is **the group of protocols defined so that communication between the source port and destination port goes smoothly**.

Example: applications on ports 50000, 55000 and 60000 of a client (192.168.100.1) talk to applications on ports 20, 25 and 80 of a server (183.181.98.148) respectively (think of the destination IP + destination port as the address label on a parcel).

### Port number ranges
A port number is a **16-bit** integer (**0–65535**).

| Port numbers | Kind | Details |
| --- | --- | --- |
| 0–1023 | **Well-known ports** | Reserved port numbers managed as Internet standards. Used as server-side ports. e.g. SMTP (mail server) is 25 |
| 1024–49151 | **Registered ports** | Port numbers registered in advance for servers. e.g. Microsoft SQL Server uses 1433/1434 |
| 49152–65535 | **Dynamic ports** | Port numbers anyone can use freely. Mainly used as client-side source ports |

### Common well-known ports (must be memorized for the CCNA)
| Port | Protocol | TCP/UDP | Summary |
| --- | --- | --- | --- |
| 20 | FTP (data) | TCP | File Transfer Protocol. Protocol for transferring files between server and client |
| 21 | FTP (control) | TCP | Same as above |
| 22 | SSH | TCP | Secure Shell. Protocol for operating a remote computer securely |
| 23 | Telnet | TCP | Teletype network. Protocol for operating a remote computer |
| 25 | SMTP | TCP | Simple Mail Transfer Protocol. A simple mail transfer protocol |
| 53 | DNS | TCP/UDP | Domain Name System. Maps host names (domain names) on the Internet to IP addresses |
| 67 | DHCP (server) | UDP | Dynamic Host Configuration Protocol. Automatically assigns IP addresses and other connection settings to devices on the network. A device with this function is a DHCP server |
| 68 | DHCP (client) | UDP | Same as above |
| 69 | TFTP | UDP | Trivial File Transfer Protocol. An efficiency-oriented file transfer protocol over UDP, without user name + password authentication |
| 80 | HTTP | TCP | Hypertext Transfer Protocol. Handles sending and receiving data between server and client; widely used on the Internet |
| 110 | POP3 | TCP | Post Office Protocol Version 3. Protocol for receiving mail. Mail is deleted from the server after it is retrieved |
| 123 | NTP | UDP | Network Time Protocol. Synchronizes device clocks to the correct time |
| 143 | IMAP | TCP | Internet Message Access Protocol. Protocol for receiving mail. Mail stays stored on the server |
| 161 | SNMP | UDP | Simple Network Management Protocol. Protocol for monitoring and managing networks over UDP/IP. The managing computer (manager) uses 161 and the monitored device (agent) uses 162 |
| 162 | SNMP (trap) | UDP | When an agent detects a problem, it sends a notification called a trap to the manager |
| 443 | HTTPS | TCP | Hypertext Transfer Protocol Secure. Protocol for making HTTP communication more secure |
| 520 | RIP | UDP | Routing Information Protocol. Protocol used for routing |

## TCP and UDP
There are two sets of rules for sending data from a sender to a receiver: **TCP** and **UDP**.

| | TCP | UDP |
| --- | --- | --- |
| Priority | **Reliability** (peace of mind matters; deliver for sure) | **Speed** (speed is everything; don't worry about details) |
| Characteristics | Delivers reliably, but takes time, so damage (such as congestion) can become severe | Fast, but accidents such as lost data can happen |

## TCP
**TCP** (**Transmission Control Protocol**), like IP, is a standard protocol on the Internet, used to achieve highly reliable communication.
A method that communicates while both source and destination check each other's status to improve reliability is called **connection-oriented**; TCP is one of them.
The data to send is split into units called **segments**, which are controlled and sent.

### Flow of TCP communication
TCP communication has three main stages: **connection**, **data transfer** and **disconnection**.

| Stage | Content |
| --- | --- |
| Connection | Establish the connection (3-way handshake) / decide the maximum segment size (MSS) / decide the initial sequence numbers |
| Data transfer | Create segments (TCP segmentation) / send segments (sequencing, acknowledgements, etc.) / handle accidents (retransmission control) / send efficiently (window control) / adjust the amount sent (flow control, congestion control) |
| Disconnection | Close the connection |

### TCP segments
A **segment** is the **PDU of the transport layer** (Protocol Data Unit). A TCP header + the data being transferred is called a **TCP segment**.
(Review: a PDU is a unit of data with a header (+ trailer) added. Its name changes by layer; be sure to remember **L2: frame, L3: packet, L4: segment**. A collision domain is sometimes also called a "segment", but that is a different thing.)

TCP header format (bits in parentheses):
- Source port (16) / destination port (16)
- Sequence number (32)
- Acknowledgement number (ACK number) (32)
- Data offset (4) / reserved (6) / **control bits** (6) / window size (16)
- Checksum (16) / urgent pointer (16)
- Options / padding

The header is roughly divided into the **source + destination port numbers** and **various control information used by TCP** (and more).

| Field | Content |
| --- | --- |
| Sequence number | Number showing where the piece being sent sits within the original data |
| Acknowledgement number (ACK number) | Number telling the sender what was received and the sequence number of the data wanted next |
| Window size | Tells the sender how much buffer space is available to receive |
| Checksum | For error checking |
| Urgent pointer | Shows the position of data that needs urgent handling |
| Options | Used freely as needed (e.g. to announce the MSS) |

### Control bits
A field used to control TCP communication, made of 6 bits: **URG / ACK / PSH / RST / SYN / FIN**. Setting a bit to 1 passes the corresponding control information to the other side.

| Bit | Meaning |
| --- | --- |
| **URG** (Urgent Pointer) | Needs urgent handling |
| **ACK** (Acknowledgement) | The ACK number is valid (OK!) |
| **PSH** (Push) | Pass to the application right after receiving (this one's urgent!) |
| **RST** (Reset) | Force the connection to end because of an error |
| **SYN** (Synchronize) | Want to start a connection |
| **FIN** (Finish) | Want to end the connection |

**Control bits (additions)**: today 3 more bits have been added for congestion control:
**NS** (2003, RFC 3540), **CWR** (Congestion Window Reduced) / **ECE** (Explicit Congestion Notification Echo) (2001, RFC 3168). All of them use space that was originally in the reserved field.

## Establishing a connection (3-way handshake)
Before communicating, TCP always exchanges information to establish a **connection**. This is called the **3-way handshake**. It uses the **SYN** and **ACK** control bits.

### Establishing one direction
1. To tell the destination it wants to connect, the source sends a segment with **SYN:1**.
2. If the destination accepts, it sends back a segment with **ACK:1**.

This makes the source → destination direction (one way) OK. Since TCP checks status in both directions, the reverse connection is also needed.

### 3-way handshake (both directions)
Let A be the source and B the destination.
1. A→B: send a segment with **SYN:1** to request a connection.
2. B→A: send back a segment with **ACK:1 / SYN:1** to accept and to request the B→A connection.
3. A→B: send back a segment with **ACK:1** to accept.

The connection is now established in both directions.

### Extra: connection vs. session
- **Session**: a series of data exchanges between applications (the communication itself).
- **Connection**: the communication route. A lower-level idea than a session; a session runs on top of a connection.

Phone call example: you call and the other person answers → the connection is established → the conversation (a series of data) is the session → the conversation ends, ending the session → you hang up, ending the connection.

## TCP segmentation and MSS
Since there is a limit to how much can be carried at once, data is **split → sent → reassembled**. This is called **sequencing**.

- **TCP segmentation**: splitting the data (the transport layer splits the data and creates TCP segments).
- **MSS** (Maximum Segment Size): the amount that can be carried at once (the maximum amount of data that can be sent in one TCP segment).

### (Review) IP fragmentation
Data larger than the MTU (the maximum size that can be sent at once) is split by **IP fragmentation**.
Example: to send 2800 bytes over a path with MTU = 1200 bytes, a router splits it into 1200/1200/400 bytes (fragmentation). Each packet gets an **identification, flags and a fragment offset**, and the destination PC joins the packets with the same identification in fragment-offset order to restore the original.
However, fragmentation makes every node split and reassemble, which is inefficient, so **it is hardly used today**.

### TCP segmentation and MSS
The transport layer handles **the path between end hosts**; the data link layer handles **the link between devices**. If TCP segments are split in advance into a size small enough for every MTU on the path, IP fragmentation does not happen.

- The MSS is **decided in the 3-way handshake**. Each side writes the MSS it wants in the options of the SYN's TCP header.
- A router on the path looks at the MSS option and, if its own is smaller, **rewrites it to the smaller value** before forwarding.
- Example: PC (MSS 1400) → router (1200) → PC (MSS 1300). The SYN asks for MSS 1400 → the router rewrites it to 1200 → the MSS is 1200. In the other direction, 1300 is requested → rewritten to 1200 → 1200.

#### MSS and MTU
- The MSS is almost always set to **MTU − 40**. (**MTU 1500 / MSS 1460 is the classic pair.** 1500 is Ethernet's maximum.)
- The MTU is the data part of a frame (headers and trailer not included), up to 1500 bytes. The MSS is the data part of a segment (header not included), up to 1460 bytes.
- The 40-byte difference is the **IP header + TCP header** (at least 20 bytes each).

#### Summary
- The maximum amount of data that can be sent in one TCP segment is the **MSS** (Maximum Segment Size).
- The MSS is decided in the 3-way handshake, based on the smallest MTU on the path.
- Splitting data into MSS-sized pieces in TCP to create TCP segments is **TCP segmentation**.
- If the MSS is set properly, IP fragmentation does not happen.

## Sequence numbers
How does the receiver **reassemble** the split data?
Each piece is sent with a **clue (tag)** saying "from which position, how much" of the original whole (e.g. a 100-ton robot). The receiver uses these clues to reassemble the pieces in the right order.

This clue is called the **sequence number**, and it is added during the sender's TCP segmentation (splitting).

### How sequence numbers are assigned
Example: 10 bytes of data, MSS 3 bytes.
1. Number each byte of the data consecutively. The first byte gets a random value (e.g. 100) (this initial value is decided in the 3-way handshake).
2. Split by MSS (3 / 3 / 3 / 2 bytes).
3. The number at the start of each piece becomes that segment's sequence number (100 / 103 / 106 / 109).

The receiving host assembles them in ascending order of sequence number.

> **Sequence number of the next data = sequence number of the received data + size (length) of the received data**
> e.g. 100 + 3 = 103

## Initial sequence and ACK numbers
- **Sequence number**: sent from source ⇒ destination; shows where the piece sits within the original data. Split data is reassembled using it.
- **Acknowledgement number (ACK number)**: sent back from destination ⇒ source; tells the source the sequence number of the data wanted next. On receiving it, the source understands "everything up to just before this was sent successfully".

Both are **used in a special way in the 3-way handshake**. The source and destination each keep a sequence number and an ACK number internally.

### How the initial values are decided in the 3-way handshake
(Example: A's initial sequence number is 1000 and B's is 2000.)
1. **A→B (SYN:1)**: as preparation, A sets its sequence number to a random value (1000), puts it in the SYN segment and sends it.
2. **On B**: B stores the received sequence number (1000) as its ACK number. To send its own connection request (SYN:1), it sets its sequence number to a random value (2000). It sets the ACK number to "**received sequence number + 1**" (1001).
3. **B→A (ACK:1 / SYN:1)**: sent with sequence number 2000 and ACK number 1001.
4. **On A**: A checks that the received ACK number is its own sequence number + 1, confirming the acceptance. It stores the received sequence number (2000) as its ACK number and sets the ACK number to "received sequence number + 1" (2001). Its sequence number is 1001.
5. **A→B (ACK:1)**: sent with sequence number 1001 and ACK number 2001. B checks that the received ACK number is its own sequence number + 1.

As a result, A continues with sequence number 1001 and ACK number 2001, and B with sequence number 2001 and ACK number 1001, for the following data transfer.
So the 3-way handshake not only prepares the connection but also **decides the initial sequence numbers**.

#### Summary
In the 3-way handshake, the sequence and ACK numbers follow these rules (A is the source, B the destination):
1. A→B: when sending the connection request (SYN:1), set the sequence number to a random value.
2. B→A: when answering the request (ACK:1), set the ACK number to "received sequence number + 1". To send its own connection request (SYN:1), set the sequence number to a random value.
3. A→B: confirm the acceptance because the received ACK number is "sent sequence number + 1". To answer the request (ACK:1), set the ACK number to "received sequence number + 1".
4. The 3-way handshake also decides the initial sequence numbers used in later communication.

## Data transfer (sequencing)
Example: initial sequence number 1001 / initial ACK number 2001 decided in the 3-way handshake, MSS 1400. 3500 bytes of data to send.

1. **TCP segmentation** (MSS = 1400) splits it into 1400 / 1400 / 700 bytes, with sequence numbers **1001 / 2401 / 3801**. (1001+1400=2401, 2401+1400=3801)
2. The source sends the first segment with sequence number 1001 and ACK number 2001 (the values decided in the 3-way handshake).
3. On receiving it, the destination creates a **reply segment** (no data, size 0 / ACK:1):
   - Sequence number: the ACK number of the received segment, as is (2001)
   - ACK number: sequence number of the received segment + size of the received data = 1001+1400 = **2401** (= the sequence number it wants next)
4. The source receives the reply, judges "sent successfully", and looks at the ACK number (2401) to choose segment 2401 as the next to send. The same repeats.
5. The reply to the last segment (3801+700) has ACK number 4501, and since there is no more data to send, it ends.

**Key points of data transfer with sequencing**
- The source host sets the sequence number and ACK number of the first data to the values decided in the 3-way handshake.
- When the destination host receives data, it sends back an acknowledgement segment (size 0 / ACK:1).
- When either host sends data back, it sets the numbers as follows:
  - Sequence number: the ACK number it received
  - ACK number: the sequence number it received + the size of the data it received

## Handling accidents (retransmission control)
Accidents can happen: data does not reach the destination, the acknowledgement gets lost, or the data is corrupted and no acknowledgement is returned.

- If no acknowledgement is received, the source treats the transfer as failed and sends the data again (**retransmission control**).
- TCP sets a **retransmission timer**: "if no reply arrives within this time, treat it as failed and resend". The waiting time depends on the network; the best time is calculated and set during the 3-way handshake.
- If no acknowledgement arrives after a certain number of retries, the source forcibly closes the connection.

## Sending efficiently (window control)
Waiting for a reply after every single segment makes communication slow.

**Window control**: a technique for sending one segment after another without waiting for replies.

### Buffers and window size
- Giving the receiver an area to store data temporarily (a **buffer**) speeds up communication. The receiver processes the data in the buffer in order.
- The **window size** is the size of the buffer space available to receive (the window size field of the TCP header). The initial window size is **sent to the source during the 3-way handshake**.

### Sliding window
Example: MSS 1000, buffer (window size) 3000 bytes.
- The source can send 3000 bytes (3 segments) in a row without acknowledgements. This sendable range is the **window**. Data outside the window waits.
- Sent segments wait for acknowledgement.
- A segment whose acknowledgement comes back is done; the window shifts back by one, and the next segment can be sent. This movement is called a **sliding window**.
- Segments waiting for acknowledgement may need to be resent, so they stay inside the window.

**Window control**: the sender-side function that sends data one after another without waiting for acknowledgements, while managing the sendable width called the window.

## Adjusting the amount sent (flow control / congestion control)
### Flow control
When the receiver is under heavy load and its buffer is about to overflow, it reduces the window size in its acknowledgements (e.g. 3000 → 1000) and tells the source. The source narrows its window and sends less.

**Flow control**: the function by which the receiver controls the amount the sender sends, by adjusting the window size, for example when it is overloaded and its buffer is about to overflow.

(Window control is a **sender-side** function; flow control is a **receiver-side** function.)

### Congestion control
Even if the receiver's buffer is 5000, only 2000 may actually be free because it is receiving data from other computers. The sender doesn't know this, so sending the whole window (5000) at once can cause **congestion**.

(Review: **congestion** = the network becomes crowded, for example by large data transfers, and communication becomes difficult. **Jitter** = signals arrive earlier or later than expected. It degrades data and causes broken audio and video.)

**Congestion control**: sending the whole window at once may overwhelm the receiver and cause congestion (crowding on the network), so this function sends data carefully.

#### Congestion window and how it moves
- Inside the window, another window called the **congestion window** is set. The congestion window is adjusted **by the sender** to control the amount sent. (The normal window size is announced by the receiver.)
- Data outside the congestion window waits, even if it is inside the normal window.
- First, send just one segment and see what happens. When one acknowledgement comes back, **extend the congestion window by the size of the acknowledged segment**.
- When two acknowledgements come back, extend by two segments and send four, and so on: it doubles 1 → 2 → 4 → 8.
- The congestion window never exceeds the (maximum) window size.
- If congestion occurs and acknowledgements don't arrive (timeout), the congestion window is reset to its initial value (1 segment) before sending resumes.

#### Slow start
The core function of congestion control. It starts with a congestion window of 1 segment and gradually widens it (= increases the amount sent), preventing congestion at the receiver. The congestion window doubles 1 → 2 → 4 → 8. On a timeout, it is reset to the initial value (1 segment) before sending resumes.

## Closing the connection
It uses the **FIN** control bit and, like the 3-way handshake, takes three steps (A is the source, B the destination):
1. A→B: send a segment with **FIN:1** to request closing the connection.
2. B→A: send back a segment with **ACK:1 / FIN:1** to accept and to request closing the B→A connection.
3. A→B: send back a segment with **ACK:1** to accept.

The connection is now closed in both directions.

## UDP
**UDP** (**User Datagram Protocol**) has none of TCP's concepts of connections or of controlling and managing the data sent; it simply sends data to the given port number. This method is called **connectionless**.

- UDP is a **best-effort** method that does not consider reliability. If reliability is needed, the upper application layer must provide it.
- The UDP header is very simple, and the nature of the data it handles differs from TCP, so the unit of data in UDP is called a **datagram**.
- Its **overhead** (processing load that comes with data transfer) is small, so it is fast. It is used for IP phones, streaming, and transferring small data that doesn't need splitting.

### UDP header (datagram)
UDP header format:
- Source port (16) / destination port (16)
- Length (16): size of the UDP header + data (in bytes)
- Checksum (16)

※ Even though it "does nothing", it does check whether the data was corrupted on the way.

### (Review) PDUs in TCP/IP
TCP/IP also has encapsulation / decapsulation. The name of a PDU depends on the protocol whose header was added.

| Layer | PDU |
| --- | --- |
| Application layer | Message |
| Transport layer (with UDP) | **UDP datagram** |
| Internet layer | **Packet** (IP datagram) |
| Link layer | **Frame** |

## TCP vs. UDP
| | TCP (reliability first) | UDP (speed first) |
| --- | --- | --- |
| Method | Connection-oriented (reliable) | Connectionless (unreliable / best effort) |
| Connection | Established and closed | No such concept |
| Control | Has quality management and recovery; flexible communication with window and congestion control | No control; tolerates some data loss |
| Overhead | Large (slower) | Small (faster) |
| Unit of data | Segment | Datagram |
| Header | Handles a lot of information, starting with the sequence number | Very simple |
| Use | Communication that needs quality, such as mail and file transfer | Communication that needs speed, such as IP phones and streaming |
