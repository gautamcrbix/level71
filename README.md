PPP Authentication using PAP

Objective
To configure PPP (Point-to-Point Protocol) authentication using PAP between two routers so that secure communication can occur over a serial link.

Devices Used
	•	2 Routers (Cisco 2911)
	•	2 PCs
	•	1 Serial DCE Cable
	•	2 Copper Straight-Through Cables
Total Devices: 4

Topology Description
PC1 is connected to Router1 using GigabitEthernet interface.
Router1 is connected to Router2 using Serial0/3/0 interface with PPP encapsulation.
Router2 is connected to PC2 using GigabitEthernet interface.
PPP authentication is configured between Router1 and Router2 using PAP protocol.

Network Diagram (Connection)
PC1 → Router1 → Router2 → PC2
Interfaces used:
PC1 → Router1 (G0/0) Router1 (Serial0/3/0) → Router2 (Serial0/3/0) Router2 (G0/0) → PC2

IP Addressing Table
Device
Interface
IP Address
Subnet Mask
Router1
Serial0/3/0
10.0.0.1
255.255.255.252
Router2
Serial0/3/0
10.0.0.2
255.255.255.252
Router1
G0/0
192.168.1.1
255.255.255.0
Router2
G0/0
192.168.2.1
255.255.255.0
PC1
NIC
192.168.1.10
255.255.255.0
PC2
NIC
192.168.2.10
255.255.255.0
Default Gateways
PC1 → 192.168.1.1 PC2 → 192.168.2.1

Protocol Used
PPP (Point-to-Point Protocol)
Authentication Method: PAP

Router Configuration
Router1 Configuration

enable
configure terminal
hostname R1

interface serial0/3/0
ip address 10.0.0.1 255.255.255.252
encapsulation ppp
clock rate 64000
ppp authentication pap
ppp pap sent-username R1 password cisco
no shutdown

username R2 password cisco


Router2 Configuration

enable
configure terminal
hostname R2

interface serial0/3/0
ip address 10.0.0.2 255.255.255.252
encapsulation ppp
ppp authentication pap
ppp pap sent-username R2 password cisco
no shutdown

username R1 password cisco


Verification Commands

show interface serial0/3/0
show running-config
ping 10.0.0.2


Result
PPP authentication using PAP was successfully configured between Router1 and Router2, and communication between both networks was verified successfully using the ping command.
