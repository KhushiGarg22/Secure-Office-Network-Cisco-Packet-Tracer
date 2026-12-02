# Design and Simulation of a Secure Office Network using Cisco Packet Tracer

A small-office Local Area Network (LAN) designed and simulated in **Cisco Packet Tracer** as a Computer Networks project.

## Project Overview

This project demonstrates how a basic office network can be designed, configured, and tested in a virtual networking environment. It uses a star topology in which end devices connect through a central switch, with a router providing the network gateway.

The project focuses on practical networking concepts including:

- LAN topology design
- Router and switch setup
- IPv4 addressing and default gateways
- Ethernet connectivity
- Connectivity testing with `ping`
- Packet-flow observation using Packet Tracer Simulation Mode
- Basic network-security concepts

> **Scope note:** This is an educational simulation. The report discusses authentication, encryption, and access control as security concepts, but does not implement advanced protections such as enterprise firewalls, IDS/IPS, or VPNs. It does not provide live Internet/WAN connectivity or real-hardware testing.

## Repository Contents

| File | Description |
|---|---|
| `SMALL OFFICE.pkt` | Cisco Packet Tracer network simulation |
| `992510170066_79_86_CN_PBL.docx` | Project report describing the design, methodology, implementation, testing, results, limitations, and future scope |

## Tools and Technologies

- **Cisco Packet Tracer** — network design and simulation
- **IPv4** — device addressing
- **Ethernet** — wired device connections
- **Cisco IOS CLI** — basic router interface configuration
- **ICMP / `ping`** — connectivity verification

## Network Design

The report describes a star-topology office LAN containing:

- One router
- One switch
- Multiple PCs
- Ethernet cables

The switch connects the end devices, while the router acts as the gateway. The report's example addressing scheme is:

| Device | Example IP address | Subnet mask | Default gateway |
|---|---|---|---|
| Router | `192.168.1.1` | `255.255.255.0` | — |
| PC1 | `192.168.1.2` | `255.255.255.0` | `192.168.1.1` |
| PC2 | `192.168.1.3` | `255.255.255.0` | `192.168.1.1` |
| PC3 | `192.168.1.4` | `255.255.255.0` | `192.168.1.1` |

These are the example values documented in the report; check the `.pkt` file for the actual configuration in the simulation.

## Basic Router Configuration

The report gives the following example Cisco IOS configuration:

```text
enable
configure terminal
interface fastethernet0/0
ip address 192.168.1.1 255.255.255.0
no shutdown
```

The interface name may differ depending on the router model used in Packet Tracer.

## How to Open the Simulation

1. Install and open Cisco Packet Tracer.
2. Clone or download this repository.
3. Open `SMALL OFFICE.pkt` in Cisco Packet Tracer.
4. Inspect the device connections and IP configuration.
5. Use **Realtime** mode to observe normal network operation.
6. Use **Simulation** mode to inspect packet movement.
7. From a PC, run a connectivity test such as:

   ```text
   ping 192.168.1.3
   ```

   Use the destination address that matches the device configuration in the `.pkt` file.

## Testing and Results

The project report records these checks:

- PC-to-PC ping test
- Router interface activation
- IP address configuration verification
- Device-to-device connectivity
- Packet-flow visualization in Simulation Mode

The report records successful connectivity and packet delivery in the simulated setup.

## Limitations

- Simulation-based; no physical routers or switches were tested.
- Focused on a small office LAN.
- No live Internet or WAN implementation.
- Advanced security controls (firewall policies, IDS/IPS, VPN, and enterprise-grade authentication) are outside the implemented scope.

## Future Enhancements

Possible extensions identified in the project report include:

- VLAN-based network segmentation
- Wireless access points
- Firewall rules and stronger encryption
- DHCP, DNS, web, or file-server integration
- Internet/WAN connectivity
- VPN for secure remote access
- IDS/IPS and network monitoring

## Team

This was a team project completed by:

- **Khushi Garg** — Network design and IP addressing
- **Jyoti Singh** — Router and switch configuration
- **Khushi Varshney** — Testing and simulation

Please confirm that all team members are comfortable with their names and contributions being published in a public repository.

## Academic Project

**Course:** Computer Network  
**Course code:** 24M11CA117  
**Programme:** Master of Computer Applications (MCA)  
**Institution:** Jaypee Institute of Information Technology, Noida  
**Academic year:** 2025–26

---

If you use or extend this project, please retain appropriate credit to the original project team.
