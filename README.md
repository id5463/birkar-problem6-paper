# Weierstrass elliptic Calabi–Yau 上的截面–判别式除子规则、ATG 一致阈值与去标记化

**Functorial divisor rules on Weierstrass elliptic Calabi–Yau varieties: a section–discriminant rule, ATG uniform thresholds, and de-marking**

Working manuscript (draft of 2026-12-25). It addresses **Problem (6)** of Birkar, *Functorial divisor rules* (arXiv:2612.25799), in the shortest-Weierstrass elliptic Calabi–Yau class over a Fano base.

## Files

| Path | Content |
| --- | --- |
| `manuscript/main.tex` | Complete LaTeX manuscript (`ctexart`, XeLaTeX; 8 sections + Chinese/English abstracts + `\input{refs}`) |
| `manuscript/refs.tex` | Inline `thebibliography` (25 items; all cited; no BibTeX needed) |
| `manuscript/main.pdf` | Rendered manuscript (137 pages; compiled with XeLaTeX, 2 passes, 0 errors / 0 undefined refs / 0 overfull) |
| `manuscript/README.md` | Compilation instructions and layout conventions |
| `draft/paper-draft.md` | Section-by-section Markdown draft (see its §9 for the latest status addendum) |
| `docs/UnifiedDivisorRules.tex` | Long technical document: module/declaration tables, audit table, residual-`\todo` list |
| `docs/TheoremsInventory.tex` | Theorem → module → audited-declaration inventory (standalone longtable) |
| `docs/README.md` | Documentation consistency pass and residual items |

## Compile

```bash
cd manuscript
xelatex main.tex
xelatex main.tex
```

Chinese text needs **XeLaTeX** (`ctexart`); `pdflatex` will not work. Only six packages are loaded: `amsmath`, `amssymb`, `amsthm`, `booktabs`, `hyperref`, `microtype`. No BibTeX/Biber run is needed.

## Main statements

Let $\pi\colon X\to B$ be the minimal short-Weierstrass elliptic Calabi–Yau $d$-fold over a Fano base $B$ with $L=\omega_B^{-1}$, $\Delta=4f^{3}+27g^{2}\in H^{0}(B,L^{12})$, and let $\sigma\subset X$ be the zero section. The paper studies the rule

$$D_c=\sigma+c\,\pi^{*}\Delta\qquad(c>0),$$

its functoriality axioms (A1 target membership, A2 isomorphism invariance, A3 divisorial base change), the consistent threshold $t<\min(1,\delta_3/c)$ via Arithmetic Tensor Geometry (ATG) height/multiplicity comparison, and the de-marking theorem: an unmarked $(1,b)$-polarised pair $(X,A)$ with $b\ge2$ cannot carry a second marked elliptic fibration $(\pi',\sigma')$ with $\sigma'\ne\sigma$; in fact $\sigma'=\sigma$ and $\pi'=\alpha\circ\pi$ for an isomorphism $\alpha$ of bases.

Highlights of the numerics (all recomputed with `sympy` during preparation):

- volume polynomials $D_c^{d}=\bigl((12c)^{d}-(12c-1)^{d}\bigr)K_B^{\,d-1}$; for $B=\mathbb P^{2}$, $D_c^{3}=9-324c+3888c^{2}$;
- division polynomials: $\operatorname{disc}_x(\psi_n)=(-1)^{(n-1)/2}\,16^{e_n}\,n^{(n^2-3)/2}\,\Delta^{e_n}$ with $e_n=\frac{(n^2-1)(n^2-3)}{24}$ (checked symbolically for $n=3,5,7$);
- worked example $y^{2}=x^{3}+5$: $\Delta=675=3^{3}\cdot5^{2}$, Sylvester determinant $=675$, Smith form $\operatorname{diag}(1,1,3,15,15)$, $\lambda h_\infty$ losses $0.542/0.896/1.247$ at $\lambda=0.5/1/2$;
- no uniform threshold: the $r$-fold $II^{*}$ family $g=s^{5}t^{5}(s+t^{m})$ has weighted $\operatorname{ord}\Delta=72m+60$ and slice order $12m+10$, so $1/(72m+60)\to0$.

## Lean 4 formalisation

All Lean artefacts live in the companion repository **`id5463/birkar-2612-25799-problem6`** (toolchain `leanprover/lean4:v4.34.1`, Mathlib v4.34.1, dependency Aglib).

Current `main` snapshot (merge commit `c61f6f380d9a16a402ee04d496b3eb8c6cac9454`, PR #51, CI run `51731661038`):

```
OK: Scanned 104 Lean files; zero sorry/admit/axiom/implemented_by/extern in code.
OK: Audited 799 declarations (18 axiom-free, 781 using only subsets of ['Classical.choice', 'Quot.sound', 'propext']).
```

Selected declarations (see `docs/TheoremsInventory.tex` and the manuscript §7 for the full tables):

- rules: `weierstrassSectionDiscriminantRule`, `sectionRule_ample_iff`, `weierstrassInfinitySectionRule`, `weierstrassWeightedSectionRule`, `weierstrassChartSectionRule`, `weierstrassSectionDiscriminantRuleFull` (`SecDiscPair`), and the unconditional `…NoInput` versions of PR #44;
- Aglib inputs discharged: `smoothRelativeDivisorIdeal : Scheme.Hom.SmoothRelativeDivisorIdeal`, `infinitySectionCartierInput : InfinitySectionCartierInput`;
- sums of divisors: `isEffectiveCartier_ker_mul` (PR #45), `flat_ker_mul_subschemeι_comp` and `isRelativeEffectiveCartier_ker_mul'` (PR #48, the unconditional relative sum), `monicPolyCartierDivisorObj_mul`, `isSMulRegular_pow`, `monicPolyCartierDivisorObj_pow` (PR #47);
- bridge: `weierstrass_snf_simultaneous_comparison` (PR #43), `weierstrass_total_mult_le` (PR #46);
- de-marking: `weierstrass_cy3_demarking`, and `weierstrass_cy3_demarking_core` with `structure DemarkingCore` (PR #49; 22 of the 25 `Prop` fields, three of them — `hπ_surj`, `hrigid`, `hF'_curve` — proved derivable, 22 minimality certificates, satisfiability model).

## Honest boundaries (what is *not* claimed)

- The de-marking theorem is proved from the `Prop` package `DemarkingInput` (`DemarkingCore` reduces it from 25 to 22 `Prop` fields, all shown minimal); the remaining geometric propositions (intersection numbers, Kodaira vanishing, adjunction, `hsecond`) are **not yet discharged** — see manuscript §8.
- The `flat` hypothesis is now derived (PR #48), but the two divisor objects of `SecDiscPair` still live on two different ambient schemes, and the integer divisor $k\sigma+p\pi^{*}\Delta$ is not yet assembled on one $d$-fold family.
- A3 is stated with the restricted quantifier ($T\to S$ with $X_T\in\mathfrak F_{\mathrm{ell}}$), which is weaker than Birkar's literal wording.
- The HMTC bridge is unconditional for the $\mathbb Z$-model presentation; the general (non-$\mathbb Z$, family-level) statement is open. External inputs G / A are cited as premises (ATG Corollary 5.9 / SimAdelic Theorem 1.3).
- $1/3444$ is a verified example of the $f=0$ reduced subfamily, not a claimed sharp constant; general $f\neq0$ is not excluded.

## Status of the draft

The manuscript is a complete, self-contained draft of the current paper. Residual working notes (audit log, port notes, hand-off) are kept locally and can be added to this repository on request.
