# Upstream source

- Repository: https://github.com/VoltAgent/awesome-design-md
- Path: design-md/<slug>/DESIGN.md (84 designs)
- Commit: fcc70284932276d085f01ef9f83edde90b1258cb (2026-10-28)
- License: MIT (see LICENSE in this folder), Copyright (c) 2026 VoltAgent

## What is ours vs. upstream

- `designs/<slug>/DESIGN.md`: copied unchanged from upstream. The upstream per-folder README.md
  files (links to getdesign.md) were left out.
- `references/catalog.md`: built from the "Collection" list in the upstream README (category and
  one-line summary per design). Slack was missing from that list; its entry was written from its
  DESIGN.md description.
- `SKILL.md`: written for this repo (planning flow, install and adaptation steps, guardrails).

## Updating

Re-copy each `design-md/<slug>/DESIGN.md` from a newer upstream commit, add or remove catalog
rows to match, and bump the commit above.

## Install

Link or copy this folder to `~/.claude/skills/design-md-library` (personal) or
`.claude/skills/design-md-library` (per project). Text only: no scripts, hooks or network use.
