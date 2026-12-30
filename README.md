# 🎯 Slingshot Bottle Knockdown

A small browser game built with plain HTML, CSS and JavaScript (Canvas) — no libraries, no build step.

Drag the stone back on the slingshot, aim with the dotted trajectory, and release to knock down all the bottles on the table.

## Levels

| Level | Target | Difficulty |
|-------|--------|------------|
| 1 | 🧴 Plastic bottles | Easy — light, falls with a gentle hit |
| 2 | 🥫 Tin cans | Medium — heavier, needs a stronger pull |
| 3 | 🍾 Glass bottles | Hard — heaviest, weak shots bounce off |

## How to play

1. Open `index.html` in any browser.
2. Drag the stone back (mouse or touch) — the red dots show the flight path.
3. Release to shoot. You get **5 stones per level**.
4. Knock down every bottle to advance. Leftover stones earn a bonus.

## Scoring

- Plastic bottle: 100 points
- Tin can: 200 points
- Glass bottle: 300 points
- Bonus: 50 points per unused stone at level end

## Tech

- Single `index.html` file
- Canvas 2D rendering, simple custom physics (gravity, collision, tipping)
- Works on desktop and mobile (touch drag supported)

Made by [Saim Ahmed](https://github.com/saim007-ops).
