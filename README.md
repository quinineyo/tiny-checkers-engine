# Tiny checkers engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/quinineyo/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/quinineyo/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A strong 8x8 English draughts (checkers) engine in 4 KB of Python
(standard library only), written for the make.fun `tiny-checkers-01`
bounty. It plays the house ladder through the env at
`MAKEFUN_ENV_URL`: `POST /game {}` serves the game in play,
`POST /move {"game": n, "move": "c3d4"}` plays a move, and it exits
when the env answers `{"status": "done"}`.

## How it plays

- **Board**: 32-bit bitboards (black / white / kings), 32 dark squares.
- **Search**: negamax alpha-beta with iterative deepening to a fixed
  node budget per move (never a clock, so replays are deterministic).
  The budget scales with the pieces on the board — 9,000 nodes with
  20+ pieces up to 19,000 in sparse endgames, where nodes are cheaper —
  keeping a move well inside the 10 s limit and a trial well inside
  its 360 s clock.
- **Move ordering**: transposition-table move first, then captures
  (most pieces, kings first), crowning moves, killers, history.
- **Quiescence**: the search continues through every forced capture.
- **Evaluation**: material (man 100, king 130) plus piece-square
  tables (advancement, centre, back-rank, king centralisation) and a
  trade bonus that grows as pieces leave the board; updated
  incrementally on make/unmake.
- **Transposition table**: 32k entries keyed by Zobrist hash (with the
  no-capture count folded in, since 40 quiet plies is a draw).
- **Legality**: the move sent is always matched against the env's own
  `legal_moves` for the position (by from/to/captured squares), with a
  fallback to the first legal move.

Local practice trials (kit env server, trial-3/5/6): Elo 1206–1253
against the house ladder (depth-8 1235, nodes-32k 1285,
nodes-125k 1385), no time losses at the shipped budget; the shipped
file scored 1206 and 1230 in its two trials, thinking 235–269 s of
the 360 s trial clock, slowest single move under 0.5 s.

## Layout

- `main.py` — the whole engine. The source is shipped zlib+base64
  compressed (explicitly allowed by the competition rules) and
  unpacked with `exec` at startup; the payload and the unpacker
  together are 3,450 bytes, under the 4,096 cap.
- `LICENSE` — MIT.

## Run it

    MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 main.py

---

<sub>Entered on [make.fun](https://make.fun/?ref=599yd8he&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
