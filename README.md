# C2/D2 Reduction for Relative Direct-Injectivity (`FORM-20821`, Problem 11.7, Lean 4)

[![Lean 4](https://img.shields.io/badge/Lean-v4.36.0-blue.svg)](https://lean-lang.org/) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25543135.svg)](https://doi.org/10.5281/zenodo.25543135)
[![Dependencies](https://img.shields.io/badge/Dependencies-Init--only-brightgreen.svg)](RelativeDirectInjective.lean)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Unsolved Science PR #4999](https://img.shields.io/badge/Unsolved%20Science-PR%20%234999-purple.svg)](https://github.com/Okidoki9903/unsolved-science/pull/4999)

Machine-checked standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports) resolution of the C2/D2 reduction question in **Problem 11.7 (Direct-Injectivity Relative to a Proper Class)** from:

> R. J. Pandey and A. K. Pandey, *Purity in Module Theory and Its Relatives: A Survey of Foundations, Recent Advances and Open Problems*, *Scholars Journal of Physics, Mathematics and Statistics* 13(10) (2026), 331–349, DOI `10.36347/sjpms.2026.v13i10.002` (catalog ID `FORM-20821`).

## Target Question (Problem 11.7, pp. 344–345)

> For a proper class $\mathcal{P}$, call $M$ $\mathcal{P}$-direct-injective if every $\mathcal{P}$-submodule of $M$ that is isomorphic to a direct summand of $M$ is a direct summand, and define $\mathcal{P}$-direct-projective dually. For which pairs $(R, \mathcal{P})$ is every $\mathcal{P}$-direct-injective module $\mathcal{P}$-injective? **When do the two notions reduce to the classical C2 and D2 conditions?**

We completely resolve the second standalone question (*"When do the two notions reduce to the classical C2 and D2 conditions?"*), proving both the exact general reduction characterizations and a sharp asymmetry counterexample showing that the "enough relative injectives" hypothesis cannot be dropped for individual C2 reduction. The first question of Problem 11.7 remains open.

## Main Results

Let $R$ be any associative unital ring and $\mathcal{P}$ a proper class of short exact sequences in $R$-Mod (Buchsbaum–Sklyarenko axioms):

1. **C2 Reduction (`c2_reduction_iff_all`):** If every $\mathcal{P}$-direct-injective left $R$-module is C2, then every $\mathcal{P}$-injective module is injective (`pDirectInjective_eq_C2_imp_pInjective_eq_injective`). Whenever $\mathcal{P}$ has enough $\mathcal{P}$-injectives (in particular, for every injectively cogenerated proper class `injCogen_hasEnoughPInjectives`, including all tensor-type purities), every $\mathcal{P}$-direct-injective module is C2 **if and only if** $\mathcal{P}$ consists of all short exact sequences.
2. **D2 Reduction (`d2_reduction_iff_all`):** Dually, if every $\mathcal{P}$-direct-projective left $R$-module is D2, then every $\mathcal{P}$-projective module is projective (`pDirectProjective_eq_D2_imp_pProjective_eq_projective`). Whenever $\mathcal{P}$ has enough $\mathcal{P}$-projectives (in particular, for every projectively generated proper class `projGen_hasEnoughPProjectives`), every $\mathcal{P}$-direct-projective module is D2 **if and only if** $\mathcal{P}$ consists of all short exact sequences.
3. **Simultaneous Reduction (`both_reduction_iff_all`):** Whenever $\mathcal{P}$ has either enough $\mathcal{P}$-injectives or enough $\mathcal{P}$-projectives (covering every purity defined by a class of test modules in Pandey & Pandey 2026), the two notions simultaneously reduce to classical C2 and D2 **if and only if** $\mathcal{P}$ consists of all short exact sequences.
4. **Sharp Asymmetry Counterexample (`P_Q_ne_all`, `P_Q_d2_fails`, `P_Q_c2_holds`):** Without enough $\mathcal{P}$-injectives, C2 reduction does **not** force $\mathcal{P}$ to be all short exact sequences. Over the discrete valuation ring $`R = \mathbb{Z}_{(2)}`$ with fraction field $\mathbb{Q}$, the projectively generated proper class $`\mathcal{P}_{\mathbb{Q}}`$ satisfies:
   - $`\mathcal{P}_{\mathbb{Q}}`$ is strictly smaller than the class of all short exact sequences (`P_Q_ne_all`);
   - $`\mathcal{P}_{\mathbb{Q}}`$-direct-projective does **not** reduce to classical D2 (`P_Q_d2_fails`);
   - **Every** $`\mathcal{P}_{\mathbb{Q}}`$-direct-injective $`\mathbb{Z}_{(2)}`$-module is C2 (`P_Q_c2_holds`).

## Repository Contents

- [`RelativeDirectInjective.lean`](RelativeDirectInjective.lean): Standalone pure Lean 4 (`v4.36.0`, `Init`-only, 5,129 lines, zero external imports, zero custom axioms, 10 audited main theorems).
- [`lean-toolchain`](lean-toolchain): `leanprover/lean4:v4.36.0`.
- [`verify_all.py`](verify_all.py): Portable Python 3 stdlib-only verification suite (live Lean 4 compilation, `#print axioms` audit, independent algebraic checks, static hygiene).
- [`REPORT.md`](REPORT.md): Detailed technical report and literature novelty audit.
- [`LICENSE`](LICENSE): MIT License.

## Verification

```bash
lean RelativeDirectInjective.lean
python3 verify_all.py
```

## Citation

- **Version DOI (`v1.0.0`):** [10.5281/zenodo.25543135](https://doi.org/10.5281/zenodo.25543135)
- **Concept DOI (all versions):** [10.5281/zenodo.25543134](https://doi.org/10.5281/zenodo.25543134)
- **Zenodo Record:** https://zenodo.org/record/25543135
