# Contributing to Tic Tac Toe

Thanks for your interest in contributing! 🎉 Whether it's a bug fix, a visual tweak, or a new game mode, contributions of any size are welcome.

## Code of Conduct

Be respectful and constructive. This project welcomes contributors of all experience levels. Disrespectful, discriminatory, or harassing behavior will not be tolerated.

## How Can I Contribute?

### 🐛 Reporting Bugs

Before opening an issue:
- Check the [existing issues](https://github.com/wasay-khanzada/Tic-Tac-Toe-Game/issues) to avoid duplicates.
- Confirm the bug reproduces on the latest version of `index.html`.

Please include:
- A clear, descriptive title.
- Steps to reproduce (the sequence of moves, and window size if it's related to the win-line rendering).
- Expected vs. actual behavior.
- Browser and OS version.
- A screenshot, if relevant.

### 💡 Suggesting Enhancements

Ideas are welcome as GitHub issues. Please include:
- What problem the enhancement solves.
- Why it benefits most players.
- Mockups or references, if you have them.

Some areas that are especially good candidates for contribution:
- A single-player mode with a basic AI opponent.
- A "reset scoreboard" control, separate from restarting the round.
- Sound effects / haptic feedback on move and win.
- Keyboard navigation for the board.

### 🔧 Pull Requests

1. **Fork** the repository and create your branch from `main`:
   ```bash
   git checkout -b feature/short-description
   ```
2. **Keep it dependency-free.** This project intentionally ships as plain `index.html`, `style.css`, and `script.js` with no build tools or libraries. Please discuss any new dependency in an issue first.
3. **Preserve the win-line math.** The win line is drawn using real `getBoundingClientRect()` coordinates so it stays visually accurate at any board size — avoid replacing this with fixed/hardcoded positioning.
4. **Keep score persistence intact.** Scores are stored in `localStorage` under the `tttScores` key; if you change the score data shape, handle migrating or gracefully ignoring old saved data.
5. **Test manually** in at least one Chromium-based browser and one other engine (Firefox or Safari), covering: a row win, a column win, a diagonal win, a draw, and a window resize while a win line is showing.
6. **Update documentation.** If your change affects behavior, update the [README](README.md) and add an entry to [CHANGELOG.md](CHANGELOG.md) under "Unreleased".
7. Submit your pull request with a clear description of the *why* behind the change, and link any related issues.

## Development Setup

No installation required:

```bash
git clone https://github.com/wasay-khanzada/Tic-Tac-Toe-Game.git
cd Tic-Tac-Toe-Game
open index.html
```

For live-reload during development, any static file server works, e.g.:

```bash
npx serve .
```

## Style Guidelines

- Use 2-space indentation, matching the current files.
- Keep functions small and focused (see `getWinningCombo`, `drawWinLine`, and `handleCellClick` as examples).
- Keep UI copy short and punchy, consistent with the existing tone (e.g. "RESTART ROUND", "CLASSIC GAME REIMAGINED").
- Reuse the existing CSS custom properties (`--blue-glow`, `--red-glow`, etc.) rather than hardcoding new colors.

## Questions?

Open a [discussion or issue](https://github.com/wasay-khanzada/Tic-Tac-Toe-Game/issues) — happy to help.
