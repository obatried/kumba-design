# kumba-design

The full design pipeline I used to ship [joinkumba.com](https://joinkumba.com), packaged so anyone can run it on their own project.

**Almost none of this is mine.** I'm a thief of what's good. This is a curated stack of skills by other people — Garry Tan, Emil Kowalski, Jakub Krehel, and Dammyjay93 — plus one orchestrator I wrote that ties them together. Real credit and source links for each author below.

I'm publishing this so the whole pipeline is in one place. If you want updates, install each skill from its original source.

---

## The pipeline

```
1. /design-consultation       (gstack — Garry Tan)
                                       asks who it's for, screenshots competitors,
                                       writes DESIGN.md

2. /design-shotgun            (gstack — Garry Tan)
                                       reads DESIGN.md, fans out six variants on
                                       one comparison page

3. /emil-design-eng           (Emil Kowalski)
   /make-interfaces-feel-better (Jakub Krehel)
                                       polish: motion, interaction, 16 craft principles

4. Ship.
```

`/design-lab` (mine) is the orchestrator that automates the parallel fan-out. You can run the skills individually or invoke `/design-lab` to run them as a coordinated pipeline.

---

## Install

**Step 1. Install gstack** (gets you `/design-consultation` and `/design-shotgun`):

[github.com/garrytan/gstack](https://github.com/garrytan/gstack) — follow the install instructions there.

**Step 2. Add the bundled skills from this repo:**

```bash
git clone https://github.com/obatried/kumba-design
cp -R kumba-design/skills/* ~/.claude/skills/
cp kumba-design/commands/*.md ~/.claude/commands/
```

Restart Claude Code. All of them become available as slash commands.

For updates to each skill, install from the original source — see [CREDITS.md](./CREDITS.md).

---

## What's in here

### `skills/`

| Skill | Author | What it does |
|---|---|---|
| `/design-lab` | **Me** | Orchestrator. Fans out generators in parallel, curates a review gauntlet. |
| `/emil-design-eng` | [Emil Kowalski](https://emilkowal.ski/) | Motion and interaction polish. Source: [animations.dev](https://animations.dev) |
| `/make-interfaces-feel-better` | [Jakub Krehel](https://jakub.kr/) | 16 polish principles applied to a build |

### `commands/`

| Command | Author | What it does |
|---|---|---|
| `/init` | [Dammyjay93](https://github.com/Dammyjay93) | Build UI with craft and consistency |
| `/critique` | [Dammyjay93](https://github.com/Dammyjay93) | Critique your build, then rebuild what defaulted |
| `/audit` | [Dammyjay93](https://github.com/Dammyjay93) | Check code against your design system |
| `/extract` | [Dammyjay93](https://github.com/Dammyjay93) | Extract design patterns into a system file |
| `/status` | [Dammyjay93](https://github.com/Dammyjay93) | Show current design system state |
| `/critic` | **Me** | YC-calibrated design critique |
| `/hero-copy` | **Me** | Hero copy generator / auditor |
| `/design` | **Me** | Full UI/UX research pass (personalized — see note) |

Note on `/design`: this is the actual file I run, so it has references to my own projects (tdmba, GRE, paths on my Mac). Treat it as a sample of what a personalized command looks like. Swap the references for your own.

### `case-study/kumba/`

The artifacts behind [joinkumba.com](https://joinkumba.com):

- `brief.md` — what went into `/design-consultation`
- `comparison-board.html` — six variants side by side (open in a browser)
- `variants/` — each variant + the variant-B polish iterations
- `process.md` — phase-by-phase walk-through

---

## How to actually run this on your own project

```bash
# 1. Brief + research
/design-consultation

# 2. Six variants on a comparison page
/design-shotgun

# 3. Pick one, then polish
/emil-design-eng
/make-interfaces-feel-better

# Optional: full review pass
/critic
```

The hand-off artifact between every skill is `DESIGN.md`. Don't skip it.

---

## Credits

Full attribution for every author whose work appears here: [CREDITS.md](./CREDITS.md).

If you only read one line: **install the originals from their authors.** This repo is a curated snapshot, not a replacement.

---

## License

MIT on the case study, my own skills, and the README. Each bundled skill keeps the license its author shipped it under. See CREDITS.md.
