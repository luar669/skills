---
name: imagegen-frontend-web
description: >-
  Write image-generation prompts for website design comps: one prompt per landing-page section,
  with varied composition, readable type, a narrative concept and one consistent palette, so
  the images can be built from accurately. Claude Code can't generate images, so this writes the
  prompts for the user to run in ChatGPT Images, Codex or another image tool. Use when the user
  wants design mockups or comps for a website before building it, or when the image-to-code
  skill has no images to work from. Claude Code adapter for Leonxlnx/imagegen-skills.
---

# Website comp prompts (Claude Code adapter)

The full art-direction rules are in `references/upstream-SKILL.md`, copied unchanged from
Leonxlnx/imagegen-skills. They tell an image-capable agent to generate the images itself.
**Claude Code cannot generate images**, so here the output is **prompts**, not images.

## Workflow

1. Read `references/upstream-SKILL.md` in full.
2. Decide the section list and the design choices exactly as the upstream rules say: section
   count and pack (upstream 5, 15), variation engine (2), hero rules (4), anti-slop (8),
   typography, rhythm, density and colour (9–13), and multi-image consistency (16).
3. Write the **shared style block** first: palette with hex values, type character, background
   and material, image direction. Every section prompt repeats it word for word, so the images
   match each other.
4. Write **one prompt per section**, numbered in page order. Each prompt is self-contained (an
   image tool sees one prompt at a time) and includes: the shared style block, the section's
   purpose and layout, the exact headline and button text, the aspect ratio (wide, e.g. 16:9 or
   3:2), and "readable text, no tiny UI".
5. Give the prompts in one copy-friendly block, then tell the user:
   - run each prompt separately in their image tool,
   - save the results in page order, e.g. `design/01-hero.png`, `design/02-features.png`, or
     attach them in chat,
   - then ask Claude to build the page; the `image-to-code` skill takes it from there.

Never claim an image was generated. Where the upstream text says "generate", read "write the
prompt for".

## Guardrails

- Don't ask the image tool to reproduce a real company's logo, product or site; describe an
  original brand for the user's project.
