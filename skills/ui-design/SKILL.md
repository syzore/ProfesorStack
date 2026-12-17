---
name: ui-design
description: The method for any UI or UX work, from references to critique. Use when designing, redesigning or critiquing a screen, flow, component or page.
---

# UI design

Run the steps in order. The designer runs 1–5; `design-critic` runs 6, routed by the design-manager.

1. **References.** The brief carries Aviv's references (inspiration images, screenshots, layout sketches, mocks) or his explicit "none". The co-founder collects them, since agents cannot ask Aviv. A brief with neither: stop and hand back asking for them.
2. **Real-world patterns.** `mobbin:search` (Cursor: `search`) for real app screens and flows that match the task; collect a few, with links. Reworking an existing screen: `mobbin:redesign-screen` (Cursor: `redesign-screen`).
3. **Options.** The brief says `bakeoff` or `usual`. Neither: stop and hand back. The co-founder asks Aviv: design bakeoff, or the usual 2–3?
   - **Usual.** `prototype` builds 2–3 throwaway variants, compared side by side, per `principle-exhaust-the-design-space`.
   - **Bakeoff.** `prototype` builds at least 5 variants. Each variant is a different visual style and a different layout type. A second skin of the same layout does not count; replace it. `principle-exhaust-the-design-space`'s 2–3 count does not apply on this branch.
     - **Interaction bakeoff.** The brief says `bakeoff (interaction)` and fixes the visual style. The 5 variants share that style and each uses a different interaction model instead.
   On both branches, photographic stock, illustrations, and other imagery a variant shows are generated with `higgsfield-generate` (Cursor and Claude Code both load `~/.claude/skills/higgsfield-generate`). Match each asset to that variant's style. When that skill is not installed, install only `higgsfield-generate` from https://github.com/higgsfield-ai/skills (not the rest of the repo), then follow it. Its own bootstrap covers the CLI and `higgsfield auth login`. Do not substitute another image generator. If the `higgsfield` CLI is missing or `higgsfield account status` is not signed in, do not install or log in. Use a drawn SVG or a labelled image slot that carries the intended prompt, report it, and the co-founder asks Aviv to run `higgsfield auth login` once.
   A bug fix or refinement on an already chosen variant skips Options; state 'no variants: fix on chosen variant' in the report.
   Pick one.
   Done when one variant is chosen, and a bakeoff's kept set has at least 5 variants that differ in both style and layout type (an interaction bakeoff's, in interaction model).
4. **Craft.** `impeccable` sets the direction and polishes the chosen variant.
5. **Interface text.** Every label, button, empty state and error goes through `unslop` and `design:ux-copy` (Claude Code only).
6. **Critique.** `design-critic` reviews with `impeccable` in critique/audit mode, plus `compliance` for accessibility. The designer resolves each finding: fixed, or kept with a reason. `design-critic` runs `impeccable` critique in its 'Read-only or delegated run' mode (Assessment A inline plus `impeccable detect --json`) without spawning sub-agents. This is the expected method for step 6; state it in the report header instead of the degraded banner.

## Report

Write the report the designer hands up through `mobbin:plain-writing` (Cursor: `plain-writing`).

Done when the report carries every step's output:

- the references used, and what each one decided
- the Mobbin links
- the prototype variants, the chosen one and why
- whether the brief was bakeoff or usual
- the Higgsfield assets used
- each critique finding and how it was resolved
