# Redesign WP1: perfectforesightree speed-ups

Part of the vc-dsge redesign on branch `redesign-projections-regimes` (the
same branch name in vc-dsge and vc-tools). The full design, with the WP1
spec in section 6.4 and the compatibility rule 6 in section 5, is in
vc-dsge: `doc/redesign-projections-regimes.md`. The status is in vc-dsge
`doc/redesign-progress.md`.

Scope:
- no `eval` in the recursion;
- an LU solve instead of `pinv`;
- skip periods already in the terminal regime;
- an optional cache for reuse across ELB iterations;
- the shock constant split from the G1/G2 sequence.

The signature and outputs stay unchanged: REE sequences equal to 1e-10.
Never edit the main checkout `~/matlab/vc-tools`.
