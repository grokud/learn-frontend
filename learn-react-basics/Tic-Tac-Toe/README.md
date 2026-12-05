# Tic-Tac-Toe

A small, interactive **Tic-Tac-Toe** game built with **React** and **Vite**. It is a learning project that follows the classic React tutorial pattern: a 3×3 board, winner detection, and a move history that lets you "time travel" back to any previous turn.

## Features

- **Playable 3×3 board** — two players take turns placing `X` and `O`.
- **Automatic winner detection** — the game checks all eight winning lines after every move and announces the winner.
- **Move history / time travel** — every move is recorded, and you can jump back to any earlier state of the board and continue playing from there.
- **Input validation** — occupied squares and moves made after a win are ignored.
- **Fast development** — Vite provides instant startup and hot module replacement (HMR).
- **Linting ready** — ESLint is configured with the recommended React, Hooks, and React Refresh rules.

## Tech Stack

| Tool                                                                | Purpose                                            |
| ------------------------------------------------------------------- | -------------------------------------------------- |
| [React 19](https://react.dev/)                                      | UI library for building the interactive components |
| [Vite 8](https://vite.dev/)                                         | Dev server and build tool                          |
| [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react) | React support for Vite (JSX + Fast Refresh)        |
| [ESLint 10](https://eslint.org/)                                    | Static analysis and code quality checks            |

## Prerequisites

- [Node.js](https://nodejs.org/) — version 20.19+ or 22.12+ (required by Vite 8)
- npm (ships with Node.js)

You can verify your setup with:

```bash
node --version
npm --version
```

## Getting Started

### 1. Install dependencies

```bash
npm install
```

### 2. Start the development server

```bash
npm run dev
```

Vite prints a local URL (usually **http://localhost:5173**) — open it in your browser to play the game. Edits to the source files are reflected instantly thanks to hot module replacement.

### 3. Build for production

```bash
npm run build
```

The optimized, minified output is written to the `dist/` folder, ready to be deployed to any static host.

### 4. Preview the production build locally

```bash
npm run preview
```

This serves the contents of `dist/` so you can verify the production build before deploying.

## Available Scripts

| Script            | Command        | Description                                                |
| ----------------- | -------------- | ---------------------------------------------------------- |
| `npm run dev`     | `vite`         | Starts the development server with HMR.                    |
| `npm run build`   | `vite build`   | Creates a production build in `dist/`.                     |
| `npm run preview` | `vite preview` | Serves the production build locally.                       |
| `npm run lint`    | `eslint .`     | Lints all JavaScript/JSX files using the configured rules. |

## How to Play

1. The game starts with **X** going first. The status line tells you whose turn it is.
2. Click any empty square to place your mark. Players alternate between `X` and `O`.
3. The first player to get **three of their marks in a row** — horizontally, vertically, or diagonally — wins, and the status line announces the winner.
4. If all nine squares are filled with no winner, the game is a draw.
5. Use the **move history** list on the right (e.g. "Go to move #3") to jump back to any earlier board state. Picking a square from that point starts a new timeline from there.

## Project Structure

```
Tic-Tac-Toe/
├── public/
│   ├── favicon.svg          # Browser tab icon
│   └── icons.svg            # Additional icon assets
├── src/
│   ├── component/
│   │   ├── header.jsx       # Optional header component
│   │   └── footer.jsx       # Optional footer component
│   ├── vite-starter/        # Leftover example files from the Vite template
│   ├── assets/              # Image assets (React and Vite logos, hero image)
│   ├── App.jsx              # Game logic and all game components
│   ├── index.css            # Global styles and board/game layout
│   └── main.jsx             # Application entry point; mounts React into #root
├── .gitignore
├── eslint.config.js         # ESLint flat configuration
├── index.html               # HTML shell and mount point
├── package.json             # Dependencies and npm scripts
├── vite.config.js           # Vite configuration (React plugin)
└── README.md                # This guide
```

## How It Works

All of the game logic lives in `src/App.jsx` and is split into three components plus a helper function:

- **`Square`** — a single button representing one cell of the board. It renders either `"X"`, `"O"`, or nothing and calls `onSquareClick` when pressed.
- **`Board`** — renders nine `Square` components in three rows, shows the current status (winner or next player), and handles clicks. It ignores clicks on filled squares or after the game has been won.
- **`Game`** (the default export) — the top-level component that owns the state:
  - `history` is an array of board snapshots; each snapshot is an array of nine values (`null`, `"X"`, or `"O"`).
  - `currentMove` is the index of the snapshot currently being viewed.
  - `xIsNext` is derived from `currentMove`: X plays on even moves, O on odd moves.
  - `handlePlay` appends a new snapshot to the history (dropping any "future" moves if you jumped back in time).
  - `jumpTo` changes `currentMove`, enabling the time-travel feature.
- **`calculateWinner(squares)`** — checks the eight possible winning combinations (3 rows, 3 columns, 2 diagonals) and returns the winning mark, or `null` if there is no winner yet.

The entry point `src/main.jsx` mounts `Game` into the `#root` element in `index.html` using `createRoot`, wrapped in React's `StrictMode` for development-time checks.

## Learning Goals

This project is a hands-on introduction to core React concepts:

- **Components and props** — composing a UI from `Square` → `Board` → `Game`.
- **State and immutability** — using `useState` and copying arrays (`slice()` / spread) instead of mutating them.
- **Unidirectional data flow** — state lives in `Game` and flows down through props; events flow back up via callbacks.
- **Derived state** — computing `xIsNext`, `currentSquares`, and `status` from existing state rather than storing them separately.
- **Lists and keys** — rendering the move history with `<li key={move}>`.

A great next step is to extend the project: highlight the winning squares, show move coordinates like `(row, col)`, add a draw message, or build an AI opponent.

## License

This project is provided for learning and personal use. Feel free to experiment, modify, and build on it.
