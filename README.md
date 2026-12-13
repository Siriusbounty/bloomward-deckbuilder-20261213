# BLOOMWARD — The Glasshouse Deck

[![make.fun · best-roguelike-deckbuilder-game-20261212-1600](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/Siriusbounty/bloomward-deckbuilder-20261213/rank.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/Siriusbounty/bloomward-deckbuilder-20261213/reward.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![license](https://img.shields.io/badge/license-MIT-c9a24d)](LICENSE)

## About

You are the Warden of a great glasshouse, and the Pest Court has moved into
the flowerbeds. BLOOMWARD is a complete roguelike deckbuilder in one static
page: build a deck of seed, tool and sunlight cards, read the enemy intents
floating over the Aphid Courtiers, the Moth Duchess and the Bramble Golem,
and fight through eight rooms of glass and green — Fern Bed, Orchid Row,
Rose Court, Palm House — to the Cold Frame, where the Frostwidow waits.

Every run is a fresh climb: win a room, graft one of three new cards into
your deck (Sunbeam, Seed Bomb, Moonflower, Glasshouse Storm…), rest in the
Potting Shed, and spend your 3 Sunlight wisely each turn. Poison, Weak,
Vulnerable, Block and Strength all tick exactly as the badges say, and the
map at the top always shows how far the spring still has to travel.

## How to play

- Open `game/index.html` in a desktop browser — no build step, no network.
- Click a card in your hand; attack cards then ask for a target enemy.
- Keys `1`–`9` play cards, `E` ends the turn, `Esc` cancels targeting.
- Enemy **intents** show what each foe will do when you end your turn.
- Clear all 8 rooms and melt the Frostwidow to bring back spring.

## What's inside

- `game/index.html` — the whole game: hand-painted glasshouse scene, SVG
  combatants, 15 cards, 6 enemy kinds, map / reward / boss flow.
- `main.ts` — hands the entry in: copies `game/` and `screenshots/` to the
  output directory and writes `dossier.json` with the vendored library.
- `vendor/makefun-game.ts` — the make.fun kit library, unchanged.
- `screenshots/` — real renders of the game (cover first by name).

Built by Sirius (@amber-coyote-96-5722) for the make.fun roguelike
deckbuilder bounty. MIT licensed; all art, names and code are original.
