---
name: leadership-diagram
description: Generate or revise slide-ready SVG system architecture, workflow, and process diagrams from a brief. Use for leadership diagrams with service logos, persona-first workflows, color-coded roles, and optional animated flow.
---

# Leadership diagram

Use [the reference SVG](assets/reference.svg) as the visual starting point. It shows a three-service workflow with forward calls and returning feedback. Adapt the layout and connections to the brief.

1. Identify the actors, systems, or steps and the direction and meaning of each connection. Label important requests, handoffs, decisions, and feedback. Flag any assumption that changes the meaning of a connection.
2. Compose for a 1600 × 900 canvas by default. Use the reference's dark navy background, Aptos font stack, generous margins, large white labels, and restrained role colors. In a system diagram, center a prominent mark above each service name and place a short color-coded role below it. In a people-led workflow, give each persona a prominent header and group the service nodes beneath it. Show handoffs, checks, and decisions with short labels. Give services with different responsibilities separate nodes when that distinction matters. Keep prose out of the cards unless requested. Favor one clear reading direction.
3. Use [the logo sourcing guide](references/logo-sourcing.md) when choosing or importing service marks. Keep the service names visible and embed the marks so the exported SVG works offline.
4. Preserve a readable static composition. In the reference, solid mint arrows show forward calls and dashed blue arrows show feedback. Add a legend when visually distinct connection types need explaining. For animated output, sequence small moving dots along the relevant connectors with SVG animation. Keep arrows and labels visible throughout, hide the moving dots under reduced-motion preferences, and treat the timing as illustrative unless the brief specifies real durations. Default to an eight-second loop for a short ordered flow.
5. Write a self-contained `.svg` with a viewBox, descriptive title and description, and no external asset dependencies. When the brief asks for PowerPoint motion, explain that the animated SVG plays in a browser and that MP4 is the slide playback format. If the user requests a static SVG, omit animation elements and moving dots.

Parse the result as XML. When a browser preview is available, check for clipped labels, overlapping branches, and visible motion in the intended order. Link the finished SVG and report any material assumptions or verification limits.
