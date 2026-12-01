# Rubik's Cube solver

Two-phase (Kociemba) solver written from scratch in plain JavaScript
(`main.ts`, no TypeScript syntax, Node 22, stdlib only).

- Coordinates + move tables + pruning tables generated at runtime.
- Multi-view search (24 whole-cube rotations + the inverse cube),
  node-budgeted shortening, and a polish layer (suffix re-solve +
  window replacement).
- Every search decision is driven by node counts, never the wall clock:
  two runs on the same set write byte-identical outputs.

Run locally on the practice set:

```
mkdir -p out
MAKEFUN_INPUT_DIR=<kit>/practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```
