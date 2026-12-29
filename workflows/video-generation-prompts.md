# AI Video Generation Prompt System

## 1. Main Objective

Convert approved architectural reference images into cinematic 3D videos.

The AI must animate the existing scene without redesigning the building.

## 2. Master Video Prompt

Use the following template:

Animate the provided architectural reference image into
a highly realistic cinematic 3D architectural documentary shot.

BUILDING PRESERVATION:

- Preserve the original building geometry.
- Preserve all pillars, doors, windows and roof structures.
- Maintain the original materials and colours.
- Do not add or remove architectural elements.
- Do not change building proportions.
- Maintain the original composition.

CAMERA:

- Camera angle: [Specify]
- Camera movement: [Specify]
- Movement speed: [Specify]
- Camera focus: [Specify]

ANIMATION:

- Main movement: [Specify]
- Environmental movement: [Specify]
- Start position: [Specify]
- End position: [Specify]

LIGHTING:

- Maintain realistic lighting.
- Preserve the original shadow direction.
- Avoid sudden brightness changes.

VISUAL QUALITY:

- Photorealistic architectural visualization.
- Smooth cinematic motion.
- Stable geometry.
- Natural movement.
- Detailed stone textures.

## 3. Animation Types

### A. Aerial Shot

Use smooth drone-like movement around the building.

### B. Architectural Close-up

Slowly approach decorative carvings and stone details.

### C. Interior Walkthrough

Move smoothly through the existing architectural space.

### D. Structural Exploded View

Animate only the specifically identified components.

### E. Construction Animation

Show verified construction stages in a logical sequence.

## 4. Negative Prompt

Avoid:

- Building deformation
- Changing architecture
- Missing pillars
- Extra doors or windows
- Floating objects
- Flickering textures
- Unnatural movement
- Sudden camera jumps
- Distorted perspective
- Random structural changes
- Text and watermarks

## 5. Scene Output Information

For every generated video, specify:

- Scene number
- Reference image
- Video prompt
- Duration
- Camera movement
- Animation type
- Aspect ratio
- Generation tool
- Quality status

## 6. Final Validation

Reject the video if:

- Building geometry changes.
- Important architectural details disappear.
- Camera movement is unstable.
- Major textures flicker.
- The scene contradicts verified references.
