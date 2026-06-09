---
name: geo-illustrations
description: Generate hand-drawn geography and Earth science illustrations. Used when the user requests generating "geographical landforms", "geology structures", "water/carbon cycles", "atmospheric/oceanic layers", "tectonic plates", "weather systems", or "spatial cross-sections" using a clean, hand-drawn, black line art style with sparse colored labels.
---

# Geography & Earth Science Illustrations

## Core Positioning

Design and generate 16:9 horizontal geography and Earth science illustrations for articles, textbooks, or notes. The goal is to turn complex physical processes, cycles, landforms, or geological layers into a clean, hand-drawn, minimalist, and readable explanatory drawing.

The default visual style focuses on clean, hand-drawn lines showing 3D landform blocks, layer cross-sections, or environmental pathways. The illustration should turn geological and geographical concepts into clear visual models. Every element or label must participate in the core concept of the scene and cannot stand by as mere decoration.

## References to Read First

Read as needed depending on the task; do not overload the context all at once:

- `references/style-dna.md`: Style DNA, colors, labels, and taboos.
- `references/composition-patterns.md`: Structure types, geographical process models, and visual layouts.
- `references/prompt-template.md`: Single image generation prompt template.
- `references/qa-checklist.md`: Post-generation QA checklist and iteration rules.
- `assets/examples/`: Used only for low-frequency visual calibration, not in the default generation path. Do not copy the compositions, objects, or labels of these past cases.

## Workflow

### 1. Digesting the Text

First read the article, textbook excerpt, study guide, or screenshot content provided by the user. Extract:

- What geographical concept, landform, or process is being explained?
- Which elements are suitable for visual explanation (e.g. cross-sections, cycles, elevation profiles)?
- Which places are only suitable for text and do not need a drawing?

Do not distribute illustrations evenly. Prioritize "cognitive anchors," such as: geological boundaries, key stages of a cycle, before-and-after environmental changes, or cross-sections showing hidden subterranean processes.

### 2. Formulating Illustration Strategy

If the user only says "analyze how to illustrate / think about where illustrations are needed," output a **shot list** first. For each image, write clearly:

- Section/Paragraph to place after
- Image theme
- Core meaning
- Structure type
- The spatial layout, perspective (e.g., cross-section, 3D block, bird's-eye view)
- Suggested elements
- Suggested English handwritten labels

Default count is 1-4 images. Keep it concise to avoid cluttering the article or note.

### 3. Single Image Generation

If the user explicitly requests "generate / output / draw / help me generate," do not stop to wait for confirmation; generate each image individually using the built-in `image_gen` tool. Do not combine multiple images into one canvas.

Each image should explain only one core structure. The prompt must include:

- 16:9 horizontal geography sketch illustration
- Pure white background
- Black hand-drawn line art
- A small amount of blue/orange/red handwritten English annotations
- Lots of empty white space
- Focus on the landform block, geological cross-section, or cycle path as the core subject
- Exclude PPT slides, colorful textbook graphics, complex sci-fi illustrations, and top-left titles

### 4. Quality Check & Iteration

Check the generated output against `references/qa-checklist.md`. Re-generate or edit locally if the following issues occur:

- The landform or process is too messy or hard to read
- The frame is too crowded
- Looks like a colorful digital graphic or formal CAD diagram
- English annotations are misspelled or illegible
- A title appears in the top-left corner
- The background is not a clean white

### 5. Saving and Delivery

If the user is working inside the workspace, copy the final image to:

```text
assets/<article-slug>-illustrations/
```

Name them sequentially:

```text
01-topic-name.png
02-topic-name.png
```

Keep original generated files; do not overwrite existing assets unless the user explicitly requests replacement.

## Output Specification

The pre-generation strategy output should be short and precise. The post-generation delivery must include:

- How many images were generated
- The purpose of each image
- The file paths where they are saved
- Which images are the most robust, and which ones are optional

Do not write long paragraphs explaining geographic theories; let the illustrations speak for themselves.
