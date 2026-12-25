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

## Files
Open the `.pkt` file in Packet Tracer. Switch and router configurations are in the `.txt` files.

[Full write-up](https://nextwork.ai/nishan-sm/docs/278242a4-4b48-453f-9bc5-4170e27dbd18)
