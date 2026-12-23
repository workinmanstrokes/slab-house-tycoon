# Slab House Tycoon — economy, lifespan, and playtest plan

Written 2026-12-23 in response to the Game Test Lab review (VEX, 6.6/10)
of the Dec 21 economy tune. This is the written decision the review
asked for; the numbers below are the ones live in `index.html`.

## What a "slab" is (theme signalling)

A slab is a trading card sealed in a graded case. Slab House Tycoon is
a graded trading-card shop — buy packs, inspect pulls, grade cards
into slabs, auction them live. It is not a house-flipping game. The
prestige reset was renamed from "Full Renovation / Renovation Stars"
to **Vault Reset / Slab Stars** so nothing on screen implies property
renovation, and the first screen now says what a slab is under the
title.

## Intended lifespan (the decision)

A multi-session card shop with an idle layer — **not** a days-long
idle game. Targets for mixed active + idle play:

| Beat | Target |
|---|---|
| First pack / first fixture | under 1 minute (both affordable on the $500 start) |
| First Slab Star | ~15 minutes |
| Six Slab Stars | ~1.5–2 hours across sessions |
| Ten Slab Stars (Hall of Fame Vault) | the post-six long goal |

Six stars is not the end: the prestige panel tracks progress to the
10-star Hall of Fame Vault, and stars keep banking past it.

## Prestige curve (retuned 2026-12-23)

Old curve: `floor(sqrt(runLifetime / 25000))` — every star cost the
same $25k run, and the +30%-per-star multiplier made each reset
faster than the last (sim: ~15 min to star one, then ~23 min for
stars two through six).

New curve: star *n* (counting stars already banked) costs
`25,000 × n^2.4` of run lifetime earnings, rounded to $500. Banking
several stars in one run costs the sum of their prices.

| Star | Run earnings for that star |
|---|---|
| 1 | $25,000 |
| 2 | $132,000 |
| 3 | $349,000 |
| 4 | $696,500 |
| 5 | $1,190,000 |
| 6 | $1,843,000 |
| 10 | $6,279,500 |

Idle-only greedy sim of the new curve (buy best payback, reset as soon
as a star is bankable): stars land at roughly 15 / 33 / 52 / 71 / 89 /
107 minutes — every interval is longer than the first, and six stars
takes ~107 minutes idle-only instead of ~38. Active pack/auction
income shortens that; the Android playtest below is what proves the
feel. Each star is still a permanent +30% Shop Floor output.

## Pack economy (documented, and disclosed in-game)

- **Currency:** in-game cash only. Sources: card sales (raw, slabbed,
  auction), story chapter rewards ($1,225 total), Card Show flips,
  and Shop Floor fixtures (including 50%-rate offline earnings,
  capped at 4 hours).
- **Pack cost:** $25–$35 cash per pack depending on set, 5 cards each.
- **Odds:** first 4 cards roll Common 55% · Uncommon 25% · Rare 12% ·
  Ultra Rare 6% · Secret 2%. The 5th card is guaranteed Rare or
  better (Rare 55% · Ultra 32% · Secret 13%) with a 1% chance to be a
  1/1 chase card worth 10×. Parallels (Refractor 8% down to Red /5 at
  0.2%), rookies, and autographs (3% sports / 1.5% other) roll on top.
  These odds are shown on the Pack Shop screen ("Pack odds &
  economy"), not just here.
- **Duplicates:** kept. Sell raw, grade and slab, auction, or hold for
  set completion. Nothing is auto-discarded or converted.
- **Monetization:** none. No in-app purchases, no paid currency, no
  ads. Cash cannot be bought, so pack odds carry no real-money risk.
  If that ever changes, this section and the in-game disclosure must
  be rewritten first.

## Save states (tested in the self-test)

`index.html?autotest=1` now covers all three explicitly:

1. **Fresh player** — first fixture ($75) affordable on the $500
   start, no star bankable, first pack affordable.
2. **Preserved pre-tune save** — `migrateIdleSave()` keeps every
   fixture and star earned under the old economy (nothing revoked,
   nothing wiped); the new curve only prices stars not yet banked.
   Corrupt/negative values clamp to zero. A migrated save with no
   fixtures and less cash than the first fixture is topped up to the
   $500 starting cash so nobody is walled off.
3. **Return after the 4h offline cap** — offline award is 50% of the
   floor rate for at most 4 hours (2h at $10/s = $36,000 uncapped;
   20h away = $72,000 capped). The welcome-back panel states the cap.

## Touch targets

All buttons are at least 48px tall; repeated primary actions
(generator Buy, Vault Reset, welcome-back Collect) are 52px. The
layout uses `viewport-fit=cover` with safe-area insets. Portrait
thumb reach, text scaling, and one-handed use still need the phone
playtest below — CSS alone does not prove them.

## Android phone playtest — STILL PENDING (Mike, on device)

This is the one item code cannot close. Before any further number
changes, run one fresh-save session on the phone and record:

- [ ] Time to first fixture, first milestone (10 owned), first pack,
      first Slab Star
- [ ] Every wait over 60 seconds with no meaningful purchase available
- [ ] Every missed or awkward tap (which button, portrait reach?)
- [ ] Text scaling at the phone's system font size; safe areas
      (notch / gesture bar) in portrait
- [ ] One-handed play: can the Buy buttons be hit repeatedly with one
      thumb?
- [ ] Does the first screen read as "graded trading cards" cold?
- [ ] Return after 4+ hours away: does the welcome-back amount feel
      fair, and did it skip a milestone you wanted to play through?

Until those boxes are checked on a real device, pacing is
sim-validated only — not human-validated.
