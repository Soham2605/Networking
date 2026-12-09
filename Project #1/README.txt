# Branch Office Network Infrastructure

## Project Overview

This project focuses on designing and implementing a network infrastructure for a branch office using **Cisco Packet Tracer**.

The network is designed to provide reliable communication between three departments while maintaining logical network segmentation through VLANs.

The implementation includes wired and wireless connectivity, automatic IP address allocation, and inter-VLAN communication.

## Project Objectives

- Design a network using one Cisco router and one Cisco switch.
- Divide the network into three departments.
- Implement VLANs for departmental network segmentation.
- Provide wireless connectivity for each department.
- Configure DHCP for automatic IPv4 address allocation.
- Enable communication between all departments using inter-VLAN routing.
- Establish reliable connectivity between wired and wireless devices.

## Departments and VLAN Configuration

| Department | VLAN ID | Network |
|---|---|---|
| Admin / IT | VLAN 10 | 192.168.1.0/26 |
| Finance / HR | VLAN 20 | 192.168.1.64/26 |
| Customer Service / Reception | VLAN 30 | 192.168.1.128/26 |

**Base Network:** 192.168.1.0/24

## Technologies Implemented

- **Cisco Packet Tracer:** Network design and simulation.
- **VLAN Configuration:** Logical network segmentation.
- **Router-on-a-Stick:** Inter-VLAN routing using router subinterfaces.
- **DHCP Configuration:** Automatic IPv4 address assignment.
- **Wireless Networking:** Access Points for departmental connectivity.
- **IP Addressing and Subnetting:** Efficient network allocation.
- **Network Cabling:** Proper connections between networking devices.
- **Connectivity Testing:** Ping tests to verify communication between departments.

## Network Devices

- 1 Cisco Router
- 1 Cisco Switch
- 3 Wireless Access Points
- Multiple PCs and wireless client devices

## Network Architecture

The Cisco switch manages VLAN segmentation and connects the end devices. The router handles inter-VLAN routing through the Router-on-a-Stick configuration and provides DHCP services.

Each department has a dedicated VLAN and wireless network to support both wired and wireless users.

## Expected Outcomes

1. Each department operates in its own VLAN.
2. Devices automatically receive IPv4 addresses through DHCP.
3. Wired and wireless devices can access their respective departmental networks.
4. Devices across different departments can communicate with each other.
5. The network operates independently without requiring a connection to any headquarters.

## Project Files

- `Branch_Office_Network.pkt` – Cisco Packet Tracer simulation file.
- `README.md` – Project documentation.

## Conclusion

This project demonstrates the practical implementation of a small office network using Cisco Packet Tracer. It covers essential networking concepts, including VLANs, subnetting, DHCP, wireless networking, and inter-VLAN routing.

The designed network provides an organized, reliable, and scalable solution for a branch office environment.
