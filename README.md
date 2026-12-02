# Tiny Checkers

Deterministic English draughts engine for make.fun's tiny-checkers-01 competition.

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
