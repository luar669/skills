---
name: visual-explainer
description: >-
  Default workflow whenever the user asks to explain a topic or concept ("explain X", "how does
  X work", "what is X", "break down X", "help me understand X"), and for every LinkedIn post. It
  writes a true, plain-language explanation, builds a first version with the anatomy skill (an
  interactive isometric figure where a real machine's mechanism is the concept), then applies a
  graphic style from design-md-library as a second version. For LinkedIn it also writes the post
  text and exports a 4:5 image or a PDF carousel. Skip only if the user asks for text only or a
  quick answer.
---

# Visual explainer

Every explanation the user asks for is made in two versions:

```
 Topic ──► 1. Truth + text ──► 2. v1: anatomy figure (default look) ──► show
                                          │
                                          ▼
                     3. Style pick (design-md-library) ──► user chooses
                                          │
                                          ▼
                     4. v2: same figure, restyled ──► 5. LinkedIn package (if a post)
```

Skills used: `anatomy` (required) and `design-md-library` (for the style pass). Read their
`SKILL.md` files when you reach their steps. If `anatomy` isn't installed, say so and stop at
step 1.

## When it applies

- **Always:** the user asks for an explanation of a topic, or asks for a LinkedIn post (about a
  topic, a project, a lesson learned).
- **Skip the figures** when the user says "quick", "text only", "just tell me", or the question
  is a yes/no or one-line fact. Answer normally and offer the visual version in one line.
- **Ask first** when the subject is a person, a news event or an opinion piece with no
  mechanism to draw. Offer text only, or a figure of the underlying idea.

## 0. Tell the user what's coming

Before building, say in two lines: the plan (text, v1 figure, then a styled v2) and the size.
Default to anatomy's **Figure** size (one mechanism, 40–80 parts). Use **Hero** only when the
user asks for something big, and give anatomy's time estimate for it. Never start an Epic. Run
`date` at the start, as anatomy's workflow asks.

## 1. Truth and text first

- Collect the real facts, numbers and steps (anatomy's "truth first"). Check facts you aren't
  sure of. Every number in the text and the figure must agree.
- Write the explanation in plain language: one-sentence answer, then 3–6 short points (what it
  is, how it works step by step, why it matters), and one analogy. This text is the source for
  the figure's caption, the readout and the LinkedIn post.
- Name the object in one sentence: which real machine the figure will show and what its motion
  means (anatomy's "invent the object").

## 2. Version 1: the anatomy figure, default look (always)

Follow the anatomy skill's workflow and craft rules fully, in its default **light** theme, with
no style changes. Work in `explainers/<topic-slug>/` in the current project (or the current
working directory when there is no project):

```
explainers/<topic-slug>/
  explanation.md        text from step 1 (and the post text from step 5)
  v1/                   build.mjs, model, the built HTML pages, shots/
  v2-<style-slug>/      the restyled copy (step 4)
  linkedin/             exports (step 5)
```

Verify v1 the anatomy way (capture, line check, read every PNG). Then show the user the v1 PNG
and the short explanation.

## 3. Pick a style (design-md-library)

Use design-md-library's recommendation step, adapted to explainers:

- Read the brief as: topic, audience (on LinkedIn: professional peers), tone, and the user's
  own brand if they have one (a `DESIGN.md` in the project, or colours they named). A brand or
  project `DESIGN.md` wins: recommend it as the top pick.
- Otherwise shortlist from `design-md-library/references/catalog.md` and recommend one top
  pick and two alternatives in a small table (design, why it fits the topic, how it changes the
  feel). Prefer light-canvas designs: anatomy's light theme is the one built and checked for
  print and shaders.
- Ask the user to pick, together with showing v1. Don't build v2 until they choose. If they
  say "you pick", use the top pick.

## 4. Version 2: restyle the same figure

Copy `v1/` to `v2-<style-slug>/` and change only the look, never the drawing, the model or the
words. Anatomy colours are all tokens (`--anatomy-*` in `kit/iso.css`), so the style is a
token override block on the plate, e.g. `.iso[data-theme="light"].style-<slug> { ... }`.

| DESIGN.md token | anatomy token(s) | Rule |
|---|---|---|
| canvas / background | `--anatomy-page`, `--anatomy-card`, `--anatomy-paper` | paper must equal card |
| surface / canvas-soft | `--anatomy-face`, `--anatomy-top`, `--anatomy-shade-0`…`3` | four shades about 3% apart in luminance, derived from the canvas |
| ink / text | `--anatomy-text`, `--anatomy-strong`, `--anatomy-hi` | keep strong contrast on the card |
| ink-mute / secondary | `--anatomy-muted`, `--anatomy-mid`, `--anatomy-lo`, `--anatomy-faint` | evenly spaced line tones |
| primary / accent | `--anatomy-lit`, `--anatomy-lit-top`, `--anatomy-lit-shade` | the one lit part only |
| semantic red / green / blue | `--anatomy-red`, `--anatomy-green`, `--anatomy-blue` | keep their meaning |
| mono font | `--anatomy-mono` | free substitute if the font is proprietary |
| display / body font | title, caption and legend text | free substitute; load from Google Fonts |

Also take the card radius, border and title treatment from the `DESIGN.md`. Anatomy's craft
rules still win: one lit accent, close shades, thin lines, calm motion. If a style breaks them
(for example a saturated canvas), soften it and say what you changed. Don't use the source
brand's name, logo or wordmark anywhere.

Rebuild, run anatomy's checks again on v2, and show v1 and v2 side by side.

## 5. LinkedIn package (for posts)

Make it for both v1 and v2 so the user can choose. Claude never posts to LinkedIn; the user
does.

- **Post text** (`explanation.md`, "LinkedIn post" section): a hook in the first ~200
  characters (what shows before "see more"); then short lines or 3–5 bullets with the
  explanation; one line on why it matters to the reader; a closing question; 3–5 hashtags.
  Plain words, no hype, under ~1,300 characters. Every number matches the figure.
- **Single image (default):** a 1080×1350 px (4:5) card: title on top, the figure plate, one
  takeaway line underneath, in the version's style. Build it as a small HTML page in
  `linkedin/` that embeds the built figure, and shoot it with anatomy's
  `scripts/drive.mjs ... --width 1080 --height 1350` (reduced motion, so it holds one still
  pose). Save as `linkedin/v1-card.png` and `linkedin/v2-card.png`. Read the PNGs and check the
  text is readable at phone size.
- **Carousel (when the topic has 3+ steps, or the user asks):** a PDF document post from
  anatomy's print step (`detailed` format, see `anatomy/references/print.md`), one step per
  page. Save as `linkedin/v1-carousel.pdf` / `v2-carousel.pdf`.
- **Interactive version:** the built HTML is the live figure. Offer to publish it as a shareable
  link the post can point to.

## Finish

End with: the one-sentence answer, the v1 and v2 images, the post text if it was a post, and
the paths of the files. Explain what changed between v1 and v2 in a few bullets.

## Guardrails

- Truth rule: no invented numbers. If a fact can't be checked, leave it out or mark it.
- Don't recreate real companies' logos, products or trademarks in the figure or the card.
- Publishing to the anatomy community gallery happens only if the user asks (anatomy's
  `references/publish.md`).
