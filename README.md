# Twin Star Curling · 双子星冰壶

A complete, original curling game that plays offline in a desktop browser
from its own files. Four ends against an AI skip on a sheet under a Dianchi
dusk — twin stars overhead, Cangshan on the horizon, gulls crossing the
last light. You are the teal 双子星 team; the AI 蒼山队 wears amber.

## The game

Real curling, top-down: a full sheet seen from above with hack, hog line,
house and back line. Eight stones per team per end, thrown alternately,
hammer (last stone) passing to the team that did not score. Only the team
with the closest stone scores — one point per stone inside every opposing
stone. Stones that stop short of the hog line or slide past the back line
are removed. Tied after four ends? An extra end decides it.

- **Aim** — mouse (or A/D); a dotted preview shows the curling line
- **Spin** — Q / E: the stone bends late as it slows, like real granite
- **Power** — hold mouse/Space and release; ~55% is draw weight,
  80%+ is takeout weight, with markers on the meter
- **Sweep** — wiggle the held mouse or hold S while your stone slides:
  sweeping cuts friction (carries farther), straightens the curl, and
  leaves a visible brush trail on the ice
- **Physics** — friction, speed-dependent curl, elastic stone-on-stone
  collisions, takeouts, guards, draws around guards
- **AI skip** — reads the house and calls draws, guards and takeouts,
  sweeps its own stones; three levels (Club / Pro / Champion, keys 1/2/3)
- **On screen** — end, hammer 🔨, score, stones remaining, end-by-end
  table, live commentary, power/spin/sweep meters
- **Sound** — all synthesised: sliding granite, collision clacks, sweep
  noise, score chimes, optional generative music (N). M mutes.
- **Keys** — H help · P pause · R restart · touch works too, with on-screen
  SPIN buttons and a first-stone coach so the first throw teaches itself
- **Feel** — impact shake and flash on big takeouts, a shot-stone readout
  after every stone ("0.76 m from the button"), confetti on a match win

## Play

Serve `game/` with any static HTTP server (or open the file) and open
`game/index.html` in a desktop browser. No network requests, no external
assets — every pixel and sound is generated in code.

## Layout

- `game/index.html` — the whole game (canvas rendering, physics, AI, audio)
- `main.ts` + `vendor/makefun-game.ts` — the make.fun hand-in
- `screenshots/` — three real renders: title, charging a draw, sweeping

Original idea, art, names and sound. MIT licensed; see `LICENSE`.

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/tongqx2-ui/twin-star-curling/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/tongqx2-ui/twin-star-curling/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
