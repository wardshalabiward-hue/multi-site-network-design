# Multi-Site Network Design and Validation

**Tools and notation:** `Cisco Packet Tracer` · `Cisco IOS CLI` · `Mermaid`

A Cisco Packet Tracer simulation I built for Networking and Cloud Computing (COMP2270) at Macquarie University. I configured IP addressing, routing and VLAN segmentation, then checked that traffic reached the intended destinations and stayed isolated where expected.

## Network design

- **Addressing:** Used variable-length subnet masks (VLSM) to allocate address space for networks of different sizes.
- **Routing:** Configured router interfaces and static routes for two routed sites and a data centre.
- **Segmentation:** Configured three VLANs at a separate site. Access ports assigned endpoints to VLANs, and an inter-switch trunk carried VLAN traffic between switches.

```mermaid
flowchart TB
    subgraph Routed["Routed portion"]
        SiteA["Site A"] --- Routing["Static routing"]
        SiteB["Site B"] --- Routing
        Routing --- DC["Data centre"]
    end

    subgraph Segmented["VLAN site"]
        SW1["Access switch A"] ---|Inter-switch trunk| SW2["Access switch B"]
        SW1 --- A["Endpoints in three VLANs"]
        SW2 --- B["Endpoints in the same three VLANs"]
    end
```

This diagram shows the two parts of the simulation at a logical level.

## Validation

| Check | Observed outcome |
| --- | --- |
| Routed connectivity | Tested paths between endpoints, router interfaces and data centre servers responded to ICMP. |
| Same-VLAN connectivity | A host pair in each of the three VLANs communicated across the switch trunk. |
| Cross-VLAN isolation | The tested cross-VLAN ping failed as expected. |

Nine ICMP checks succeeded and one cross-VLAN check showed the expected isolation. I also used Cisco IOS show commands to verify router interfaces, static routes, VLAN membership and trunk status.

### Packet Tracer screenshots

These excerpts show the packet totals from the simulation.

**Routed connectivity** — Four replies across the routed sites, with 0% packet loss.

![Packet Tracer routed ping summary showing four sent and four received](routed-connectivity.png)

**Same-VLAN connectivity** — Four replies across the inter-switch trunk, with 0% packet loss.

![Packet Tracer same-VLAN ping summary showing four sent and four received](same-vlan-connectivity.png)

**Cross-VLAN isolation** — Four requests and no replies, which was the expected result for this path.

![Packet Tracer cross-VLAN ping summary showing four sent and zero received](cross-vlan-isolation.png)

## Proposed expansion

I drew a separate hub-and-spoke extension to show how two additional sites could connect to a central location. This was a design proposal. The validation results above apply to the original simulation.

## What I learned

I found it helpful to write down which paths should work before running connectivity tests. Checking both allowed traffic and expected isolation gave me more confidence in the configuration. It also gave me a clearer troubleshooting sequence across addressing, routing and switching.
