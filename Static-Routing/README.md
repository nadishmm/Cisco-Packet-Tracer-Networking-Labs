# Static Routing – Cisco Packet Tracer

## 1. Project Overview

This project demonstrates the implementation of **Static Routing between multiple Local Area Networks (LANs)** using Cisco Packet Tracer.

The network consists of four separate LANs, each connected to its respective router. These routers are interconnected through serial connections to establish communication between different networks.

Static routing is configured manually on each router to determine the paths through which data packets must travel to reach remote networks.

The objective of this project is to understand how routers communicate with each other and how static routes enable communication between multiple networks.

**Note:** The uploaded `.pkt` file contains the actual network topology, device arrangement, IP addressing scheme, and router configurations used in this project.

## 2. Network Topology

The network contains four separate LANs interconnected through four routers using serial links.

Each router provides connectivity to its respective LAN. Static routes are configured to enable communication between remote networks.

The exact device arrangement, connections, and IP addressing scheme can be inspected in the uploaded Cisco Packet Tracer file.

## 3. Technologies and Concepts Used

- Cisco Packet Tracer
- IPv4 Addressing
- Subnet Masks
- LAN Configuration
- Router Interface Configuration
- Serial WAN Connections
- Default Gateway
- Static Routing
- Next-Hop IP Address
- Routing Tables
- Network Connectivity Testing

## 4. Network Implementation

The network was designed and configured using the following approach:

### LAN Configuration

- Created four separate Local Area Networks.
- Connected the end devices in each LAN through network switches.
- Connected each LAN to its respective router.
- Assigned IPv4 addresses and subnet masks to the end devices.
- Configured the appropriate default gateway for each device.

### Router Configuration

- Configured the router interfaces connected to the LANs.
- Assigned IP addresses to the router's LAN interfaces.
- Configured serial interfaces to establish connections between routers.
- Enabled the required interfaces using the `no shutdown` command.
- Configured clock rate on the DCE serial interfaces where required.

### Static Routing Configuration

Configured static routes on the routers to allow communication with remote LAN networks.

Static routes were configured using the following Cisco IOS command:

```bash
ip route [destination-network] [subnet-mask] [next-hop-ip]
```

**Command Explanation:**

- `destination-network`: The network address of the remote LAN.
- `subnet-mask`: The subnet mask of the destination network.
- `next-hop-ip`: The IP address of the neighboring router through which packets should be forwarded.

Each router was configured with the necessary routes to reach networks that were not directly connected to it.

## 5. Important Cisco IOS Commands Used

| Command | Purpose |
|---|---|
| `enable` | Enter privileged EXEC mode |
| `configure terminal` | Enter global configuration mode |
| `interface` | Select a router interface |
| `ip address` | Assign an IP address and subnet mask |
| `no shutdown` | Enable a router interface |
| `clock rate` | Configure clocking on a DCE serial interface |
| `ip route` | Configure a static route |
| `show ip interface brief` | Check interface status and IP addresses |
| `show ip route` | Display the routing table |
| `show running-config` | View the active device configuration |
| `ping` | Test network connectivity |

## 6. Verification and Testing

After completing the configuration, the network was tested to verify connectivity between different LANs.

The following verification methods were used:

- Checked router interface status.
- Verified IP addressing on router interfaces.
- Inspected routing tables to confirm static routes.
- Tested communication between devices in different LANs using the `ping` command.
- Verified end-to-end connectivity across the interconnected networks.

## 7. Project Outcome

Implemented static routing across four interconnected LANs using Cisco routers and serial connections.

Configured routers to forward packets to remote destination networks using manually defined static routes.

This project provided practical experience in:

- Understanding communication between multiple LANs.
- Configuring router LAN and serial interfaces.
- Understanding next-hop forwarding.
- Configuring and verifying static routes.
- Troubleshooting network connectivity issues.

## 8. Project Files

The complete Cisco Packet Tracer project is included in this repository.

**File:** `Static-Routing.pkt`

The Packet Tracer file can be opened in Cisco Packet Tracer to inspect:

- Actual network topology.
- Device connections and arrangement.
- IP addressing configuration.
- Router interface configurations.
- Static routing configurations.

## 9. Tools Used

- **Cisco Packet Tracer** – Network design, configuration, simulation, and connectivity testing.

