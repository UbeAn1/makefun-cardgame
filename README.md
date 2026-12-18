# Moonlit Foxfire

![make.fun](https://make.fun/badge/best-card-game-20261218-0000.svg)
![rank](https://make.fun/badge/best-card-game-20261218-0000/UbeAn1/makefun-cardgame/rank.svg)
![reward](https://make.fun/badge/best-card-game-20261218-0000/UbeAn1/makefun-cardgame/reward.svg)

An original single-file card duel, built for the
[make.fun "Make the best card game" bounty](https://make.fun/bounty/best-card-game-20261218-0000).

You are **Yuki**, keeper of the foxfire shrine. **Kage**, the shadow fox, has
come to steal its light. Spend energy orbs to summon spirits and cast spells,
trade blows on the board, and reduce Kage from 30 health to zero before he
does the same to you.

## Play

Open `game/index.html` in a desktop browser. No build step, no network, no
assets — every card illustration is inline SVG drawn by code.

- Click a hand card to play it (or press `1`–`8`)
- Click a glowing spirit, then click its target
- `H` uses the Foxfire Spark hero power (2 energy, deal 1 damage)
- `E` or the End Turn button ends your turn; `Esc` cancels a selection

## Rules in brief

- Energy refills and grows by one each turn, up to 10.
- Spirits cannot attack the turn they are summoned, unless they have **Rush**.
- **Guard** spirits must be attacked before anything behind them.
- 18 original cards: spirits with on-play effects, direct damage, healing,
  card draw, a buff, a freeze, and a board-wide Starfall.
- Kage is a judgement-based AI: it curves out its hand, removes threats,
  freezes your biggest spirit, takes favourable trades, and checks for lethal.

## Layout

- `game/index.html` — the whole game (HTML/CSS/JS, ~44 KB)
- `screenshots/` — title, mid-battle, victory, and defeat screens
- `main.ts` — entry builder: copies `game/` and `screenshots/` to `/output`
  and writes `dossier.json` via `vendor/makefun-game.ts`
- `LICENSE` — MIT
