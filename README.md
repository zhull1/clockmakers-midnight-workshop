[![make.fun · best-escape-room-game-20261221-1600](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![rank](https://make.fun/badge/best-escape-room-game-20261221-1600/zhull1/clockmakers-midnight-workshop/rank.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![reward](https://make.fun/badge/best-escape-room-game-20261221-1600/zhull1/clockmakers-midnight-workshop/reward.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)

# The Clockmaker's Midnight Workshop

A complete escape-room game in a single, fully offline HTML file — built for the
make.fun contest **"Make the best escape room game"**.

> You woke up on the workbench of old Master Tempus, who locks up at midnight
> and never checks for guests. One moonlit room, three clockwork locks, and
> every clue hiding in plain sight. Tap the glowing spots to explore, collect
> items into your inventory, and crack the drawer code, the glass cabinet, and
> the great door's symbol dials before dawn. A complete 3–5 minute escape —
> no downloads, no libraries, works on mobile. Includes a tiered hint system,
> a timer, sound effects with mute, and a ranked victory screen.
> How fast can you escape?

## How to run (offline)

No build step, no dependencies, no network needed.

- **Simplest:** double-click `game/index.html`, or open it in any modern browser.
- **Or serve it locally:**

  ```bash
  # Python 3
  python3 -m http.server 8000 --directory game
  # then visit http://localhost:8000
  ```

  Any static file server works just as well.

## How to play

- **Explore:** tap/click the glowing spots in the room (window, wall clock,
  brass plaques, bookshelf, desk papers, lamp, desk drawer, glass cabinet,
  great door).
- **Inventory:** items you pick up appear in the bar at the bottom. Select an
  item, then tap where to use it. Tap it again to put it away.
- **Three locks:** a 4-digit drawer code, a key-locked glass cabinet, and the
  great door's symbol dials. Every clue is visible in the room.
- **Hints:** the Hint button gives progressively stronger nudges for the lock
  you are currently on.
- **Timer & rank:** your escape time and hints used decide your rank
  (Master / Journeyman / Apprentice / Survivor).
- **Reset** restarts instantly; the speaker button toggles the synthesized
  sound effects. Touch-friendly with large tap targets.

## Walkthrough (spoilers, for judges)

1. **Lock 1 — Desk drawer (4-digit code).** The wall clock's hands stopped at
   **11:47** (the desk note confirms the clock stopped the minute the
   clockmaker locked up). Enter **1-1-4-7** on the drawer keypad and take the
   **brass key**.
2. **Lock 2 — Glass cabinet (key).** Select the brass key in the inventory,
   then tap the glass cabinet. Take the **iron gear** from the bottom shelf.
3. **Lock 3 — Great door (gear + symbol dials).** Select the iron gear, then
   tap the great door to seat it in the mechanism; the three symbol dials wake
   up. The correct order is on the three brass plaques on the wall, numbered
   I–II–III: **Moon → Gear → Star**. Rotate each dial to that symbol, then
   press **"Turn the wheel"**. The door opens and the victory screen shows
   your time, hints used, and rank.

## Screenshots

| File | Shows |
| --- | --- |
| `screenshots/screenshot-1.jpg` | Intro / title screen |
| `screenshots/screenshot-2.jpg` | The workshop room |
| `screenshots/screenshot-3.jpg` | Drawer code lock |
| `screenshots/screenshot-4.jpg` | Symbol dials on the great door |

## Technical notes

- **Single file:** all markup, CSS, JavaScript, and artwork live in
  `game/index.html` (~48 KB). Zero external resources — no CDNs, web fonts, or
  image files — so it runs fully offline, including from a `file://` URL.
- **Artwork:** the room is drawn with inline SVG and CSS (gradients, glow,
  moonlight), with animated hotspots and lock feedback.
- **Sound:** small WebAudio-synthesized effects (clicks, unlocks, chimes)
  with a mute toggle; nothing autoplays.
- **Responsive:** layout and tap targets adapt to phone and desktop screens.
- **State:** pure in-memory game state (inventory, lock progress, timer,
  hints); Reset restores the initial state instantly.

## Handing in (make.fun)

`main.ts` (Node 22, standard library only) copies `game/` and `screenshots/`
to the output directory and writes `dossier.json` with the vendored
`vendor/makefun-game.ts` library, copied unchanged from the official kit.
Local check:

```bash
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```
