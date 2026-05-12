# How Kumba Was Designed — Process Log

The full chain that produced [joinkumba.com](https://joinkumba.com). Reconstructed from file timestamps and the artifacts in this folder.

## Phase 1 — Consultation (gstack)

**Skill:** `/design-consultation` (Garry Tan's gstack)

What it did:
1. Asked who it was for, how it should feel, and what it was NOT.
2. Ran `browse` to screenshot competitor and reference sites in the space.
3. Wrote `DESIGN.md` as the project's design source of truth.
4. Generated `color-preview.html` and `font-preview.html` for quick sign-off.

What this produced: the brief in this folder + a typography and color direction.

## Phase 2 — Shotgun (gstack)

**Skill:** `/design-shotgun` (Garry Tan's gstack)

What it did:
1. Read `DESIGN.md` for constraints.
2. Spawned six agents in parallel, each making a distinct stylistic bet.
3. Composed `comparison-board.html` — six variants side by side in iframes.

The six variants:

| Tag | Name | Distinctive choice |
|---|---|---|
| A | Editorial Folio | Three-column magazine grid, drop cap, oxblood accent. FT Weekend / Stripe Press energy. |
| B | Quiet Luxury | All lowercase, Inter 300, single centered column, no buttons. Aesop restraint. |
| C | Members' Library | Bookplate. Cream stock, oxblood ink, members' stamp rotated, ledger of figures. **(picked)** |
| D | Bloomberg, Warmed | Split surface, ticker + mono numerics, amber on warm dark. Finance native, not cold. |
| E | The Letter | 580px sheet, manuscript width, drop-capped salutation, signed by Oba. |
| F | Salon Notice Board | Inter Tight 700 at 120px, hairline rules, moss + ochre, ledger row. Highest density. |

## Phase 3 — Polish (custom skills)

I initially leaned toward variant B and ran it through my polish layer.

**Skills used:**
- `/emil-design-eng` → `variant-b-tightened-emil.html` (motion, interaction polish, hardware accel)
- `/make-interfaces-feel-better` → `variant-b-tightened-mibf.html` (16 polish principles: radius, shadow, typography, optical alignment)

Plus colorway experiments: `variant-b-tightened-dark.html`, `variant-b-tightened-warmdark.html`.

Settled on `variant-b-tightened-final.html` for that direction.

## Phase 4 — Direction change

After polish, the bookplate (C) still felt closer to the brief — it visually performed "you have arrived somewhere serious people are" in one move, not just calm restraint. The cream stock + oxblood ink kept it warm and earned, not corporate.

Shipped variant C. Live at [joinkumba.com](https://joinkumba.com).

## What you can learn from this

- **Two skills do most of the work.** `/design-consultation` (asks + researches + writes DESIGN.md) → `/design-shotgun` (reads DESIGN.md + generates six variants). That alone gets you 80% of the way.
- **Polish layer matters.** The variants come out at 80% craft. Running them through `/emil-design-eng` and `/make-interfaces-feel-better` is what makes the difference between "AI mockup" and shippable.
- **The hand-off is `DESIGN.md`.** Every skill reads or writes it. Don't skip it.
- **You can change direction late.** I polished B for an hour, then shipped C. The exploration phase is supposed to be cheap.
