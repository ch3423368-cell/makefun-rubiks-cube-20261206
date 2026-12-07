# Rubik's Cube Solver — make.fun bounty

[![make.fun](https://make.fun/badge/rubiks-cube-solver-01-run-20261206.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/ch3423368-cell/makefun-rubiks-cube-20261206/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/ch3423368-cell/makefun-rubiks-cube-20261206/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)

Entry for make.fun's ["Build the best Rubik's Cube solver, 6 December 2026"](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206) bounty ($150 USDC, 50 places paid).

## What it is

A single self-contained program, `main.ts` (Node 22, standard library only, no
network, no dependencies), that solves a set of 10 scrambled 3×3×3 cubes. It reads
`$MAKEFUN_INPUT_DIR/<id>/cube.txt` (a 54-letter facelet string in Kociemba's order)
and writes `$MAKEFUN_OUTPUT_DIR/<id>/solution.txt` (moves separated by spaces, in the
half-turn metric) for each instance, in one run.

## Method

Herbert Kociemba's two-phase algorithm, implemented from scratch in this session:

- **Cube model**: cubie representation (corner/edge permutation + orientation) with
  the facelet string in Kociemba's order, exactly as the bounty checker replays it.
- **Phase 1** drives the cube into the subgroup ⟨U, D, R2, F2, L2, B2⟩ (corners and
  edges oriented, middle-slice edges in the middle slice), guided by pruning tables
  (slice×flip and slice×twist distances) built at run time by BFS.
- **Phase 2** solves inside the subgroup, guided by pruning tables (slice×corner
  permutation×parity and slice×edge permutation×parity).
- **Driver**: first finds any solution of at most 22 moves (so every cube is always
  answered), then keeps searching for shorter ones until a fixed, deterministic
  **node budget** (20,000,000 search nodes per cube) is spent. The search is cut off
  by node count only, never by the clock, so two runs write byte-identical output.

This beats the house baseline (make.fun's own two-phase 1.0.0, which takes the
*first* solution of at most 22 moves) by searching on for shorter solutions instead
of stopping at the first one.

## Measured results (all verified locally with the kit's own scorer)

Practice set (the 10 cubes published in the bounty kit):

| | Score | Solution lengths |
|---|---|---|
| House baseline (two-phase 1.0.0) | 585,405 | 22, 22, 22, 22, 20, 22, 22, 22, 22, 21 |
| **This entry** | **667,388** | 20, 20, 20, 20, 19, 20, 21, 18, 19, 20 |

30 further cubes drawn with the same distribution as the bounty (random 16–18 move
scrambles, no cancelling neighbours), in 3 sets of 10, scored with the kit's checker:
scores 682,841 / 728,521 / 693,077; all 30 solved; average solution length 19.3 moves.

## Verification

- Two runs on the practice set write **byte-identical** output (`diff -r` clean).
- One run pinned to a single CPU: **11.7 s** for the whole set of 10 (limit 60 s),
  with output identical to the unpinned run.
- Whole repository is far under the 1 MiB limit (see file sizes below).

## Run it

```sh
mkdir -p out
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Files

- `main.ts` — the solver (20,597 bytes)
- `LICENSE` — MIT License
- `transcript.md` — transcript of the agent session that built this entry
- `.makefun/owner.json` — claim file naming the entrant's wallet
