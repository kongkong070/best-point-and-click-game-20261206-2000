# The Lantern Keeper's Last Night

[![make.fun bounty](https://make.fun/badge/best-point-and-click-game-20261206-2000.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000)
[![rank](https://make.fun/badge/best-point-and-click-game-20261206-2000/kongkong070/best-point-and-click-game-20261206-2000/rank.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000)
[![reward](https://make.fun/badge/best-point-and-click-game-20261206-2000/kongkong070/best-point-and-click-game-20261206-2000/reward.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000)

A hand-painted (entirely in code) point-and-click adventure. The lighthouse has
gone dark in a storm, the mail ship is threading the rocks, and Mira — apprentice
keeper, cat owner, professional rug-looker-under — has one night to relight it.

**Keeper's work, in order: oil, trim, light, turn.**

## How to play

Open `game/index.html` in a desktop browser (or serve `game/` with any static
server). No build step, no network, no external assets.

- **Click a hotspot** — Mira walks over and examines or uses it. Hovering shows
  its name.
- **Click an inventory item, then a hotspot** — use the item there (fill the oil
  can at the barrel, unlock the gate, oil / trim / light the lamp, fit the crank).
- **Talk to Nara the cat** — she has dialogue choices, opinions, and a weakness
  for moonflowers.
- **H** = hint, **M** = mute, **1–6** = select inventory item, **Esc** = cancel,
  **←/→** = walk.

## The adventure

Three painted scenes — the keeper's cottage, the cliff path, and the lamp room —
plus a dawn ending. Gather storm matches, an oil can, the brass gate key (under
the blue flowerpot, obviously), wick scissors, and the lens crank; read Grandma's
logbook; mind the order of work, because lighting an untrimmed wick smokes and
dies. Score points for every step, earn a keeper's rank at dawn, and maybe win
Nara's respect with a moonflower.

Everything is drawn with canvas code — the storm, the sea, the ship, the cat —
and every sound (rainy clicks, a match strike, a purr of approval, the win
chime) is synthesised with WebAudio. Deterministic screenshot states live at
`?shot=cottage`, `?shot=cliff`, `?shot=lamp`, and `?shot=end`.

## Layout

- `game/index.html` — the whole game, one static file
- `main.ts` — hands the entry in: copies `game/` + `screenshots/` to the output
  and writes `dossier.json` via the vendored library
- `vendor/makefun-game.ts` — the kit's library, unchanged
- `screenshots/` — real renders of the game

## License

MIT — see `LICENSE`.
