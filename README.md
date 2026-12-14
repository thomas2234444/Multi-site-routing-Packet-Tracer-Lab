# Multi-site routing

Two branches joined by a primary routed link with an encrypted backup over the internet, and an addressing plan that keeps a third site from becoming a rewrite.

The two sites had their own networks and no plan for joining them. This lab gives each site a contiguous block, advertises it with OSPF over a dedicated link, and keeps a floating static route and an IPsec tunnel as the backup when that link fails.

Case study deck: [Multi-site-routing.pptx](https://github.com/thomas2234444/Multi-site-routing-Packet-Tracer-Lab/blob/main/Multi-site-routing.pptx) covers the problem, why per-network static routes were rejected, the verification plan and what I would change next.

## Topology

| Device | Model | Role |
| --- | --- | --- |
| R1 | 2911 | Headquarters edge. LAN 172.16.10.0/24, primary serial to R3, internet link to R2. |
| R3 | 2911 | Branch edge. LAN 172.16.20.0/24, primary serial to R1, internet link to R2. |
| R2 | 2911 | The provider. Two links, no route to either site network. |
| SW1, SW2 | 2960 | One access switch per site, single VLAN, plain access ports. |
| PC-A | PC | 172.16.10.10, gateway 172.16.10.1. |
| PC-B | PC | 172.16.20.10, gateway 172.16.20.1. |

## Addressing

| Device | Interface | Address | Note |
| --- | --- | --- | --- |
| R1 | Gi0/0 | 172.16.10.1/24 | Headquarters LAN |
| R1 | S0/0/0 | 10.0.0.1/30 | Primary link, OSPF area 0 |
| R1 | Gi0/1 | 198.51.100.1/30 | Towards the provider, crypto map |
| R2 | Gi0/0 | 198.51.100.2/30 | Towards R1 |
| R2 | Gi0/1 | 198.51.100.6/30 | Towards R3 |
| R2 | Loopback0 | 8.8.8.8/32 | Stands in for a public host |
| R3 | Gi0/1 | 198.51.100.5/30 | Towards the provider, crypto map |
| R3 | S0/0/0 | 10.0.0.2/30 | Primary link, OSPF area 0 |
| R3 | Gi0/0 | 172.16.20.1/24 | Branch LAN |
| PC-A | NIC | 172.16.10.10/24 | Gateway 172.16.10.1 |
| PC-B | NIC | 172.16.20.10/24 | Gateway 172.16.20.1 |

## Connections

| From | Interface | To | Interface | Link |
| --- | --- | --- | --- | --- |
| R1 | Gi0/0 | SW1 | Access port | Headquarters LAN |
| SW1 | Access port | PC-A | NIC | Copper straight-through |
| R1 | S0/0/0 | R3 | S0/0/0 | Serial, 10.0.0.0/30, primary path |
| R1 | Gi0/1 | R2 | Gi0/0 | 198.51.100.0/30, internet path |
| R2 | Gi0/1 | R3 | Gi0/1 | 198.51.100.4/30, internet path |
| R3 | Gi0/0 | SW2 | Access port | Branch LAN |
| SW2 | Access port | PC-B | NIC | Copper straight-through |

## What was built

- OSPF process 1 in area 0 on both site routers, advertising the LAN and the inter-site link, with the internet-facing interface set passive so no hellos leave towards the provider.
- A floating static route for the far LAN pointing at the provider, with a distance of 200 so OSPF's 110 wins whenever the primary link is up.
- An IPsec crypto map, `BACKUPMAP 10 ipsec-isakmp`, over the provider path on both routers, with ACL 120 matching the two LANs, so the backup path is encrypted.
- The provider router with no route to 172.16.10.0/24 or 172.16.20.0/24, so a working ping can only come from OSPF or from the tunnel.
- A site-per-block addressing plan: one /24 per site, with the inter-site link on its own /30 so it extends neither site's range.

## Verification

| Command | What it shows |
| --- | --- |
| `show ip ospf neighbor` | R1 sees 10.0.0.2 in state FULL |
| `show ip route 172.16.20.0` | Known via OSPF, distance 110, metric 65, learned over Serial0/0/0 |
| `show ip protocols` | OSPF 1 with GigabitEthernet0/1 listed as passive |
| `show crypto isakmp sa` | Empty while the primary path carries traffic |
| `show crypto ipsec sa` | No counters until the primary link goes down |
| `show ip route 172.16.20.0` after shutting S0/0/0 | Known via static, distance 200, next hop 198.51.100.2 |
| `show crypto isakmp sa` after the shutdown | Phase 1 up with peer 198.51.100.5 |

Behaviour tests:

| Test | Expected |
| --- | --- |
| PC-A to PC-B with the primary link up | Reply, and no IPsec SA counters |
| Shut down S0/0/0 on R1, wait 40 seconds | Ping resumes by itself over the tunnel |
| `show crypto ipsec sa` after the failover | Counters rising, traffic now inside the tunnel |
| Bring S0/0/0 back up | After about 40 seconds OSPF returns and the route moves back to the primary link |
| Shut Gi0/1 on R1 with the primary link up | Ping to PC-B unaffected, the tunnel is not the active path |

## What broke and how I fixed it

The first failover test looked like a failure. After shutting the primary serial link, the ping failed for about 40 seconds before recovering, which is the OSPF dead interval, not a broken tunnel. The fix was in the test: wait out the dead timer before reading the result, then confirm with `show ip route` that the far LAN moved from OSPF to the floating static, and with `show crypto ipsec sa` that traffic is now inside the tunnel.

## Files

| File | What it is |
| --- | --- |
| [Multi.pkt](https://github.com/thomas2234444/Multi-site-routing-Packet-Tracer-Lab/blob/main/Multi.pkt) | Packet Tracer topology with the primary link, the provider and the backup tunnel |
| [Multi-site-routing.pptx](https://github.com/thomas2234444/Multi-site-routing-Packet-Tracer-Lab/blob/main/Multi-site-routing.pptx) | Case study: problem, approach, solution, verification plan, next steps |

## How to run it

1. Open the `.pkt` file in Cisco Packet Tracer 8 or newer.
2. Ping PC-A to PC-B and read the routing table on R1: the far LAN should be an OSPF route.
3. Shut down S0/0/0 on R1, wait out the dead timer, and watch the route become a static route over the tunnel.
4. Bring the link back with `no shutdown` and confirm the route returns to OSPF.

## Skills covered

OSPF adjacency and route selection, passive interfaces, floating static routes and administrative distance, IPsec as a backup path, site-per-block addressing, and reading a routing table to prove which path is live.
