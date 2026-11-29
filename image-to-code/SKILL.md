---
name: image-to-code
description: >-
  Build a website or UI that matches design images: screenshots, mockups, Figma or Dribbble
  exports, or AI-generated comps (one image per section works best). Studies each image in
  depth, extracts text, type, spacing, colour, layout and components, then implements the page to
  match closely without drifting into generic AI layouts. Use when the user shares or points to
  design images and asks to build, recreate or "turn this into code", or wants an image-first
  workflow for a visually important page. Claude Code adapter for Leonxlnx/imagegen-skills.
---

# Image to code (Claude Code adapter)

The full rules are in `references/upstream-SKILL.md`, copied unchanged from
Leonxlnx/imagegen-skills. They were written for Codex, where the agent generates its own design
images. **Claude Code cannot generate images**, so this file changes only how the images are
obtained. Everything after that follows the upstream rules.

`<skill>` below means this skill's folder.

## 1. Get the design images (replaces upstream sections 2–7 and 10–11)

Wherever the upstream file says "generate the image(s) yourself", use images that already exist:

1. **The user provided images:** files attached in chat, or paths in the repo (e.g. `design/`,
   `mockups/`). Read every image before planning.
2. **No images yet:** say plainly that Claude Code can't generate images, then offer:
   - **Write prompts to run elsewhere.** Use the `imagegen-frontend-web` skill to write one
     prompt per section for ChatGPT Images, Codex or another image tool, and ask the user to
     bring the results back (attach them, or save them in the repo as `design/01-hero.png`,
     `design/02-features.png`, ...).
   - **Build without images.** Go straight to code using `design-md-library` (pick a design
     system) and `design-taste-frontend` if they are installed. Upstream sections 12–17 and 29–33
     still apply as design rules.

   Let the user choose. Never claim to have generated an image.
3. **Images that are too small or compressed** (a whole site on one board, unreadable text):
   don't guess. Ask for a larger image per section, or a detail image of the unclear part. This
   replaces upstream sections 5–7 ("generate a fresh image"): the user regenerates or
   re-exports, Claude doesn't.

## 2. Analyse, then build (upstream sections 8–9 and 12–38, skipping 18, which is image generation)

Read `<skill>/references/upstream-SKILL.md` and follow it from the analysis step on:

1. Deep analysis of every image (upstream 8–9).
2. Extract text, typography, spacing, buttons and components, and colour (upstream 21–25).
   Write the extraction down as a short spec (tokens + section list) before coding.
3. Implement to match, with the copy, anti-drift and missing-detail rules (upstream 26–28), and
   the hero, responsive first-view, anti-nested-box and density rules (upstream 14–17, 30–32).
4. Run the clarity check (upstream 35).

If the project has a `DESIGN.md`, use its tokens where the images don't decide. If the images
and the `DESIGN.md` disagree, the images win for layout and the `DESIGN.md` wins for tokens;
say so in the summary.

## 3. Check the result

Take screenshots of the built page with Playwright and compare them side by side with the
source images at the same width. Fix the biggest differences first (layout, then type scale,
then spacing, then colour). If `web-design-guidelines` is installed, run it on the result.

## Guardrails

- Recreate a third party's live site from a screenshot only when the user owns it or has the
  right to. Don't copy other brands' logos, photos or copy into the user's site; use
  placeholders and say so.
- Upstream "Codex" wording applies to Claude Code the same way, except for image generation.
