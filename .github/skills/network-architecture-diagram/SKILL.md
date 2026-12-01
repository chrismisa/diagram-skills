---
name: network-architecture-diagram
description: Create or revise slide-ready SVG network architecture diagrams. Use for connectivity, network boundaries, VNets, VPCs, subnets, routing, load balancers, and ingress or egress paths.
---

# Network architecture diagram

Use the [Azure connectivity example](assets/azure-prefect-dbt-snowflake.svg) for the dark navy palette, Aptos typography, embedded service marks, nested network boundaries, and short labels. Adapt the topology to the user's environment.

1. Inventory the endpoints and where they run. Group resources by ownership and network boundary. Nest subnets inside their VNet or VPC and distinguish customer workloads from vendor-hosted SaaS. Separate a self-hosted agent or worker from its managed control plane. Use supplied CIDRs and endpoint details. Mark invented values and deployment choices as illustrative.
2. Trace each connection from its initiator to its destination. Label the purpose and, where relevant and known, protocol or port and whether it uses a public or private path. Separate control requests from data traffic when both matter. Show a response path only if it adds information.
3. Place network components where they affect the connection. Show a load balancer's frontend and backend relationship when relevant, and label its role as ingress or outbound translation. Associate route tables and security rules with the resources they govern using a dashed line or annotation. Label route destinations and next hops separately from packet paths. Include a gateway, firewall, private endpoint, or DNS component only when it applies to the depicted connectivity. If those details are part of an example, state the assumptions on the diagram.
4. Use a 16:9 layout by default. Give boundaries readable names and distinct outlines, use short connector labels, and place ports and addresses beneath the main labels. Prefer locally supplied or approved logos, then vendor-provided marks if the session can fetch them. Embed local, static SVG artwork with unique IDs and no external references. Use a generic network glyph and a text label when a suitable mark is unavailable.
5. Deliver a self-contained SVG with a title, description, and readable static arrows. If motion is requested, use moving dots on the traffic paths and respect reduced-motion preferences. Keep configuration associations static.

Verify that each arrow reaches the intended endpoint, resources sit inside the correct boundaries, and configuration links cannot be mistaken for traffic. Parse the SVG as XML and preview it when possible. Call out assumptions that would change the topology.
