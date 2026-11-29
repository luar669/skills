---
name: design-md-library
description: >-
  Library of 84 DESIGN.md design systems inspired by well-known product websites (Stripe, Linear,
  Vercel, Notion, Supabase, Airbnb, Spotify and more). Use it while PLANNING any new app, website,
  dashboard or UI, or a redesign: read the project description, recommend the best-fitting
  DESIGN.md (one top pick plus two alternatives, with reasons) before any UI is built, then install
  the chosen one into the project as its DESIGN.md. Also use when the user asks for a page "in the
  style of" a product, asks which design language fits a project, or names a DESIGN.md.
---

# DESIGN.md library

`DESIGN.md` is a plain-markdown design system that coding agents read to build consistent UI:
tokens (colours, type, spacing, radii), components, and do's and don'ts. This skill holds 84 of
them in `designs/<slug>/DESIGN.md`, and an index in `references/catalog.md`.

`<skill>` below means this skill's folder.

## When to use it

- **Planning (main use).** The user is planning a new app, site, dashboard or feature with a UI,
  or a redesign, and no design system has been chosen yet. Run the **Planning flow** below as
  part of the plan, before any UI code is written.
- **Direct request.** The user asks for a look "like X", asks which style fits, or names a
  design from the catalog. Skip to step 4 of the planning flow with that design.
- **Skip it** when the project already has a `DESIGN.md`, a design system, or brand guidelines,
  unless the user asks to replace them. Say that one exists and follow it instead.

## Planning flow

### 1. Read the project brief

From the description, the repo (README, existing pages, package.json) and the conversation, note:

| Signal | Examples |
|---|---|
| Domain / industry | fintech, dev tool, AI, e-commerce, media, travel, internal tool |
| Audience | developers, consumers, enterprise buyers, creatives, kids |
| Product surface | marketing site, dashboard / app shell, docs, store, editorial / blog |
| Content density | data-dense tables vs. spacious storytelling |
| Tone | trustworthy, playful, premium, technical, warm, bold |
| Theme | light-first, dark-first, both |
| Constraints | existing brand colour, accessibility needs, stack (Tailwind, React, plain CSS) |

If a signal is unknown and would change the pick (usually surface or tone), make a reasonable
assumption and state it. Ask only if the brief is too thin to choose at all.

### 2. Shortlist from the catalog

Read `<skill>/references/catalog.md`. Pick 4–6 candidates. Match on **surface and tone first,
industry second**: a fintech dashboard can fit a dev-tool design better than a fintech marketing
site does. Look across categories, not only the project's own industry.

### 3. Confirm by opening the files

For each candidate, read the front matter `description`, the overview / "Visual Theme &
Atmosphere" section, and the do's and don'ts of its `DESIGN.md`. Drop any that clash with the
signals: wrong theme, wrong density, or a look that depends on assets the project won't have
(heavy photography, 3D renders, custom illustration). Keep the best three.

### 4. Recommend: one top pick and two alternatives

Put this in the plan, in this shape:

```
Design system recommendation
Brief read as: <surface> for <audience>, <tone>, <theme>

| Rank | Design | Why it fits | Watch out for |
|------|--------|-------------|---------------|
| 1 (recommended) | Linear | dense app shell, precise, dark-first like the brief | purple accent: swap for brand colour |
| 2 | Vercel | ... | ... |
| 3 | Notion | ... | ... |

Key tokens of the top pick: primary #..., canvas #..., ink #..., display font -> free substitute, radius ...
```

Add a short note on how each alternative would change the feel ("warmer", "more editorial").
Then let the user choose. The choice of visual identity belongs to them, so don't install it
until they pick or approve the recommendation. If the plan is being written for later approval,
make the pick an explicit open decision in the plan.

### 5. Install the chosen design into the project

1. Copy `<skill>/designs/<slug>/DESIGN.md` to the project root as `DESIGN.md`. If one already
   exists, ask before replacing it.
2. Adapt it so it is the project's own design, not the source brand's:
   - Replace the source brand name in `name`, `description` and the prose with the project name.
     Keep a single credit line at the top, e.g. `> Based on the <Source>-inspired DESIGN.md from
     VoltAgent/awesome-design-md (MIT).`
   - Swap proprietary fonts (e.g. Söhne, SF Pro, Circular) for free ones with a similar feel.
     Most files have a font substitutes note; use it, or pick a close Google Fonts match.
   - If the project has a brand colour, map it onto the `primary` token and its tints and keep
     the rest of the system.
   - Remove references to the source company's logos, mascots, product names and illustrations.
3. Tell the user in a few bullets what was changed.

### 6. Build with it

Before writing or changing UI, read the project's `DESIGN.md` and use its tokens and component
rules. Put the tokens into the stack's theme (CSS custom properties, Tailwind config, etc.) once
rather than hard-coding values. If the `design-taste-frontend` skill is used for the build, give
it this `DESIGN.md` as the design system. If `web-design-guidelines` is available, use it to
review the result.

## Mixing designs

If no single design fits, one design may supply the base and another a specific part (for
example Notion's typography with Linear's app shell). Keep one design as the base for tokens,
name the borrowed parts in the recommendation, and keep the mix to two designs.

## Guardrails

- These files describe other companies' brand styles. Use them as a starting point for the
  project's own identity. Never reproduce a company's logo, wordmark, product names, marketing
  copy or images, and never build a page meant to pass as that company's.
- Don't download or bundle proprietary font files. Use the font substitutes.
- The Retro Web designs (Dell 1996, Nintendo 2001) are period pastiche. Recommend them only when
  the brief asks for a retro look.

## Files

- `references/catalog.md`: index of all designs by category, with a one-line style summary.
- `designs/<slug>/DESIGN.md`: the design systems.
- `UPSTREAM.md`: source, version and how to update. `LICENSE`: upstream MIT licence.
