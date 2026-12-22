---
name: leadership-diagram
description: Generate or revise slide-ready SVG system architecture, workflow, and process diagrams from a brief. Use for leadership diagrams with service logos, persona-first workflows, color-coded roles, and optional animated flow.
---

# Leadership diagram

## Choose the visual style first

Use the style specified in the request, whether given by name, plain description, a reference to match, or a `style=` option. Honor custom styles and requests for several versions. If the user asks you to choose, pick a suitable style and say which you used.

If the request leaves the style open, ask **“Which visual style would you like?”** Show the four numbered choices below with their short descriptions and link to the [style preview](assets/styles.svg) in this skill folder. Wait for the answer before creating or editing the diagram. A request for motion or a file format alone still needs a style choice. Accept the number, name, or alias and continue with the original brief. Keep the choice for follow-up edits to this diagram. Ask again for a new diagram if its style is unspecified.

1. **Apple-inspired** (`style=apple`) — White canvas, soft gradients, rounded icon tiles and thin arrows.
2. **Night Transit** (`style=transit`) — Dark map, glowing colored routes and circular stations. Animate traffic by default.
3. **Editorial** (`style=editorial`) — Ivory and forest green, serif headings and an illustrated split layout.
4. **Original Dark Navy** (`style=navy`) — Navy canvas, Aptos typography, large service logos and mint arrows.

Apply the chosen look throughout. Explicit animation or static-output requests take precedence over the theme.

## Draw the diagram

Use the [Original Dark Navy example](assets/reference.svg) for service marks and an example of forward calls and returning feedback. Adapt the layout and connections to the brief.

1. Identify the actors, systems, or steps and the direction and meaning of each connection. Label important requests, handoffs, decisions, and feedback. Flag any assumption that changes the meaning of a connection.
2. Compose for a 1600 × 900 canvas by default. Use generous margins, high-contrast labels and restrained role colors. In a system diagram, center a prominent mark above each service name and place a short color-coded role below it. In a people-led workflow, give each persona a prominent header and group the service nodes beneath it. Show handoffs, checks, and decisions with short labels. Give services with different responsibilities separate nodes when that distinction matters. Keep prose out of the cards unless requested. Favor one clear reading direction.
3. Use [the logo sourcing guide](references/logo-sourcing.md) when choosing or importing service marks. Keep the service names visible and embed the marks so the exported SVG works offline.
4. Preserve a readable static composition. In the reference, solid mint arrows show forward calls and dashed blue arrows show feedback. Add a legend when visually distinct connection types need explaining. For animated output, sequence small moving dots along the relevant connectors with SVG animation. Keep arrows and labels visible throughout, hide the moving dots under reduced-motion preferences, and treat the timing as illustrative unless the brief specifies real durations. Default to an eight-second loop for a short ordered flow.
5. Write a self-contained `.svg` with a viewBox, descriptive title and description, and no external asset dependencies. When the brief asks for PowerPoint motion, explain that the animated SVG plays in a browser and that MP4 is the slide playback format. If the user requests a static SVG, omit animation elements and moving dots.

Parse the result as XML. When a browser preview is available, check for clipped labels, overlapping branches, and visible motion in the intended order. Link the finished SVG and report any material assumptions or verification limits.
