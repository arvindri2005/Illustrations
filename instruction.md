# Step-by-Step Guide: Generating Geography Illustrations

This guide walks you through how to use the **Geography Illustrations** Codex skill to design, generate, and refine custom inline illustrations for your Earth science articles, notes, or textbooks.

---

## Prerequisites

Make sure you have installed the skill directory to your Codex home:
```bash
mkdir -p ~/.codex/skills
cp -R ./ian-xiaohei-illustrations ~/.codex/skills/
```

---

## Step 1: Design the Illustration Strategy (Shot List)

Do not generate images immediately. Instead, let the AI Agent analyze your geographic text and output a **shot list** (usually 1–4 illustrations) so you can review the concepts and layouts.

### Copy-Paste Prompt into Codex:
```text
Use $geo-illustrations. Do not generate images yet.
Please analyze the following textbook chapter/article to determine where illustrations are needed, and output a shot list of about 3 images.
For each image, clearly define:
- Which section/concept it should follow
- Image theme
- Core meaning/concept (e.g. water cycle stage, plate movement direction)
- Structure type (e.g. Cross-Section, 3D Block Diagram, Process Cycle, etc.)
- The spatial layout and perspective (e.g., side profile view, isometric view)
- Suggested geographical elements (e.g., ocean basin, rain clouds, fault lines)
- Suggested English handwritten labels (e.g. Crust, Magma, Subduction)

<PASTE YOUR GEOGRAPHY TEXT HERE>
```

### Review Guidelines:
- **Spatial Concept Check**: Did the agent design a clear spatial/geographical model instead of a generic workflow chart?
- **Text Labels**: Are the suggested labels short, clear, and scientifically correct?

---

## Step 2: Generate the Illustrations

Once you approve the shot list, instruct Codex to generate the images.

### Prompt:
```text
Use $geo-illustrations to generate the approved illustrations for the text.
Requirements: 16:9 horizontal layout, pure white background, black hand-drawn line art, and sparse handwritten annotations in blue (for water/atmosphere), orange (for directions/vectors), and red (for geothermal/heat).
```

The model will process the prompts and save the resulting PNG files directly into your workspace:
```text
assets/<your-topic-slug>-illustrations/
  ├── 01-first-illustration-theme.png
  ├── 02-second-illustration-theme.png
  └── ...
```

---

## Step 3: Perform Quality Assurance (QA)

Check every generated image against the following criteria:

| Check Item | Pass Standard | Failure Signal (Needs Re-generation) |
| :--- | :--- | :--- |
| **Aspect Ratio** | 16:9 Landscape | Square (1:1) or Portrait (4:5) |
| **Background** | Clean, pure solid white | Gradients, shadows, paper textures, or beige/off-white tints |
| **Geographic Model** | Clear, clean 3D block, cycle flow, or cross-section | Neat corporate flowcharts, PPT templates, or generic icons |
| **English Labels** | Clean handwritten style; correctly spelled; relevant to the concept | Severe typos, illegible text, or long paragraphs on the canvas |
| **No Titles** | Clean canvas | A title (e.g., "The Water Cycle") written in the top-left corner |

---

## Step 4: Iteration & Editing

If any image fails the QA checks, you can ask Codex to edit it or regenerate it with a refined prompt.

### Scenario A: Removing unwanted titles or labels
If the image generator added a messy header or typo, ask Codex to remove it:
```text
Use $geo-illustrations to edit this image:
Remove the handwritten title "{text_to_remove}" and its underline from the top-left corner. Replace it with a clean white background. Do not alter any other line, landscape, or label.
```

### Scenario B: The model is too simple or generic
If the terrain features are too static or lack clear processes:
```text
Use $geo-illustrations to refine this image:
Keep the core concept, but make the physical flows or geological boundaries more central to the layout. Keep the layout clean, hand-drawn, and sparse.
```

### Scenario C: The image looks too corporate or computerized
If the layout looks too formal/vector:
```text
Use $geo-illustrations:
Regenerate this image to remove the neat grids, straight lines, and vector borders. Make it look like a hand-drawn sketch on white paper with wobbly contours and natural textures.
```
