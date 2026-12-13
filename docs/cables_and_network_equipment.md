**English** | [日本語](cables_and_network_equipment_ja.md) · [Back to README](../README.md)

# Cables and Network Equipment
## Common network equipment
Besides computers such as clients and servers, **network equipment** — hardware used to build a network — also counts as nodes.
A concentrator that connects several nodes is called a **hub** (**repeater hub**). It forwards data to nodes other than the destination as well.
A smart hub that can send data only to the intended node is called a **switch** (**switching hub**).

Unlike hubs and switches, a device that enables communication with non-adjacent nodes and interconnects different networks is called a **router**.

Network equipment divides its roles by layer. The **hub works at layer 1**, the **switch at layer 2** and the **router at layer 3**, each providing the functions needed to build a network at that layer.

## Hub
![image](../assets/hub.png)

Image taken from [here](https://wa3.i-3-i.info/diff98hub.html).

A hub is a device that works at the physical layer, treating data only as electrical signals (an **L1 device**).
It works as a **concentrator** that connects several nodes and lets them communicate, and has a **repeater function** that amplifies weakened signals, regenerates the waveform and relays them. **It has no control function such as choosing a specific destination.**
Its official name is **repeater hub**, but Cisco simply calls it a hub.

## Twisted pair cable
![image](../assets/twisted_pair.png)

Image taken from [here](https://tohan-denshi.co.jp/technical-information/8291/).

A cable with 8 wires, as 4 sets of 2 twisted wires, is called a **twisted pair cable**.
Twisting the pairs reduces noise and its effects; it is **the most used cable in today's LANs**.
It is divided into **UTP** (Unshielded Twisted-Pair) and **STP** (Shielded Twisted-Pair) depending on whether it has shielding.
Its maximum transmission distance (segment length) is **about 100 meters**.

Twisted pair cables are divided into categories by quality.
**Only category 3** (**Cat3**) **or higher** can be used for LANs.
The higher the category number, the faster and higher-quality the communication.

## RJ-45 connector
![image](../assets/rj45.png)

Image taken from [here](https://techterms.com/ja/definition/rj45).

The device attached to the end of a cable is called a connector.
The 8-pin connector commonly used with twisted pair cables is the **RJ-45 connector**.
Most NICs and network devices support RJ-45.

## Network interface card (NIC)
![image](../assets/nic.png)

Image taken from [here](https://www.amazon.co.jp/Gigabit-ネットワークカード-E1G42ET-ロープロファイルのイーサネットカード-Windowsサーバー/dp/B074PQWQB5).

An expansion part used to connect a computer to a network is called a **NIC** (**Network Interface Card**).
It is also called a LAN card, network adapter or network card.
Most support wired LAN, especially Ethernet.

## Straight / crossover cables
![image](../assets/straight.png)
![image](../assets/cross.png)

Images taken from [here](https://kanda-it-school-kensyu.com/network-basic1-contents/network-basic1_ch03/network-basic1_0304/).

Twisted pair cables are divided into **straight cables** and **crossover cables** by the order of their copper wires.
A straight cable has the pins in the same order at both ends.
A crossover cable has its wires crossed.
Depending on the standard, either pins 1-3 and 2-6 are crossed, or pins 1-3, 2-6, 4-7 and 5-8 are crossed (all wires cross).

## MDI / MDI-X
![image](../assets/mdi.png)

Image taken from [here](https://kanda-it-school-kensyu.com/network-basic1-contents/network-basic1_ch03/network-basic1_0304/).

A port (also called a **modular jack**) is classified as **MDI** or **MDI-X** by which pins it uses to send and receive.
**MDI sends on pins 1 and 2 and receives on pins 3 and 6; MDI-X receives on pins 1 and 2 and sends on pins 3 and 6.**

**A straight cable is used to connect different port types** (**MDI - MDI-X**).
Using a straight cable between ports of the same type (MDI - MDI, MDI-X - MDI-X) makes communication fail.

**A crossover cable is used to connect ports of the same type** (**MDI - MDI, MDI-X - MDI-X**).
Using a crossover cable between different port types (MDI - MDI-X) makes communication fail.

Each kind of node has a fixed port type.
**Nodes with MDI: PCs (NIC), routers**
**Nodes with MDI-X: hubs, switches**

## Fiber optic cable
![image](../assets/fiber.png)

Image taken from [here](https://active.nikkeibp.co.jp/atcl/act/19/00281/041900001/).

A cable that converts electrical signals from a computer into light signals and transmits them is called a **fiber optic cable**.
It consists of a **core** through which the light travels, a **cladding** that keeps the light inside the core, and an outer jacket.
Unlike electrical signals, light signals produce no noise, enabling long-distance and very high-speed communication (but it is expensive).
Its transmission distance (segment length) is very long: 500 m to several km.

A fiber with a small core (about 9 μm) that carries one mode (light signal) is called **single-mode fiber** (**SMF**). It allows fast, long-distance transmission, but the core is delicate, hard to handle and costly.
A fiber with a large core (about 50 μm) that carries several modes is called **multi-mode fiber (MMF)**. Since each mode takes a different time to arrive, it is slower and suited to short distances. It is robust and cheap to install.

## Other cables
![iamge](../assets/coaxial.png)

Image taken from [here](https://www.i-pex.com/ja-jp/product/micro-coaxial_twinaxial).

The **coaxial cable** was widely used in the early days of LANs. It blocks noise well and carries high-quality signals, so it is still widely used for things like TVs.

![image](../assets/serial.png)

Image taken from [here](https://item.rakuten.co.jp/maveek/hks02024-bl/).

The **serial cable** is **mainly used for WAN connections**. There are various standards depending on the device, such as routers.
