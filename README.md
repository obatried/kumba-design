# kumba-design

Whenever I need to design something, I go through this flow. It works pretty well.

Most of the skills here aren't mine. I curated a stack from [Garry Tan](https://github.com/garrytan/gstack), [Emil Kowalski](https://animations.dev), [Jakub Krehel](https://jakub.kr/), and [Dammyjay93](https://github.com/Dammyjay93/interface-design), wrote one orchestrator that ties them together, and shipped it as one bundle so you can install everything at once and follow the same flow.

It's all Claude Code skills. You install them, then you can call any of them as slash commands.

---

## The flow

```
1. /design-consultation
       asks who your product is for, how it should feel, what it's NOT,
       screenshots competitors, writes DESIGN.md

2. /design-shotgun
       reads DESIGN.md, gives you 6 different design variants on one page,
       you pick the one you like

3. /emil-design-eng     polish: motion, interaction, the invisible details
   /make-interfaces-feel-better     polish: 16 craft principles applied to the build

4. Ship.
```

You can run each step manually, one slash command at a time.

Or run **`/design-lab`** (the one skill I wrote) which fans the whole thing out for you, asks you to pick at the moments where a human needs to pick, and runs the rest on its own.

---

## Install

**Step 1.** Install gstack (gets you `/design-consultation` and `/design-shotgun`):

[github.com/garrytan/gstack](https://github.com/garrytan/gstack) — instructions on the repo.

**Step 2.** Add the rest from this repo:

```bash
git clone https://github.com/obatried/kumba-design
cp -R kumba-design/skills/* ~/.claude/skills/
cp kumba-design/commands/*.md ~/.claude/commands/
```

Restart Claude Code. Every slash command listed below is now available.

For updates to each skill, install from its original source — full list in [CREDITS.md](./CREDITS.md).

---

## What's in here

### `skills/`

| Skill | Author | What it does |
|---|---|---|
| `/design-lab` | **Me** | Orchestrator. Runs the whole flow with you in the loop at the pick moments. |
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
| `/critic` | **Me** | Ruthless design critique calibrated to YC standards |
| `/hero-copy` | **Me** | Hero copy generator and auditor |
| `/design` | **Me** | Full UI/UX research pass (personalized — see note in [CREDITS.md](./CREDITS.md)) |

### `case-study/kumba/`

What this flow actually produces. The artifacts behind [joinkumba.com](https://joinkumba.com):

- `brief.md` — what went into `/design-consultation`
- `comparison-board.html` — the 6 variants `/design-shotgun` generated, side by side (open in a browser)
- `variants/` — each variant + the variant-B polish iterations
- `process.md` — phase-by-phase walk-through of what ran and what I picked

If you want to see what the output looks like before installing anything, open `comparison-board.html`.

---

## Credits

This whole stack is mostly other people's work. Real shoutouts and source links: [CREDITS.md](./CREDITS.md).

If you only read one line: **install the originals from their authors.** This repo is a curated snapshot, not a replacement.

---

## License

MIT.
