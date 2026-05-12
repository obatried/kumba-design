---
name: design-lab
description: Oba's end-to-end design workflow. Starts with a quick feeling brief, fans out to all relevant design-generation skills in parallel, presents outputs side-by-side for comparison, then offers a curated menu of review skills to run on the winner. Use when asked to "design this", "make the UI", "design lab", "new interface", or any UI build from scratch. Four phases - Brief, Generate, Pick, Review.
---

# design-lab

Oba's preferred design workflow. Four phases: **Brief** (feeling + what-it-is-NOT) → **Generate** (parallel fan-out) → **Pick** (compare + choose) → **Review** (curated gauntlet).

## Phase 0 — Brief (60 seconds, not skippable)

Before firing generators, capture a minimum viable brief. This is what keeps downstream output from looking like default AI slop. Generators invent random directions without a brief; with one, they have a real target.

**If `DESIGN.md` exists and already contains feeling/NOT statements, read it and skip the questions.** Otherwise, ask Oba these four things in ONE `AskUserQuestion` block:

1. **Who is this for?** One-sentence user description. Example: "overthinker tired of being on their phone", "B2B ops lead at a Series B startup", "solo indie builder shipping SaaS from a terminal".
2. **How should it feel?** 3-5 adjectives. Example: "calm, analog, quiet" or "fast, dense, serious" or "warm, premium, trustworthy".
3. **What is it NOT?** 3-5 negations. Example: "not social, not a productivity tool, not needy" or "not corporate, not gradient-mesh, not another Linear clone". This is the slop defense.
4. **Anchor reference?** Optional. Image URL, site, or product. If Oba has nothing in mind, suggest opening cosmos.so for 5 minutes before continuing.

Compile the answers into a short block labeled `## Feeling Brief` (5-8 lines total) and **prepend it to every Phase 1 agent's prompt**. Every generator starts with a real brief, not a guess.

Save the brief to `DESIGN.md` if one exists; otherwise keep it in the session and offer to write it to `DESIGN.md` in Phase 2 if Oba picks a direction he likes.

## Phase 1 — Generate (parallel)

Detect context first, then spawn **in a single message** with multiple Agent tool calls so they run concurrently. Each agent invokes its named skill and returns the artifact.

**Always run:**
- `design-shotgun` — multiple AI variants on a comparison board
- `interface-design:init` — craft-first UI (best for apps/dashboards/tools)

**Conditionally run:**
- `design-html` — only if there's an approved plan/mockup/description to convert
- `design-consultation` — only if no `DESIGN.md` exists in the project
- `critique` — skip in Phase 1 (it's regenerative review, belongs in Phase 3)

**Context detection checklist:**
1. Does `DESIGN.md` exist anywhere in the project? (`Glob` for it)
2. Is there an existing plan/mockup file the user referenced?
3. Is this a marketing site or an app/dashboard? (`interface-design:init` is app-focused)

Announce which skills you're firing and why the others were skipped. Do NOT ask Oba to confirm — just go. He can interrupt.

## Phase 2 — Pick

When all generation agents return:
1. Summarize each output in 2-3 lines: aesthetic, distinctive choice, tradeoff.
2. Show screenshots / code paths side-by-side if available.
3. Ask Oba which he prefers, or if he wants to merge elements from multiple.
4. Produce a single consolidated artifact (the "winner") before Phase 3.

Do not proceed to Phase 3 until Oba has picked.

## Phase 3 — Review menu

Present the curated gauntlet. Describe each in one line so Oba picks quickly:

| Skill | What it catches | Output |
| --- | --- | --- |
| `design-review` | Live-site visual QA: spacing, hierarchy, AI slop, slow interactions | Iterative fixes, committed atomically |
| `make-interfaces-feel-better` | 16 polish principles: radius, shadows, animations, typography | Review + applies fixes |
| `emil-design-eng` | Motion/interaction specialist: easing curves, durations, `:active` feedback, popover origin, hardware accel | `Before \| After \| Why` table |
| `audit` | Violations of your DESIGN.md (spacing, color, depth, patterns) | Report (requires DESIGN.md) |
| `critique` | Craft-level taste check, then **rebuilds** what defaulted | New artifact, opinionated rewrite |
| `critic` | Ruthless YC-calibrated design critique | Report only |

Ask Oba which to run. If he says "all of them" or "run the gauntlet", fan them out in parallel the same way as Phase 1 — single message, multiple Agent calls. Skip `audit` if no DESIGN.md. Skip `critic` if this isn't a marketing site.

## Phase 4 — Compare review outputs (if gauntlet)

When multiple reviews return:
1. Group findings by category (spacing, motion, hierarchy, etc.).
2. Flag overlap (expect ~30% redundancy across reviewers).
3. Surface disagreements — those are the taste calls.
4. Let Oba pick which fixes to apply.

## Rules

- **Parallel means parallel**: multiple Agent tool calls in ONE message. Sequential fan-out defeats the workflow.
- **Never skip Phase 2**: the pick step is the whole point of generating multiple options.
- **Don't ask permission for Phase 1**: Oba wants you to just fire the generators. Ask between phases, not within them.
- **Cap the gauntlet at 3 reviewers** unless Oba explicitly asks for more — otherwise findings drown each other out.
