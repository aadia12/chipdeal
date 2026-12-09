# ChipDeal

**Play home poker with real cards and no chips.** One person opens ChipDeal on a phone or laptop, and it tracks every player's stack, bets, blinds and pots, then works out who pays whom at the end of the night.

**Try it: [aadia12.github.io/chipdeal](https://aadia12.github.io/chipdeal/)**

![A hand in progress: five players' stacks, the pot, the acting player, and the betting controls](docs/images/game-in-progress.png)

## Features

### No Chips mode

- **Game setup.** Enter players and a buy-in (each player can buy in for a different amount). Blinds can be set automatically from the buy-in.
- **Full betting engine.** Fold, check, call, bet, raise and all-in, with minimum-raise rules, quick bet sizes (½ pot, pot, 2× and 3× the big blind), and the dealer button and blinds moving each hand.
- **Side pots.** All-ins at different stack sizes are split into side pots automatically, each with its own list of eligible players.
- **Run it up to three times.** For an all-in hand, the host can pick a winner for each runout, and every pot is split across runouts correctly, including when a runout winner isn't eligible for a side pot.
- **Mid-game changes.** Rebuys, partial or full cash-outs, adding a player (who joins next hand), and drag-to-reorder seating.
- **Undo and game log.** Every action is logged and can be undone.
- **Settlement.** At the end, ChipDeal shows each player's net result and the payments that square everyone up, matching the biggest loser with the biggest winner to keep the number of payments low. If one person collected all the buy-ins, bank mode lists what the bank pays each player instead.

![The game setup screen: buy-in, blinds, and player list](docs/images/game-setup.png)

### Chip calculator

For groups with a physical chip set: enter the buy-in, number of players, blinds and your chip inventory, and ChipDeal works out how many of each color to hand every player and what stays in the bank for rebuys. It builds each stack from the small chips up, the way a dealer would: enough of each chip to make change for the next one up, then the rest in the biggest useful chips, adding up to the buy-in exactly. It warns when the smallest chip is bigger than the small blind or when starting stacks are unusually shallow or deep. **Copy Link** saves the whole setup in a shareable URL.

## How it's built

- **One self-contained HTML file** with vanilla JavaScript and CSS: no framework, no build step, no dependencies beyond Google Fonts. Open it in any browser and it works.
- **Game state engine.** A single game state object drives the table. Side pots are built by layering each player's contribution into levels at each all-in amount (folded players' chips count toward the pots but never start one), and undo keeps snapshots of the state before each action.
- **Responsive layout** that works on a phone at the table or a laptop.
- **Usage counter.** A small Cloudflare Worker (not in this repo) counts games and hands played. If it's unreachable, the app carries on without it.

## Running it

Open the [live version](https://aadia12.github.io/chipdeal/), or download [`index.html`](index.html) and open it in a browser. There's nothing to install.

## Repository layout

`index.html` is the current version, served by GitHub Pages. The earlier files (`chipdeal (1).html` through `chipdeal_v18 (1).html`) are kept to show how the app grew, from a chip calculator into a full virtual chip tracker.
