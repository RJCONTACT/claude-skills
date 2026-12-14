# Design system migration — Claude skill

A Claude skill that moves a legacy Figma design system onto a base kit such as Untitled UI **without changing what users see**, adds a second product look as a variable mode, and proves the result by rebuilding real screens next to their sources.

**Free to use.** The skill is in [`figma-ds-migration/SKILL.md`](figma-ds-migration/SKILL.md). More on my [Tools page](https://rishik-jha.rishikrkjha.workers.dev/tools). How it was built: [case study](https://rishik-jha.rishikrkjha.workers.dev/case-study/design-system-migration).

## What it does

1. **Audit** the old system: styles, variables, components, icons, hard-coded values on real screens.
2. **Foundations**: the old values become variables; the kit's scales and semantic tokens point at them.
3. **Components**: base components restyled first so every variant inherits; new components where the kit has no match.
4. **Theme modes**: a second product as a variable mode plus number variables for size differences, with the default look unchanged.
5. **Validation screens**: inventory, rebuild from library instances only, compare by eye and by layer values, fix the library.
6. **Coverage tests**: more screens chosen for untested components, until every component type passes.
7. **Hand-off**: decisions, tokens, remaining differences and version checkpoints written up.

It includes a strict pass rule (colours exact, sizes and spacing within 1px, same weight, same icon and position) and the Figma limits found along the way, with workarounds.

## Install

- **Claude (claude.ai):** download [`figma-ds-migration`](figma-ds-migration) as a folder, zip it, and upload it under Settings → Capabilities → Skills.
- **Claude Code:** copy the `figma-ds-migration` folder into `~/.claude/skills/` (or your project's `.claude/skills/`).

Then open your legacy library and the kit copy in Figma Desktop with the Desktop Bridge plugin running, and ask Claude to migrate the design system.

## Works with

Claude and Claude Code, driving Figma through the Figma Desktop Bridge (figma-console MCP server).

## Also available

The same workflow as five slash commands for Figma's design agent: [figma-skills](https://github.com/RJCONTACT/figma-skills).

MIT licensed, © 2026 Rishik Jha. If it helps you, a star or a note about your migration is welcome.
