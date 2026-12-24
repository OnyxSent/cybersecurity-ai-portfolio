# Lab 02 — Network Traffic and Packet Analysis

## 1. Project Objective

After completing my first networking lab, I wanted to understand what actually happens behind the scenes when two computers communicate.

Using my existing warehouse network, I analyzed network traffic to learn how computers identify each other, exchange information and confirm connectivity.

## 2. Tools Used

- Cisco Packet Tracer
- Cisco 2960-24TT switch
- Two desktop computers
- Copper straight-through Ethernet cables
- Simulation Mode
- Command Prompt

## 3. Network Design

I reused the warehouse network I created in Lab 01.

| Device | Department | IP Address |
|---|---|---|
| PC0 | Packing | 192.168.10.10 |
| PC1 | Shipping | 192.168.10.20 |

Both computers used the subnet mask `255.255.255.0`.

## 4. What I Did

1. Opened my existing warehouse network.
2. Saved a separate copy for network traffic analysis.
3. Checked the ARP table using Command Prompt.
4. Entered Simulation Mode.
5. Generated network traffic using the ping command.
6. Observed packets traveling between devices.
7. Inspected ARP requests and replies.
8. Analyzed ICMP Echo Requests and Echo Replies.
9. Verified the information stored in the ARP cache.

### Commands Used

- `arp -a`
- `ping 192.168.10.20`

## 5. ARP Traffic Analysis

While inspecting network traffic, I noticed that PC0 sent a broadcast request to discover the MAC address associated with PC1's IP address.

PC1 recognized its IP address and responded directly to PC0 with its MAC address.

### Findings

| Information | Results |
|---|---|
| Source IP | 192.168.10.10 |
| Target IP | 192.168.10.20 |
| PC0 MAC Address | 000C.8588.05C6 |
| PC1 MAC Address | 0009.7CBE.8D86 |
| Broadcast Address | FFFF.FFFF.FFFF |
| Protocol | ARP |

<!-- Insert ARP screenshot here -->

## 6. ICMP Traffic Analysis

I observed how the ping command uses ICMP to test communication between devices. In the Layer 3 details at PC1, I identified two different ICMP message types.

| Message Type | Function | Source IP | Destination IP |
|---|---|---|---|
| Type 8 | Echo Request | 192.168.10.10 | 192.168.10.20 |
| Type 0 | Echo Reply | 192.168.10.20 | 192.168.10.10 |

I noticed that the source and destination IP addresses switched places when the receiving computer responded. This helped me understand how two-way communication works.

<!-- Insert ICMP screenshot here -->

## 7. ARP Cache Verification

Before running another ping test, I checked the ARP table and found no entries.

After successfully communicating with PC1, I checked the ARP table again and discovered that PC0 had temporarily stored PC1's IP and MAC addresses together.

| Internet Address | Physical Address | Type |
|---|---|---|
| 192.168.10.20 | 0009.7CBE.8D86 | Dynamic |

I verified that the MAC address matched the one I previously observed in Simulation Mode.

<!-- Insert ARP table screenshot here -->

## 8. Connectivity Results

| Test | Results |
|---|---|
| Packets Sent | 4 |
| Packets Received | 4 |
| Packets Lost | 0 |
| Packet Loss | 0% |
| Minimum Response Time | 4 ms |
| Maximum Response Time | 8 ms |
| Average Response Time | 5 ms |

## 9. What I Learned

- ARP helps devices discover local MAC addresses.
- ICMP is used to test network connectivity.
- Computers temporarily store learned IP-to-MAC address mappings.
- Broadcast messages reach devices within the same broadcast domain.
- Layer 1 handles physical transmission.
- Layer 2 handles Ethernet frames and MAC addresses.
- Layer 3 handles IP addressing and routing.
- Packet analysis helps technicians understand network behavior.

## 10. Real-World Application

Working in logistics, I'm familiar with tracking packages from one department to another.

Analyzing network traffic reminded me of that process because I could follow information from its starting point to its destination and observe the response.

I can see how these skills would help an IT technician troubleshoot communication problems or help a cybersecurity analyst identify unusual network activity.

## 11. Skills Demonstrated

- Network Traffic Analysis
- Packet Inspection
- ARP Analysis
- ICMP Analysis
- MAC Address Identification
- IPv4 Addressing
- OSI Model
- Network Troubleshooting
- Technical Documentation

## 12. Personal Reflection

During my first lab, I learned how to establish communication between computers.

During this lab, I learned how to examine that communication and understand what was happening behind the scenes.

Being able to visually follow network traffic helped me connect what I've been studying with practical experience.

I'm becoming more comfortable using networking tools and interpreting technical information as I continue transitioning into the IT and cybersecurity field.

---

**Lab Environment:** Cisco Packet Tracer

**Difficulty:** Beginner

**Status:** Core packet analysis completed
