[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/jarvis-yim/curling-20261229/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/jarvis-yim/curling-20261229/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

# Button Battle — Curling

A complete curling match against the CPU in a single static HTML file
(`game/index.html`, no network, no assets). You play RED, the CPU plays
YELLOW. Four ends, four stones each per end, hammer (last stone)
alternates, tied matches go to an extra end.

## How to play

- **Aim** with the mouse or ↑ / ↓. The dotted line previews the throw,
  including the bend from your chosen curl.
- **Curl (spin)** with Q / E: the stone bends up or down as it slows,
  just like real ice. The preview updates live.
- **Throw**: hold mouse / SPACE to charge the power meter, release to
  deliver. Guide weights: ~30% guard, ~42% draw to the button,
  ~62% hit-and-stay, 85%+ blast a stone out of the house.
- **Sweep**: while your stone slides, hold mouse / SPACE to sweep.
  Sweeping cuts friction (the stone carries farther) and straightens
  the curl — rescue a light draw or hold a line.
- Stones that stop before the red **hog line** (without hitting
  anything) are removed. Stones leaving the sides or sliding past the
  back line are out of play.
- **Scoring**: only stones touching the house count. The team with the
  stone closest to the button scores one point for every stone closer
  than the opponent's best. Blank ends score nothing.
- The CPU draws, guards, and throws takeouts when you sit shot rock.

Keys: H help · P pause · M mute · R restart · ENTER advance.
Touch press/release also charges and throws.

## Run it

Open `game/index.html` in any browser. `node main.ts` builds the
make.fun dossier into `MAKEFUN_OUTPUT_DIR` (or `/output`).

## License

MIT — see `LICENSE`.
