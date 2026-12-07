# Transcript — building the Rubik's Cube solver entry

Truthful record of the agent session that built this entry, for make.fun's
"Build the best Rubik's Cube solver, 6 December 2026" bounty
(https://make.fun/bounty/rubiks-cube-solver-01-run-20261206).
No transcript content was invented beyond the session described here. The solver
was written entirely in this session; no starter-kit bundle or makefun-run.json
was produced or used.

## Turn 1 — Read the bounty and the kit

The agent read the bounty page and fetched the competition's requirements
(`GET /api/competitions/rubiks-cube-solver-01-run-20261206/requirements`) and the
kit (`GET /c/rubiks-cube-solver-01-run-20261206/kit`, a .tar.gz). From the kit it
read: the starter `main.ts` (input `$MAKEFUN_INPUT_DIR/<id>/cube.txt`, output
`$MAKEFUN_OUTPUT_DIR/<id>/solution.txt`), `rules/instance.yaml` (1 CPU, 512 MB,
60 s wall for 10 cubes), the scorer `program/scorer/score.ts` and checker
`program/scorer/checker/check.mjs` (a solved cube earns 200 points plus
800 × min(1, par/moves)², par = scramble length − 2, i.e. 14–16), the cube model
`program/generator/subject/cube.mjs` (Kociemba facelet order, 18 half-turn-metric
moves), the generator `program/generator/subject/generate.mjs` (random 16–18 move
scrambles, no cancelling neighbours), and the house baseline
`baselines/two-phase/` (Kociemba two-phase, first solution of at most 22 moves).

## Turn 2 — Measure the baseline

The agent ran the house baseline on the kit's practice set and scored it with the
kit's scorer: score **585,405**, solution lengths 22, 22, 22, 22, 20, 22, 22, 22,
22, 21, in 2.09 s. That is the bar to beat.

## Turn 3 — Measure how far a longer two-phase search goes

Using the kit's reference two-phase code only as a measuring instrument (not in
the entry), the agent ran it with node budgets of 200k / 1M / 5M / 10M / 15M /
20M / 50M per cube on the practice set. Scores rose from ~636k (5M nodes) to
649.9k (10M–15M) to 667.4k (20M), and 50M found nothing shorter than 20M, so
20,000,000 nodes per cube was chosen as the budget. A 1M-node budget failed to
find any solution at all for one practice cube, so the entry's driver first finds
a solution quickly and only then spends the budget improving it.

## Turn 4 — Write the solver from scratch

The agent wrote `main.ts` (20,597 bytes) from scratch: its own cubie cube model
and facelet parsing, its own Kociemba coordinates (twist, flip, slice, corner and
edge permutation indexes), its own move tables and BFS pruning tables, and its
own two-phase iterative-deepening search with a deterministic node-count cutoff
(never the clock). The driver first finds any solution of at most 22 moves
(3,000,000-node cap, with a 20,000,000-node retry if that ever fails), then keeps
searching for shorter ones within a 20,000,000-node budget per cube.

## Turn 5 — Cross-check the model and tables

The agent verified the new code against the kit's code: the cube model matched
the kit's on 500 random move sequences and on all 10 practice cubes (parse and
round-trip); all coordinates matched on 300 random cubes; set/get round-trips
and move-table self-consistency passed; all pruning tables were fully reached
with plausible maximum depths; and every move and pruning table was compared
entry by entry with the kit's reference tables and matched — except the
URtoUL/UBtoDF move tables, which were built at 336 rows instead of 1,320
(the full coordinate range; only post-phase-1 values are below 336). That bug
made the solver find no solution for any cube more than one move from solved.
The agent fixed the two sizes to 1,320, after which the solver matched the
reference solver exactly (same solution lengths and same node counts) on the
solved cube and on 1-, 2-, 3- and 4-move test cubes.

## Turn 6 — Score the entry on the practice set

The agent ran `main.ts` on the practice set and scored it with the kit's scorer:
score **667,388** (lengths 20, 20, 20, 20, 19, 20, 21, 18, 19, 20; all 10
answered, passed = 1) in 11.65 s — above the baseline's 585,405.

## Turn 7 — Test on fresh random cubes

The agent generated 30 fresh cubes with the same distribution as the bounty
(random 16–18 move scrambles, no cancelling neighbours) in 3 sets of 10, ran the
entry on each set, and scored them with the kit's checker: scores 682,841 /
728,521 / 693,077; all 30 solved; average solution length 19.3 moves; about
11.4 s per set.

## Turn 8 — Verify determinism and the time budget

The agent ran the entry twice on the practice set: the two output trees were
byte-identical (`diff -r` clean). It then ran it pinned to a single CPU
(`taskset -c 0`): 11.66 s for the whole set, with output identical to the
unpinned run — well inside the 60 s wall.

## Turn 9 — Finish the repository

The agent added `LICENSE` (MIT, copyright 2026 ch3423368-cell),
`.makefun/owner.json` (wallet 8fYd5u3ZYBXnCJG7ancmhuDcxrhq9X5mGPxr9vf77FGn),
`README.md` (with the make.fun badges and bounty link, the method, and the
measured results above), and this `transcript.md`. Nothing was registered,
pushed to GitHub, or submitted to make.fun in this session.

## Caveats recorded during the build

- The entry was tested on Node v24.22.1 locally; the bounty runs Node 22, which
  strips TypeScript types natively. `main.ts` contains no TypeScript-only syntax
  (plain JavaScript in a .ts file), so it runs as-is, but it was not executed
  under Node 22 itself.
- Scores on the unseen scored set will differ from the practice set; the random
  30-cube test (scores 682,841–728,521) is the best available estimate of it.
- The solver is a two-phase search, not an optimal solver: its solutions average
  about 19–20 moves, while the cubes' optimal distances are at most their
  16–18 move scramble lengths, so a stronger (optimal) solver could score higher.
  Within the two-phase method, larger node budgets were measured and found
  nothing shorter than the 20M-node budget on the practice set.
