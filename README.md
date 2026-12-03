# Rock, Paper, Scissors

[![Live site](https://img.shields.io/badge/Live%20site-2ea44f?style=for-the-badge&logo=vercel&logoColor=white)](https://rock-paper-scissors-master-peach.vercel.app)
[![Code](https://img.shields.io/badge/Code-github-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/dimetuuna/rock-paper-scissors-game)
[![React](https://img.shields.io/badge/React-19-20232A?style=flat-square&logo=react&logoColor=61DAFB)](https://react.dev)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vitejs.dev)
[![Vitest](https://img.shields.io/badge/Vitest-3-6E9F18?style=flat-square&logo=vitest&logoColor=white)](https://vitest.dev)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](./LICENSE)

A responsive implementation of the [Rock, Paper, Scissors challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/rock-paper-scissors-game-pTgwgvgH). Pick a hand, the house picks one, and the score keeps counting across reloads.

![Screenshot of the game board on desktop](screenshots/game.webp)

## Features

- **Three choices** — rock, paper and scissors, each with its own colour and depth treatment.
- **Persistent score** — stored in `localStorage`, so a refresh never resets the round count.
- **Clear results** — the house hand is revealed next to yours together with the outcome.
- **Rules dialog** — built on the native `<dialog>` element and opened with `showModal()`.
- **Keyboard and screen reader support** — every control is a real `<button>`, the outcome is announced through a live region, and focus is always visible.
- **Responsive** — mobile-first layout that scales up to desktop.
- **Unit tested** — the game logic is covered with Vitest.

## Tech stack

- [React 19](https://react.dev) and the built-in hooks API
- [Vite 8](https://vitejs.dev) for the dev server and the build
- [Vitest](https://vitest.dev) for the unit tests
- [oxlint](https://oxc.rs) for linting
- CSS Modules for styling

## Run it locally

Requires Node 20.19+ or 22.12+ (Vite 8).

```bash
npm install
npm run dev      # http://localhost:5173
npm run build    # production build
npm run preview  # serve the build
npm test         # unit tests
npm run lint     # lint
```

## How it is put together

```
src/
├── components/      GameBoard, ChoiceButton, Header, ResultView, RulesModal
├── hooks/           useScore — score state persisted to localStorage
├── lib/             game.js — pure game logic, no React
└── App.jsx          the game state machine
tests/
└── game.test.js     unit tests for the pure logic
```

The rules live in `src/lib/game.js` as plain functions (`getResult`, `applyScore`, `randomChoice`), which keeps them testable without rendering anything.

## Links

- Live site — https://rock-paper-scissors-master-peach.vercel.app
- Challenge — https://www.frontendmentor.io/challenges/rock-paper-scissors-game-pTgwgvgH
- Portfolio — https://dimetuuna.github.io/portfolio


## Related projects

More front-end work by [Pablo Bermejo](https://github.com/dimetuuna):

- [Portfolio](https://github.com/dimetuuna/portfolio) — the bilingual Next.js site that presents this and every other project.
- [Multi-step Form](https://github.com/dimetuuna/multi-step-form) — a four-step subscription flow built with Vite and TypeScript.
- [Interactive Card Details Form](https://github.com/dimetuuna/interactive-card-details-form) — a card form with live preview and per-field validation.


## Author

Built by [Pablo Bermejo](https://github.com/dimetuuna).
