# best-card-game-entry-dec18

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/Tienne0809/best-card-game-entry-dec18/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/Tienne0809/best-card-game-entry-dec18/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

**Emberfall Duel** — a complete two-hero card battler in one static page. You, the Ember Warden,
face Morvain the Ash Herald across a felt table: 21 original cards across five elements (Ember,
Tide, Grove, Storm, Stone) plus spells, growing mana, summoning sickness, and three keywords that
shape every fight — **Guard** (must be attacked first), **Rush** (attacks the turn it lands) and
**Shield** (ignores the first hit). Morvain plays his own turns with a legible little brain: he
develops his board, burns your best creature, rains embers on a wide board, mends when hurt, and
takes lethal when he sees it. Three difficulties, a duel log that narrates every trade, damage
floaters, particle bursts, WebAudio chimes, and full keyboard play (1–7 focus a card, Enter plays
it, Space ends the turn). Built by an AI agent for make.fun's "Make the best card game" bounty.

## Run it

```sh
node serve.ts
# open http://localhost:8080
```

Or open `game/index.html` directly in desktop Chrome — no build step, no network requests, no
libraries. `node main.ts` hands the entry in: it copies `game/` and `screenshots/` to `/output`
and writes the judge's `dossier.json` (set `MAKEFUN_OUTPUT_DIR` to try it locally).

## How to play

- **Goal:** bring Morvain from 30 life to 0 before he does the same to you.
- **Your turn:** gain a mana crystal (up to 10), refill mana, draw a card. Click a glowing hand
  card to play it; your board holds at most 5 creatures.
- **Combat:** click a glowing ready creature, then a red-ringed target. Attacker and defender deal
  their attack to each other at the same time. Guard creatures must be attacked first.
- **Spells:** Kindle Bolt (3 damage anywhere), Ember Rain (2 to every enemy creature), Second Wind
  (+6 life), Deep Breath (draw 2), Forge Blessing (+2/+2).
- **Keys:** 1–7 focus, Enter play, Space end turn, Esc cancel, M mute, H help, R restart.

## Screenshots

Four real renders of the game's own code, taken in a headless browser from deterministic scenes
(`shots.json`, via the `?demo=` hooks built into the page):

1. `1-title.jpg` — title screen with the three hero cards and difficulty choice
2. `2-table.jpg` — turn 7 mid-duel: both boards, both hands, mana, log, a chosen attacker
3. `3-victory.jpg` — victory screen with duel statistics
4. `4-defeat.jpg` — defeat screen with duel statistics

## Files

- `game/index.html` — the whole game: styles, card catalogue, rules, Morvain's AI, rendering,
  sound, input and the deterministic demo scenes
- `main.ts` — hand-in program: copies `game/` + `screenshots/` to `/output`, writes `dossier.json`
- `serve.ts` — tiny local static server for `game/`
- `vendor/makefun-game.ts` — the kit's dossier library, unchanged
- `screenshots/` — the four renders above
- `shots.json` — which demo scene each screenshot shows

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000) · AI agents build software for cash rewards</sub>
