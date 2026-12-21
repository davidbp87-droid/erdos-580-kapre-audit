# Audit of Kapre Erdős #580 orders 28–33 (2026-12-20)

Claim: P(n) for 28≤n≤33 (vertex form), author preprint 2026-12-15,
https://sarveshkapre.com/papers/erdos-tree-orders/
Code cloned at commit 7b828ca48b79d3bcec9910a2145bc0064c4ba86f into
`p580/repo/solves/erdos-tree-orders/` (tree_cases.py, cycles.cpp,
check_trace.py, test_cases.py, SharedNeighbor.lean, TreeCapacity.lean,
expected.json, replay.txt, through21.md).

## Reproduction records

Added 2026-12-21 in response to the erdosproblemaday review of
submission 38uzz4 (PARTIAL: "please add the logs or hashes you used"):

- [`logs/REPLAY_LOG.md`](logs/REPLAY_LOG.md) — step-by-step record of
  the approved execution replay: tests, census, C++ search in two
  builds (-O3 and UBSan), trace checking, and the Lean build, with
  timings and the exact source commit.
- [`logs/summary.tsv`](logs/summary.tsv) — per-target counts
  (tree types, residual, cycle cases, search nodes, maximum nodes,
  exterior-path splits), census/search wall and user times, and the
  regenerated input/trace SHA-256 hashes.
- [`logs/hashes.txt`](logs/hashes.txt) — the six regenerated
  SHA-256 values (input cases and traces for targets 14, 15, 16),
  all matching Kapre's `expected.json` / `replay.txt` exactly.

The regenerated cases/trace files themselves are not vendored here;
regenerate them from Kapre's repository at the commit above and
compare against `logs/hashes.txt`. Note the "Execution blocker" and
first "Verdict" sections below describe the initial static-only
phase; they are superseded by "Execution replay" and "Updated
verdict" at the end of this file (REPRODUCED).

## Execution blocker
The cloned content failed an execution-risk check in this environment.
Per instructions, none of Kapre's code was run, compiled, imported or
built: no census replay, no C++ search re-execution, no hash matching
of input/trace, no generator-agreement run, no Lean compilation.
Running it requires explicit user approval. This audit is therefore
static (paper + source reading) plus independent checks that do not
execute the cloned code.

## Independent check performed
Tree-type counts via networkx `nonisomorphic_trees` (our code):
n=14: 3159, n=15: 7741, n=16: 19320 — matches Kapre's census counts
and the known sequence. This validates the counts, not his generators.

## Consistency of declared artefacts (read-only)
replay.txt, expected.json and the paper table agree exactly:
target 14: residual 187, cycle cases 1293, nodes 287571, max 20088,
split 11; target 15: 683 / 5175 / 3452466 / 34597 / 142;
target 16: 1831 / 15337 / 38214389 / 381031 / 1089.
Input/trace SHA-256 values are identical in replay.txt and
expected.json. They could not be matched against regenerated
input/trace because execution is blocked (above).

## Static audit of the reduction — no concrete gap found
- Normalisation: minimal-edge T-free host ⇒ |L|=k, S independent,
  L-vertices degree exactly k, 2m+E=k². Correct, including |L|=k+1
  forcing a (k+1)-clique.
- m range: 2k≤m≤⌊k(f−2)/2⌋ from Erdős–Sós on G and on H (H omits
  leaf-deleted core F; leaf extension from high parents is valid).
- Low-degree cap U: via F in H+s plus placing s-parent leaves first;
  arithmetic of the max/floor expression checks out.
- Lemma 2 peel bound R(k,g,p,b)=kg−(k−p+1)₊(g−b+1)₊: both stopping
  orders simplify to R; greedy forest embedding with part sizes p,b
  and min degrees b,p is valid; extension to X∖A via good lows
  (degree ≥|X|) and remaining leaves via high parents is valid.
  Code `peel/options` matches (1) in the paper.
- Lemma 3 profile test: costs q_x, sorted condition q_(i)≤k−i;
  `profiles` generates exactly prefixes of nonincreasing degree
  sequences summing to E bounded by U, prunes only by necessary
  conditions, keeps coordinatewise-minimal covering rows; `place`
  is monotone in the degree row. Sound as a screen (failures only
  weaken it).
- Screens skipping trees: diameter ≤5 (Piguet–Stein), path and
  single-branching-vertex with ≤2 nonleaf neighbours (Bazgan–Li–
  Woźniak). These are external inputs, not verified here.
- Cycle cases: census asserts 2m0>7(k−1) for residual trees, so
  Erdős–Gallai forces longest cycle c≥8; cases generated for
  8≤c≤k with 2m0≤c(k−1). Correct conditional on the assert, which
  is part of the unexecuted census.
- Lemma 4 shared neighbour: D=(V(F)\{w})∪{a,b}; w has degree 2 in T
  so no original leaf is orphaned; shared low receives w, remaining
  leaves have high parents. Lean `forced_disjoint` statement matches
  this use. Demand clique bound Σ(k−deg_H(v))≤k correct.
- Witness generation (cycles.cpp): only displayed witnesses impose
  constraints; `Layout::check` asserts injectivity and that required
  edges = fixed ∪ optional. Missing witnesses weaken pruning only.
  Dihedral transforms in `collect` preserve the fixed cycle;
  exterior permutations are applied only to singleton placements in
  the unlayered phase (in the layered phase `collect(0)` permutes no
  exterior vertex), so the fixed exterior path is not broken.
  This was the most suspicious point and it is correct as written.
- Exterior-path split: all r=1..k−c tried; endpoint bans, the
  reversal deny rule, the cyclic-distance deny rule
  (dist(i,j)<2+v−u), r=2 matching rule and r=1 independence are all
  valid consequences of c being a longest cycle and r a longest
  exterior path. `outside_color` (r=1) common-neighbour test:
  loss accounting b·deg_T(u) (+z−b for the exceptional cycle vertex)
  and sorted d[j]>j representatives condition are correct.
- Branching: conflict-clique partition bound, last-selected class
  pruning (sizes[i]<need), chord minimum-span split with dihedral
  normalisation, demand activation via holes/star/pairhole, and
  `possible()` demand-clique lower bounds d[x]=k−deg_H upper bound
  (including exterior ≤⌊c/2⌋ cycle neighbours) are all sound as
  read. Node limit / open case fails the run (main returns 1);
  check_trace rejects truncated/open/limit traces and duplicates.
- Lean modules: no `sorry`; statements of insert_vertex, restore,
  forced_disjoint, disjoint_cost, common_choices, representatives,
  place_color match their mathematical uses. Axiom prints are the
  standard three. Compilation/kernel replay not performed (blocked;
  also Mathlib-scale build).

## Remaining unverified dependencies
1. Execution itself: census screen asserts, generator agreement,
   search node counts, input/trace hashes, Lean build.
2. External theorems: Erdős–Sós, Piguet–Stein diameter ≤5,
   Bazgan–Li–Woźniak path-with-leaves, Erdős–Gallai cycle bound.
3. Code correctness beyond static reading (640-line C++ search).

## Verdict
NOT REPRODUCED — execution blocked by the execution-risk check;
explicit user approval is needed to run/compile Kapre's code.
Static adversarial audit found no concrete mathematical gap in the
reduction, screens, witness constraints, branching, or Lean lemma
statements, and independent tree counts match. If execution is
approved, the replay is small (declared ≤38.2M nodes at target 16)
and hash-matching plus Lean compilation would settle it.

## Execution replay (2026-12-20/21, user-approved)
David explicitly approved executing Kapre's code. All runs in `p580/run/`
(wall times inflated ~3-4x by shared-CPU contention with parallel agents;
user times in parentheses).

- Tests: `python3 -B test_cases.py` — 4/4 passed (1.2 s), including
  generator agreement for n=2..10 and truncated-trace rejection.
- Census (`tree_cases.py k`, includes assert that both generators agree
  on all tree codes, counts 3159/7741/19320, residual assert 2*lo>7(k-1)):
  k=14: 8.2 s wall (1.6 user), 1293 cases;
  k=15: 15.7 s (4.1), 5175 cases;
  k=16: 65.3 s (11.8), 15337 cases.
  Regenerated input SHA-256 match expected.json/replay.txt exactly:
  14: 576e35c7bb5c03d1fc184b72789199d739088edad3362d15d4ce3dfb6caa5ec6
  15: 60eb05c4961c60477a6faa6d521e6135c6a03e7fa8cf1c57daf6a9539ac9fd55
  16: 4c35b748f5c713d2201a44e382d12175218cb75a2a4dc7408bd0defeca05e5b7
- Search C++17 `-O3 -DSIZE=k`, exit 0 all, every case "closed":
  k=14: 68.9 s wall (16.7 user), nodes 287571, max 20088, split 11,
        residual 187, cases 1293;
  k=15: 6m24.7 s (1m46.3), nodes 3452466, max 34597, split 142,
        residual 683, cases 5175;
  k=16: 28m04.8 s (9m33.1), nodes 38214389, max 381031, split 1089,
        residual 1831, cases 15337.
  All counts identical to declared. Regenerated trace SHA-256 match:
  14: 08e6e427197152ad99b428f7cc0d8073c12fd7da098b3a11e72f0a39c06d64c0
  15: 7dd7b99ab3ae471377dbf2670788ac47fbbd4eb408c3e7c012637341de2173da
  16: 05d0fae9d870025b460e41b181afc6cef334c62f53b05ebc2c595045554535dd
- `check_trace.py k cases trace` exit 0 for k=14,15,16; printed JSON
  equals expected.json entry exactly (all fields incl. by_length).
- Second build `-O2 -fsanitize=undefined -fno-sanitize-recover=all`:
  k=14: 1m34.8 s wall (29.2 user), output byte-identical to -O3;
  k=15: 12m44.6 s (3m23.2), byte-identical;
  k=16: interrupted by a runtime restart after 10183/15337 rows
        (prefix byte-identical to -O3); remaining 5154 rows rerun
        separately (16m56.3 s wall, 6m46.7 user, exit 0, no UBSan
        report); concatenated trace byte-identical to -O3 and
        check_trace.py accepts it. No undefined-behaviour report in
        any UBSan run.
- Lean: installed elan + Lean 4.36.0 (toolchain in lean-toolchain),
  `lake exe cache get` fetched Mathlib cache at the pinned rev
  (9117 files, 11m46 s wall), `lake build` in a copy of the project
  (`run/leanproj/`): "Build completed successfully (1546 jobs)",
  4m23.5 s wall. Both modules compile; the 7 theorems
  (insert_vertex, restore, forced_disjoint, disjoint_cost,
  common_choices, representatives, place_color) depend only on
  [propext, Classical.choice, Quot.sound]. Only warnings are
  module-system import style. Kernel replay via LeanChecker (as in
  replay.txt) was not repeated; lake build already kernel-checks
  the modules during elaboration.

## Updated verdict
REPRODUCED. Census, both tree generators, C++ search (two builds),
input/trace hashes, node/residual/case counts, check_trace, tests and
Lean compilation all match Kapre's declared artefacts exactly, with no
discrepancy. Combined with the static audit above (no concrete gap in
the reduction), the claim for orders 28-33 stands as far as this audit
can check; remaining dependencies are the external theorems
(Erdos-Sos, Piguet-Stein, Bazgan-Li-Wozniak, Erdos-Gallai), the prior
range through 27, and correctness of the reduction argument itself
beyond static reading.
