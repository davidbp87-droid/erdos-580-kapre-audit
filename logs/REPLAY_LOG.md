# Replay log — Kapre Erdős #580, orders 28–33

Audit run 2026-12-20/21, with David's explicit approval to execute
Kapre's code. Wall times were inflated ~3–4× by shared-CPU contention
with parallel agents; user times are the better guide.

Source: https://github.com/sarveshkapre/discoveries at commit
`7b828ca48b79d3bcec9910a2145bc0064c4ba86f`, directory
`solves/erdos-tree-orders/`. Claim preprint 2026-12-15:
https://sarveshkapre.com/papers/erdos-tree-orders/

## Steps performed

1. Ran Kapre's test suite: 4/4 groups passed (1.2 s), including
   agreement of the two tree generators for n=2..10 and rejection
   of a truncated trace.
2. Ran the census for targets k=14, 15, 16. It asserts both tree
   generators agree on all tree codes (counts 3159 / 7741 / 19320)
   and the residual assert 2·lo > 7(k−1). Output case files hashed
   to the input SHA-256 values in `hashes.txt`, matching
   `expected.json` / `replay.txt` exactly.
3. Compiled the C++17 search at `-O3` with the target size set per
   k and ran it on each census output: exit 0, every case closed.
   Node/residual/case counts in `summary.tsv`, identical to the
   declared values; trace SHA-256 in `hashes.txt`, matching exactly.
4. Ran Kapre's trace checker for k=14, 15, 16: exit 0 each; printed
   JSON equals the corresponding `expected.json` entry field by
   field, including `by_length`.
5. Rebuilt the search at `-O2` with UndefinedBehaviorSanitizer
   (`-fsanitize=undefined -fno-sanitize-recover=all`) and re-ran:
   output byte-identical to the `-O3` build at each target, no
   UBSan report. Target 16 was interrupted by a runtime restart
   after 10183/15337 rows (prefix byte-identical); the remaining
   5154 rows were re-run separately (16m56.3 s wall, 6m46.7 s
   user — this is the UBSan time recorded for target 16 in
   `summary.tsv`), and the concatenated trace is byte-identical
   and accepted by the trace checker.
6. Lean: elan + Lean 4.36.0 (pinned toolchain), Mathlib cache
   fetched at the pinned revision (9117 files, 11m46 s wall),
   `lake build` in a copy of the project: "Build completed
   successfully (1546 jobs)", 4m23.5 s wall. The 7 theorems
   (insert_vertex, restore, forced_disjoint, disjoint_cost,
   common_choices, representatives, place_color) depend only on
   [propext, Classical.choice, Quot.sound]. Only warnings were
   module-system import style. Kernel replay via LeanChecker was
   not repeated; `lake build` already kernel-checks during
   elaboration.

## Results

See `summary.tsv` for counts and times per target and `hashes.txt`
for the regenerated input/trace SHA-256 values. Everything matched
Kapre's declared artefacts exactly, with no discrepancy.

Remaining dependencies (not settled by this replay): the external
theorems (Erdős–Sós, Piguet–Stein, Bazgan–Li–Woźniak,
Erdős–Gallai), the prior range through order 27, and correctness
of the reduction argument beyond the static audit in `../README.md`.
