# Aurora Curling — Championship on Ice

An original, complete curling game in a **single HTML file**. No build step,
no dependencies, no network requests — open `index.html` in any modern
desktop browser and play, fully offline.

## How to play

You (red stones) face the Aurora AI (blue stones) over **3 ends**, with
**4 stones per player per end**. The first thrower alternates each end.

1. **Aim** — move the mouse; a dotted preview line shows the stone's path,
   including curl, with a dashed marker at the predicted resting spot.
2. **Throw** — hold the mouse button (or `Space`) to charge the power meter,
   release to deliver. The meter ping-pongs, so timing matters.
3. **Curl** — set spin with the slider or `A` / `D` keys. Spin bends the
   stone sideways, more strongly as it slows — bend around guards or
   curl into the house.
4. **Sweep** — hold `S` or the Sweep button while your stone slides to
   reduce friction, stretching it farther and straighter.
5. **Score** — after all 8 stones, only the team with the stone closest to
   the button scores: 1 point for every stone closer than the opponent's
   best. Blank ends score nothing. Highest total after 3 ends wins the cup.

Strategy works like real curling: draw to the button, guard your counting
stones, and take out the opponent's best stone with a heavier hit.

## Features

- Real-time physics: ice friction, spin-induced curl that grows as the stone
  decelerates, elastic stone–stone collisions with energy loss, side-wall
  rebounds, stones knocked out of the sheet are removed.
- AI opponent that reads the house: draws to the button, or plays a takeout
  on your best stone, with human-like aim/weight errors and curl compensation.
- Live scoreboard with end-by-end results, stones-remaining pips, turn
  indicator, power meter, spin control, end/match banners, restart.
- Hand-drawn ice: pebbled texture, skate scratches, hog lines, full house
  rings, glossy granite stones with rotating handles, collision sparks and
  screen shake, synthesized WebAudio clicks (mutable).
- Responsive layout; pointer + keyboard controls; touch works too.

## Tech

Pure HTML5 Canvas + vanilla JavaScript + CSS in one file (~30 KB).
Fixed-substep physics integration (4 substeps/frame) for stable collisions.
No external assets, fonts, or libraries — the aurora backdrop, ice, and
stones are all drawn with CSS gradients and Canvas.

## Run

```
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

Or serve the folder with any static file server.
