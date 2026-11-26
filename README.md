# Network Segmentation & ACL Lab

## Overview
A small enterprise network built in Cisco Packet Tracer, segmented into
three VLANs with inter-VLAN routing and ACL-based access control.

## Objective
Isolate guest users from internal resources while allowing management
access to servers.

## Topology
![Topology](screenshots/01-topology.png)

| Department | VLAN | Subnet |
|---|---|---|
| Management | 10 | 192.168.10.0/24 |
| Servers | 20 | 192.168.20.0/24 |
| Guest | 30 | 192.168.30.0/24 |

## What I Implemented
- VLAN creation and access port assignment on the switch
- 802.1Q trunk between the switch and the router
- Router-on-a-stick inter-VLAN routing
- Extended ACL (GUEST-IN) blocking the Guest VLAN from the Management
  and Servers VLANs

## Verification
| Test | Result |
|---|---|
| Management to Servers | Allowed |
| Guest to Servers | Blocked |
| Guest to Management | Blocked |
| Guest to Guest | Allowed |

![VLANs](screenshots/02-vlans.png)
![Trunk](screenshots/03-trunk.png)
![Management ping OK](screenshots/04-ping-mgmt-ok.png)
![Guest ping blocked](screenshots/05-ping-guest-blocked.png)
![ACL matches](screenshots/06-acl-matches.png)

## Limitation
Standard ACLs are stateless, so return traffic is also filtered.
A stateful firewall (pfSense) is covered in the next project.

## Tools
Cisco Packet Tracer, Cisco IOS CLI
