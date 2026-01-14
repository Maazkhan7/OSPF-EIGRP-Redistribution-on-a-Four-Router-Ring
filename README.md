<div align="center">

# OSPF and EIGRP Redistribution on a Four-Router Ring

![Lab](https://img.shields.io/badge/Lab-Cisco%20Packet%20Tracer-0A66C2)
![Level](https://img.shields.io/badge/Level-CCNA-1f6feb)
![Topic](https://img.shields.io/badge/Topic-REDISTRIBUTION-2ea44f)

</div>

---

## Overview

Four routers form a serial ring, with OSPF area 0 on most of the network and EIGRP AS 100 behind Router3. Router3 redistributes between the two protocols, and web servers on both sides prove that traffic crosses.

| Item | Detail |
|---|---|
| **Lab date** | 14 January 2026 |
| **Ring links** | 1.1.1.0, 2.1.1.0, 3.1.1.0 and 4.1.1.0 (/24) |
| **OSPF area 0** | VLANs 10 to 90 (192.168.1.0 to 192.168.9.0) |
| **EIGRP 100** | VLANs 100 to 120 (192.168.10.0 to 192.168.12.0) |
| **Web servers** | 192.168.100.2 on the OSPF side, 192.168.200.2 on the EIGRP side |
| **Switching** | Four 3560 multilayer and four 2950 access switches |

## Topology

<p align="center">
  <img src="topology.png" alt="Topology" width="900">
</p>

## Verification

### Route table on router3

Router3 holds both OSPF and EIGRP routes. Some OSPF networks have two equal-cost paths around the ring.

![Route table on router3](01-route-table-on-router3.png)

### OSPF routes on router3

Only the OSPF routes on Router3.

![OSPF routes on router3](02-ospf-routes-on-router3.png)

### EIGRP routes on router3

Only the EIGRP routes on Router3.

![EIGRP routes on router3](03-eigrp-routes-on-router3.png)

### External routes on router1

Router1 receives the EIGRP networks as O E2 with cost 20.

![External routes on router1](04-external-routes-on-router1.png)

### OSPF routes on router1

The OSPF routes on Router1.

![OSPF routes on router1](05-ospf-routes-on-router1.png)

### Ping across both protocols

PC6 reaches 192.168.7.10 and 192.168.11.10, 4 of 4 replies each.

![Ping across both protocols](06-ping-across-both-protocols.png)

### Web page on the OSPF side

PC11 opens http://192.168.100.2.

![Web page on the OSPF side](07-web-page-on-the-ospf-side.png)

### Web page on the EIGRP side

PC11 opens http://192.168.200.2.

![Web page on the EIGRP side](08-web-page-on-the-eigrp-side.png)

> 📝 **Note:** Some LAN labels in the diagram do not match the route tables. Router1 also learns 192.168.10.0 as an internal OSPF route, although VLAN 100 on the EIGRP side uses the same network. The route tables show the real state of the lab.

## Key Takeaways

- Redistributed routes enter OSPF as **O E2** with a default cost of 20 that does not grow along the path.
- In a ring, two paths with the same cost are both installed, so OSPF load-balances.
- Every subnet must be unique before redistribution, because an internal route hides an external one.

## Files

| File | Description |
|---|---|
| `OSPF-EIGRP-Redistribution-on-a-Four-Router-Ring.pkt` | Packet Tracer lab file |
| `topology.png` | Network diagram |
| `01-route-table-on-router3.png` to `08-web-page-on-the-eigrp-side.png` | Verification screenshots |

*Lab completed on 14 January 2026. Uploaded to GitHub in December 2026.*

---

<div align="center">

**Maaz Khan** · CCNA-Certified Network & NOC Engineer

[Portfolio](https://maazkhan7.github.io) · [More labs](https://github.com/Maazkhan7?tab=repositories)

</div>
