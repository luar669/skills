# Upstream source

- Repository: https://github.com/Leonxlnx/imagegen-skills
- Path: skills/imagegen-frontend-web/SKILL.md
- Commit: beb16b0d0f4dae9a6f5cb04ea41e97b93a54ab8e (2026-10-19)
- License: MIT (see LICENSE in this folder), Copyright (c) 2026 Leonxlnx

## What is ours vs. upstream

- `references/upstream-SKILL.md`: the upstream SKILL.md, copied unchanged.
- `SKILL.md`: a Claude Code adapter written for this repo. Upstream was written for Codex, where
  the agent generates design images itself. Claude Code can't generate images, so the adapter
  changes only that step and points to the upstream rules for everything else.

## Updating

Re-copy the upstream SKILL.md over `references/upstream-SKILL.md`, check the section numbers
the adapter cites still match, and bump the commit above.

## Install

Link or copy this folder to `~/.claude/skills/imagegen-frontend-web` (personal) or `.claude/skills/imagegen-frontend-web`
(per project). Text only: no scripts, hooks or network use.
