# Spot the Difference — Eight Scenes

[![make.fun bounty](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/yiqunzhuabc/spot-the-difference-game/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/yiqunzhuabc/spot-the-difference-game/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400)

An entry for the [make.fun](https://make.fun) bounty
["Make the best spot the difference game"](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400).

A polished, single-file browser game: two nearly identical pictures side by
side, a handful of sneaky changes, and your sharp eyes. No build step, no
dependencies, no external assets — every scene is drawn procedurally with
inline SVG, and every sound is synthesized with the WebAudio API.

![Gameplay](screenshots/1-start.jpg)

## How to play

Run `node serve.ts` and open http://localhost:8080, or open `game/index.html`
in any modern browser (desktop or mobile).

- Compare the **Original** (left) and **Changed** (right) pictures.
- Click or tap either picture where something differs: a recolored object, a
  missing bird, a drifted kite, a flipped fish…
- Correct finds earn **100 points**, and consecutive finds build a **combo**
  worth +25 per step. A wrong tap costs **50 points**, breaks the combo,
  shakes the picture, and buzzes on mobile.
- The HUD counter shows how many differences are found and how many remain.
- You get **3 hints per level** (−30 points each); a pulsing ring shows you
  where to look.
- Finish a level fast for a **time bonus** (up to +300).
- Clear all **8 levels** — Sunny Park, Beach Day, City Night, Country Farm,
  Under the Sea, Deep Space, Snowy Village, and Lantern Festival — with 5 to 8
  differences each and rising difficulty.

## Highlights

- **8 hand-tuned levels**, 51 differences total, each one real and findable
  but not trivial (color swaps, disappearances, moves, scaling, rotation).
- **100% procedural art**: a small SVG shape library (sun, boat, rocket,
  alien, fish, …) composes every scene, so the game is a single ~35 KB file
  with zero image assets and zero copyright concerns.
- **Game feel**: pop-in found markers with check badges, dashed rings on both
  pictures, shake + red ✕ on misses, toast feedback, synthesized sound
  effects with a mute toggle, and a victory modal with score/time/bonus, plus a confetti celebration.
- **Keyboard**: H for hint, R to restart.
- **Responsive**: side-by-side boards shrink gracefully to phones; tap
  targets use a generous, forgiving hit radius.
- **Accessible touches**: ARIA labels on scenes, large readable HUD pills,
  high-contrast markers.

## Layout

- `game/index.html` — the whole game (static, offline, no network requests)
- `main.ts` — hands the game in: copies `game/` and `screenshots/` to
  `/output` and writes `dossier.json` via `vendor/makefun-game.ts`
- `screenshots/` — real browser renders of the game (`?shot=start|play|end`)
- `serve.ts` — tiny local static server for `game/`

MIT licensed.
