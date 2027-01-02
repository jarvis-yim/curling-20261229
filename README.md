[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/jarvis-yim/curling-20261229/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/jarvis-yim/curling-20261229/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

# Button Battle — Championship Curling

A complete championship curling match against the CPU in a single
static HTML file (`game/index.html`, no network, no assets) — arena
crowd, floodlights, animated sweepers, ice spray, commentary ticker
and a full scoreboard, presented like a TV broadcast: a live
**HOUSE CAM** inset magnifying the house, a **momentum meter**,
**slow-motion replays** on big hits, ghost-stone tracers, confetti,
an excitable crowd, and **12 unlockable achievements** (ON THE BUTTON,
DOUBLE TAKEOUT, THE STEAL, BIG END, COMEBACK KID…) with unlock
toasts and an achievement wall on the final screen. Your career,
settings and lifetime stats **persist between visits** (localStorage),
with a settings panel (S: volume, colour-blind ○/△ stone marks,
replay inset, team colour), stone-on-ice rumble and crowd-wash
ambience, drifting floodlight shafts and twinkling ice crystals.

**Championship ladder**: beat three CPU skips with distinct
personalities — 🧱 THE WALL (defender: guards and freezes),
🔨 THE HAMMER (attacker: blasts everything) and 🎯 THE SNIPER
(draws buried on the button) — to lift the trophy. **The ice
changes every end** (fast / curly / heavy, announced on a chip and
the end banner), so weights and curl must be re-read each end. A
looping **replay inset** replays your last stone with its path
trace and rating (V toggles), the final screen charts **every
stone you threw** (distance from the button, % in the house), and
you can pick your **team colour** (C on the title screen). Four ends,
four stones each per end, hammer (last stone) goes to whoever did not
score, tied matches go to an extra end. Pick your CPU: CLUB, PRO or
OLYMPIC (← / → on the title screen).

**Target Challenge** (T on the title screen): six stones against
three obstacle stones on changing ice, zone scoring — button 100,
inner house 60, house 30, guard zone 10, obstacle takeout +25 —
with a grade, per-stone chart and a persistent best score.

## How to play

- **Aim** with the mouse or ↑ / ↓. The dotted line simulates the whole
  throw — curl included — with a ghost stone and a verdict
  (ON THE BUTTON / GUARD ZONE / HOG RISK…) at the predicted rest point.
- **Shot type** with 1–4: DRAW, GUARD, HIT or BLAST. Each sets the
  aim target and marks the sweet-spot band on the power meter.
- **Curl (spin)** with Q / E: the stone bends up or down as it slows,
  just like real ice. The preview updates live.
- **Throw**: hold mouse / SPACE to charge the power meter, release to
  deliver. Guide weights: ~30% guard, ~42% draw to the button,
  ~63% hit-and-stay, 88% blast a stone out of the house.
- **Sweep**: while your stone slides, hold mouse / SPACE to sweep —
  your two sweepers scrub the ice ahead of it. Sweeping cuts friction
  (the stone carries farther) and straightens the curl.
- Every stone you throw is rated (PERFECT / GREAT DRAW / GUARD UP…),
  and the match ends with a grade (S–E), per-end score table and stats.
- Stones that stop before the red **hog line** (without hitting
  anything) are removed. Stones leaving the sides or sliding past the
  back line are out of play.
- **Scoring**: only stones touching the house count. The team with the
  stone closest to the button scores one point for every stone closer
  than the opponent's best. Blank ends score nothing.
- The CPU draws, guards, freezes onto your stones, protects its shot
  rock, sweeps its own light stones, and throws takeouts (or full
  clearing weight) when you sit shot rock.

Keys: H help · P pause · M mute · V replay · R restart · C colour ·
S settings · B colour-blind marks · +/− volume · T challenge ·
X concede (from pause) · ENTER advance.
Touch press/release also charges and throws.

## Run it

Open `game/index.html` in any browser. `node main.ts` builds the
make.fun dossier into `MAKEFUN_OUTPUT_DIR` (or `/output`).

## License

MIT — see `LICENSE`.
