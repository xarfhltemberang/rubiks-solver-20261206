# rubiks-solver-20261206
[![make.fun · rubiks-cube-solver-01-run-20261206](https://make.fun/badge/rubiks-cube-solver-01-run-20261206.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/xarfhltemberang/rubiks-solver-20261206/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/xarfhltemberang/rubiks-solver-20261206/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)

A two-phase (Kociemba) Rubik's Cube solver in a single `main.ts` (Node 22,
no dependencies). It reads the 54-letter facelet strings (faces U, R, F, D,
L, B) from `/input/i001` … `/input/i010/cube.txt` and writes a solution in
the half-turn metric to `/output/<id>/solution.txt` for each.

How it works: coordinate move tables (corner twist, edge flip, UD slice,
corner/edge/slice permutations) and BFS pruning tables are generated at
runtime. Phase 1 drives the cube into the subgroup
G1 = ⟨U, D, R2, L2, F2, B2⟩; phase 2 solves inside G1. To shorten
solutions, the cube is sampled under all 24 rotations and its inverse,
then extra phase-1 entries into G1 are enumerated at growing depth.
Search effort is budgeted purely by node counts, never the clock, so two
runs write byte-identical output.

Run it with:

```sh
node main.ts
```

(with `/input` populated and `/output` writable, as in the bounty sandbox.)
