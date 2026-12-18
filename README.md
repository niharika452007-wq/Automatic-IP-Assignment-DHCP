# Automatic IP Address Assignment Using DHCP
## Project Overview

This project demonstrates Automatic IP Address Assignment using DHCP (Dynamic Host Configuration Protocol) in Cisco Packet Tracer.

DHCP automatically assigns IP addresses and other network configuration details to connected devices without manually configuring each computer.

## Network Configuration

| Device | IP Address | Subnet Mask |
| ------ | ---------- | ----------- |
| Server0 | 10.0.0.10 | 255.0.0.0 |
| PC0 | 10.0.0.11 | 255.0.0.0 |
| PC1 | 10.0.0.12 | 255.0.0.0 |
| PC2 | 10.0.0.13 | 255.0.0.0 |
| PC3 | 10.0.0.14 | 255.0.0.0 |
| PC4 | 10.0.0.15 | 255.0.0.0 |

**Default Gateway:** 10.0.0.1

## Tools Used

- Cisco Packet Tracer

## Implementation

1. Open Cisco Packet Tracer.
2. Add one router, one 2960 switch, one server, and five PCs.
3. Connect all devices to the switch using Copper Straight-Through cables.
4. Configure the router interface with IP address `10.0.0.1` and subnet mask `255.0.0.0`.
5. Configure the server with a static IP address `10.0.0.10`.
6. Open the server and navigate to **Services → DHCP**.
7. Turn ON the DHCP service.
8. Configure the DHCP pool with the following details:
   - Pool Name: LAN
   - Default Gateway: 10.0.0.1
   - DNS Server: 10.0.0.10
   - Start IP Address: 10.0.0.11
   - Subnet Mask: 255.0.0.0
   - Maximum Users: 50
9. Click Add to save the DHCP configuration.
10. Open each PC and navigate to **Desktop → IP Configuration**.
11. Select DHCP to obtain IP addresses automatically.
12. Verify the assigned IP addresses using the `ipconfig` command.
13. Test connectivity between PCs using the `ping` command.

## Testing

Use the following commands in the PC Command Prompt:

```bash
ipconfig
```

To test connectivity:

```bash
ping 10.0.0.12
```

## Expected Output
- DHCP server automatically assigns IP addresses to all five PCs.
- Each PC receives a unique IP address.
- Network connectivity is verified using the ping command.
## Project File
Download the `.pkt` file from this repository and open it using Cisco Packet Tracer.
