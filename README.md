# PUMP RUNNER 🏃

An endless runner in the Subway-Surfers style, themed for Crypto Twitter — sprint the endless wooden pier across a golden-hour tropical island, dodge red candles, slide under the FUD, grab $PUMP, run forever. Built as a single self-contained `index.html` (no build step, no deps).

**Setting:** sunset sky with sun + drifting clouds, animated turquoise ocean with sun-glint reflection, passing palm-tree sandbars, and a distant island with a villa on the horizon. Pure decorative scenery — no depiction of, or reference to, anything beyond a generic tropical resort island.

> **On the "exact copy" ask:** this is the *same gameplay genre* (3 lanes, jump/slide/dodge, coins, ramping speed, character select, power-ups) built as an original work you fully own. It does **not** ship Subway Surfers' actual art, characters, name, or logo — those are SYBO's trademarks/copyright, and cloning them is the fastest way to get a token launch taken down.

## Run it
```
npx serve pumprunner -l 4321
# open http://localhost:4321
```

## Controls
- **← →** or swipe — change lane
- **↑ / Space** or swipe up / tap — jump
- **↓** or swipe down — slide (and fast-fall in the air)
- **Esc / P** — pause

## Swapping in real KOLs (the main thing you wanted)
Open `index.html` and edit the `CHARS` array near the top of the `<script>`:

```js
const CHARS = [
  { id:'degen', name:'DEGEN', role:'apes everything', emoji:'🦍', color:'#19e3a0', cost:0 },
  // id     -> unique key (also the localStorage save key, don't reuse)
  // name   -> shown on the card + nothing else, make it the handle
  // role   -> tiny tagline under the name
  // emoji  -> drawn as the character's face in-game
  // color  -> the runner's body/jersey color (hex)
  // cost   -> $PUMP needed to unlock (0 = free starter)
];
```

Each entry is one selectable runner. To use **real headshots** instead of emoji, the cleanest upgrade is: drop `kol-name.png` files in this folder, add an `img` field, and in `drawFace()` / the select-card `.av` swap the emoji draw for an `Image`. Say the word and I'll wire image avatars in.

## Themed obstacles (rename freely in the `OBS` map + `drawObstacle`)
- 🔴 **red candle** — jump over
- 🟢 **green candle** — slide/duck under
- 🚧 **truck** — change lane
- 🚆 **RUG train** — change lane. Renders `pumprunner/rug.png` if present.
- 🧑 **guy1 / guy2** — change-lane blockers that render `pumprunner/guy1.png` / `pumprunner/guy2.png`.

### Putting faces on the obstacles
Faces are set by URL near the top of the script:
```js
const IMG_A = 'https://i.imgur.com/8URKGbH.png';
const IMG_B = 'https://i.imgur.com/....png';   // must be a DIRECT image link, not an album page
loadImage('guy1', IMG_A);
loadImage('guy2', IMG_B);
loadImage('rug',  IMG_A);
```
Use a **direct** image link (`i.imgur.com/xxxx.png`). An album page (`imgur.com/a/xxxx`) is HTML and won't load. If a URL fails, the obstacle falls back to its text label. To add more image obstacles, `loadImage('key','url')` and add an `OBS` entry with `img:'key'`.

## Sound
SFX (coin/jump/slide/crash/power-up) are synthesized live via Web Audio — no audio files. Background music was removed. The menu **sound on/off** toggle gates SFX.

## Difficulty
Scales with distance: speed ramps 25 → 80, and rows get denser (more full blockers + trains) up to ~2200m, after which speed + tighter row spacing keep raising the pressure while staying solvable. Tune in `update()` (speed/`gap`) and `spawnRow()` (the `diff` probabilities).

## Power-ups
🧲 magnet · 2× score · 🛡 shield (eats one crash). Coins ($PUMP) bank across runs and unlock characters.

## Notes
- Saves to `localStorage` under `pr_*` (best score, $PUMP bank, unlocked chars, sound).
- `?test` runs a headless 4000-frame smoke sim that logs to console (handy for CI / quick sanity checks).
- Replace the `CA:` line in the menu with your real token mint before launch.
