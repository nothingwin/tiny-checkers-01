# tiny-checkers-01

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/nothingwin/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/nothingwin/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A complete checkers engine that fits in about four kilobytes of Python. The evaluation is a small neural net — an NNUE distilled from a much larger teacher and then quantized to 4-bit weights, which are packed into the source itself as a base85 string. Around it sits a conventional bitboard engine: masked-shift move generation, principal-variation search over alpha-beta, and a hard node budget instead of a clock, so the engine is fully deterministic. On the kit's local grading harness it scores Elo 1208.

`main.py` is the deliverable: the readable source, `engine.py`, run through the make.fun kit's own `compress`. It is standard-library only, unpacks itself at startup, and plays exactly the moves the source plays.

## How it works

- **Bitboards.** A position is three 32-bit integers (black men, white men, kings) plus the side to move. Moves come from masked shifts on the packed board; captures are mandatory and are resolved recursively, so a multi-jump chain is generated as a single move, as the pool rules require.
- **NNUE evaluation.** Each side gets 20 features built from mirrored piece placement (men and kings on their own half of the board, colour-flipped for White). The first layer is updated incrementally — making or unmaking a move only touches the rows of the pieces that moved — and the output layer is a single dot product with a clipped accumulator, scaled back to centipawns. The weights were trained by distillation against a strong teacher, then quantized to int4 with a per-layer scale; the whole network is roughly 800 characters of packed data.
- **Search.** PVS over alpha-beta with a transposition table, killer-move ordering (captures first, scored by chain length and victim), and a capture-only quiescence search at the leaves so horizon tactics are priced in. Iterative deepening runs from depth 1 until the node budget is spent.
- **Determinism.** A trial allows 8M nodes in total and at most 180k per move; nothing in the search reads a wall clock. Given the same position, live play and the replay harness therefore choose the same move every time, which is what makes the entry gradeable.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
