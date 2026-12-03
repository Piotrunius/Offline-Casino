# Offline Casino

> [!CAUTION]
> **Archived / Unmaintained:** Offline Casino is no longer actively maintained. The static build remains hosted at [casino.piotrunius.dev](https://casino.piotrunius.dev/) as a reference.

Offline Casino is a client-side collection of 18 casino and arcade games built with React, TypeScript, Vite, and Tailwind CSS. All gameplay uses virtual currency stored locally in the browser with no registration or real-money transactions.

## Features

- Includes 18 playable games across card, dice, crash, and instant-win categories.
- Runs completely client-side with offline PWA caching (`vite-plugin-pwa`) and `localStorage` persistence for balance, history, and statistics.
- Supports progress export/import, synthesized Web Audio sound effects, and responsive dark-theme layouts.

## Games

| Game | Category | Description |
| :--- | :--- | :--- |
| Blackjack | Cards | Beat the dealer by reaching closer to 21 without busting |
| Baccarat | Cards | Bet on player, banker, or tie |
| Dragon Tiger | Cards | Predict whether Dragon or Tiger draws the higher card |
| 3 Card Poker | Cards | Beat the dealer with a three-card poker hand |
| Video Poker | Cards | Hold and draw cards to form winning poker hands |
| War | Cards | Classic high-card head-to-head comparison |
| HiLo | Cards | Predict whether the next card is higher or lower |
| Dice | Dice / Number | Roll over or under a configurable target threshold |
| Sicbo | Dice / Number | Bet on three-dice roll combinations |
| Keno | Dice / Number | Pick numbers and match the automated draw |
| Limbo | Multiplier | Target a custom multiplier threshold |
| Crash | Multiplier | Cash out before the rising multiplier crashes |
| Mines | Grid | Uncover safe tiles while avoiding hidden mines |
| Tower | Grid | Climb levels without hitting trap tiles |
| Coin Flip | Instant | Classic 50/50 heads or tails wager |
| Slots | Instant | Spin reels for matching symbol combinations |
| Scratch Cards | Instant | Reveal hidden tiles for instant multiplier payouts |
| Tic Tac Toe | Arcade | Classic 3x3 board against virtual stakes |

## Requirements

- Node.js 18+
- npm

## Local development

```bash
git clone https://github.com/Piotrunius/Offline-Casino.git
cd Offline-Casino
npm install
npm run dev
```

Build the production bundle and run tests:

```bash
npm run build
npm run test
```

## Tech stack

- **React 18** and **TypeScript** — UI components and game logic
- **Vite** and **vite-plugin-pwa** — bundling and offline service worker generation
- **Tailwind CSS** and **Framer Motion** — styling and animations
- **Vitest** — unit tests

## Disclaimer

> [!NOTE]
> This is a **free virtual-currency simulation** created solely for entertainment and educational purposes. No real money is accepted, wagered, or paid out. If you or someone you know is experiencing gambling-related harm, support is available via [BeGambleAware.org](https://www.begambleaware.org/) or GamCare (`0808 8020 133`).

## License

Offline Casino was created by [@Piotrunius](https://github.com/Piotrunius) and released under the [MIT License](LICENSE).
