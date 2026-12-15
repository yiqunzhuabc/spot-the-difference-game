# Spot the Difference — Six Scenes

A polished, single-file browser game: two nearly identical pictures, a handful
of sneaky changes, and your sharp eyes. No build step, no dependencies, no
external assets — every scene is drawn procedurally with inline SVG, and every
sound is synthesized with the WebAudio API.

## How to play

Open `index.html` in any modern browser (desktop or mobile). That's it.

- Compare the **Original** (left) and **Changed** (right) pictures.
- Click or tap either picture where something differs: a recolored object, a
  missing bird, a drifted kite, a flipped fish…
- Correct finds earn **100 points**, and consecutive finds build a **combo**
  worth +25 per step. A wrong tap costs **50 points**, breaks the combo,
  shakes the picture, and buzzes on mobile.
- You get **3 hints per level** (−30 points each); a pulsing ring shows you
  where to look.
- Finish a level fast for a **time bonus** (up to +300).
- Clear all **6 levels** — Sunny Park, Beach Day, City Night, Country Farm,
  Under the Sea, and Deep Space — with 5 to 7 differences each and rising
  difficulty.

## Highlights

- **6 hand-tuned levels**, 36 differences total, each one real and findable
  but not trivial (color swaps, disappearances, moves, scaling, rotation).
- **100% procedural art**: a small SVG shape library (sun, boat, rocket,
  alien, fish, …) composes every scene, so the game is a single ~35 KB file
  with zero image assets and zero copyright concerns.
- **Game feel**: pop-in found markers with check badges, dashed rings on both
  pictures, shake + red ✕ on misses, toast feedback, synthesized sound
  effects with a mute toggle, and a victory modal with score/time/bonus.
- **Responsive**: side-by-side boards shrink gracefully to phones; tap
  targets use a generous, forgiving hit radius.
- **Accessible touches**: ARIA labels on scenes, large readable HUD pills,
  high-contrast markers.

## Tech

Vanilla HTML/CSS/JavaScript in one file. Scenes are data-driven: each level
lists its elements and the diffs applied to the right-hand picture, so adding
a level is just adding data. MIT licensed.
