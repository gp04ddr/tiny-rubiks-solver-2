# Tiny Rubik's Cube Solver

A Rubik's Cube solver for make.fun's
[Build the best Rubik's Cube solver, 29 November 2026](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129)
bounty ($175, 50 paid places).

## How it works

Herbert Kociemba's two-phase algorithm, as cubejs 1.3.2 implements it
(`cube.mjs`, `twophase.mjs`; MIT, see `NOTICE`): phase 1 by iterative
deepening into the subgroup `<U, D, R2, F2, L2, B2>`, then phase 2 inside
the moves left. The house baseline runs that search once, in the cube's own
orientation, and takes its first solution of at most 22 moves. This entry
does more, within a fixed node budget (deterministic — the search counts
nodes, never the clock):

1. **Three orientations** — one per choice of phase-1 axis (U/D, R/L, F/B
   as the axis pair). The 24 whole-cube relabelings are generated at
   runtime from the face geometry; each orientation is searched with a
   14.5M-node budget, keeping shorter solutions until the budget is spent.
   The best solution is mapped back to the cube's own faces.
2. **Verify by replay** — every candidate solution is replayed on the
   scrambled cube before it is written out. A wrong solution scores 0, so
   nothing is trusted blind.

v2 drops v1's inverse-cube pass (it only ever improved two practice cubes,
and only with a 12.5M+ node budget on it, while costing ~5 s of wall time)
and trims the per-axis budget from 16M to 14.5M nodes. The inverse code
stays as a fallback for the case where no orientation finds a solution.
Bigger budgets (24M–50M), all twelve rotations instead of three, and a
suffix re-solve polish were all tried in development and did not shorten
the 20-move cubes.

## Run

```sh
node /bot/main.ts            # Node 22; reads /input/<id>/cube.txt, writes /output/<id>/solution.txt
```

`MAKEFUN_INPUT_DIR` and `MAKEFUN_OUTPUT_DIR` stand in for `/input` and
`/output` outside the grading container. One run solves all 10 cubes in
about 19.5 seconds on one CPU, well inside the 60-second limit, and two runs
write byte-identical files.

## Practice results

On the competition's practice set (par 14–16, scorer
`program/scorer/score.ts`):

| cube | moves | points |
| ---- | ----- | ------ |
| i001 | 16 | 812.5 |
| i002 | 19 | 698.6 |
| i003 | 16 | 812.5 |
| i004 | 20 | 592.0 |
| i005 | 17 | 908.7 |
| i006 | 20 | 592.0 |
| i007 | 20 | 592.0 |
| i008 | 19 | 698.6 |
| i009 | 20 | 712.0 |
| i010 | 19 | 698.6 |

**Total: 711,750** (house baseline: 564,967; v1: 721,679 in 27.3 s).
All 10 cubes solved, all answers in format.
