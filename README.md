# WEEK 1 – TASK 2
## IP Addressing, Subnetting and VLSM Using Cisco Packet Tracer

### 1. Introduction

In this task, I worked on IP addressing, binary conversion, subnetting and VLSM. I also created and configured a network using Cisco Packet Tracer.

The main purpose of this task was to understand how IP addresses are assigned to different networks and how multiple LAN networks communicate with each other through routers.

### 2. Objectives

- To understand IP addressing and binary conversion.
- To learn the basic concepts of subnetting.
- To calculate network addresses and subnet masks.
- To divide a network using VLSM.
- To create a network topology using Cisco Packet Tracer.
- To configure routers, switches and PCs.
- To test communication between different LAN networks.

### 3. Tools Used

- Cisco Packet Tracer
- Routers
- Switches
- PCs
- Ethernet cables
- CLI (Command Line Interface)

### 4. Binary Conversion

First, I practised converting decimal numbers into binary and binary numbers into decimal.

I learned that computers use binary numbers, which contain only 0 and 1. IP addresses are usually written in decimal format, but they can also be represented in binary.

This helped me understand the structure of IP addresses.

### 5. Understanding Subnetting

Subnetting means dividing one large network into smaller networks.

I learned four important concepts:

- **Network Address:** Identifies a particular network.
- **Broadcast Address:** Used to send information to all devices in a network.
- **Usable Host Range:** The IP addresses that can be assigned to devices.
- **Subnet Mask:** Identifies the network part and host part of an IP address.

### 6. VLSM Subnet Calculation

For this task, I was given the network address:

`192.168.10.0/24`

I had to divide this network into five subnets based on the required number of hosts: 50, 25, 12, 2 and 2.

I used VLSM (Variable Length Subnet Masking) to allocate different subnet sizes according to the network requirements.

I calculated the largest subnet first, followed by the smaller subnets.

| Network | Required Hosts | Network Address | Subnet Mask |
|---|---:|---|---|
| LAN 1 | 50 | 192.168.10.0/26 | 255.255.255.192 |
| LAN 2 | 25 | 192.168.10.64/27 | 255.255.255.224 |
| LAN 3 | 12 | 192.168.10.96/28 | 255.255.255.240 |
| Router Link 1 | 2 | 192.168.10.112/30 | 255.255.255.252 |
| Router Link 2 | 2 | 192.168.10.116/30 | 255.255.255.252 |

This calculation helped me understand how to divide one network into smaller networks based on the number of required hosts.

### 7. Network Topology Design

After completing the subnet calculations, I started creating the network topology in Cisco Packet Tracer.

I used:
- Three routers (Router0, Router1 and Router2).
- Three switches.
- PCs connected to each LAN.
- Router-to-router connections.

I connected the PCs to the switches and connected the switches to their respective routers.

I also connected the routers to each other so that all three LAN networks could communicate.

### 8. IP Address Configuration

After creating the topology, I started assigning IP addresses based on my VLSM calculations.

I configured the IP addresses on the router interfaces using the CLI.

I also assigned IP addresses, subnet masks and default gateway addresses to the PCs.

I understood that a router can have multiple IP addresses because each interface connects to a different network.

The default gateway is the router's LAN IP address. It allows a PC to communicate with devices in other networks.

### 9. Static Routing Configuration

After configuring the router interfaces, I configured static routes to allow communication between the different LAN networks.

Static routing helps a router identify the path to reach another network.

I used the CLI to enter the routing commands and configured the routes required for communication between the LANs.

### 10. Connectivity Testing

After completing the configurations, I used the ping command to test communication between the PCs.

I tested connectivity from different LAN networks, including PC0 in LAN 1, PC3 in LAN 2 and PC5 in LAN 3.

I received successful ping replies from the destination devices.

This confirmed that the network communication was working correctly.

### 11. What I Learned

Through this task, I learned how to divide IP addresses into different subnets using VLSM.

I also learned how to calculate network addresses, subnet masks, broadcast addresses and usable host ranges.

I gained practical experience in:
- Creating network topologies.
- Connecting routers and switches.
- Assigning IP addresses to router interfaces.
- Configuring PCs and default gateways.
- Configuring static routes.
- Testing network connectivity using ping.

At first, I found subnetting and router configuration a little confusing. But after performing the calculations and configuring the devices step by step, I understood the process better.

### 12. Conclusion

Finally, this task helped me understand the practical use of IP addressing, subnetting and VLSM.

I learned how to divide a network according to host requirements and how to connect multiple LAN networks using routers.

This practical work improved my basic networking knowledge and gave me more confidence in using Cisco Packet Tracer.

### 13. Project Files

This repository contains:

- `README.md` – Project description and documentation.
- `Week1_Task2_VLSM_Network.pkt` – Cisco Packet Tracer project file.
- `Week1_Task2_Report.docx` – Detailed project report with network topology, configuration screenshots and ping test results.
