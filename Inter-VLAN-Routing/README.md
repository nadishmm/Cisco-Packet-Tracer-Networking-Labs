# Inter-VLAN Routing – Cisco Packet Tracer

## 1. Project Overview

This project demonstrates the implementation of **Inter-VLAN Routing** using Cisco Packet Tracer.

The objective is to create multiple Virtual Local Area Networks (VLANs) within a switched network and enable communication between devices belonging to different VLANs through a router.

VLANs are used to logically divide a physical network into separate broadcast domains. By default, devices belonging to different VLANs cannot communicate directly with each other.

Inter-VLAN Routing allows communication between these separate VLANs through a Layer 3 routing device.

In this project, router subinterfaces are configured to provide routing between multiple VLANs using the **Router-on-a-Stick** method.

**Note:** The uploaded `.pkt` file contains the actual network topology, device arrangement, VLAN configuration, IP addressing scheme, and router configurations used in this project.

## 2. Network Topology

The network is designed with multiple VLANs connected through switches and a router.

The router is connected to the switch using a single physical link configured as a trunk link. Multiple logical router subinterfaces are created to handle traffic from different VLANs.

The actual device arrangement, connections, and addressing details can be inspected in the uploaded Cisco Packet Tracer file.

## 3. Technologies and Concepts Used

- Cisco Packet Tracer
- Virtual LAN (VLAN)
- VLAN Configuration
- Access Ports
- Trunk Ports
- IEEE 802.1Q Encapsulation
- Inter-VLAN Routing
- Router-on-a-Stick
- Router Subinterfaces
- IPv4 Addressing
- Default Gateway
- Network Connectivity Testing

## 4. Network Implementation

### VLAN Configuration

- Created multiple VLANs on the switches.
- Assigned appropriate VLAN IDs and names.
- Configured switch access ports.
- Assigned end devices to their respective VLANs.
- Verified VLAN membership using switch commands.

### Trunk Configuration

- Configured the switch port connected to the router as a trunk port.
- Enabled VLAN traffic to pass through a single physical connection.
- Used IEEE 802.1Q encapsulation to identify VLAN traffic.

### Router Configuration

- Configured router subinterfaces for the respective VLANs.
- Assigned an IP address to each subinterface.
- Configured IEEE 802.1Q encapsulation using the appropriate VLAN ID.
- Used router subinterface IP addresses as default gateways for the corresponding VLANs.

### Inter-VLAN Routing Configuration

Implemented Inter-VLAN Routing using the Router-on-a-Stick method.

The following Cisco IOS commands were used:

```bash
interface gigabitEthernet 0/0.10
encapsulation dot1Q 10
ip address [gateway-ip] [subnet-mask]
```

Similar subinterfaces were configured for the other VLANs using their respective VLAN IDs and gateway IP addresses.

## 5. Important Cisco IOS Commands Used

| Command | Purpose |
|---|---|
| `vlan 10` | Create a VLAN |
| `name` | Assign a VLAN name |
| `show vlan brief` | Display VLAN information |
| `switchport mode access` | Configure an access port |
| `switchport access vlan 10` | Assign a port to a VLAN |
| `switchport mode trunk` | Configure a trunk port |
| `show interfaces trunk` | Verify trunk connections |
| `interface gigabitEthernet 0/0.10` | Create/select a router subinterface |
| `encapsulation dot1Q 10` | Associate a subinterface with a VLAN |
| `ip address` | Assign an IP address |
| `no shutdown` | Enable a router interface |
| `show ip interface brief` | Check interface status and IP addresses |
| `show running-config` | View the active configuration |
| `ping` | Test network connectivity |

## 6. Verification and Testing

After completing the configuration, the network was tested to verify communication between devices in different VLANs.

The following verification methods were used:

- Verified VLAN creation and port assignments.
- Checked trunk port configuration.
- Verified router subinterface configuration.
- Checked IP addresses and default gateways.
- Tested connectivity between devices belonging to different VLANs using the `ping` command.

## 7. Project Outcome

Implemented Inter-VLAN Routing using the Router-on-a-Stick method in Cisco Packet Tracer.

Configured VLANs, access ports, trunk connections, and router subinterfaces to enable communication between separate VLANs.

This project provided practical experience in:

- Understanding VLAN segmentation.
- Creating and managing VLANs.
- Configuring access and trunk ports.
- Understanding IEEE 802.1Q encapsulation.
- Configuring router subinterfaces.
- Enabling communication between different VLANs.
- Troubleshooting VLAN and routing connectivity issues.

## 8. Project Files

The complete Cisco Packet Tracer project is included in this repository.

**File:** `Inter_VLAN_Routing_Topology.pkt`

The Packet Tracer file can be opened in Cisco Packet Tracer to inspect:

- Actual network topology.
- Device connections and arrangement.
- VLAN configurations.
- Switch port assignments.
- Trunk configurations.
- Router subinterfaces.
- IP addressing and routing configurations.

## 9. Tools Used

- **Cisco Packet Tracer** – Network design, configuration, simulation, and connectivity testing.
