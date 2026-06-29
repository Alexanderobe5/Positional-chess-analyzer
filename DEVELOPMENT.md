# Development notes

Everything lives in a single file: `index.html`. No build step, no dependencies to
install — open it in a browser and it runs. The chess.js engine is embedded inside
the file (a `<script>` block near the bottom, starts with `const SYMBOLS=`), so the
tool also works fully offline. Auto-fetch from Chess.com / Lichess needs an https URL.

## How the code is organized (inside `index.html`)
The second `<script>` block (after the embedded chess.js) is the whole app:

- `controlMaps(b)` — core engine: for a board, counts value-weighted attackers/
  defenders of every square (`WEIGHT` = pawn 6, N/B 4, R 3, Q 2, K 1). Handles
  sliding-piece blocking.
- `netGrid(b)` — white control minus black control per square.
- `pawnInfo(b, white)` — isolated / doubled / backward / passed pawn detection.
- `kingSafety(b, w, k, white)` — defenders vs attackers around the king, open files.
- `parseGame` / `splitGames` — PGN parsing (single or many games).
- `fetchChessCom` / `fetchLichess` — pull games from the public APIs.
- `renderMulti` — the multi-game recurring-weakness report.
- `buildInsight` — the per-position "What to notice" text (level-aware).
- `render` — draws the board + active layer (control / pawns / king).
- Practice mode (`qmove`, `qweak`) — active-recall quizzes.

## Backlog (in priority order toward a sellable product)
1. **Stockfish integration** — replace heuristics with a real engine (free WASM build,
   load from a CDN as a Web Worker). Removes the credibility blocker for charging.
   This is the single most valuable next step.
2. **Pin / overloaded-defender awareness** — current control counts assume every
   attacker can actually capture; pinned pieces are over-counted.
3. **Progress over time** — track a weakness across dates ("you lose d5 less often now").
4. **Linked training** — turn each detected weakness into a drill/puzzle.
5. **Accounts + saved history** — needs a backend (Supabase/Firebase free tier).
6. **Refine multi-game report** — weight central squares more, smarter thresholds.

## Known limitations (be honest in marketing)
- Analysis is heuristic, not engine-verified (see #1, #2 above).
- Multi-game report only becomes meaningful with ~15-20 games.
- All logic is client-side, so the browser version is technically viewable source.

## Deploy
Free hosting via GitHub Pages — see README. The repo must be **public** for free
Pages; if you want the source private, host on Netlify/Cloudflare from a private repo
instead.

## Legal
Proprietary, all rights reserved — see `LICENSE`. The git history is the timestamped
record of authorship (first commit: 2026-06-29, Alexander Willems).
