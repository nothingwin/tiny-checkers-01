# tiny-checkers-01

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/nothingwin/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/nothingwin/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in 3,277 bytes of Python: bitboard move generation, PVS alpha-beta with a transposition table, killers, capture quiescence and an incremental evaluation (man 100 / king 290, piece-square tables, endgame trade term). Deterministic fixed-node pacing (8M nodes per trial, max 180k per move) — no wall clock in the search, so live and replay runs agree move for move.

`main.py` is self-contained (standard library only). It is the readable engine source, `engine.py`, packed with the make.fun kit's own `compress`; the packed file unpacks itself at startup and plays identically to the source.

## Design notes

- **Bitboards.** The position is three integers (black men, white men, kings) plus side to move; move generation works on masked shifts, and captures are forced chains resolved recursively, matching the "must capture, must complete the chain" rule of the pool.
- **Search.** Principal-variation search over alpha-beta with a transposition table, killer moves and capture-only quiescence at the leaves. Evaluation is incremental: material (man 100, king 290), piece-square tables, and an endgame term that rewards trading down when ahead.
- **Determinism.** The node budget is fixed (8M nodes per trial, max 180k per move) and no wall clock is read anywhere in the search, so the same position always yields the same move — live runs and replays agree exactly.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
