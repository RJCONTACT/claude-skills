---
name: "figma-ds-migration"
description: "Migrate a legacy Figma design system onto a base kit (e.g. Untitled UI) with zero visual change, add theme modes, and prove coverage by rebuilding real screens."
---

# Figma design system migration (no visual change)

Use when the user wants an existing product's design system moved onto a base kit copy (Untitled UI or similar) while every screen must look exactly as before. Covers audit, foundations, components, extra themes, side-by-side tests, coverage tests, publishing and documentation.

Works through the Figma Desktop Bridge (figma-console MCP: figma_list_open_files, figma_navigate, figma_execute, figma_take_screenshot, figma_get_variables, figma_audit_design_system_report). Load those tools in one ToolSearch call before starting.

## Ground rules
- No visible UI change. Keep the base kit's property and variant names; change only visuals to match the old components.
- Save a named version before every major step: "Before <step> (Claude)" and after: "<step> (Claude)". These are the rollback points.
- Verify with screenshots after every component change. Never report a match without a screenshot comparison.
- Respect project naming rules (e.g. client anonymisation) in all written outputs; inside Figma files follow the user's instruction.
- Code comments map to Figma concepts if the user prefers that.

## Step 1 — Audit
1. figma_list_open_files; identify the legacy DS file(s), the base kit copy, and any product screen files.
2. For each legacy file record: pages, styles (colour, text, effect), variables and modes, components and variant properties, icon set, logos, hardcoded values seen on real screens.
3. Write an audit doc to the project ("Design System Audit — <month year>"): inventory, inconsistencies, hardcoded values, risks.
4. Ask once (AskUserQuestion) only for real decisions: primary brand if several, naming (keep kit names vs old names), icon strategy, which kit pages to remove.

## Step 2 — Foundations
1. Create `Colors/<Product> legacy/*` primitives for every old style plus every typed-in hex found on real screens.
2. Re-alias the kit's primitive scales (Neutral, Brand, Error, Success, Warning…) to the nearest legacy values so all kit semantics inherit the old look.
3. Point semantic tokens (text, border, bg, fg, brand) at old usage.
4. Typography: old font family, size scale, line heights. Radius and shadows to old values (turn off kit shadows on buttons/inputs if the old UI had none).
5. Add logo and old icon set as components; keep kit icons for gaps.
6. Remove example/marketing pages the user approved.

## Step 3 — Components
Order: Button → Input → Select / Multi-select / Dropdown → Checkbox / Radio / Toggle → Tabs → Breadcrumbs → Badge → Tooltip → Table (header cell, cell, label) → Date picker → Modal → Alert → Page header → Header navigation → Sidebar navigation → Charts / metrics.
For each: screenshot old component, edit the kit's base (`_…`) component first so all variants inherit, bind every fill/stroke/padding/radius/size to variables, screenshot and compare.
Also sweep the legacy "Visuals"/screen pages for elements with no kit equivalent and create them as new `<Product> / <Name>` components.

## Step 4 — Extra themes (when a second product look exists)
1. Add a mode to the semantic collection (e.g. "Product B"); look up mode IDs by name, never hardcode.
2. Create theme-specific COLOR tokens (Nav/*, Header/*, Tabs/*, Table/*, Alert/*, Background/bg-page…) and FLOAT `Theme/*` metric tokens (paddings, font sizes, line heights, row min-heights, radii) with the old value in the default mode so the default look is unchanged.
3. Add a `Type=<Theme>` variant to header and sidebar where structure differs; set the explicit variable mode on that variant.
4. Apply a theme to a screen with setExplicitVariableModeForCollection on the frame.

## Step 5 — Validation screens (how to prove "no visual change")
This is the acceptance test for the whole migration. Run it once on one screen per theme (Step 5a), then widen it (Step 6).

### 5a. Pick and inventory
1. Pick a real production screen per theme, preferably one the user already tried to recreate.
2. Inventory the source with figma_execute: walk the tree and list every distinct element (nav, header, field types, buttons, tables, charts, alerts, icons) with its fills, strokes, font size/weight, padding, radius and size. This list is the checklist.
3. Map each element to a library component + variant. Anything with no match is already a gap — note it before building.

### 5b. Build rules
- Create a test page "🧪 <Theme> test — <Screen>". Place a clone of the source on the left and the rebuild on the right, same width, 200px apart, both labelled.
- Rebuild from library instances only: no detaching, no hardcoded fills or sizes. Text content and data may be overridden.
- Set the theme with setExplicitVariableModeForCollection on the rebuild frame — never by overriding colours.
- If a value can only be matched by an override, that is a gap, not a pass.

### 5c. Compare (two passes)
1. Visual: figma_take_screenshot of both frames at the same scale, then section crops (header, nav, filters, content, footer). List every difference you can see.
2. Measured: figma_execute to pair source and rebuild nodes by role and diff resolved values — fill hex, stroke, font family/size/weight/line height, padding, gap, radius, width/height, icon position. Report differences as a table.
3. Pass rule: colours exact; sizes and spacing within 1px; same font weight; same icon and position. Anything else is a gap.

### 5d. Fix and re-check
- Classify every gap: library token, new theme token (Theme/* metric or colour), new variant, new component, or per-screen override (data-driven or one-off values only).
- Fix in the library first, re-screenshot, re-diff. Repeat until only accepted overrides remain.
- Check the default theme did not move: screenshot one default-mode screen before and after every library fix.
- Publish, then repeat the build in the consumer file via importComponentByKeyAsync / importVariableByKeyAsync to prove the published library matches, not just the local one.

## Step 6 — Coverage tests
1. List component types not yet exercised by Step 5. Choose 4–6 more screens that together cover them (dashboards/charts, dense tables, forms, enclosed tabs, notifications, questionnaires, modals, date pickers). Prefer screens with unique components over similar ones.
2. Build each on a "🧪 Coverage tests" page, labelled A, B, C…, using the full 5a–5d procedure.
3. Keep a coverage matrix: rows = component types, columns = screens, cell = pass / fixed / override. Every type must be exercised at least once.
4. Stop when all types are covered and remaining differences are only data-driven or accepted one-offs. List those per screen with the reason.
5. Record checkpoints "Before coverage tests" and "Coverage tests A–<n> + fixes".

## Step 7 — Document and hand off
Update the project doc "Design System Migration — <kit> base": decisions, foundations, theme metric table, tokens added, components changed, tests, remaining per-screen differences, known gaps, version checkpoints (latest first). Then tell the user to publish and what will be mirrored into the consumer file next.

## Known Figma limitations (plan around them)
- STRING variables bound to fontStyle do not re-render per mode. Set weights directly in theme variants; document per-instance overrides (e.g. labels Medium).
- Resizing a nested frame inside an instance's auto layout is ignored. Use Value variants (e.g. bar 5–100% in 5% steps) instead.
- Component sets clip children outside their bounds — resize the set after adding variants.
- Components whose names start with "_" are not published; consumers can only reach them through public parents.
- Fixed-height cells break density themes: set HUG and bind a minHeight Theme variable.
- Long figma_execute calls can time out while still completing: wait, then re-query state before retrying. After a plugin restart, re-check variable aliases (remaps can be lost).
- Publishing while offline stalls: save a local copy, wait for sync, unpublish/republish if stuck. On a bridge port conflict, ask the user to re-run the plugin.

## Report format
Short and direct: screens tested, gaps found and fixed (grouped: new components, tokens, variants, small fixes), remaining differences with reason, the one next step.