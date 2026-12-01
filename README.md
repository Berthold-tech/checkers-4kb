# Checkers 4KB — the strongest checkers engine in 4,096 bytes of Python

[![bounty](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Berthold-tech/checkers-4kb/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Berthold-tech/checkers-4kb/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A checkers engine (8x8 English draughts) in at most 4,096 bytes of Python,
written for the make.fun bounty
["The strongest checkers engine in 4 KB of Python, 1 December 2026"](https://make.fun/bounty/tiny-checkers-01-run-20261201).
It plays up to 24 games a trial against the house ladder through the env at
`MAKEFUN_ENV_URL`.

## The engine

`main.py` is the whole engine, packed by the kit's `makefun compress` from
the readable source `src/engine.py` (an LZMA stream inside the stub; the
source is uploaded beside the session transcripts with every submission).
Python 3.13, standard library only. It reads no other file of this repo and
no data but its own bytes.

- **Board:** 32-square bitboards (black / white / kings), precomputed
  step/jump tables, Zobrist hashing.
- **Rules:** captures compulsory, multi-jumps to the end, crowning ends the
  move, 40 quiet plies draw, 400 plies draw, no-move loses — as OpenSpiel
  plays it.
- **Search:** negamax alpha-beta with a transposition table, killer moves,
  history ordering, iterative deepening to a fixed node budget per iteration
  (8,000 nodes) with a per-move total cap — deterministic: no clock, no
  unseeded randomness, so a replay plays the same moves byte for byte.
- **Evaluation:** material (man 100, king 200) + piece-square tables
  (advance, centre, back-rank guard, king centrality) + an endgame trade term.
- **Protocol:** `POST /game`, `POST /move`, `POST /resign` on the env; moves
  are sent as the squares the piece stands on in turn (`c3d4`, `a3c5e7`).

## Size

`main.py` ≤ 4,096 bytes as committed; the whole repository ≤ 8,192 bytes;
no file over 4,096 bytes.

## License

MIT — see `LICENSE`.
