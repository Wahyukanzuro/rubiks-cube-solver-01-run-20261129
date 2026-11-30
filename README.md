# Rubik's Cube solver

[![competition](https://make.fun/badge/rubiks-cube-solver-01-run-20261129.svg)](https://make.fun/competitions/rubiks-cube-solver-01-run-20261129)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/Wahyukanzuro/rubiks-cube-solver-01-run-20261129/rank.svg)](https://make.fun/competitions/rubiks-cube-solver-01-run-20261129)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/Wahyukanzuro/rubiks-cube-solver-01-run-20261129/reward.svg)](https://make.fun/competitions/rubiks-cube-solver-01-run-20261129)

Optimal HTM Rubik's Cube solver for the [rubiks-cube-solver-01-run-20261129](https://make.fun/competitions/rubiks-cube-solver-01-run-20261129) competition on make.fun. Two-phase search over 12 views with a shared node budget; practice score 828,887 / 1,000,000.

## Usage

```sh
node main.ts
```

Reads each scrambled cube from `/input/<id>/cube.txt` and writes its solution to `/output/<id>/solution.txt`. Node 22, standard library only.

## Files

- `main.ts` — the whole solver.
- `LICENSE` — MIT, see [LICENSE](LICENSE).
