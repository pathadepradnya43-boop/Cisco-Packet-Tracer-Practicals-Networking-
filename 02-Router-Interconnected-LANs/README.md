Practical 01 – Router Interconnecting Two LANs

Aim

To configure a Cisco router to connect two different LANs and verify communication between devices on both networks using Cisco Packet Tracer.

Topology

The topology consists of:

- 1 Cisco 1941 Router
- 2 Cisco 2960-24TT Switches
- 4 PCs

The first switch is connected to PC0 and PC1, while the second switch is connected to PC2 and PC3. Both switches are connected to the router.

Network Configuration

LAN 1

- Network: "192.168.1.0/24"
- Router interface: "GigabitEthernet0/0"
- Router IP: "192.168.1.1"

LAN 2

- Network: "192.168.2.0/24"
- Router interface: "GigabitEthernet0/1"
- Router IP: "192.168.2.1"

Router Configuration

The router interfaces were configured with IP addresses and enabled using the "no shutdown" command.

enable
configure terminal

interface g0/0
ip address 192.168.1.1 255.255.255.0
no shutdown
exit

interface g0/1
ip address 192.168.2.1 255.255.255.0
no shutdown
exit

Result

The router was successfully configured with two different IP networks. The two LANs were connected through the router, and connectivity was tested using ICMP/PDU in Cisco Packet Tracer.

Software Used

Cisco Packet Tracer
