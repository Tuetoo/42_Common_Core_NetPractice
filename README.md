*This project has been created as part of the 42 curriculum by jiezhang.*

# NetPractice

## Description

NetPractice is a practical networking exercise from the 42 curriculum designed to introduce the fundamentals of computer networking. Across 10 levels of increasing complexity, you are presented with a broken network diagram and must correct it by configuring IP addresses, subnet masks, default gateways, and routing tables until all devices can communicate as required.

The networks are simulated and run entirely in the browser — no physical hardware is involved. Each level builds on the previous one, gradually introducing more devices, more subnets, and more complex routing scenarios.

By completing this project, you will develop a solid working understanding of how TCP/IP addressing functions, how packets are routed between networks, and how to diagnose and fix common network misconfigurations.

## Instructions

### Running the Training Interface

1. Download and extract the project files to any folder on the machine.
2. Navigate into the folder and run:

```bash
./run.sh
```

This starts a local web server and opens the interface in the default browser.

If the script does not work, you can launch the server manually:

```bash
python3 -m http.server 49242
```

Then open `http://localhost:49242` in the browser.

### Working Through the Levels

- Enter your 42 login on the welcome screen to load your personal configuration.
- The **Evaluation** tab generates a random configuration suitable for practice and defense sessions.
- Each level displays a network diagram with some fields locked (shaded) and others open to editing. Only modify the unshaded fields.
- Click **[Check again]** at any time to test whether your current configuration is valid.
- The log panel at the bottom of the screen shows detailed error messages to help you identify what is wrong.

### Exporting the Configuration

Once a level is marked as complete, click **[Get my config]** to download your configuration as a JSON file. Do this before advancing to the next level — once you move on, you cannot go back to export it.

Rename each file to match its level number: `level1.json`, `level2.json`, and so on.

### Submission

Place all 10 exported configuration files at the root of the Git repository alongside this README:

```
/
├── README.md
├── level1.json
├── level2.json
├── level3.json
├── level4.json
├── level5.json
├── level6.json
├── level7.json
├── level8.json
├── level9.json
└── level10.json
```

## Resources

### Networking Concepts Studied

---

#### TCP/IP Addressing

Every device on an IP network is identified by an IP address. In IPv4 — the version used throughout this project — an address is a 32-bit binary number. For readability, it is written as four groups of decimal digits separated by dots, where each group represents 8 bits (called an **octet**). For example:

```
192.168.1.10
```

In binary, this is:

```
11000000 . 10101000 . 00000001 . 00001010
```

Each octet can range from 0 to 255 in decimal (since 8 bits can represent 2⁸ = 256 values). This gives IPv4 a total address space of approximately 4.3 billion unique addresses.

Every IP address is divided into two logical parts:

- The **network portion**: identifies which network the device belongs to. All devices on the same network share the same network portion.
- The **host portion**: identifies a specific device within that network. Every device on the same network must have a unique host portion.

The boundary between these two parts is not fixed — it is determined by the **subnet mask**, which is applied alongside the IP address to calculate the network address.

---

#### Subnet Masks

A subnet mask is a 32-bit value that defines how many bits of an IP address belong to the network and how many belong to the host. In binary, a subnet mask is always a contiguous block of `1` bits followed by a contiguous block of `0` bits — never mixed. The `1` bits cover the network portion; the `0` bits cover the host portion.

For example, the subnet mask `255.255.255.0` in binary is:

```
11111111 . 11111111 . 11111111 . 00000000
```

The first 24 bits are `1` (network), and the last 8 bits are `0` (host). This is why this mask is also written as `/24` in CIDR notation.

**How a network address is calculated:**

To find the network address of a device, perform a bitwise AND between its IP address and its subnet mask. Every bit that is `1` in the mask is preserved; every bit that is `0` in the mask is zeroed out.

Example — IP address `192.168.1.10` with mask `255.255.255.0`:

```
IP:   11000000.10101000.00000001.00001010
Mask: 11111111.11111111.11111111.00000000
AND:  11000000.10101000.00000001.00000000  →  192.168.1.0
```

The network address is `192.168.1.0`. Any other device with an IP address that also produces `192.168.1.0` after the same AND operation is on the same network and can communicate directly — no router needed.

**Reserved addresses in every subnet:**

Within any subnet, two addresses are always reserved and cannot be assigned to a host:

- **Network address** — the first address (all host bits set to `0`). It represents the subnet itself. Example: `192.168.1.0` in a `/24` subnet.
- **Broadcast address** — the last address (all host bits set to `1`). Packets sent to this address are delivered to every device on the subnet. Example: `192.168.1.255` in a `/24` subnet.

This is why a `/24` subnet has 256 total addresses but only 254 usable ones.

**Common subnet masks and their host capacities:**

```
CIDR   Subnet Mask        Total Addresses   Usable Hosts   Typical Use
/24    255.255.255.0      256               254            Standard LAN
/25    255.255.255.128    128               126            Medium LAN, split /24
/26    255.255.255.192     64                62            Small LAN
/27    255.255.255.224     32                30            Small segment
/28    255.255.255.240     16                14            Very small segment
/30    255.255.255.252      4                 2            Point-to-point router link
```

The `/30` mask deserves special attention. With only 4 total addresses — 1 network, 1 broadcast, and 2 usable — it is the standard choice for the link between two routers, where exactly two addresses are needed and wasting address space is undesirable.

---

#### CIDR Notation

CIDR stands for Classless Inter-Domain Routing. It is a way of expressing an IP address and its subnet mask together in a single compact string by appending a slash and the number of network bits to the IP address.

For example:

```
192.168.1.0/24
```

This means: the network address is `192.168.1.0`, and the subnet mask has 24 `1`-bits — equivalent to `255.255.255.0`. From the prefix length alone you can derive everything: the mask, the network address, the broadcast address, the usable range, and the number of hosts.

To calculate the number of usable hosts from a prefix length:

```
Usable hosts = 2^(32 - prefix) - 2
```

For `/26`: `2^(32-26) - 2 = 2^6 - 2 = 64 - 2 = 62`

Before CIDR was introduced, IP addresses were divided into fixed classes (Class A, B, C) with rigid boundaries. CIDR replaced this with flexible, arbitrary prefix lengths, making it possible to allocate exactly the right-sized block of addresses for a given network rather than being forced into a predefined size.

---

#### Default Gateway

When a device wants to send a packet to another device, it first checks whether the destination IP address is on the same subnet as itself. It does this by applying its own subnet mask to both its IP address and the destination IP address and comparing the resulting network addresses. If they match, the destination is local and the packet is sent directly. If they do not match, the destination is on a different network and the device cannot send the packet directly — it does not know how to reach networks outside its own subnet.

This is where the **default gateway** comes in. The default gateway is the IP address of a router interface that sits on the same subnet as the host. When a device has a packet to send to a destination it cannot reach directly, it forwards the packet to the default gateway instead, and trusts the router to handle the rest.

Key rules for default gateways:

1. The gateway address must be on the same subnet as the host. If the host is `192.168.1.10/24`, the gateway must be somewhere in the range `192.168.1.1` to `192.168.1.254`.
2. The gateway address must actually exist — it must be the IP address assigned to a real interface on a connected router. Pointing to an address that no router interface holds means packets disappear into nothing.
3. Hosts typically have a single default gateway. Routers may have multiple routes and typically have a default route rather than a default gateway.

If no gateway is configured, or if it is configured incorrectly, the device will be able to reach other devices on its local subnet but will fail to communicate with anything outside it.

---

#### Routers and Switches

**Switches** operate at Layer 2 of the OSI model — the Data Link layer. A switch connects multiple devices within the same network segment. When a frame arrives on one of its ports, the switch reads the **MAC address** in the frame header to determine which port the destination device is connected to, then forwards the frame only to that port. Switches learn MAC addresses dynamically by observing which source MAC arrives on which port over time.

From an IP addressing perspective, a switch is transparent. All devices connected through a switch are considered to be on the same network segment and must share the same subnet. The switch does not read or act on IP addresses — it does not route; it only bridges.

**Routers** operate at Layer 3 — the Network layer. A router connects two or more distinct networks. Unlike a switch, a router has multiple interfaces, and each interface is assigned its own IP address that belongs to a different subnet. When a packet arrives on one interface, the router reads the **destination IP address** in the packet header, looks it up in its routing table, selects the best matching route, and forwards the packet out through the appropriate interface — potentially rewriting the Layer 2 frame header in the process.

This distinction is fundamental: a switch joins devices into the same network; a router joins different networks together and controls how traffic moves between them.

In this project, routers are the central challenge. Configuring the IP address on each router interface correctly, and then ensuring the routing table on each router contains the right entries, is the core skill the levels test.

---

#### Routing Tables

Every router maintains a **routing table**: a structured list of entries, each describing how to reach a particular destination network. When a router receives a packet, it reads the destination IP address, scans its routing table, and selects the entry whose network prefix most specifically matches the destination. This is called the **longest prefix match** rule — a more specific route (longer prefix) always wins over a more general one.

A routing table entry typically contains:

- **Destination network** — the network address and prefix length that this entry applies to (e.g., `192.168.2.0/24`)
- **Next hop** — the IP address of the next router to forward the packet to, or the name of the outgoing interface if the destination is directly connected
- **Metric** — a cost value used to choose between multiple routes to the same destination (not directly visible in this project, but relevant in real networks)

**The default route:**

The default route is written as `0.0.0.0/0`. Because its prefix length is 0, it matches every possible destination — but it is the least specific route possible, so it only wins when no other entry matches. It is used to represent "send anything you don't have a specific route for to this next hop." In practice, it points toward an upstream router or an internet gateway.

In this project, hosts are configured with a single default route (gateway) pointing at their local router. Routers may need specific routes to reach particular subnets, plus their own default route for reaching the internet or other unknown destinations.

A routing configuration error — for example, a router that has no route to a particular subnet — means packets destined for that subnet are silently dropped. The source device sends the packet, the router receives it, and since no route matches, the router discards it. This is one of the most common causes of failures in the later levels of this project.

---

#### OSI Model Layers

The OSI (Open Systems Interconnection) model is a conceptual framework that divides the responsibilities of a network communication system into seven distinct layers. Each layer handles a specific aspect of the communication process and provides services to the layer above it. The three layers most directly relevant to this project are:

**Layer 1 — Physical**
This layer deals with the transmission of raw bits over a physical medium — electrical signals over copper cables, light pulses over fibre, or radio waves in wireless networks. In the context of this project, Layer 1 is represented by the lines connecting devices in the diagram. When you see a cable connecting two devices, that is a Layer 1 connection.

**Layer 2 — Data Link**
This layer is responsible for reliable transmission of frames between devices that are directly connected on the same network segment. It uses **MAC (Media Access Control) addresses** to identify devices at this level. Switches operate here. When two devices are on the same subnet and connected through a switch, they communicate at Layer 2 — the IP address is used only to initiate the lookup; the actual frame delivery uses MAC addresses resolved via ARP (Address Resolution Protocol).

**Layer 3 — Network**
This layer handles the end-to-end delivery of packets across multiple networks. It uses **IP addresses** for addressing and relies on routers to forward packets hop by hop from source to destination. All of the IP address configuration, subnetting, and routing work in this project takes place at Layer 3.

Understanding which layer is responsible for what helps clarify why, for example, a switch does not need an IP address to do its job (it works at Layer 2, not Layer 3), and why misconfiguring an IP address on a router interface breaks communication even if all the cables are connected correctly.

---

### Troubleshooting Guide

When the configuration fails the validation check, the log panel will describe what is broken. Use the following process to diagnose problems systematically rather than changing values at random.

**Step 1 — Identify which hosts cannot communicate.**
Read the objectives at the top of the level. The interface will indicate which connections are failing. Start with the simplest failing path — ideally one that involves only two devices and a single link.

**Step 2 — Check the link level first.**
For every link (connection between two devices or between a device and a switch/router), verify that both endpoints have IP addresses in the same subnet. Apply the subnet mask to both addresses and confirm that the resulting network addresses are identical. If they are not, neither device will recognise the other as local.

Example: if device A has `192.168.1.10/24` and device B has `192.168.2.10/24`, they are on different subnets (`192.168.1.0` and `192.168.2.0` respectively) and cannot communicate directly, even if they are connected by a cable.

**Step 3 — Verify subnet masks are consistent.**
Both devices on the same link must use the same subnet mask. Using different masks means each device calculates a different network address from the same IPs, causing one or both to fail to recognise the other as a local peer.

**Step 4 — Check gateway configuration on hosts.**
Every host that needs to reach a device outside its local subnet must have a gateway configured. The gateway address must satisfy two conditions: it must be within the same subnet as the host, and it must actually be the IP address assigned to the router interface on that link. If the gateway points to an address that no interface holds, the host cannot exit the subnet.

**Step 5 — Trace the routing path on every router.**
For each router in the diagram, check whether its routing table contains a valid route to every destination that traffic must pass through it to reach. If a router receives a packet for a network it has no route to, it drops the packet silently. Work through every required source-destination pair and trace the path hop by hop, verifying that each router along the path has the necessary route.

**Step 6 — Watch out for reserved addresses.**
Confirm that no IP address assigned to a host or router interface is a network address (all host bits zero) or a broadcast address (all host bits one). Assigning `192.168.1.0` or `192.168.1.255` to a device in a `/24` subnet is invalid and will cause errors even if everything else is correct.

**Step 7 — Look for IP address conflicts.**
Every IP address in the entire diagram must be unique. Two devices sharing the same IP address will cause unpredictable failures that can be difficult to trace. Scan the full diagram to confirm there are no duplicates.

---

### Reference Materials

- [IBM z/OS TCP/IP Getting Started](https://www.ibm.com/docs/en/zos/3.1.0?topic=commands-getting-started-tcpip) — official IBM documentation covering TCP/IP fundamentals, addressing concepts, and configuration commands.
- [RFC 791 — Internet Protocol](https://tools.ietf.org/html/rfc791) — the original IETF specification for IPv4, defining the packet format, addressing, and fragmentation.
- [RFC 1918 — Address Allocation for Private Internets](https://tools.ietf.org/html/rfc1918) — defines the three private IP address ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) that are reserved for use within private networks and are not routed on the public internet.
- [Practical Networking — Subnetting Mastery](https://www.practicalnetworking.net/stand-alone/subnetting-mastery/) — a thorough, example-driven guide that explains subnetting from binary fundamentals through to practical calculation, without assuming prior knowledge.

### AI Usage 

ChatGPT and Claude AI were used as learning aids to clarify networking concepts (IP addressing, subnetting, gateways, and routing) and to help structure and draft this README based on the official project specification. All AI-generated content in this document has been read, understood, and verified before inclusion.

## Conclusion

NetPractice provides a hands-on introduction to core networking concepts by requiring the configuration of IP addresses, subnet masks, default gateways, and routing tables across progressively more complex network topologies. Through these exercises, I developed a practical understanding of how devices identify their local networks, how routers forward packets between subnets, and how routing decisions are made.

Completing all ten levels reinforced the importance of accurate addressing, correct gateway configuration, and consistent subnet design. This project helped bridge the gap between theoretical TCP/IP principles and real-world network behavior, establishing a solid foundation for further studies in networking and system administration.