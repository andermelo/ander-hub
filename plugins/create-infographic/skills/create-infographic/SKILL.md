---
name: infographic-builder-skill
description: Generates structured infographic layouts using app screenshots and annotated visual elements in Excalidraw-style. Use when analyzing app flows and creating visual storytelling from screen references.
---

# Infographic Builder Skill

This skill analyzes user-submitted screenshots of an application (typically sequential frames or UI flows), creates a structured visual breakdown, and outputs a full prompt-ready JSON spec for image generation in Excalidraw-like visual style.

## Purpose
Use this skill when:
- You receive multiple screen captures of an app flow (e.g. onboarding, favorites, features)
- You want to visualize the app structure or UI logic for presentation, tutorials, or product demos
- You plan to generate 4K illustrated layouts with separate elements for animation

## What it does
1. Accepts a batch of 1–6 app screenshots from the user
2. Analyzes layout, UI context, and visible features
3. Creates explanatory labels, icons, arrows, or titles to support those screens
4. Outputs a prompt in structured **JSON**, ready for visual generation using models like Gemini, DALL·E or SDXL with img-to-img capability
5. Always ensures:
   - Pure white background
   - 4K horizontal canvas (3840x2160)
   - Excalidraw-style strokes, sketch-like lines and minimalism
   - Modular elements (easy to crop/mask in post)

## Output Format (JSON)
Output is always in JSON. It must include:
- `prompt`: The global intent (Excalidraw aesthetic, high resolution, centered screens)
- `reference_images`: Filenames or descriptions of attached app screenshots
- `layout`: Configuration (centered, white background, wide margins)
- `elements[]`: List of visual blocks, arrows, titles, or icons to surround the UI
- `global_style`: Controls resolution and illustration feel
- `purpose`: Human-readable summary of how this output will be used (e.g. for animated videos)

## Example Elements
```json
{
  "type": "arrow + label",
  "text": "Tap to favorite",
  "position": "right of screen",
  "color": "#000000"
}
```

## Best Practices
- Stick to what is visible on the app screen — never invent content
- Use short, 1-line labels only; avoid over-explaining
- Maximize spacing between elements to help with cropping
- Avoid realistic assets or people — this skill focuses purely on UI and interface flows

## When to Use
Trigger this skill when the user:
- Uploads 1 or more UI screens or mobile app prints
- Asks for a visual summary, video layout, or infographic of their app
- Mentions terms like "presentation", "storyboard", "Excalidraw style", or "interface overview"

## Not For
- Code explanation
- Backend system diagrams
- Generating mockups from text

This skill specializes in front-end mobile flows and turning real UI screenshots into stylized infographic blocks with high visual consistency.
