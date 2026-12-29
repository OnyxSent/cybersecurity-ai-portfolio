# Lab 03 — VLANs and Network Segmentation

## 1. Project Objective

In my first two labs, I wanted Packing and Shipping to be able to reach each other. This time I added a guest computer and asked a different question. Could I keep those two departments connected while separating a visitor’s laptop on the same switch?

## 2. Tools Used

- Cisco Packet Tracer
- Cisco 2960-24TT switch and three simulated PCs
- Cisco IOS command-line interface (CLI)
- Command Prompt and `ping`

## 3. Network Design

I used the same warehouse network and added PC2 as the guest. I kept the IP settings the same before and after the change so I could focus on what happened when I moved one switch port.

| Workstation | Role | IPv4 address | Switch port | VLAN after change |
|---|---|---|---|---|
| PC0 | Packing | 192.168.10.10 | Fa0/1 | 1 |
| PC1 | Shipping | 192.168.10.20 | Fa0/2 | 1 |
| PC2 | Guest | 192.168.10.30 | Fa0/3 | 20 (GUEST) |

All three PCs used the subnet mask `255.255.255.0`. This was a controlled experiment with no router. In a routed network, I would normally use a separate IP subnet for each VLAN.

## 4. Before the Change

From PC2, I ran both commands to check what a visitor could reach.

```text
ping 192.168.10.10
ping 192.168.10.20
```

Packing and Shipping each replied to all four requests. That gave me a starting point for comparison.

<!-- Evidence 01: Guest ping results before segmentation -->

## 5. Creating the Guest VLAN

I created VLAN 20, named it GUEST and checked the port list. These are the steps to reproduce the configuration from the switch’s user prompt.

```text
enable
configure terminal
vlan 20
name GUEST
end
show vlan brief
```

The switch listed VLAN 20 as active, but its port list was empty. Fa0/3 was still in VLAN 1. Creating the guest VLAN alone left the guest computer on the employee network.

<!-- Evidence 02: VLAN 20 active with no ports assigned -->

## 6. Troubleshooting and Assigning the Port

I first typed `interface fast Ethernet 0/3`. The switch rejected it and marked the problem with a caret (`^`). I removed the space between “fast” and “Ethernet” and entered the command again.

```text
configure terminal
interface FastEthernet 0/3
switchport mode access
switchport access vlan 20
end
show vlan brief
```

I checked the output again. This time, Fa0/3 appeared under GUEST, while Fa0/1 and Fa0/2 stayed in VLAN 1.

<!-- Evidence 03: Corrected command and verified port assignment -->

## 7. Testing Guest Isolation

I repeated both pings from PC2. I also tested Shipping from PC0 because a failed guest ping alone wouldn’t tell me whether employees could still work.

| Test | Before change | Expected after change |
|---|---|---|
| Guest to Packing | 4 of 4 replies | No replies |
| Guest to Shipping | 4 of 4 replies | No replies |
| Packing to Shipping | Previously connected in Lab 02 | Replies |

I completed the follow-up tests. The last column shows the expected behavior. I’ll add the recorded results alongside the screenshots.

<!-- Evidence 04: PC2 to PC0 and PC1 after segmentation -->
<!-- Evidence 05: PC0 to PC1 after segmentation -->

## 8. Saving the Configuration

To keep the switch port assignment after a restart, the command from privileged mode is `copy running-config startup-config`. Saving the Packet Tracer project also keeps a copy of the lab for later practice.

## 9. What I Learned

Lab 02 helped me understand why this works. When PC2 needs to find the MAC address for Packing, it sends an ARP broadcast. The switch keeps that broadcast inside VLAN 20. Packing is in VLAN 1, so it never receives the request. The cable can still show a green light because the physical connection is working.

## 10. Real-World Application

In a warehouse, a contractor might need a network connection without needing access to the stations we use to process orders. I’d check both sides of the change before handing it over to the next shift. Can visitors reach anything they shouldn’t? Can Packing still reach Shipping?

## 11. Skills Demonstrated

Cisco IOS configuration · VLAN creation · Access port assignment · Network segmentation · Connectivity testing · CLI troubleshooting

## 12. Personal Reflection

The most useful part of this lab was running the same command twice and seeing what changed. The first time, I saw the name GUEST. The second time, I saw the guest port listed beside it. Now I know what to look for when I check a switch configuration.
