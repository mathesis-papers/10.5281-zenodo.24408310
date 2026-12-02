# Proving Hanna's conjecture in OEIS A181074, Comments (2 October 2010): extensions of Moree (2003) and Gossow (2024)

**Authors:** Haobo Ma, Wenlin Zhang

Extending coefficient congruences of Moree (2003) and Gossow (2024), we prove Paul D. Hanna's conjecture in the Comments of OEIS A181074 (2 October 2010) that exp(sum_{n>=1,k>=0} binomial(n+k-1,k)^(k+1) x^(n+k)/n) has integer coefficients. The general affine-power and reflected-polynomial theorems prove six companion integrality conjectures. A bivariate Euler product treats A209424, A228899, A209196 and A228904, including row sums A167007 and A184730. Written proofs also give logarithmic Dold congruences and Kotesovec's limits in A209428 and A166895. Exact rational coefficients confirm the sources' lowered-power nonintegrality assertions. The exponential/Euler-product criterion is credited to Du, Huang and Li (2005), and its Dold formulation to Byszewski, Graff and Ward (2021).

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.24408311](https://doi.org/10.5281/zenodo.24408311)
- Concept DOI: [https://doi.org/10.5281/zenodo.24408310](https://doi.org/10.5281/zenodo.24408310)
- License: CC-BY-4.0
- Version: 3
- Mathesis record: [hanna-a181074-binomial-exponentials](https://mathesis-omega-research.apps.chrono-ai.fun/papers/hanna-a181074-binomial-exponentials?version=3)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Proving Hanna's conjecture in OEIS A181074, Comments (2 October 2010): extensions of Moree (2003) and Gossow (2024). Mathesis, version 3. https://doi.org/10.5281/zenodo.24408311

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/abb48f723fe221da235c625800ba0d2ca1755296/D5/S1/Recurrence/Algebraic/HannaA181074Integrality.lean) | No public receipt |
| Corollary (s10) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/abb48f723fe221da235c625800ba0d2ca1755296/D5/S1/Recurrence/Algebraic/HannaA181074Integrality.lean) | No public receipt |
| Corollary (s11) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/abb48f723fe221da235c625800ba0d2ca1755296/D5/S1/Recurrence/Algebraic/HannaA181074Integrality.lean) | No public receipt |
| Corollary (s12) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/abb48f723fe221da235c625800ba0d2ca1755296/D5/S1/Recurrence/Algebraic/HannaA181074Integrality.lean) | No public receipt |
| Lemma (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/abb48f723fe221da235c625800ba0d2ca1755296/D5/S1/Recurrence/Algebraic/HannaA181074Integrality.lean) | No public receipt |
| Lemma (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/abb48f723fe221da235c625800ba0d2ca1755296/D5/S1/Recurrence/Algebraic/HannaA181074Integrality.lean) | No public receipt |
| Lemma (s4) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/abb48f723fe221da235c625800ba0d2ca1755296/D5/S1/Recurrence/Algebraic/HannaA181074Integrality.lean) | No public receipt |
| Corollary (s5) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/abb48f723fe221da235c625800ba0d2ca1755296/D5/S1/Recurrence/Algebraic/HannaA181074Integrality.lean) | No public receipt |
| Corollary (s6) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/abb48f723fe221da235c625800ba0d2ca1755296/D5/S1/Recurrence/Algebraic/HannaA181074Integrality.lean) | No public receipt |
| Corollary (s7) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/abb48f723fe221da235c625800ba0d2ca1755296/D5/S1/Recurrence/Algebraic/HannaA181074Integrality.lean) | No public receipt |
| Corollary (s8) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/abb48f723fe221da235c625800ba0d2ca1755296/D5/S1/Recurrence/Algebraic/HannaA181074Integrality.lean) | No public receipt |
| Corollary (s9) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/abb48f723fe221da235c625800ba0d2ca1755296/D5/S1/Recurrence/Algebraic/HannaA181074Integrality.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.

<!-- Mathesis generated repository guide; refresh with paper.py front. -->

## Reading and materials

[Paper site](https://papers.trureturing.org/10.5281-zenodo.24408310-proving-hanna-s-conjecture-in-oeis-a181074-comments-2-october-2010/) · [Frozen PDF](paper.pdf) · [Citation](CITATION.cff)

[中文阅读](https://papers.trureturing.org/10.5281-zenodo.24408310-proving-hanna-s-conjecture-in-oeis-a181074-comments-2-october-2010/hanna-a181074-binomial-exponentials/zh/) · [Read in English](https://papers.trureturing.org/10.5281-zenodo.24408310-proving-hanna-s-conjecture-in-oeis-a181074-comments-2-october-2010/hanna-a181074-binomial-exponentials/en/)

[Proof contributions · 证明贡献](docs/layer-mathesis/CONTRIBUTE.md) · [Mathesis task pool · 总任务榜](https://mathesis-omega-research.apps.chrono-ai.fun/formalizations?view=list)

[Slides](https://papers.trureturing.org/10.5281-zenodo.24408310-proving-hanna-s-conjecture-in-oeis-a181074-comments-2-october-2010/hanna-a181074-binomial-exponentials/slides/) ([sources](books/hanna-a181074-binomial-exponentials/slides/)) · [Videos](https://papers.trureturing.org/10.5281-zenodo.24408310-proving-hanna-s-conjecture-in-oeis-a181074-comments-2-october-2010/hanna-a181074-binomial-exponentials/films/) ([sources](books/hanna-a181074-binomial-exponentials/films/))

These are publication routes; available built materials are inventoried in [mathesis-materials.json](https://papers.trureturing.org/10.5281-zenodo.24408310-proving-hanna-s-conjecture-in-oeis-a181074-comments-2-october-2010/mathesis-materials.json).

## Book and formalization

Catalog formalization status above is separate from the statement comparisons below. A nearby declaration does not verify the complete written result.

| Book result | Comparison with formal base | Compared declaration |
|---|---|---|
| `a181074-exact` | same | `D5/S1/Recurrence/Algebraic/HannaA181074Integrality.result` |
| `array-criterion` | variant | `D5/S1/Recurrence/Algebraic/HannaA181070Integrality.integralGeneric` |
| `coefficient-lift` | variant | `D5/S1/Recurrence/Algebraic/HannaA181070Integrality.coeffLift` |
| `powered-array` | special case | `D5/S1/Recurrence/Algebraic/HannaA181070Integrality.variableExponent` |
| `general-integrality` | special case | `D5/S1/Recurrence/Algebraic/HannaA181074Integrality.result` |
| `reflected-integrality` | special case | `D5/S1/Recurrence/Algebraic/HannaA181080Integrality.result` |
| `eight-exponentials` | special case | `D5/S1/Recurrence/Algebraic/HannaA181074Integrality.result` |
| `a181070-exact` | same | `D5/S1/Recurrence/Algebraic/HannaA181070Integrality.result` |
| `a181080-exact` | same | `D5/S1/Recurrence/Algebraic/HannaA181080Integrality.result` |
| `eight-logarithms` | variant | `D5/S1/Recurrence/Algebraic/DoldExponentialIntegrality.integral_exp_of_dold` |
| `bivariate-product` | variant | `D5/S1/Recurrence/Algebraic/HannaA181070Integrality.integralGeneric` |
| `triangle-slices` | special case | `D5/S1/Recurrence/Algebraic/HannaA181070Integrality.result` |
| `lowered-triangles` | none | — |
| `companion-limit` | none | — |
| `array-maxima` | variant | `D5/S1/Recurrence/Algebraic/HannaA181070Integrality.variableExponent` |

Book stage: **complete**; 0 pending claims. [Statement comparisons](.mathesis/REVIEW.md).

## Repository map

| Zone | Location |
|---|---|
| Paper record | `paper.json`, `CITATION.cff`, `paper.pdf`, `manuscript/`, `formalization/nodes.json`, `LICENSES/`, `.mathesis/` |
| Content | `books/hanna-a181074-binomial-exponentials/`: Chinese/English text, figures, visualizations, videos, slides, assets |
| Machinery | Upstream and layer managed paths; update with `tbook template update` |
| Repository front | This README, changelog, contribution guide, licence, project/site/pin configuration, `template.d/` |

See [the enforced layout](docs/layer-mathesis/LAYOUT.md). Preparation run records and built outputs stay outside the committed tree.
