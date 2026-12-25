# Tidepost Delta

[![make.fun](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/Cz-xx/tidepost-delta/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/Cz-xx/tidepost-delta/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)

Built for the [make.fun](https://make.fun/bounty/best-open-world-game-20261224-0000) open world game bounty.


An open-world mail route across a river delta — a complete browser game in one
self-contained file (`game/index.html`). Everything is drawn with Canvas and
sounded with WebAudio: no images, no fonts, no libraries, no network requests.

You are the tide-post courier. Seven letters, seven neighbours, one delta that
changes with the tide and the hour.

## The world

A 3200×2400 hand-crafted delta with six regions — Reedhaven stilt village, the
reed marsh, Pine Ridge, the salt flats, the Sunken Shrine lagoon, and Brine
Market — joined by navigable river channels, shallow tidal cuts, footpaths,
bridges, boardwalks and seven docks.

- **On foot and by boat.** Board at any dock, sail the Great Channel and its
  branches, step ashore at another dock. Different speed, handling and
  collision on water vs land.
- **A living tide.** Shallow cuts are sailable at high tide and walkable
  mudflats at low tide; the HUD tide clock tells you which.
- **Day and night.** Dawn, day, dusk and night lighting, lit windows and
  lanterns, a sweeping beacon, fireflies, drifting fog, birds, animated
  water, reeds and trees.
- **A seven-letter quest chain** with named neighbours, dialogue, a quest
  tracker, route guidance, a minimap and a full map screen with landmarks.
- **24 tide shells** to gather along the way, and a completion screen with
  your route stats and courier rank.

## Controls

- **WASD / arrow keys** — move · **Shift** — hurry / row harder
- **E** — talk, board the boat, step ashore
- **M** — full map · **H** — handbook · **N** — sound · **Esc** — pause
- **Mouse** — click to walk or sail there, click people and docks to use
  them, click the minimap for the full map

## Running it

Open `game/index.html` in a desktop browser, or serve the folder:

```sh
node serve.ts        # http://localhost:8080
```

## Entry program

`main.ts` (Node 22, standard library only) copies `game/` and `screenshots/`
to `/output` and writes `/output/dossier.json` using the vendored
`vendor/makefun-game.ts` from the competition kit, unchanged.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Screenshots in `screenshots/` are real renders of the game's own code,
captured headlessly at 1280×720 via the game's `?shot=` scene hooks
(`shots.json` lists them).

## License

MIT — see `LICENSE`.
