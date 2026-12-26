# Office Network with Inter-VLAN Routing

A two-department office network (Sales and Engineering) built in Cisco Packet Tracer 9.0, using one switch, one router and four PCs.

![Topology](topology.png)

## What I configured
- Two VLANs: 10 and 20
- A trunk link between the switch and router
- Router-on-a-stick with 802.1Q subinterfaces
- DHCP on the router, excluding addresses already in use

## Test
Pinged across the two VLANs.

![Ping result](ping.png)

## Configuration checks

VLAN port assignments:
![Switch VLANs](switch.png)

Router interfaces:
![Router interfaces](router.png)

DHCP address received by a Sales PC:
![DHCP](DHCP.png)

## Files
Open `office_Network.pkt` in Cisco Packet Tracer to explore the network.
