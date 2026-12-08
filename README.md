# Cylinder rigidity for minimum words in dual projective codes

**Keyang Feng · Research preprint · v1.0.0 · 8 December 2026**

[Paper (PDF)](https://github.com/Kyf-eng/cylinder-rigidity-q9-q25/releases/download/v1.0.0/cylinder-rigidity-q9-q25.pdf) · [LaTeX, Lean and verification package](https://github.com/Kyf-eng/cylinder-rigidity-q9-q25/releases/download/v1.0.0/cylinder-rigidity-v1.0.0-source-and-verification.zip) · [Release and SHA-256 checksums](https://github.com/Kyf-eng/cylinder-rigidity-q9-q25/releases/tag/v1.0.0)

The manuscript proves the fixed-order cases **q = 9 and q = 25**, for all projective dimensions n ≥ 3, of Adriaensen’s cylinder conjecture for dual point–line codes. It does **not** settle the conjecture for arbitrary finite fields.

- **q = 9:** Lean verifies the point–line cylinder classification with no open mathematical assumption.
- **q = 25:** Lean verifies the minimum-word dichotomy and the cylinder classification in the scaled weight-45 branch. The written proof excludes the weight-44 branch using [Clark, Hatfield, Key and Ward, Corollary 1.2](https://doi.org/10.1515/advg.2003.2003.s1.140). This planar exclusion is not asserted as Lean-checked.

Each pinned Lean toolchain rebuilt 194 project modules in isolation, using pinned external dependency caches. The package includes the two proof projects, acceptance and arithmetic checks, and third-party notices. The manuscript discloses AI contributions.

Problem source: [Left to Solve, arxiv-2601.12451](https://lefttosolve.com/p/arxiv-2601.12451) · [Adriaensen’s paper](https://arxiv.org/abs/2601.12451).
