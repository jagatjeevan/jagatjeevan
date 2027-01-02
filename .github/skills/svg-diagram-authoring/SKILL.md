---
name: svg-diagram-authoring
description: "Create original, responsive SVG flow diagrams using this site's reusable visual style. Use for course roadmaps, step sequences, workflows, branches, and loops."
argument-hint: "Describe the flow, its steps and branches, and the desired SVG output path"
user-invocable: true
---

# SVG Diagram Authoring

Create a standalone SVG that explains the user's process or progression. The SVG is the final asset; do not add a code generator, framework component, or external rendering dependency. Course Markdown already supports referencing SVGs with ordinary image syntax.

## Workflow

1. **Understand the flow.** Extract the audience, purpose, exact step labels, order, relationships, branch conditions, loopbacks, and any important emphasis from the user's description. Ask for clarification when relationships or outcomes are ambiguous; do not invent process steps. Choose a left-to-right layout for short flows and a top-to-bottom layout when that better fits a long or branching flow.
2. **Choose a visual structure.**
   - Use consistent rounded cards for steps or stages, connected by clear directional arrows.
   - Use a diamond for a decision, label each outgoing path with its condition, and keep paths visually distinct.
   - Show a loop with a return arrow that points back to the step it repeats. Route it around other nodes and label it when the reason to repeat is not obvious.
   - Use terminal shapes for clear start/end states when they help explain the flow. Avoid decorative nodes that do not convey meaning.
   - Keep the main path easy to scan. For complex flows, split the diagram into clear sections rather than crossing many connectors.
3. **Apply the shared style.** Follow the card and connector treatment in [the course's prompt-improvement loop](../../../public/courses/claude-at-work/diagrams/improve-loop.svg). Use a restrained blue/indigo/teal palette, dark slate labels, consistent rounded corners, and typography. Use one primary accent per stage; reserve a distinct amber accent for a review gate or other meaningful exception. Reuse dimensions, spacing, and line weights. Keep text readable at the intended display size and do not communicate meaning by color alone. Do not copy existing diagram wording or content.
   - Every step or entity card must have a relevant thin-line SVG icon inside a circular, lightly tinted badge. A number or label is not a substitute for an icon. Use one recognizable icon per card; for example, use a table glyph for database entities. Keep icons secondary to text and mark their groups decorative (`aria-hidden="true"`).
   - Draw an outline-only outer card frame and a separate, rounded inner content panel. Inset the panel at least 10 SVG units from the frame, fill it white or with a very light gradient, and apply a subtle shadow. Keep the space between the colored outline and the content panel visibly open; do not fill it with a second card background.
   - Use open-chevron arrowheads, not filled triangles or marker-based arrowheads. Draw the connector and its two short arrowhead strokes in the same color with rounded caps and joins, matching the source card's accent. Keep line weight and arrowhead size consistent; route branch connectors cleanly and label their outcomes.
4. **Create the SVG.** Save a self-contained `.svg` file at the requested path. If no path is specified for a course diagram, use `public/courses/<course-slug>/diagrams/<descriptive-name>.svg`. Use SVG shapes and paths instead of raster images, scripts, external stylesheets, or externally loaded fonts. Define a `viewBox` matching the drawing and preserve its aspect ratio so the asset scales when embedded in Markdown. Use numeric `width`/`height` values matching the `viewBox` or omit both attributes; never set the SVG XML `height` attribute to `auto`.
5. **Add accessible naming.** Give the root SVG `role="img"` and connect it with `aria-labelledby` to a concise `<title>` and a `<desc>` that explains the flow and meaningful outcomes. Give those IDs and every gradient, filter, and other referenced SVG definition a unique ID within the file. Mark the icon groups as decorative to assistive technology; the title, description, labels, and Markdown alt text must carry the meaning. Ensure the alt text describes the diagram's purpose without repeating every visible label.
6. **Check the result.** Verify that the SVG is well-formed XML, every referenced ID exists and is unique, every card has an icon and visible frame-to-content inset, arrowheads are open chevrons, connectors reach the intended nodes, branch labels are clear, and no text or paths are clipped or overlapping. Check that the diagram remains understandable without relying on color, that the title/description match the visible content, and that it is legible when scaled down. When a browser preview is available, check that it renders without SVG attribute errors. Do not claim a visual or validation check that was not performed.
7. **Reference it from Markdown when requested.** Preserve ordinary Markdown image syntax and use a descriptive alt text, for example:

   ```md
   ![A workflow moves from a scoped request through validation to human review, then follows approved or revise paths.](/courses/my-course/diagrams/review-workflow.svg)
   ```

## SVG structure

Use this as the baseline for each standalone diagram, adapting the `viewBox` and content to the flow:

```svg
<svg xmlns="http://www.w3.org/2000/svg"
     viewBox="0 0 900 320"
     width="900"
     height="320"
     role="img"
     aria-labelledby="diagram-title diagram-description">
  <title id="diagram-title">Short diagram title</title>
  <desc id="diagram-description">A concise explanation of the steps, decisions, and outcomes.</desc>
  <!-- Define unique reusable styles and SVG definitions here. -->
  <!-- Draw nodes and directional connectors in a readable order. -->
</svg>
```

For each card, draw an outline-only rounded outer frame, then an inset white panel with its own rounded corners and shadow. Leave at least 10 SVG units of visibly open space between them. Place the card's icon in a tinted circular badge above its step label and title. Use unique IDs if the SVG defines gradients or filters.

Draw each arrow as a connector stroke followed by two strokes forming an open chevron, matching this example:

```svg
<path d="M 200 130 L 222 130 M 215 123 L 223 130 L 215 137"
      fill="none"
      stroke="#3b82f6"
      stroke-width="2.2"
      stroke-linecap="round"
      stroke-linejoin="round" />
```

Keep the SVG readable and maintainable: group related elements with `<g>`, use a small number of reusable style classes, use `<text>`/`<tspan>` for labels, and avoid enormous path data for basic geometry. Make sure connector paths do not obscure node text. For multi-line labels, position each line deliberately and check the rendered bounds rather than relying on automatic wrapping.

## Output

Create only the requested diagram assets and Markdown references. Summarize the output path and any assumptions; note validation that could not be completed. Do not modify existing diagrams unless the user specifically asks.
