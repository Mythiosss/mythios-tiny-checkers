# Tiny Checkers

[![make.fun - tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Mythiosss/mythios-tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Mythiosss/mythios-tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

Deterministic English draughts engine for [make.fun's tiny-checkers-01
competition](https://make.fun/bounty/tiny-checkers-01-run-20261201).

`main.py` is the complete Python 3.13 entrypoint and uses only the standard
library. It plays on 36-bit ghost-square bitboards, generating child positions
directly (no make/unmake). Search: iterative-deepening negamax with PVS,
late-move reductions, a transposition table kept across a game's moves,
killer/history ordering and forced-capture extension. Evaluation: a small
two-tower network (linear piece-square tower plus 8 clipped-ReLU hidden units,
side-to-move view) trained on our own self-play games, quantised to 7 bits and
evaluated with SWAR big-integer table lookups. The eval fades toward a draw as
the 40-ply no-capture count runs up, so the engine forces captures when ahead.
Search is bounded by node counts only (18,000 a move, 1.3 million a game,
21 million a trial, sized for a grader about twice as slow as our machine),
so a replay plays the same moves.

Local results with the kit's env (house engines, practice instances): trial-0
1468 Elo, trial-1 1536 Elo; 62.5% (39W 72D 9L) over 120 games against
nodes-125k at the deployed budget.

The committed entrypoint is packed with the official `makefun compress`
command. The readable development source and benchmark records are kept in the
workspace research folder, outside the committed size-limited repository.

## Run it

```sh
python main.py
```

Run inside the make.fun harness, which supplies `MAKEFUN_ENV_URL`.

---

Entered on [make.fun](https://make.fun/bounty/tiny-checkers-01-run-20261201).
