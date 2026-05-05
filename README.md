# Inter-VLAN Routing 

## Overview

This project demonstrates the implementation of **Inter-VLAN Routing** using Cisco devices in Packet Tracer. The lab simulates how multiple VLANs communicate with each other through a Layer 3 device.

## Objectives

* Create and configure multiple VLANs
* Assign ports to VLANs
* Configure trunk links between switch and router
* Implement Inter-VLAN routing using Router-on-a-Stick
* Verify connectivity using ping and troubleshooting commands

## Tools Used

* Cisco Packet Tracer
* CLI (Command Line Interface)
* Basic Networking Protocols (VLAN, Trunking, Routing)

## Concepts Covered

* VLAN segmentation
* 802.1Q trunking
* Sub-interface configuration
* Default gateway setup
* Network troubleshooting

### VLAN Configuration

* VLAN 10 → Sales
* VLAN 20 → HR
* VLAN 30 → IT

### Router Configuration (Router-on-a-Stick)

* Sub-interfaces created for each VLAN
* Encapsulation dot1Q configured
* IP addressing for inter-VLAN communication

## Verification

* Successful ping between devices in different VLANs
* Proper trunk link configuration verified
* Routing functioning correctly

## Learning Outcome

This project helps understand how enterprise networks isolate traffic using VLANs while still enabling communication via routing techniques.

## How to Run

1. Open the `.pkt` file in Cisco Packet Tracer
2. Check configurations on router and switch
3. Use ping to verify connectivity
