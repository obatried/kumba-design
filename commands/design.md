You are running a full UI/UX research and design review pass. Execute every step below without asking for permission mid-run.

---

## What was asked

The user invoked /design. Read their message for:
- **What to review** (specific page, component, or "the whole site")
- **Any extra reference sites** they mentioned (add to the baked-in list below)
- **Any specific complaints** (e.g. "the lesson pages look terrible") — treat these as priority issues

If no specific page was mentioned, default to a full-site audit.

---

## Step 1 — Read the current code first

Before launching any agents, read the relevant code so every agent has accurate context:

- Find and read the main CSS file(s) for the area being reviewed (search for `.css`, `globals.css`, or `styles/` in the project)
- Read the component files for the page(s) in question
- Note: for the GRE section specifically, key files are in `src/app/gre/` — the lesson page, module page, PracticeClient, QuestionCard, ModuleGrid, and layout

Summarize what you find in 3-5 bullets: what CSS system is in use, what's clearly unstyled, what layout model is being used.

---

## Step 2 — Find TTP screenshots

Screenshots live at: `~/Desktop/`

- Read `TTP.png` always
- Read all screenshots from `Screenshot 2026-03-15 18*.png` — this is the most recent TTP batch
- Read any other screenshots from the past 7 days that look relevant
- For each screenshot: describe the UI pattern visible (card design, typography, spacing, layout, colors, progress indicators, how lesson content is presented)

---

## Step 3 — Launch all agents in parallel

Launch all of the following simultaneously. Do NOT wait for one to finish before launching the next.

### Claude agents (3)

**Agent 1 — UX Researcher** (`subagent_type: UX Researcher`)
Prompt: Analyze the current GRE section code (provide the code summary from Step 1). Identify every usability issue: information hierarchy problems, missing visual feedback, navigation confusion, readability problems in lesson content, mobile pain points. Produce a numbered list of specific issues, most severe first.

**Agent 2 — UI Designer** (`subagent_type: UI Designer`)
Prompt: You are reviewing the GRE prep section of thedeferredmba.com. Based on the code summary (provide it) and the TTP screenshot descriptions (provide them), produce specific visual design recommendations for: (a) lesson page — typography, spacing, max-width, blockquote styling, Must Know callout design; (b) module practice page — question card, progress header, result banner; (c) lesson banner on module page. For each: describe the exact change, the CSS properties involved, and show a before/after description.

**Agent 3 — UX Architect** (`subagent_type: UX Architect`)
Prompt: You are the technical CSS architect for the GRE section of a Next.js 16 / React 19 app. Based on the code summary (provide it), design a minimal CSS system that fixes the layout and typography issues. Provide: (a) a CSS custom properties block (design tokens — colors, spacing scale, type scale); (b) specific class definitions for `.gre-lesson-content`, `.gre-lesson-banner`, `.gre-lesson-nav`, `.gre-lesson-cta`; (c) responsive rules for mobile (max-width: 640px). Write actual CSS, not descriptions.

### GitHub agents (5)

**Agent 4 — Brand Guardian** (`subagent_type: Brand Guardian`)
Prompt: Review the GRE section of thedeferredmba.com for brand consistency. Based on the code (provide summary), identify: does a coherent visual identity exist? Is there a color system? Typography system? Does the GRE section feel consistent with the rest of the site? What brand elements should be established before any visual redesign begins?

**Agent 5 — Whimsy Injector** (`subagent_type: Whimsy Injector`)
Prompt: You are reviewing a GRE prep course product. The current UI is dry and unstyled. After the core layout and typography are fixed, where are the specific opportunities to add personality and delight? Think: progress celebrations, correct answer animations, lesson completion moments, module card hover states, loading states. Produce 5-8 specific, implementable ideas — not general advice.

**Agent 6 — Visual Storyteller** (`subagent_type: Visual Storyteller`)
Prompt: You are reviewing the lesson pages for a GRE prep course. Each lesson is 1,000-1,500 words of markdown rendered as HTML. Right now it renders as unstyled text. How should long-form educational content be visually structured? Reference Khan Academy (https://www.khanacademy.org/) specifically — how do they handle lesson readability, section breaks, callout boxes, worked examples, and code/formula display? Provide specific design patterns with visual descriptions.

**Agent 7 — general-purpose** (desktop research)
Prompt: Research the desktop UI of these three sites and document their design patterns specifically for lesson/course pages:
1. Khan Academy — https://www.khanacademy.org/ (find a lesson page, not just the homepage)
2. Target Test Prep — describe based on screenshots provided: [include TTP screenshot descriptions from Step 2]
3. Brilliant.org — https://brilliant.org/
For each: layout (sidebar? full-width? max-width?), typography (font size, line-height, heading scale), how they present worked examples, how they show progress, color palette, card design.

**Agent 8 — general-purpose** (mobile research — separate pass)
Prompt: Research the MOBILE UI of these sites — specifically how they adapt lesson and practice pages for small screens:
1. Khan Academy mobile — https://www.khanacademy.org/
2. Duolingo — https://www.duolingo.com/ (exercise flow on mobile)
3. Magoosh GRE — https://magoosh.com/gre/
Document: single-column vs. sidebar collapse, sticky CTAs, tap target sizes, how they handle long text on mobile, bottom navigation vs. top navigation, font size adjustments.

---

## Step 4 — Compile findings

After all 8 agents complete, compile everything into a single structured markdown document.

Save to: `business/projects/tdmba/GRE_UI_FINDINGS_[YYYY-MM-DD].md`

Structure:
```
# GRE UI/UX Findings — [date]

## 1. Current State Audit
[From UX Researcher + UX Architect — what's broken, specific issues numbered]

## 2. Brand & Identity Gaps
[From Brand Guardian]

## 3. Competitor Patterns — Desktop
[From Visual Storyteller + desktop research agent + TTP screenshots]

## 4. Competitor Patterns — Mobile
[From mobile research agent]

## 5. Specific Recommendations by Component
### Lesson Page (priority #1)
### Module Practice Page
### Lesson Banner
### Module Grid Cards

## 6. CSS Architecture Proposal
[From UX Architect — actual CSS tokens + class definitions]

## 7. Delight & Polish Opportunities
[From Whimsy Injector — after core fixes]

## 8. Suggested Implementation Order
[Priority 1 → Priority 2 → Priority 3 — what to fix first]
```

---

## Reference assets (baked in — always available)

| Asset | Location | What it contains |
|-------|----------|-----------------|
| TTP screenshot | `~/Desktop/TTP.png` | Target Test Prep UI |
| TTP screenshot batch | `~/Desktop/Screenshot 2026-03-15 18*.png` | Most recent TTP screenshots |
| TTP scraped text — all pages | `~/Documents/ClaudeCode1\research\ttp\all_text.txt` | Full text dump of TTP course pages |
| TTP scraped text — individual pages | `~/Documents/ClaudeCode1\research\ttp\pages\*.txt` | Per-page: lessons, study plan, analytics, bookmarks |
| Khan Academy | https://www.khanacademy.org/ | Live site — lesson + exercise UI |
| Brilliant.org | https://brilliant.org/ | Live site — course pages |
| Magoosh GRE | https://magoosh.com/gre/ | Live site |
| Wispr Flow | https://wisprflow.ai/ | Visual polish reference |

When running the competitor research agents (Steps 7 and 8), always read `research/ttp/all_text.txt` first for TTP content — it contains scraped lesson structure, navigation copy, and UI text that reveals the product's information architecture even without screenshots.

Add any sites mentioned in the user's /design invocation to this list for the current run.

---

## Notes on optional tools

- **gstack `/browse`**: If gstack is installed (`~/.claude/commands/browse.md` exists), use it to visit the actual live dev server at `http://localhost:3000/gre` and get real screenshots of the current state. This is the most accurate "before" picture.
- **WebDesignAgent** (DAMO): If installed at `~/WebDesignAgent/`, run `python webdesign.py` with a TTP screenshot as input to generate a design reference. Optional — only if available.

---

## Final output

End with a message to the user:
- How many agents ran
- Where the findings file was saved
- The single most important thing to fix first (one sentence)
