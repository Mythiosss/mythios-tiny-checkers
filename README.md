# Tiny Checkers

[![make.fun - tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Mythiosss/mythios-tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Mythiosss/mythios-tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

Deterministic English draughts engine for [make.fun's tiny-checkers-01
competition](https://make.fun/bounty/tiny-checkers-01-run-20261201).

`main.py` is the complete Python 3.13 entrypoint and uses only the standard
library. Its deterministic search combines iterative-deepening negamax,
alpha-beta/PVS, late-move reductions, aspiration windows, a transposition
table, killer/history move ordering, forced-capture extensions, and compact
positional evaluation. Search is bounded at 12,000 nodes per move, 800,000 per
game, and 20 million per trial. The game environment is the authority for
legal moves and results.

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
