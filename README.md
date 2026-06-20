# 🎱 Bingo Caller

A clean, browser-based bingo caller for hosting live 75-ball bingo games. Track called numbers, display the last call, and show players the winning pattern — all in a single page with no setup.

We used this for fun while playing a family Bingo in Baguio. Year 2025

**▶️ Live app:** https://hernandezharries08.github.io/bingo-caller/

## Features

- **75-ball board** — full B-I-N-G-O grid (B 1–15, I 16–30, N 31–45, G 46–60, O 61–75). Click a number to mark it called; click again to undo.
- **Last Called display** — large, color-coded readout of the most recent number with its letter.
- **Call history** — running list of every number called, newest first.
- **Live stats** — drawn count and remaining count, always visible.
- **Pattern board** — a 5×5 pattern display (with a free center space) to show players the current winning pattern.
- **80+ pattern presets** — lines, diagonals, X, frame, diamond, every letter, every digit 0–9, stamps, shapes (heart, star, hourglass), objects (tree, house, rocket, crown), and special patterns (Tic Tac Toe, Railroad, Blackout, and more). You can also click cells to build a custom pattern.
- **Themes** — Ocean, Light, and Dark. Your choice is remembered between sessions.
- **Reset** — clear the board and start a fresh game in one click.

## Usage

1. Open the [live app](https://hernandezharries08.github.io/bingo-caller/) (or `index.html` locally).
2. As you draw each ball, click its number on the board. The Last Called display and history update automatically.
3. Pick a winning pattern from the **Presets** panel, or click cells to make your own. Use **Clear** to reset just the pattern.
4. Click **Reset** to start a new game.

## Running locally

No build step or dependencies — it's plain HTML, CSS, and JavaScript. Just open the file:

```bash
git clone https://github.com/hernandezharries08/bingo-caller.git
cd bingo-caller
open index.html   # or double-click it
