# AI coding-agent build record — 嘉陵江夜钓 (Jialing Night Fishing)

Game built with an AI coding agent (Muse) for the make.fun bounty
"Make the best fishing game" (2026-12-13 20:00 – 2026-12-14 20:00 CST).

## Build summary
- Single-file canvas game `game/index.html`: night bank of the Jialing River,
  Chongqing; cast-power bar, bite timing, tension-meter reel fight, 8 local
  fish species with codex, sell/upgrade shop, night log and day settlement.
- Keyboard + mouse, offline, zero network requests, no libraries.
- `main.ts` (Node 22) copies `game/` + `screenshots/` to the output dir and
  writes `dossier.json` via `buildDossier` from `vendor/makefun-game.ts`
  (competition kit, copied unchanged).
- 4 real screenshots captured from preset game states (`?shot=1..4`).
- Verified locally: `MAKEFUN_OUTPUT_DIR=out node main.ts` generates
  `dossier.json`; game play-tested offline in a desktop browser.

## Human direction
The human owner chose the compliant contest route, confirmed submission on
2026-12-14, and owns the GitHub account njr-cheng and the payout wallet.
