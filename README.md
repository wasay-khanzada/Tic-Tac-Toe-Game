# ❌⭕ Tic Tac Toe

**The classic game, reimagined — two-player, glowing neon UI, animated win line, and a persistent scoreboard.**

A polished take on Tic Tac Toe: automatic win/draw detection, a smooth animated line drawn precisely through the winning cells, and scores that carry over between rounds (and browser sessions).

<p>
  <img alt="No dependencies" src="https://img.shields.io/badge/dependencies-none-brightgreen">
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-blue">
  <img alt="Client-side only" src="https://img.shields.io/badge/runs-100%25%20client--side-3fa9f5">
</p>

---

## ✨ Features

- **Two-player, turn-based gameplay** — Player X and Player O alternate turns on a classic 3×3 grid.
- **Automatic win / draw detection** — checks all 8 winning combinations (rows, columns, diagonals) after every move, and detects a full-board draw.
- **Animated win line** — on a win, a glowing gradient line is drawn geometrically between the exact on-screen positions of the first and last winning cells (correctly angled for rows, columns, *and* diagonals), and re-aligns automatically if the window is resized.
- **Persistent scoreboard** — wins for Player X, wins for Player O, and draws are tallied and saved to `localStorage`, so your score survives a page refresh.
- **Instant restart** — the **Restart Round** button resets the board immediately while keeping the running scoreboard intact.
- **Live turn indicator** — a status line always shows whose turn it is, or announces the winner / draw, color-coded to match each player.
- **Neon dual-tone design** — a dark panel UI with blue (X) and red (O) glow accents, built with Bebas Neue and Manrope.
- **Fully responsive** — the layout collapses from a two-column feature/board view to a single column on smaller screens.
- **Accessible controls** — board cells are real `<button>` elements with descriptive `aria-label`s.
- **No backend, no build step** — plain HTML/CSS/JS; the only persistence is your own browser's local storage.

## 🖥️ Preview

<p align="center">
  <img src="screenshots/win-state.png" alt="Tic Tac Toe showing Player X winning with an animated diagonal win line and scoreboard" width="700">
</p>

## 🚀 Getting Started

This is a single self-contained web page — no build step, no package installation.

### Option 1: Open directly
```bash
git clone https://github.com/wasay-khanzada/Tic-Tac-Toe-Game.git
cd Tic-Tac-Toe-Game
open index.html   # macOS
# or just double-click index.html on Windows/Linux
```

### Option 2: Serve locally
```bash
npx serve .
# or
python3 -m http.server 8000
```
Then visit `http://localhost:PORT`.

### Option 3: GitHub Pages
Enable GitHub Pages on the `main` branch (root) in the repository settings for a live, shareable link.

## 📝 Usage

1. Player X goes first — click any empty cell to place a mark.
2. Players alternate turns until someone gets three in a row, or the board fills up.
3. On a win, the winning cells highlight and an animated line is drawn through them; the scoreboard updates automatically.
4. Click **Restart Round** to clear the board and play again — your scoreboard total is preserved.

## 🛠️ Tech Stack

- HTML5 & CSS3 (no frameworks) — Bebas Neue (display) and Manrope (body) via Google Fonts
- Vanilla JavaScript (no libraries) — win detection, geometric win-line rendering via `getBoundingClientRect()`, and `localStorage` for score persistence
- No external APIs, no build tools

## 📁 Project Structure

```
Tic-Tac-Toe-Game/
├── index.html   # markup and structure
├── style.css    # neon design system and layout
└── script.js    # game state, win detection, win-line drawing, scoring
```

## 🤝 Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on how to get started.

## 📜 License

This project is licensed under the [MIT License](LICENSE).

## 🙋 Author

**Abdul Wasay Khan**
[Portfolio](https://abdul-wasay-khan-portfolio.netlify.app) · [GitHub](https://github.com/wasay-khanzada)

---

If you find this game fun, consider giving the repo a ⭐ — it helps others find it too.
