# Image Generation Prompt Template

Generate each image individually. Replace variables based on the geographical content; do not combine multiple images into a single frame.

```text
Generate one standalone 16:9 horizontal geography sketch illustration.

Visual DNA:
Pure white background. Minimalist black hand-drawn line art. Slightly wobbly pen lines. Lots of empty white space. Sparse blue/pencil-gray handwritten English annotations. Clean field-notebook sketch feeling. No gradients, no shadows, no paper texture, no complex background, no commercial colorful textbook style, no PPT/CAD infographic look, no childish cartoon, no realistic satellite view, no photographic components.
Visual DNA is strictly limited to black, blue, and pencil (gray) pen strokes. No orange or red colors.

Theme:
{Illustration theme}

Structure type:
{Structure type: Cross-Section / Process Cycle / Layer Diagram / 3D Block Diagram / Map Route / Before & After / Rapid Outline Map / Tricellular Atmospheric Model / Ocean Relief Profile / Geomorphic Landforms}

Core idea:
{Core geographical process or landform concept this image explains}

Composition:
{Specific spatial layout details: main terrain features, geological layers, ocean/sky elements, and flow arrow paths}

Suggested elements:
{element 1} / {element 2} / {element 3} / {element 4}

English handwritten labels:
{label 1} / {label 2} / {label 3} / {label 4} / {optional label 5}

Color use:
Black for base line art and terrain. Blue for water features (rain, ocean, rivers, clouds) and active flows (wind paths/arrows). Pencil (gray) for stipples, shading, cross-hatching, and secondary annotations. Under no circumstances should Orange, Red, or other colors be used.

Constraints:
One image explains only one core geographical structure. Keep the main landscape or block around 40%-60% of the canvas. Preserve at least 35% blank white space. Use short handwritten English labels. Do not write a title in the top-left corner. Do not write the structure type on the image. It should look like a clean, elegant field notebook sketch, clear and scientifically accurate but minimalist and hand-drawn.
```

## Image Editing Prompts

Remove the top-left title:

```text
Edit the provided image. Remove only the handwritten title "{text_to_remove}" and its underline from the top-left corner. Fill that area with the same clean white background, matching the surrounding blank paper. Preserve everything else exactly: terrain, layers, labels, paths, line style, composition, aspect ratio, and image quality. Do not add any new text or objects.
```

Enhance the hand-sketched feeling:

```text
Regenerate this geography illustration with the same core concept and simple layout, but make the hand-drawn line art more clean and minimalist. The terrain and arrows should be doing the explanatory work. Keep it clean, sparse, hand-sketched, and not overly complex.
```
