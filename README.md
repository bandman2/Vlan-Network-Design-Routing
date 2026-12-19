# VLAN Network Design and Router Configuration

**Project type:** Academic networking lab  
**Focus:** VLAN segmentation, switchport configuration, trunking, router interfaces, and RIP v2

## Overview

This project documents a small multi-router, multi-switch network lab. The design uses VLANs to separate groups of endpoints and router interfaces to connect the local networks. The configuration evidence includes VLAN creation, access-port assignment, trunk configuration, router interface addressing, and RIP version 2 commands.

## Network Design

The topology shown in the final lab screenshot contains three router-and-switch segments connected across the top of the diagram, with endpoint PCs attached to each access switch.

The VLANs configured in the switch exercise were:

| VLAN ID | Name |
|---:|---|
| 10 | Admin |
| 20 | Students |
| 30 | Faculty |
| 40 | Guests |

## Configuration Work

The lab evidence shows the following tasks:

1. Created VLANs on the switches.
2. Assigned switch access-port ranges to VLANs.
3. Configured a switch uplink as a trunk and allowed VLAN traffic.
4. Configured router interfaces with IP addresses and enabled the interfaces.
5. Configured RIP version 2 and advertised the lab networks.
6. Reviewed routing-table output and attempted connectivity testing with ping.

## Example Commands

```text
vlan 10
 name Admin
vlan 20
 name Students
vlan 30
 name Faculty
vlan 40
 name Guests

interface range fa0/1-5
 switchport mode access
 switchport access vlan 10

interface gi0/1
 switchport mode trunk
 switchport trunk allowed vlan all

router rip
 version 2
 no auto-summary
 network 10.0.0.0
 network 192.168.20.0
```

The commands above are representative of the configuration shown in the submitted lab. Interface names and network statements may need to be adapted to a different topology.

## Testing and Troubleshooting

The submitted ping screenshot shows requests timing out, with 4 packets transmitted and 0 received (100% packet loss). The original lab notes also identify that a configuration mistake remained.

For that reason, this project is documented accurately as a **configuration and troubleshooting exercise**, not as a successfully validated end-to-end network. The next troubleshooting steps would be to verify interface status and IP addressing, VLAN membership, trunk configuration, router subinterfaces or Layer 3 gateway configuration as applicable, routing-table entries, and return routes before repeating connectivity tests.

## What I Learned

This lab provided practical exposure to VLAN segmentation, switch configuration, router interface addressing, dynamic routing, and the importance of validating a network with end-to-end tests. It also reinforced that seeing interfaces come up or routes appear in a routing table does not by itself prove that hosts can communicate successfully.

## Evidence

Screenshots in [`evidence/`](evidence/) include switch VLAN configuration, access-port and trunk settings, router interface and RIP configuration, routing-table output, ping test results, and the network topology.

## Notes

This is a student networking lab. The unsuccessful ping test is included transparently as part of the troubleshooting record.
