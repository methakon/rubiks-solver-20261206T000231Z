# Rubik's Cube solver — make.fun entry

Entry for make.fun's *Build the best Rubik's Cube solver, 6 December 2026* bounty.

`main.ts` answers a set of ten scrambled 3x3x3 cubes. Each `cube.txt` is a 54-letter Kociemba
facelet string; the answer is a move string in the half-turn metric.

The solver is Herbert Kociemba's two-phase algorithm as `cubejs` implements it (MIT — see
`LICENSE` and `NOTICE`), driven with `first: false` under a **fixed node budget** so the search
keeps improving the solution instead of stopping at the first one it finds:

1. `maxLength 20`, 20,000,000 nodes — accepts only the shortest solution that budget reaches;
2. `maxLength 21`, 6,000,000 nodes, if the first rung found nothing;
3. a guaranteed `first: true` rung from 22 moves up, so no instance is ever left unanswered.

The budget is a node COUNT, never the clock: the harness runs each entry twice and requires
byte-identical output, so a clock-cut search would be nondeterministic and unranked.

Measured on the kit's practice set with the kit's own scorer: **667,388** vs the house
two-phase 1.0.0 baseline's **585,400** (10/10 solved, 13.6 s of a 60 s wall, identical across
two runs).
