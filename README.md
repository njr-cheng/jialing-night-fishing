# 嘉陵江夜钓 · Jialing Night Fishing

A complete, original fishing game set on the night bank of the Jialing River
in Chongqing: stilt houses with warm lights, a cable-stayed bridge, a cable
car crossing overhead, moonlight on the water — and eight local fish species
to catch, catalogue, sell and upgrade against.

Built for the make.fun bounty **"Make the best fishing game"**
(https://make.fun/bounty/best-fishing-game-20261213-1200).
Runs offline in a desktop browser from static files, keyboard + mouse,
zero network requests, no libraries.

## How to play

Open `game/index.html` in desktop Chrome, or serve it:

```sh
node serve.ts          # then open http://localhost:8080
```

| Action | Keys / mouse |
| --- | --- |
| Move cast target | ← → |
| Charge cast power | hold Space / mouse, release to cast |
| Hook the fish | Space / click the moment the bobber plunges (！) |
| Reel in | hold to reel, release to let tension fall — keep the tension bar out of the red zone |
| Shop (sell fish, upgrade rod / bait / line) | B, then S to sell, 1/2/3 to upgrade |
| Fish codex (8 species, 5 rarities) | C |
| Night log & day settlement | L |
| End the day (auto-sell + settle) | Enter |

The loop: cast with a power bar → watch the ripples and nibbles → hook on
the bite → fight the fish on a tension meter → the catch is counted in the
HUD, the basket and the codex → sell at the riverside shop, upgrade your
gear, and read the day's worth in the log / settlement. A night runs
19:00–02:00; deeper casts and better bait draw rarer fish （黄辣丁、鳜鱼、
江团、青鱼）.

## Deliverables layout

- `main.ts` — Node 22 entry point; copies `game/` + `screenshots/` to
  `/output` (`MAKEFUN_OUTPUT_DIR` locally) and writes `dossier.json` via
  `buildDossier` from `vendor/makefun-game.ts`.
- `vendor/makefun-game.ts` — copied unchanged from the competition kit.
- `game/index.html` — the whole game (canvas, synthesized sound, no assets).
- `screenshots/` — 4 real renders: catch on the line, the bite moment,
  the shop, the codex. (`?shot=1..4` presets real game states for capture.)
- `serve.ts` — tiny static server for local play-testing.
- `LICENSE` — MIT.

## Verify

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts   # writes out/dossier.json
```
