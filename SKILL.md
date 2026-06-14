---
name: aesthetic-descriptions
description: Curated aesthetic modifier library for visual prompt writing, image generation, design moodboards, photography direction, and visual style refinement. Use when Codex needs to classify, expand, translate, combine, or apply aesthetic descriptors such as color, lighting, material, composition, era/style, lens language, mood, and post-processing effects.
---

# Aesthetic Descriptions

## Overview

Use this skill to enrich visual descriptions with organized aesthetic modifiers. It is useful for AI image prompts, art direction, moodboard briefs, photography plans, interface visual themes, and style vocabulary expansion.

## Workflow

1. Identify the user's target medium: AI image prompt, photography brief, UI direction, poster design, product render, character concept, scene description, or vocabulary lookup.
2. Choose 2-4 relevant categories rather than overloading the prompt.
3. Select modifiers that agree with each other. Pair concrete visual properties before abstract mood words.
4. Convert the selected modifiers into the user's requested language and format.
5. If the user asks for more options or a categorized list, read `references/glossary.md`.

## Category Guide

- **Color**: palette, saturation, hue contrast, temperature, and color grading.
- **Lighting**: light source, direction, intensity, contrast, and atmospheric light.
- **Material**: surface texture, reflectivity, tactile quality, and rendering feel.
- **Composition**: camera placement, framing, subject scale, balance, and visual hierarchy.
- **Era/Style**: historical, cultural, art movement, design, and genre aesthetics.
- **Lens**: focal length, depth of field, camera motion, format, and optical effects.
- **Mood**: emotional tone and subjective atmosphere.
- **Post**: grading, film treatment, digital effects, sharpness, noise, and finishing.

## Prompt Pattern

For image generation, prefer this order:

```text
subject + scene + composition + lighting + color + material + mood + lens/post effects
```

Example:

```text
A ceramic tea set on a dark walnut table, centered composition with generous negative space, soft window light, muted sage and cream palette, subtle glaze reflection, quiet and poetic mood, shallow depth of field, fine film grain
```

## Bundled Resources

- `references/glossary.md`: Full categorized modifier library with Chinese and English-friendly terms.
- `assets/aesthetic-modifiers.html`: Standalone browsing interface with category filters, search, tags, visual previews, and example prompt fragments.
- `assets/aesthetic-modifiers-icon.png`: Bright abstract icon for shortcuts or UI use.

Use the HTML asset when the user wants a browsable interface or a local reference page. Use the glossary when the user asks for more terms, classification, translation, or prompt expansion.
