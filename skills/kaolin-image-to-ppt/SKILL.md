---
name: kaolin-image-to-ppt
description: Create editable PowerPoint .pptx files by visually recreating reference images, screenshots, poster pages, slides, diagrams, tables, and flowcharts. Use when the user asks for image-to-PPT, screenshot-to-PPT, picture-to-PowerPoint, visual replication, high-fidelity editable PPT reconstruction, or provides requirements such as editable text boxes, native PPT shapes, gradients, arrows, tables, preview export, and not using the whole reference image as a slide background.
---

# Kaolin Image To PPT

Use this skill to recreate a provided reference image or screenshot as a visually similar, editable 16:9 PowerPoint deck. The goal is faithful reconstruction, not redesign.

## Core Rules

- Do not place the full reference image as the slide background.
- Rebuild all major text as editable PowerPoint text boxes.
- Rebuild regular geometry with native PowerPoint shapes: rectangles, rounded rectangles, circles, ellipses, lines, arrows, connectors, tables, cards, labels, dividers, shadows, transparency, and gradients.
- Use image crops only for complex logos, complex icons, photos, textures, illustrations, intricate decorative patterns, or effects that cannot be reasonably redrawn with PowerPoint primitives.
- Preserve the reference language and wording. Do not paraphrase unless the user explicitly asks.
- Use 16:9 widescreen slide size unless the user asks for another ratio.
- Prefer Chinese sans-serif fonts for Chinese content: Microsoft YaHei, Source Han Sans, PingFang SC, SimHei. Use a visually close sans-serif for Latin text.

## Workflow

1. Inspect the reference image.
   - Identify canvas ratio, major regions, background, title hierarchy, text blocks, tables, flow paths, arrows, icons, images, decorations, color palette, spacing, alignment, shadows, borders, and rounded corners.
   - Extract visible text exactly. If text is unclear, mark it as uncertain and choose the closest visible reading.

2. Plan the slide structure.
   - Create a layer plan from back to front: background, large containers, decorative shapes, images/icons, tables/flows, labels, text.
   - Decide which elements are native PPT objects and which are image fallbacks.
   - Keep all objects separately editable where practical.

3. Recreate with editable objects.
   - Use `python-pptx` or another PowerPoint-capable library available in the workspace.
   - Use native text boxes for titles, subtitles, body text, numbers, table text, tags, legends, and labels.
   - Use native tables for simple tables. If table styling is too custom, use native rectangles and text boxes to keep text editable.
   - Use native shapes for cards, panels, badges, dividers, simple icons, and chart-like blocks.
   - Use native connectors, arcs, freeform approximations, or composed shapes for straight arrows, curved arrows, circular arrows, process arrows, and callout lines.

4. Recreate visual style.
   - Sample or approximate original colors from the reference.
   - Preserve title size, font weight, color, line spacing, and alignment.
   - Rebuild gradients instead of flattening them to solid colors whenever the reference uses gradient title bars, buttons, labels, arrows, center shapes, table headers, background glow, or translucent overlays.
   - Match border thickness, corner radius, shadow softness, transparency, and spacing as closely as practical.

5. Use image fallback carefully.
   - Crop only the needed component region, not the entire page.
   - Prefer transparent PNG components when possible.
   - Do not rasterize major text, tables, headings, numbers, simple shapes, or common arrows.
   - Record which elements were image fallbacks in the final response.

6. Verify before delivery.
   - Export at least one preview image of the generated PPT slide.
   - Compare the preview against the reference for ratio, module positions, text hierarchy, colors, gradients, shadows, arrows, borders, roundness, overflow, occlusion, and editability.
   - Reopen the PPTX programmatically if possible to confirm it is not corrupt.
   - Fix obvious deviations before final delivery.

## Fidelity Checklist

Before sending the final answer, confirm:

- The slide is 16:9 widescreen.
- The layout, visual weight, margins, and module alignment are close to the reference.
- Main text is editable, not embedded in images.
- Normal shapes are PowerPoint native shapes.
- Gradients and translucent effects are approximated with PPT-native fills where possible.
- Arrows and curved arrows resemble the reference, not generic replacements when the original is distinctive.
- Tables and flowcharts preserve structure and editable labels.
- No text is clipped, hidden, badly wrapped, or outside its intended container.
- The full reference image was not used as a page background.
- A preview image was exported and checked.

## Final Response

Keep the final response concise and include:

- The generated `.pptx` path.
- The exported preview image path.
- A short note on editable text, native shapes, and any image fallback components.
- Any limitations, such as uncertain OCR text or complex effects approximated with images.
