# Weierstrass elliptic Calabi–Yau 上的截面–判别式除子规则、ATG 一致阈值与去标记化

**Functorial divisor rules on Weierstrass elliptic Calabi–Yau varieties: a section–discriminant rule, ATG uniform thresholds, and de-marking**

Working manuscript (draft of 2026-12-25). It addresses **Problem (6)** of Birkar, *Functorial divisor rules* (arXiv:2612.25799), in the shortest-Weierstrass elliptic Calabi–Yau class over a Fano base.

## Files

| Path | Content |
| --- | --- |
| `manuscript/main.tex` | Complete LaTeX manuscript (`ctexart`, XeLaTeX; 8 sections + Chinese/English abstracts + `\input{refs}`) |
| `manuscript/refs.tex` | Inline `thebibliography` (25 items; no BibTeX needed) |
| `manuscript/main.pdf` | Rendered manuscript (166 pages; compiled with XeLaTeX, 2 passes, 0 errors / 0 undefined refs / 0 overfull / 0 missing characters) |
| `manuscript/README.md` | Compilation instructions and layout conventions |
| `paper30/` | 30-page companion paper (`main.tex`, `refs.tex`, `main.pdf`; 30 pages): compact natural-language account of the section–discriminant rule, HMTC comparison and de-marking at the final Lean snapshot |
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

Current `main` snapshot (final frozen merge commit `72f16d9b515dc3ce13f2c6995fa39a3690121410`, short hash `72f16d9b515d`, PR #69; **PRs #27–#69 all merged**, PR #18 closed unmerged so there are **no open PRs**; main CI run **`51784571081`**, `success`):

```
OK: Scanned 119 Lean files; zero sorry/admit/axiom/implemented_by/extern in code.
OK: Audited 1437 declarations (51 axiom-free, 1386 using only subsets of ['Classical.choice', 'Quot.sound', 'propext']).
```

`119 = 118 + 1` (`BirkarProblem6/` modules plus root `BirkarProblem6.lean`; `Audit.lean` itself holds all 1437 `#print axioms` directives and is not in the lexical scan list). Historical snapshots (such as PR #47's `103` files / `739` declarations, commit `12d976e4…`, run `51653710545`, and PR #51's `104` files / `799` declarations, commit `c61f6f38…`, run `51731661038`) are historical records only.

Selected declarations (see `docs/TheoremsInventory.tex` and the manuscript §7 for the full tables):

- rules: `weierstrassSectionDiscriminantRule`, `sectionRule_ample_iff`, `weierstrassInfinitySectionRule`, `weierstrassWeightedSectionRule`, `weierstrassChartSectionRule`, `weierstrassSectionDiscriminantRuleFull` (`SecDiscPair`), and the unconditional `…NoInput` versions of PR #44;
- Aglib inputs discharged: `smoothRelativeDivisorIdeal : Scheme.Hom.SmoothRelativeDivisorIdeal`, `infinitySectionCartierInput : InfinitySectionCartierInput`;
- sums of divisors: `isEffectiveCartier_ker_mul` (PR #45), `flat_ker_mul_subschemeι_comp` and `isRelativeEffectiveCartier_ker_mul'` (PR #48, the unconditional relative sum), `monicPolyCartierDivisorObj_mul`, `isSMulRegular_pow`, `monicPolyCartierDivisorObj_pow` (PR #47);
- bridge: `weierstrass_snf_simultaneous_comparison` (PR #43), `weierstrass_total_mult_le` (PR #46);
- de-marking: `weierstrass_cy3_demarking`, and `weierstrass_cy3_demarking_core` with `structure DemarkingCore` (PR #49; 22 of the 25 `Prop` fields, three of them — `hπ_surj`, `hrigid`, `hF'_curve` — proved derivable, 22 minimality certificates, satisfiability model).

Further audited modules merged since PR #51 (all listed with representative declarations in manuscript §7 table groups G–H):
- **New modules (`StringTheory/` and `Rules/` and `TensorGeometry/`)**: `WeierstrassDemarkingDischarge` (PR #52, 32 audited entries; model-level 22 fields, combinatorial `h0`/`h0ω` in that file), `WeierstrassDivisionPoly` (PR #50, 53 audited; `ψ₃` discriminant symbolic over `ℤ[a,b]`, non-principal `(3,a²)` — **`ψ₅` discriminant closed form not formalized**, CAS reference only), `WeierstrassCommonAmbientRule` (PR #57, 67 audited; common-ambient `commonAmbientLinearCombObj` and corrected coefficient-point pullback `weierstrassDiscIdealUniv_comap_coeffPoint`), `WeierstrassOpenSubfunctorA3` (PR #56, 107 audited; `D(Δ)` open base abbreviated `weierstrassSmoothParamSchemeA3`, literal A3 base-change closure `OpenKltMinLocus.baseChange_isUnit_discriminant` on explicit open data, `(4,6)` closed non-minimality loci, upgraded pseudo-rule/groupoid/`G_m` scaling), `WeierstrassDemarkingGen` (PR #55, 67 audited; parameterized `DemarkingGen`/`weierstrass_gen_demarking`, 10 `DelPezzoFamily` numerical families and `d≥4` volumes, sharpness/non-`(1,b)`/torsion counterexamples; same PR `gate.sh` `mktemp` E2BIG fix), `WeierstrassReconstructibility` (PR #60, 25 audited; numerical `weierstrassBound_reconstructs`, `f=0` two-to-one, decoupled polarisation failure), `GeneralHMTCBridge` (PR #58, 44 audited; general/ramified DVR Smith and `diagLoss` derivative results, explicit `structure PriceInput` hypothesis bundle, `uniform_family_codim1_klt_threshold`, `2×2×2` Cayley hyperdeterminant comparison), `WeierstrassNumericalAlignment` (PR #59, 25 audited; `Φ_{1/k}` grid, `NumericalData` target instance, 10 Kodaira `ord`/`fiberLct`/`deltaLct` and 10 del Pezzo `c=1/4` volumes), `Cy3CodimTwoCollision` (PR #64, 20 audited + PR #66, 3 audited: no codim-1 `(4,6)` witness, weights `(2(6m+5),3(6m+5),6m,6)`, log discrepancy `1−(72m+60)u`, exact ceiling `weierstrass_codimTwo_delta3_threshold`, `1/636` for `m≤8`, `CodimTwoLctLowerInput`, `codimTwo_no_uniform_lct_lower_bound`; BSD citations), `WeierstrassQuasiFinite` (PR #63, 25 audited; exact `Module.finrank` dimensions `91/190/703/281`, `b_eq_inter_sigma_sub` giving `b = I(A,σ) − I(σ,σ)`, discriminant homogeneity, `f≠0` collision `Δ=31`), `WeierstrassDemarkingDischarge2` (PR #67, 22 audited; `DemarkingCore2` with only 9 numerical `Prop` fields and 13 discharged by theorems, real `Sheaf.H` `p2CohH0`, `demarkingCore2Full` proving 22/22, hypothesis-free `weierstrass_cy3_demarking_discharge2`), `WeierstrassRelativeStructure` (PR #69, 31 audited; merge `72f16d9b515dc3ce13f2c6995fa39a3690121410`, PR CI run `51783410898` success and main run `51784571081` success: (1) `σ|_σ ≅ ω_B` via `Ports.Adjunction` — `infinitySmoothSection_normal_nonempty_iso_canonical`, `infinitySmoothSection_normal_iso_unit`; (2) chart `3σ` version on `D(h)` via `shortCurve_chartV_mul_factor` and `infinitySmoothEval_ker` giving Cartier ideal-kernel powers `iv.ker = iu.ker^3` and `iv.ker = iσ.ker^3` (`shortCurveLocalDivV_ker_eq_pow`, `shortCurveLocalDivV_ker_eq_sigma_ker_pow`, `div(z)=3σ`); (3) smooth-chart `K_{X/S}=0` via `smoothChart_omega_iso_unit` and `smoothChart_relativeCanonical_classOf_eq_zero`);
- **New `Ports/` modules**: `Ports/Adjunction` (PR #53, 6 audited: canonical adjunction via Aglib purity), `Ports/Intersection` (PR #54, 81 audited: `IsHyperbolicSectionFibrePair`, `picInter`, `ℙ²`/`Bl_p ℙ²` models and `SectionFibreIntersectionFacts` — `PicEulerSurface.inter_add_right` is an explicit field), `Ports/Kodaira` (PR #62, 30 audited: real `CategoryTheory.Sheaf.H`, Kodaira vanishing on `ℙⁿ` over any commutative ring, canonical-sheaf Serre duality, `p2H0ω`, `demarkingCoreKodairaFano`);
- **Zero-audit-delta merges**: PR #61 (Aglib native CI cache), PR #65 (ColdPrice provenance, AxiomMath/MMP `NOTICE`, `openai/math` `v4.34.1` toolchain docstrings, pointers to `isRelativeEffectiveCartier_ker_mul'`), PR #68 (records PR #18's closure on 2026-12-25 in repo README and audit doc).

## Honest boundaries (what is *not* claimed)

- The original de-marking theorem `weierstrass_cy3_demarking` is proved from `DemarkingInput` (25 `Prop` fields). `DemarkingCore` (PR #49) reduces this to 22 `Prop` fields (3 dropped fields proved derivable; 22 minimality certificates), and `DemarkingCore2` (PR #67) reduces the structured-model premise to **only 9 numerical `Prop` fields** (11 data fields) with the other **13 `Prop` fields discharged by theorems**. On the concrete model `demarkingCore2Full` all 22/22 `Prop` fields are proved, giving hypothesis-free `weierstrass_cy3_demarking_discharge2` (real `Sheaf.H` cohomological `p2CohH0` and `p2H0ω`, Euler-characteristic intersection on `Bl_p ℙ²`). **Boundary**: the model total set is still `dcBase k × k` (`ℙ²_k × 𝔸¹_k`), **not a Weierstrass CY3 scheme**; in model data `σ'=σ` so `hsecond` is vacuous; on a genuine Weierstrass CY3 scheme the geometric numerical fields (notably global `hnef` and a non-vacuous geometric `hsecond`) and closed-subscheme/family equality remain open (manuscript §8).
- The relative-sum `flat` hypothesis is **derived**, not an open assumption (PR #48 `isRelativeEffectiveCartier_ker_mul'` and `flat_ker_mul_subschemeι_comp`; PR #41's `hflat` is kept only for compatibility). PR #57 also builds common-ambient `kD₁+mD₂` and corrected coefficient-point pullback of `Δ`, but its global carrier is the dimension-1 universal curve or abstract environment; the **global `d`-fold `Proj` scheme-level model** over a general base `B`, `MCl` divisorial pullback and geometric `smmObj` remain open.
- The three `Ports/` modules have explicit scope: `Ports/Adjunction` assumes local Noetherian ambient; `Ports/Intersection` takes bi-additivity `PicEulerSurface.inter_add_right` as an explicit field and models intersection on `ℙ²`/`Bl_p ℙ²` (not a CY3); `Ports/Kodaira` proves Kodaira vanishing on `ℙⁿ` over any ring and Serre duality on `ℙⁿ` over a field (general arbitrary-`X` `KodairaSerreDual` is **not** claimed; in `demarkingCoreKodairaFano` `h0ω` is cohomological while `h0` is still combinatorial).
- **Relative structural identities (PR #69 scope)**: of the four relative structural identities, **three are now chart-level Lean theorems** — (1) `σ|_σ ≅ ω_B` via `Ports.Adjunction` (`infinitySmoothSection_normal_nonempty_iso_canonical`, `infinitySmoothSection_normal_iso_unit`), (2) the chart `3σ` divisor version on `D(h)` (ideal-sheaf/Cartier kernel cube identities `iv.ker = iu.ker^3` and `iv.ker = iσ.ker^3`), and (3) smooth-infinity-chart `K_{X/S}=0` (`smoothChart_relativeCanonical_classOf_eq_zero` in `PicardGroup`). **The fourth, the pushforward decomposition `π_*O(1) ≅ O ⊕ L^{-2} ⊕ L^{-3}`, remains docstring prose** (needs relative `Proj` pushforward; Aglib `twistingSheaf` is for `ProjectiveSpace`). Also left as remark/prose: the global `PicardGroup` identity `3•[σ] = [O(1)]` is **only a remark** (the Aglib pin has no global `O(1)` for `Proj (grading W)`), and global smooth-locus gluing of `K_{X/S}=0` is prose. Scheme `IsAmple` of `D_c`, full klt (`Vendor/LogPairs` `IsKlt` not connected to the thresholds) and **family-level slc** remain open.
- A3 is stated with the restricted quantifier (`T→S` keeping `X_T` in the Weierstrass class), which is weaker than Birkar's literal wording. PR #56 proves literal A3 base-change closure on `totalOpens` of explicit open data `OpenKltMinLocus`, but `kltOpens`/`minOpens` are supplied open sets (general MMP klt-openness not derived) and the literal A3 quantifier plus equality on the full moduli functor in `MCl` remains open.
- PR #58 proves general DVR Smith/multiplicity/`diagLoss` results and defines `PriceInput` as an explicit **hypothesis bundle** (`structure`, not an axiom or proof of G/A). The **general HMTC bridge** from an `MCl`/Mumford presentation to `D_c` with `PriceInput.height` uniformly controlled by `Ξ` on families (non-DVR, non-`ℤ`/`k[t]`) is still open.
- §3.3 combinatorial/dimension results (PR #63) and the numerical `reconstruction_criterion` instance (PR #60) are proved, but **geometric Torelli** / quasi-finiteness on coarse moduli spaces and `MCl`-level reconstructibility for `D_c` are open (`moduli_morphism_exists_unique` still takes `CoarseModuliSpace` as input).
- External inputs **G** (ATG Corollary 5.9 `modular:cor:hilbert`) and **A** (SimAdelic Theorem 1.3 `thm:A3`) are cited as external preprint premises: **neither G nor A is formalized in `openai/math`** (by OpenAI's own scope docs `lean/docs/382.md` L24, `lean/docs/379.md` L17, `lean/docs/385.md` L14). `openai/math`'s Lean proves downstream headline results (ERH/RH, abc, Beal, BSD rank equality) through **weaker price mechanisms** (e.g. `ColdPrice.exists_pf`, `HeightPrice.exists_price`, BSD's internal product-formula systems), not G/A. Toolchain correction: `openai/math`'s `lean/lean-toolchain` is **`v4.34.1`** and its Mathlib pin is **`d13f23b723b8a846827a245b89c10fc7d3f11612`** — **identical to our repo**, not `v4.36.0` (the `v4.36.0` attribution belongs only to `atlas-lean` and `AxiomMath/MMP`).
- `1/3444` is a verified example of the `f=0` reduced subfamily, not a claimed sharp constant; general `f≠0` is not excluded. Generalizations (`DemarkingGen`, 10 del Pezzo families, `d≥4`) are currently parameterized skeletons/numerical families plus sharpness counterexamples; scheme-level geometric instances on actual del Pezzo surfaces / general Fano `(d-1)`-folds, and any extension to all of `𝔉_slc`, are outside what is claimed here.

## Status of the draft

The manuscript is a complete, self-contained draft of the current paper. Residual working notes (audit log, port notes, hand-off) are kept locally and can be added to this repository on request.
