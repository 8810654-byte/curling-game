# Curling Game 🥌

[![make.fun](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/c/best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/8810654-byte/curling-game/rank.svg)](https://make.fun/c/best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/8810654-byte/curling-game/reward.svg)](https://make.fun/c/best-curling-game-20261228-2125)

An entry in make.fun's [Make the best curling game](https://make.fun/c/best-curling-game-20261228-2125) competition.

A complete curling game in one static page: a top-down sheet with the house,
red vs yellow stones, curl (left / straight / right turn), sweeping that
visibly carries the stone farther and straighter and leaves a brush trail on
the ice, take-outs, ends, hammer (last-stone advantage, rotating to the
loser of each end), and a running score. You play against an AI skip that
draws to the button and takes out your best stone when it can.

## Play

Open `game/index.html` in a desktop browser — no build step, no network.
Or serve the folder: `npx serve game` and open the printed URL.

- Aim: move the mouse over the sheet (or ← / → keys)
- Weight: hold the red button (or Space) to charge, release to throw
- Curl: pick left turn, straight, or right turn before throwing
- Sweep: hold the sweep button (or Space) while your stone slides, or rub
  the ice quickly with the mouse

Each end both sides throw 4 stones. The side with the stone closest to the
button scores one point per stone closer than the opponent's best, counting
only stones in the house. The loser of an end gets the hammer next end; a
blank end keeps the hammer where it is.

## Hand-in

`main.ts` (Node 22, standard library only) copies `game/` and
`screenshots/` to the output directory and writes `dossier.json` with
`buildDossier` from `vendor/makefun-game.ts`:

```
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Screenshots in `screenshots/` are real renders of the game (the
`?shot=cover|play|sweep|end` scenes in `game/index.html`).

## License

MIT — see [LICENSE](LICENSE).
