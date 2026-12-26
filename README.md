# Counterexamples to Schmidt's sign-smoothing conjecture 1.99 and a sharp threshold for uniform oscillation

**Authors:** Haobo Ma, Wenlin Zhang

The Trureturing prime-pair construction (Codex via loning) of 1 December 2026 (Completely multiplicative counterexamples to Schmidt’s Conjecture 1.99) refutes all four parts of Schmidt's Conjecture 1.99 (arXiv:2209.12287v1, Appendix A.1, pp. 90–91) by forcing opposite signs at arbitrarily large odd indices. We extend the construction from finite families to possibly infinite families of real kernels with K(0)=1 and a common bound on each coefficient. Fix α, β ≥ 0 and impose |K(m)| ≤ m^α for m ≥ 1. A nonvanishing completely multiplicative integer-valued f, positive on odd integers and satisfying |f(n)| ≤ n^β, can make the convolutions of its Dirichlet inverse with all such kernels take both signs at common odd indices beyond every cutoff exactly when β > 2α+1.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.25635377](https://doi.org/10.5281/zenodo.25635377)
- Concept DOI: [https://doi.org/10.5281/zenodo.25635376](https://doi.org/10.5281/zenodo.25635376)
- License: CC-BY-4.0
- Version: 5
- Mathesis record: [schmidt-sign-smoothing](https://mathesis-omega-research.apps.chrono-ai.fun/papers/schmidt-sign-smoothing?version=5)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Counterexamples to Schmidt's sign-smoothing conjecture 1.99 and a sharp threshold for uniform oscillation. Mathesis, version 5. https://doi.org/10.5281/zenodo.25635377

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/9ee688f4c3402c255d408142b29a91562df0628a/D5/S3/Arith/DirichletInverse/SchmidtSignSmoothing.lean) | No public receipt |
| Corollary (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/9ee688f4c3402c255d408142b29a91562df0628a/D5/S3/Arith/DirichletInverse/SchmidtSignSmoothing.lean) | No public receipt |
| Theorem (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/9ee688f4c3402c255d408142b29a91562df0628a/D5/S3/Arith/DirichletInverse/SchmidtSignSmoothing.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
