# FORM-21238: Disproof of Problem 1.2 on Super $(a, 3)$-Edge-Antimagic Total Labelings of Disjoint Unions of Uniform Caterpillars (Lean 4)

[![unsolved-science PR](https://img.shields.io/badge/unsolved--science-PR%20%234714-blue)](https://github.com/Okidoki9903/unsolved-science/pull/4714)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24990838.svg)](https://doi.org/10.5281/zenodo.24990838)
[![Verify Lean 4](https://github.com/sntntHb/caterpillar-super-eat-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/caterpillar-super-eat-lean4/actions/workflows/verify.yml)

Standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, zero custom axioms) formalization and complete mathematical resolution of **Section 1, Problem 1.2** (posed by Martin Bača) from S. Arumugam, M. Bača, D. Fronček, J. Ryan, and K. A. Sugeng, *Some open problems on graph labelings*, AKCE Int. J. Graphs Comb. 10(2), 2013, pp. 237–243 ([doi:10.1080/09728600.2013.12088740](https://doi.org/10.1080/09728600.2013.12088740)).

> **Note on Scope:** Exclusive sum numbers of unions of triangles and pentagons (Section 4) are excluded from this repository.

## Problem Statement (Problem 1.2)

For the graph $m S_{n_1, n_2, \dots, n_r}$ with $n_1 = n_2 = \dots = n_r = t$, determine whether there exists a super $(a, 3)$-edge-antimagic total (EAT) labeling for every $m \ge 2$, $r \ge 2$, and $t \neq 2$.

## Summary of Results (Answer: NO)

1. **Exact Modular Obstruction (`CaterpillarSuperEAT.necessary_congruence_odd`):** For all odd $m \ge 1$, odd $r \ge 3$, and odd $t \ge 3$, any super $(a, 3)$-EAT labeling of $m S_{t, \dots, t}$ satisfies

   $$-(m - 1) \le \delta \le m - 1 \qquad \text{and} \qquad 2(t - 1) \mid \bigl(2 m \delta + (t - 1)\bigr),$$

   where $\delta = a - (p + m + 3)$ and $p = m(r(t - 1) + 2)$.
2. **Infinite Non-Existence Family (`CaterpillarSuperEAT.no_super_a3_large_odd_t`):** Whenever $m \ge 1, r \ge 3, t \ge 3$ are all odd and $t > 2 m (m - 1) + 1$, $m S_{t, \dots, t}$ has **no** super $(a, 3)$-EAT labeling for any $a$.
3. **Minimal Counterexample (`CaterpillarSuperEAT.counterexample_3S999`) & Disproof (`CaterpillarSuperEAT.problem_1_2_disproved`):** The graph $3 S_{9, 9, 9}$ ($p = 78$ vertices, $q = 75$ edges) has no super $(a, 3)$-EAT labeling for any $a$, refuting Problem 1.2.
4. **Constructive Positive Theorems (`CaterpillarSuperEAT.mCat_multiplier`, `CaterpillarSuperEAT.even_r_super_a3_exists`):** Any super $(a_0, 3)$-EAT labeling of $S_{t, \dots, t}$ ($a_0 \ge 3$) lifts to $m S_{t, \dots, t}$ for every $m \ge 1$, and every even $r \ge 2$ with any $m \ge 1$ and valid $t$ has an explicit super $(m(r(t - 1) + 3) + 3, 3)$-EAT labeling.

## Exported Theorems (`CaterpillarSuperEAT.lean`)

All 6 exported theorems reside in [CaterpillarSuperEAT.lean](CaterpillarSuperEAT.lean) (1,867 lines, `Init`-only, standard axioms `[propext, Classical.choice, Quot.sound]` only):

- `CaterpillarSuperEAT.necessary_congruence_odd`
- `CaterpillarSuperEAT.no_super_a3_large_odd_t`
- `CaterpillarSuperEAT.counterexample_3S999`
- `CaterpillarSuperEAT.problem_1_2_disproved`
- `CaterpillarSuperEAT.mCat_multiplier`
- `CaterpillarSuperEAT.even_r_super_a3_exists`

See [REPORT.md](REPORT.md) for the complete proofs and prior-art audit.

## Verification

```bash
lean CaterpillarSuperEAT.lean
python3 verify_all.py
```
