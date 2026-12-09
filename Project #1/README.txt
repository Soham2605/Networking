#Branch Office Network Infrastructure

## Project Overview

This project focuses on designing and implementing a network infrastructure for a branch office using Cisco Packet Tracer.

The network is designed to provide reliable communication between three departments while maintaining network segmentation through VLANs.

The implementation includes wired and wireless connectivity, automatic IP address allocation, and communication between different departments.

## Project Objectives

- Design a network using one Cisco router and one Cisco switch.
- Divide the network into three departments.
- Implement separate VLANs for each department.
- Provide wireless connectivity for all departments.
- Configure DHCP for automatic IPv4 address allocation.
- Enable communication between all departments using inter-VLAN routing.
- Establish reliable connectivity between wired and wireless devices.

## Departments and VLAN Configuration

The network is divided into the following three departments:

**1. Admin / IT**
- VLAN ID: 10
- Network Address: 192.168.1.0/26

**2. Finance / HR**
- VLAN ID: 20
- Network Address: 192.168.1.64/26

**3. Customer Service / Reception**
- VLAN ID: 30
- Network Address: 192.168.1.128/26

**Base Network:** 192.168.1.0/24

## Network Devices

- 1 Cisco Router
- 1 Cisco Switch
- 3 Wireless Access Points
- Multiple PCs
- Wireless client devices

## Technologies Implemented

- **Cisco Packet Tracer:** Network design and simulation.
- **VLAN Configuration:** Logical network segmentation for different departments.
- **Router-on-a-Stick:** Inter-VLAN routing using router subinterfaces.
- **DHCP Configuration:** Automatic IPv4 address assignment to connected devices.
- **Wireless Networking:** Access Points for wireless connectivity in each department.
- **IP Addressing and Subnetting:** Dividing the available network into separate departmental subnets.
- **Network Cabling:** Proper connections between routers, switches, access points, and end devices.
- **Connectivity Testing:** Using ping commands to verify communication between departments.

## Network Architecture

The Cisco switch manages VLAN segmentation and connects the end devices. The Cisco router handles inter-VLAN communication through the Router-on-a-Stick configuration and provides DHCP services.

Each department has its own VLAN and wireless network to support both wired and wireless users.

## Expected Outcomes

- Each department operates within its own VLAN.
- All devices automatically receive IPv4 addresses through DHCP.
- Wired and wireless devices can connect to their respective departmental networks.
- Devices from different departments can communicate with each other.
- The branch network operates independently without requiring a connection to headquarters.

## Project Files

- **Branch_Office_Network.pkt:** Cisco Packet Tracer simulation file.
- **README.md:** Project documentation.

## Conclusion

This project demonstrates the practical implementation of a small office network using Cisco Packet Tracer.

It covers essential networking concepts such as VLANs, subnetting, DHCP, wireless networking, network cabling, and inter-VLAN routing.

The designed network provides an organized, reliable, and scalable network solution for a branch office environment.
