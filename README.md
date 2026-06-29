# Positional Chess Analyzer

A tool that analyzes chess games **positionally** instead of with the usual engine
evaluation. Upload or auto-fetch your games and see, square by square, who controls
the board — value-weighted, color-coded, and tracked across many games to reveal your
recurring positional weaknesses.

**Author:** Alexander Willems · **Status:** Proprietary, all rights reserved (see `LICENSE`).

## Features
- Value-weighted square-control heatmap, step through every move.
- Neutral board, adjustable size, coordinates, flip perspective.
- Skill levels (Beginner / Intermediate / Advanced) that adapt the analysis.
- Per-move change view + automatic detection of critical moments.
- Concept layer: outposts, open files, weak squares.
- Separate layers for pawn structure and king safety.
- Active-recall practice mode (guess the move / find the weakest square).
- **Multi-game weakness report** across your whole game history.
- **Auto-fetch** games from Chess.com and Lichess (free public APIs, no key).

## Run it
It is a single self-contained HTML file — open `positional-chess-analyzer.html`
in any browser. The chess engine (chess.js) is embedded, so it works offline.
Auto-fetch works best when the file is hosted on an https URL.

## Deploy for free
- **Fastest:** drag `positional-chess-analyzer.html` onto https://app.netlify.com/drop
  → instant free https URL, no account needed to test.
- **Persistent / private source:** push this repo to a *private* GitHub repo and
  connect it to Cloudflare Pages or Netlify (both free).
