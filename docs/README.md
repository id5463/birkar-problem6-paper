# `birkar-paper-draft` — working LaTeX draft

**Working title.** *Height–Multiplicity Thresholds for Canonical Divisor Rules:
A Unified Framework via Fitting Ideals, Jet Determinants and Arithmetic Tensor
Geometry.*

**Status.** First-pass working draft. Deliberately over-written (the plan is to
cut it down for a "四区" target journal). Everything that could not be verified
from the local sources is flagged with `\todo{...}` and renders in red; every
snapshot number taken from a repository README or project brief is flagged
with `\snapshot{...}` and renders in blue italics.

**No local `pdflatex`, `lake` or `lean` was run.** Only source files were
written. All Lean declaration names quoted in the draft were read out of the
local source trees (`I:\birkar-p0-work\tree_full\BirkarProblem6\`,
`I:\birkar-psi-staging\BirkarProblem6\`).

**Docs consistency pass (2026-12-25).** Birkar section pointers, the
bibliography, the Lean audit snapshot and the Lean-module tables of
`UnifiedDivisorRules.tex` and `TheoremsInventory.tex` (and matching entries
here) were updated in a documentation-only pass — still **no `pdflatex`,
`lake` or `lean` run**, and no file in the Lean repository modified.  For
newly added post-PR #30 modules the local Lean checkout (at `80106779`) is
too old, so declaration names were taken from the verified `main` records
(`HANDOFF.md` §13 and the task's verified snapshot records at commit
`c61f6f38`); pre-PR #30 module names and headers were checked against local
`.lean` files.  Every change and every unresolved item is logged in
`docs-cleanup-notes.md`.  On 2026-12-25 `README.md` was accidentally
corrupted by a bad PowerShell replace turning every `(` into `P`; it was
restored from the verified clean text and re-synced to commit `c61f6f38`
(#48) below (see the one-line log entry in `docs-cleanup-notes.md`).

---

## Files

| File | Size | What it is |
| --- | ---: | --- |
| `UnifiedDivisorRules.tex` | 5790 lines | Main paper source: abstract, 8 sections, 4 appendices, inline `thebibliography` (14 bibitems). |
| `TheoremsInventory.tex` | 419 lines | Standalone theorem → module → audit inventory (longtable; its newer-module rows cover the **#27–#49** module set with block header label `PRs #27--#49` (including the PR #45–#49 rows added 2026-12-25), plus shared preamble macros), plus the consolidated residual `\todo` list. Snapshot numbers refreshed to `c61f6f38` / 104 / 799. |
| `Problem6-novelty-notes.md` | 119 lines | Novelty-audit evidence file (written by the parent agent, not by this draft pass): exact Birkar line ranges for what the paper already contains, and the resulting positioning rules. Read it alongside the paper. |
| `flat-notes.md` | notes | Port log for #48 and line-by-line TauCeti (Apache-2.0) attribution for `flat_ker_mul_subschemeι_comp` / `isRelativeEffectiveCartier_ker_mul'` (author notes of #48). |
| `demark-core-notes.md` | notes | `DemarkingCore` (#49) design, minimality and survey of external Lean formalisations (Kodaira vanishing, Néron–Severi, Fano rigidity) (author notes of #49). |
| `README.md` | this file | Draft notes, current Lean snapshot and #27–#49 module coverage, structure map, compile instructions, residual `\todo` list, open/blocked items. |
| `docs-cleanup-notes.md` | report | Change-by-change log and unresolved items for the documentation consistency clean-up. |

**Provenance of the Birkar citations.** All section/label/line references to
Birkar's paper in `UnifiedDivisorRules.tex` and `TheoremsInventory.tex` were
read directly from the local source
`I:\birkar-2026-paper\.source\src\canonical-marking-modular-compactification-12.tex`
(total 7429 lines).  The ones used most heavily are: Problem (6) at 514–542,
the "extending well beyond" sentence at 545–547, §4 *Sheaf cokernel rules* at
1822–2620 (`prop-determinantal-divisor` 1846,
`prop-determinantal-divisors-families` 2071,
`thm-relative-cokernel-div-with-boundary` 2166,
`thm-cokernel-functorial-div-rules` 2451), `eq-relative-jet-evaluation` 2818,
`prop-relative-jet-divisors` 2969, the evaluation bundle and Gaussian map
6653–6717, the Hessian example 6567–6581, `lem-wronskian` 6725–6753, and
`cor-relative-wronskians` 6858–6897 (with the genus-one statement at 6882 and
6892–6896: $m=\ell-1$, $\deg R_m=\ell^2$).  Line numbers quoted from Birkar's
source were left unchanged; section numbers were re-checked directly against
that file:

* §2.2 *Polarised minimal models* at line 731 (`Φ_c` at 739), §2.4 *Stable
  minimal models* at line 934 (**not** §2.6).
* §3.1 *Functorial divisor rules* at 997, §3.2 *Numerical data* at 1219, §3.3
  *Moduli morphisms, Torelli problems, and reconstructibility* at 1287
  (finite Torelli / quasi-finiteness of `ρ_R` at **1350–1356**, i.e. §3.3, not
  §3.7), §3.4 *Compactification of moduli spaces* at 1493.
* §4 *Sheaf cokernel rules* at 1822, with §4.4 *Cokernel functorial divisor
  rules* at **2447** (cokernel was sometimes cited as §5 — fixed to §4 / §4.4).
* §5 *Jet evaluation rules* at 2627, with §5.2 at **2964** (`prop-relative-jet-divisors`
  at 2969; jet was sometimes cited as §6 — fixed to §5).
* §6 *Examples and applications*: §6.10 *Evaluation bundles* at **6653**
  (snake lemma at line 6707 — the draft's **"§6.10 snake lemma" is already
  correct** and was kept), §6.11 *Wronskians* at 6720.
* Line 100 `\title` is *Functorial divisor rules and moduli of polarised
  varieties*, confirming `BirkarSecond` was a duplicate of `Birkar2026` (now
  merged).  Birkar's `Thm. 1.14` for the projective coarse moduli space
  `M_slc(Ξ)` is `\cite{Birkar-Moduli}` (*Moduli of algebraic varieties*,
  `arXiv:2211.11237`, bibkey `BirkarModuli` in our draft), cited at lines 980
  and 1504 — not Theorem 1.14 of `Birkar2026` itself.  Kollár's
  Definition–Theorem 4.7 (line 800), Definition 4.68 (lines 802, 1202) and
  Theorem 4.76 (line 1205) are all in `Kollar-Moduli` = Kollár, *Families of
  Varieties of General Type*, Cambridge Tracts **231** (2023), **not** CT 200
  (2013).

---

## Current Lean snapshot and what is / is not formalised (PRs #27–#49)

**Current audit snapshot (`main` HEAD).** As of commit `c61f6f38` (PR #51 gate-axiom-regex fix; PR #48 and #49 just before);
#45–#47 just before), i.e. full merge commit
**`c61f6f380d9a16a402ee04d496b3eb8c6cac9454`** (**PR #51**, current `main` HEAD; merge
commit of **PR #49** **`e433867d1ddeb0674c7830dcc896ace3bfb600dc`** merged immediately
before it, and **PRs #45–#47** merged just before that):

* **`main` gate result: 104 Lean files scanned / 799 audited declarations
  (18 axiom-free, 781 using only subsets of `[propext, Classical.choice, Quot.sound]`)**
  (note `18 + 781 = 799`; the intermediate pre-#48 figure 794 is superseded).
* **CI gate run: `51731661038`** (post-merge `main` run for #48, success).
* Historical progression (not current numbers): #49's `main` run was `51725223229`
  (104 files / 794 declarations then, superseded by 799); #47's was `51653710545`
  (103 / 739 then); #44's merge was `afdf53b653...` (103 / 735 then).  All older counts
  (`517 / 11 / 506`, `735`, `739`, `794`) and gate runs (`50999157039`, `51649172660`)
  are superseded by the `104 / 799` (`18`/`781`) figures and run `51731661038` above.
  Those `104 / 799` and `c61f6f38` / `51731661038` numbers were also refreshed into
  `UnifiedDivisorRules.tex` (§7.1 and App. C) and `TheoremsInventory.tex` by the main agent.

**Module tables pointers (and what those tables currently list).**

* `UnifiedDivisorRules.tex` §7.2 module architecture longtable (`tab:modules`) and Appendix C `tab:audit` (theorem → module
  → Lean declaration table, ~120 original data rows plus the appended newer-module blocks) list the original formalisation
  modules plus the **#27–#49** module set, including the **PR #45–#49** rows added in the 2026-12-25 docs update
  (`isEffectiveCartier_ker_mul`; `weierstrass_total_mult_le`; `isSMulRegular_pow`, `monicPolyCartierDivisorObj_pow`;
  `flat_ker_mul_subschemeι_comp`, `isRelativeEffectiveCartier_ker_mul'` plus the 10 `CartierSumFlat` lemmas; the PR #49
  `WeierstrassDemarkingCore` rows); the old `isRelativeEffectiveCartier_ker_mul` row marks `hflat` as **derivable (PR #48), not an open hypothesis**; snapshot numbers are `c61f6f38` / 104 / 799.
* `TheoremsInventory.tex` standalone longtable likewise carries the newer-module blocks with header label
  `PRs #27--#49`, the PR #45–#49 rows, the `c61f6f38` / 104 / 799 audit row, and the `flat` status cell
  updated to `hflat` derivable (PR #48).
* This README summary (covering **#27–#49**) and the `.tex` tables now agree: the `.tex` tables carry the
  corresponding PR #45–#49 rows and the updated `flat` status, so the summary below is no longer the only
  authoritative source for #45–#49.

**What landed in PRs #27–#49 (module coverage).**

* **PRs #27–#43 (already tabulated in `tab:modules` / App. C / `TheoremsInventory.tex`):**
  affine formal-class `kσ + pπ^*Δ` rule and `sectionRule_ample_iff` (`Core/WeierstrassSectionDiscriminantRule`,
  #27/#28, formal `SecDiv` label); `weierstrassDiscriminantRuleScheme` (#29, over `Spec ℤ` — see
  caveat below); infinity section closed immersion and Cartier object (#30); scheme `σ`-rule
  (#31) and weighted `kσ` rule `SecDiscDiv` / `weierstrassWeightedSectionRule` (#32); demarking
  `DemarkingInput` and `weierstrass_cy3_demarking` / `weierstrass_cy3_reconstruct_sigma`
  (`StringTheory/WeierstrassDemarking.lean`, #33); chart input (`ChartSectionInput`,
  `chartSectionInput_of_std`, #34); concrete `y² = x³ + 5` price/SNF example
  (`Core/WeierstrassPriceExample.lean`, `sylvesterCubic_zero_five_snF`, `weierstrassVolCoeff3`, #35 — explicit SNF);
  chart relative-Cartier divisor rules context (#36); ideal-module pullback to chart (#37);
  global local rank one from `SmoothRelativeDivisorIdeal` (`infinitySection_idealModule_isLocallyRankOne`,
  `infinitySectionCartierInput_of_std`, #38); monic principal divisor sums
  (`isSMulRegular_mul`, `monicPolyCartierDivisorObj_mul`, #39); `OfStd` rules (#40); relative
  Cartier sum with `flat` hypothesis (`isRelativeEffectiveCartier_ker_mul`, #41 — now
  superseded by `…ker_mul'` below, old theorem kept); parameter-space rule
  `weierstrassSectionDiscriminantRuleFull` with `SecDiscPair` / `SecDiscPairIso` (#42); and
  the ℤ Sylvester bridge `weierstrass_snf_simultaneous_comparison` (`StringTheory/WeierstrassBridge.lean`, #43).
* **PR #44 (`Rules/WeierstrassUnconditional.lean`, merge `afdf53b653e122e45ab7703ff3a80badda06295c`):**
  `smoothRelativeDivisorIdeal : Scheme.Hom.SmoothRelativeDivisorIdeal` and
  `infinitySectionCartierInput : InfinitySectionCartierInput` — **discharged, not
  assumptions** (proved from Aglib's `idealModule_isLocallyRankOne_of_smooth_of_finite_flat`);
  unconditional `…NoInput` rules: `weierstrassInfinitySectionRuleNoInput`,
  `weierstrassWeightedSectionRuleNoInput`, `weierstrassChartSectionRuleNoInput`,
  `weierstrassSectionDiscriminantRuleFullNoInput` (only `IsQuasicoherent` typeclass instance
  parameters remain, plus explicit `IsQuasicoherent` instances on some objects).  Also included
  in the docs table annotations are `weierstrassInfinitySectionRuleOfStd` / `weierstrassWeightedSectionRuleOfStd`
  (#40) and `weierstrassChartSectionRule` context (#36).
* **PR #45 (`Rules/CartierZeroDivisorSum.lean`, merge `47ed62b2391efca7bbf451499588a81bfa421001`):**
  `isEffectiveCartier_ker_mul` — the product ideal subscheme `i₁.ker * i₂.ker` is
  **absolutely effective Cartier** (closed immersion + local rank one), **no flatness needed**.
* **PR #46 (`StringTheory/WeierstrassBridge.lean`, merge `9d546fd1c4ba445733aa8f245f820f3f9a521e01`):**
  `weierstrass_total_mult_le` — from the same Smith data of the `5×5` Sylvester presentation,
  via `total_mult_le_of_simultaneous_comparison`, gives total multiplicity
  `∑_{p∈S} ∑_{j:Fin 5} ν_p(d_j)·log p ≤ 5(log‖Φ‖_F − log 5/2)` (ℤ-model instance).
* **PR #47 (`Rules/CartierDivisorSum.lean`, merge `12d976e4ac5e441127851b77d533c53555493fb5`):**
  `isSMulRegular_pow` and `monicPolyCartierDivisorObj_pow` — powers of regular elements and
  `k`-fold powers of monic principal Cartier zero divisors (`Z(f^k)`).
* **PR #48 (`Rules/CartierZeroDivisorSum.lean`, helpers in `CartierSumFlat` namespace; merge
  `c61f6f380d9a16a402ee04d496b3eb8c6cac9454`, current HEAD):**
  `flat_ker_mul_subschemeι_comp` proves `Flat ((i₁.ker * i₂.ker).subschemeι ≫ p)` from flatness
  of each summand (`h₁ : Flat (i₁ ≫ p)`, `h₂ : Flat (i₂ ≫ p)`) and local rank one (only `k₁`
  mathematically needed; `_k₂` position kept in signature).  Consequently
  **`isRelativeEffectiveCartier_ker_mul'`** (with trailing prime) **is the unconditional
  relative sum theorem**: given two `IsRelativeEffectiveCartier` hypotheses it proves
  `IsRelativeEffectiveCartier (i₁.ker * i₂.ker).subschemeι p` with **no `flat` hypothesis
  parameter**.  The old `isRelativeEffectiveCartier_ker_mul` (with `flat`) and
  `isEffectiveCartier_ker_mul` are **kept unchanged for compatibility**; existing callers such
  as `WeierstrassSectionDiscriminantRuleFull` can optionally switch to the prime version.
  Supporting lemmas are **ports from TauCeti (Apache-2.0)** with full attribution recorded in
  `flat-notes.md` (TauCeti files `RingTheory/Flat/Extensions.lean`, `QuotientRegular.lean`,
  `IdealSheaf/BaseChange.lean`, `IdealSheaf/Affine.lean`, `EffectiveCartierDivisor/Sum.lean`,
  `Basic.lean`; local generators taken from Aglib's `exists_affine_regular_idealGenerator_of_isLocallyRankOne`).
* **PR #49 (new module `StringTheory/WeierstrassDemarkingCore.lean`, merge
  `e433867d1ddeb0674c7830dcc896ace3bfb600dc`):** does not modify `WeierstrassDemarking.lean` or
  `DemarkingInput`.  Defines `structure DemarkingCore` with the same 21 data fields but only
  **22 of the 25 `Prop` fields** of `DemarkingInput`.  The three dropped fields are **proved
  derivable**: `hπ_surj` (from `hsec.1`), **`hrigid`** (**Fano rigidity** — derived via the
  intersection/numerical chain, `hdeg`, `curve_pullback_is_point`, image a singleton,
  anti-factorisation `β`, surjectivity and `demarkingCore_bijective_of_comp` giving `α` an
  isomorphism) and `hF'_curve` (derived via `σ' ⊆ σ` and `β` injective back to `hF_curve`).
  - Conversion and demarking: `DemarkingCore.toDemarkingInput` (also `DemarkingCore.ofDemarkingInput`)
    and `weierstrass_cy3_demarking_core` (`C.σ' = C.σ ∧ ∃ α : B ≃ B', ...`).
  - **Minimality:** 22 certificates `demarkingCore_minimal_*` — for each of the 22 retained
    fields, concrete data where the other 21 hold and this one fails, so the remaining 22
    fields are minimal (no further field can be dropped in this formalism).
  - **Satisfiability model (honesty: satisfiability, not geometric content):**
    `demarkingInputModel : DemarkingInput (ℤ × ℤ) ℤ ℤ ℤ ℕ` with
    `demarkingInputModel_nonempty` (and `demarkingCoreModel_nonempty`).  In this abstract
    integer model `σ'=σ` (`demarkingInput_sigma_eq`), and `demarkingInput_sigma_ne_impossible`
    shows `σ' ≠ σ` is impossible there — so it proves non-emptiness/consistency of the input
    structure only, **not** geometric existence or geometric discharge.

**What is not formalised / blocked items (honesty summary).**

* **Demarking geometric hypotheses still open:** the remaining **22 `Prop` fields** of
  `DemarkingCore` and **`DemarkingInput` itself** are **still not discharged geometrically**
  (only reduced from 25 to a minimal 22).  Geometric discharge still needs surface intersection
  theory / numerical groups / projection formula / `(-K_B)·C ≥ 3` and nefness, cohomology LES
  with adjunction `O_σ(σ) ≅ ω_B` and the corresponding `h0`/`Div`/`LinearlyEquivalent` models,
  algebraic Kodaira vanishing, and geometric sources of `himage_point`/`hsecond`.  The survey
  of external formalizations is in **`demark-core-notes.md`**: Aglib `LineBundle.IsAmple` is
  already available at the pin; `openai/math` has `Picard/NeronSeveri.lean`,
  `IntersectionTheory/Defs.lean` (definition only) and `Kodaira/Vanishing.lean` (analytic Dolbeault
  Kodaira vanishing, no sorry/axiom, toolchain matches but would add a dependency); `AxiomMath/MMP`
  (`KodairaSerreDual.lean`, `SmoothAdjunction.lean`, v4.36.0 + Stacks), `PaperLib` Néron–Severi
  files (v4.37.0) and `TauCeti` Néron–Severi (v4.38.0-rc2/master) have toolchain mismatches; Fano
  rigidity itself had no public formalisation and is no longer needed (derived in #49 above).
* **`SecDiscPair` still uses two separate ambients:** the `σ` divisor object lives on the
  smooth chart (`Spec (infinitySmoothRing W)`) and `Δ` on `Spec ℤ[f,g]`; `SecDiscPair` pairs
  `(k, p, σ_S, Δ_S)` rather than summing them into one ambient divisor.
* **A3 quantifier still restricted:** on the Weierstrass elliptic subfunctor `𝔉_ell`, (A3) is
  stated for `T → S` with `X_T` still in the subfunctor (klt is not stable under specialisation),
  weaker than Birkar's literal "(3) for every `T → S`".
* **`weierstrassDiscriminantRuleScheme` functor is `Spec ℤ`:** its `F` and `S'` are both
  `yoneda.obj (Spec ℤ)` (via `cartierZeroRuleOfUniversal`), **not**
  `yoneda.obj weierstrassParamScheme` (the parameter-space variant is
  `weierstrassSectionDiscriminantRuleFull`).
* **HMTC bridge on the Weierstrass rules is the ℤ-model instance only:**
  `weierstrass_snf_simultaneous_comparison` and `weierstrass_total_mult_le` instantiate HMTC
  over the ℤ Sylvester presentation; abstract unconditional comparisons exist over ℤ and
  `k[t]`, but no general family-level geometric HMTC bridge is formalised yet.
* **Other standing boundaries (unchanged):** codimension-1 HMTC thresholds do not imply full
  klt/slc (the `1/(72m+60) → 0` counterexample is at higher-codimension centres); full relative
  Mumford-divisor machinery and strict Problem (6) reading open; `D_{α,β}` parked; full-text
  ledger still reports `theorems_proved = 0/61` (external snapshot).

---

## Compiling

```bash
# plain pdflatex; no .bib database needed
pdflatex UnifiedDivisorRules.tex
pdflatex UnifiedDivisorRules.tex      # second pass for TOC + \ref
pdflatex TheoremsInventory.tex
pdflatex TheoremsInventory.tex
```

Packages used: `geometry`, `amsmath`, `amssymb`, `amsthm`, `mathtools`,
`enumitem`, `booktabs`, `longtable`, `array`, `stmaryrd`, `xcolor`,
`hyperref`. Two local macros matter:

* `\code{...}` — prints a Lean identifier verbatim via `\detokenize`
  (`\code{maxMinorIdeal_map}`). Lean identifiers containing Unicode Greek
  letters (`Γ`, `σ`, `Ω`, `Ψ₃`, `ℂ`) are **not** put inside `\code{}` because
  `pdflatex` has no Type-1 glyphs for them inside `\texttt`; those are
  described in prose instead.
* `\todo{...}` (red) and `\snapshot{...}` (blue italics).

After the second pass, grep the log for `Warning: Reference` / `undefined`.
The draft was written without a compile run, so a handful of label typos are
possible; the expected set of labels is listed in
`TheoremsInventory.tex`.

---

## Structure map

| § | Title | Role in the HMTC dictionary |
| --- | --- | --- |
| 1 | Introduction | Birkar Problem (6) as quoted from lines 514–542; **§1.2 Related work: what Birkar's paper already contains** (Birkar's §4 cokernel mechanism with its four labels, §4.4 functorial rules; Birkar's §5 relative jet rule, §5.2; `lem-wronskian`; `cor-relative-wronskians`; the Gaussian map; the paper's own Hessian example); the four threads collapsed into the four-layer dictionary (Layer A rule / B arithmetic height / C arithmetic premise / D models & sharpness); contributions (N1)–(N6) + Remark "none of (N1)–(N6) is a new divisor rule"; **"What is a worked instance, not a new rule"** and **"What is not claimed at all"**. |
| 2 | Polarised varieties, functorial divisor rules, numerical data | `FunctorialDivisorRule`, `toNatTrans`, `NumericalData`, `targetVolumePoly`, `targetGamma`, `reconstruction_criterion`, harmonic sum rule. |
| 3 | From presentations to canonical divisors | **Layer A.** `Fitt₀` = `maxMinorIdeal`; square reduction; base change; `GL`+twist invariance; the counterexample `exampleNonSquare = [X₀,X₁]`; intrinsic Smith normal form; jet ranks `r_{d,m} = C(d+m,d)`, `c_{d,m} = C(d+m,d+1)`, `r+c = r_{d+1,m}`; `jetTargetData`; `jet_reconstruct_polarisation`; exact `sum_sym_rank` / `sum_sym_det_exp` hockey-stick sums; the §6.10 snake lemma (Birkar §6.10, verified). Includes a remark stating that Birkar §4 already has the sheaf-level cokernel mechanism, and what Layer A adds. |
| 4 | Arithmetic tensor-geometry loss and global comparison | **Layer B.** `softR`, `diagLoss = Δ_{E,λ}`; derivative calculus (first/second/rank-drop); tensor additivity; conditional theory over ℤ (Hadamard + Frobenius `−½ log q`; archimedean HMTC height `h = log‖T‖_F − ½ log q` with log-weighted exponents, distinguished from the integer-exponent single-prime threshold with effective height `h/log p ≤ log‖T‖_F/log p`) and over `k[t]` at all closed points (zero loss); thresholds; `birkarCurveMatrix`; the `5×5` Sylvester `30H` vs `12H` gap. |
| 5 | The Height–Multiplicity–Threshold Correspondence | Main theorem (proved form), conditional geometric form (Conjecture), compatibility with `Ξ'`, and **Layer C**: tensor restriction / Vojta / BMY / many-term `abc` premise shapes and their derived bridges. |
| 6 | Geometric models and sharpness | **Layer D.** Sylvester `Fitt₀ = ⟨Δ⟩` (explicitly attributed to Birkar §4's mechanism; discriminant-sign footnote unifying `+675` / `−675` / `−10800`); 7-brane `D_c` volume polynomial `(12c)^d − (12c−1)^d`, pushforward `π_*O(1) = O ⊕ L^{-2} ⊕ L^{-3}` giving `36c − 3 > 0 ⟺ c > 1/12`, `3σ ∼ O(1)` via `div(z) = 3σ`, `Γ' = {(12c)^d − (12c−1)^d}·K_B^{d−1}` (not `{1}`) and `σ'(t) = t^d D_c^d`, small-`t` `t < min(1, δ₃/c)` and subfunctor-restricted (A3); Kodaira table (elliptic fibres of `X → B`) and blow-up log discrepancies; K3 `min(1, 1/(60c))` sharp at `c=1/6, t=1/10`; CY3 `1/132` and `1/564`; CY4 `1/708 < 1/564`; `r`-fold family `1/(72m+60) → 0`; the jet table; **`R₂(L)`** (Ψ₃, 2-jet Wronskian `2Ψ₃`, Bézout identity, 9 reduced points, rank 9, contact orders `{0,1,3}` / `{0,1,2}`) with an explicit "this is `cor-relative-wronskians` + `lem-wronskian`" remark and a comparison with the paper's Hessian example; §6.7 coefficient divisor `D_{α,β}`; §6.8 affine Problem (6) instances; **§6.9 "Problem (6): novelty boundary and open directions"** — strict reading, Lemma "Ω¹_E ≅ Θ_E ≅ O_E" obstruction in `d=1`, three concrete `d=1` obstacles, Table of candidate sources. |
| 7 | The Lean 4 formalisation | Toolchain, zero-custom-axiom discipline, `gate.sh`, module architecture table (containing the #27–#49 newer-module rows with snapshot numbers refreshed to `c61f6f38` / 104 / 799; README section "Current Lean snapshot" above records PRs #27–#49 coverage including #44–#49 updates), audit snapshot as of commit `c61f6f38` (104 files scanned / 799 declarations: 18 axiom-free, 781 standard-subset; gate run `51731661038`), what the audit does **not** say, the full-text ledger snapshot (`0/61`), reproduction, and an explicit list of things the formalisation does not prove. |
| 8 | Conclusion, limitations, open problems | What is claimed (explicitly: none of the four is a new divisor rule); Remark on priority ordering; 10 named limitations with (M1) "No new Problem (6) construction" and (M2) "Both concrete rules we treat are the paper's" first; 5 open problems; outlook. |
| A | Proof details | Deferred proofs: Frobenius sharpening, factorisation log, closed-point sum, the K3 `1/(60c)` bound, weighted blow-up discrepancy. |
| B | Worked computations | Sylvester determinant by hand; Bézout expansion; jet-rank arithmetic; K3 `II*` numbers. |
| C | Theorem–module–audit correspondence | 4-column longtable, 120 data rows (plus a newer-modules subheader), mapping each numbered statement (and the additional landed modules) to its Lean declaration(s) and module. |
| D | Reproduction | `lake exe cache get / lake build / bash gate.sh`, `pdflatex` commands, external artefact identifiers. |

---

## Honesty invariants kept in the draft

1. **`R₂(L)` is not sold as new.** §1.2 (Related work), §1.3 ("What is a worked
   instance, not a new rule"), the opening of §6.6 and the remark
   *"Relation to the paper's own Hessian example"* (`rem:hessian-comparison`)
   in §6.6, plus §8 (M2), all state that `R₂(L)` is the
   genus-one, `ℓ=3`, `m=2`, degree-`ℓ²=9` case of Birkar's own
   `cor-relative-wronskians` (lines 6882, 6892–6896) plus `lem-wronskian`
   (6725–6753); what is new is the explicit computation (Hessian/Wronskian,
   Bézout, 9 points, multiplicities, contact orders).
2. **The Sylvester rule is attributed to Birkar §4 (§4.4 for functorial rules).** The mechanism
   (`prop-determinantal-divisor` → `thm-cokernel-functorial-div-rules`, lines
   1846, 2071, 2166, 2451) is the paper's; our contribution is the concrete
   Weierstrass presentation and the exact coincidence with the 7-brane divisor.
3. **Novelty is located in**: the four-layer dictionary; the Fitting
   base-change obstruction classification (`exampleNonSquare`); the intrinsic
   SNF comparison theorems; the uniform thresholds from heights; the
   sharpness/necessity models; the machine-checked core.
4. **Problem (6) is reported as partially addressed.** §6.9 states the strict
   reading as open, gives a structural obstruction in `d = 1`
   (`Ω¹_E ≅ Θ_E ≅ O_E`, so canonical sheaves built from `(A, Ω¹, Θ)` are sums of
   powers of `A`), lists three concrete `d = 1` obstacles (`H⁰(M_A) = 0`,
   `det M_A = O(−A)`, `Pic⁰(E)` has `r`-torsion), and tabulates candidate
   sources for a genuine construction (`M_A` jet variants, `Ω¹⊗A^k`, `T⊗A^k`,
   twisted forms, Fourier–Mukai kernels, Hilbert-scheme/diagonal evaluation
   maps, VHS/deformation sheaves, higher Gaussian maps).
5. **Lean names are only those that exist, and no Unicode inside `\code{}`.**
   Original `\code{...}` identifiers were read from local `.lean` sources; the
   newly added #27–#49 identifiers come from the verified `main` snapshot
   records (#27–#49 checked during the table pass; #44–#49 checked against
   `HANDOFF.md` §13 and the notes files) at commit `c61f6f38` (and #27–#30
   files checked locally).  Identifiers
   containing Greek letters (`WeierstrassCurve.Δ_short`,
   `idealModule_ker_mul_subschemeι_isLocallyRankOne`) are never placed raw
   inside `\code{}` (which uses `\detokenize` in `\texttt`); the Greek letter
   is set in math mode between ASCII `\code{...}` segments.
6. **Conditional results are labelled.** Layer C objects
   (`TensorRestriction`, `VojtaInequalitySample`, `BMYCurveSample`,
   `ManyTermAbcSample`) are stated as *interfaces*, and their derived bridges
   are *conditional* theorems. `Conjecture` (HMTC geometric form) is a
   conjecture, not a theorem. The rank-`s` jet determinant, the `jet_reconstruct`
   torsion hypothesis, and `harmonic_lc_sum_rule_inv` are labelled `C`.
7. **`klt` is qualified, and codimension-1 is separated from higher codimension.**
   Except where a scheme-level `logDiscrepancy` is explicitly meant, the HMTC
   thresholds are called **codimension-1** klt (Remark "Honest scope of `klt`"):
   they bound codimension-1 multiplicities over a finite set of places and do
   not imply full klt/slc.  The `1/(72m+60) → 0` (and `1/132`, `1/564`, `1/708`)
   counterexamples are geometric `lct` bounds at **higher-codimension centres**
   (Reid weighted blow-ups), stated as a separate part.
8. **The ledger metric is presented as honesty, not achievement**: `0/61`
   theorems re-proved means *none*, and the draft says so.
9. **Prose-only results are marked `T` in the inventory.** Lemma `lem:elliptic-trivial`
   (Ω¹_E ≅ Θ_E ≅ O_E) is proved in the paper's prose and has no Lean
   counterpart.  The 7-brane pushforward/structure/numerical-data facts added
   to §6.2 (`3σ ∼ O(1)` via `div(z) = 3σ`, `π_*O(1) = O ⊕ L^{-2} ⊕ L^{-3}`,
   `Γ'`, `σ'(t)`, Kodaira fibre scope, `min(1, δ₃/c)`, (A3) subfunctor scope)
   are likewise marked `T` (prose), not sold as Lean theorems.
10. **Discriminant sign convention is unified.** Principal definition
    `Δ = 4f³ + 27g²` (`= Res(P,P')`, so `Δ(0,5) = +675`); polynomial
    discriminant `disc_x(x³+fx+g) = −4f³ − 27g² = −Δ` (`−675` at `(0,5)`);
    Mathlib `WeierstrassCurve.Δ = −16(4f³+27g²)` (`−10800` at `(0,5)`, proved
    by `WeierstrassCurve.Δ_short` in `StringTheory/Weierstrass7Brane.lean`).
    One footnote at `thm:det-sylvester` (§6.1) explains all three signs; the
    old loose phrase "the discriminant of the cubic equals the resultant"
    was replaced by `Δ = Res(P,P') = −disc_x(P)`.
11. **Scheme-level rule functors and residual hypotheses are stated exactly.**
    `weierstrassDiscriminantRuleScheme` has `F = S' = yoneda.obj (Spec ℤ)`
    (via `cartierZeroRuleOfUniversal`, over `Spec ℤ`), **not**
    `yoneda.obj weierstrassParamScheme`; the parameter-space variant is
    `weierstrassSectionDiscriminantRuleFull`.  The latter pairs
    `(k, p, σ_S, Δ_S)` in `SecDiscPair` on two separate ambients rather than
    summing them into one ambient divisor.  As of #48 the `flat` hypothesis
    of `isRelativeEffectiveCartier_ker_mul` is derivable via
    `flat_ker_mul_subschemeι_comp`, and `isRelativeEffectiveCartier_ker_mul'`
    is unconditional (old `isRelativeEffectiveCartier_ker_mul` kept with
    `flat` for compatibility).  `DemarkingCore` (#49) derives 3 of the 25
    `DemarkingInput` fields (`hπ_surj`, `hrigid` Fano rigidity, `hF'_curve`),
    leaving a minimal 22 fields that — together with `DemarkingInput` itself —
    are still not discharged geometrically.  `InfinitySectionCartierInput` and Aglib's
    `SmoothRelativeDivisorIdeal` are **discharged/proved** unconditionally by
    `infinitySectionCartierInput` and `smoothRelativeDivisorIdeal` in
    `Rules/WeierstrassUnconditional.lean`, never listed as open assumptions.
    Affine `Core.weierstrassSectionDiscriminantRule` uses a formal-class pair
    `(n, d) ∈ SecDiv` where `σ` is a formal label, not the scheme section.

---

## Residual `\todo` list (16 markers: 11 in the body, 5 in the bibliography)

Run `grep -n '\\todo{' UnifiedDivisorRules.tex` to regenerate: **18 hits**, of
which **16** are actual `\todo` markers (11 in the body between
`\begin{document}` and `\begin{thebibliography}`, and 5 in the bibliography),
1 is the `\newcommand{\TODO}` macro definition (which contains `\todo{#1}`)
and 1 is the preamble comment.  Counts checked with `Select-String`.

**In the body (11):**

1. §1.6 (closing subsection of §1) — toolchain pin + Mathlib commit hash
   confirmation at submission (could not be re-verified at `c61f6f38` from the
   local checkout, which sits at `80106779`).
2. Our §3.7 (evaluation-bundle diagram subsection, not Birkar's sectioning) —
   whether "coker of the jet evaluation = jet bundle" has a named module.
3. §6.4 (`cor:necessity`, Corollary 6.16) — link from the `1/(72m+60)` family
   to a presentation height `h(Φ_{r,m})` and hence to `jet_rule_uniform_klt_threshold`:
   currently the two computations live in different modules.  The codim-1 HMTC
   bounds and the higher-codimension geometric `lct` obstruction are now stated
   as two separate parts around this open link.
4. §6.6 — scheme-level reducedness of the flex zero scheme (open-cover assembly).
5. §6.7 — status of the coefficient divisor `D_{α,β}` (resolve or drop).
6. §6.8 — do not claim `IsKlt`-membership for `smmObj` until steps (i)–(iii)
   are formalised.
7. §7.3 — repository honesty note quoted verbatim with its commit hash.
8. §7.4 — full-text ledger numbers (schema v2, 1307 units, `theorems_proved` 0/61)
   and ledger identifier (external ledger snapshot, not re-verified here).
9. §8.3 — do not advertise the listed `d ≥ 2` routes as results.
10. App. B — the hand-expansion of the Bézout identity (intermediate lines
    unchecked; the identity itself is proved by `ring`).
11. App. C — per-declaration axiom column to be generated mechanically from
    `Audit.lean`.

**In the bibliography (5 remaining red `\todo`s):** `Mathlib` (commit hash at
submission and preferred software/dataset citation form), `Vojta` (exact
theorem number), `BMY` (single-purpose forms for the three 1977 citations),
`EGA` (Stacks/EGA tags for cohomology base change and projection formula), and
`Seesaw` (exact statement number or Stacks tag).

**Open bibliographic items moved to plain `% TODO:` comments (not rendered in
red):**

* `Birkar2026`: confirm the exact arXiv version (`arXiv:2612.25799v1` vs
  published version) and published page/equation numbering at submission.
* `Aglib`: licence to be confirmed from upstream `LICENSE`; author name behind
  GitHub handle `kangxyz` (`[authors to be confirmed]` in a `%` comment only).
* `AlpogeAnon`: author list / citation format (`[authors to be confirmed]` in a
  `%` comment only; the unverified `A. V. Sutherland et al.` was removed from
  rendered text, and the four mirrored file paths are now listed in the
  bibitem itself).
* `AtlasLean`: upstream maintainer (`[authors to be confirmed]` in a `%`
  comment only) and licence to be confirmed (`Meta Platforms, Inc. and
  affiliates` in the rendered text is explicitly quoted from the provenance
  header of `Vendor/LogPairs.lean`, and the path
  `library/MathlibExt/AlgebraicGeometry/LogPairs.lean` is named).

**Resolved / removed in this clean-up (no longer red `\todo`s):**

* `Birkar2026` and `BirkarSecond` merged into one `\bibitem{Birkar2026}`: line
  100 `\title` of `canonical-marking-modular-compactification-12.tex` is
  literally *Functorial divisor rules and moduli of polarised varieties*, and
  `BirkarSecond` had zero `\cite` uses outside its own entry.  Its bibitem and
  todo were deleted.  Also verified `§6.10` (Evaluation bundles at line 6653,
  snake lemma at 6707) and `§4.4` (line 2447), removing that part of the
  `Birkar2026` todo.
* `\bibitem{Kollar}` (Cambridge Tracts **200**, 2013) replaced by
  `\bibitem{Kollar-Moduli}` (Kollár, *Families of Varieties of General Type*,
  Cambridge Tracts **231**, 2023), which is what Birkar's line 800 cites for
  Def–Thm 4.7 (and line 802 for Def 4.68).  The citation at former line 2427
  now uses `\cite{Kollar-Moduli}`; CT 200 was removed because nothing cites it
  for a different fact (removal explained in a `%` comment).
* Unused `\bibitem{Magma}` deleted (zero citations; no Magma computations).
* Misattributed `\bibitem{Mumford}` removed (zero citations): Birkar's
  `lem-mumford-divisors-fibrewise` (line 1185, proof lines 1195–1217) uses
  `Kollar-Moduli` Definitions 4.24 and 4.68 and Theorem 4.76 (separatedness of
  `MDiv_r(X/S)`), not Mumford's GIT; Lemma `lem:fibrewise` now cites those.
* `BridgelandFM` resolved from the header docstring of
  `StringTheory/BridgelandAndFourierMukai.lean`: A. Mäkelä (Anthony Mäkelä),
  *Negative effective divisors and Bridgeland stability of line bundles on
  surfaces*, `arXiv:2608.26080v1`, August 26, 2026.
* `OpenAIMath` updated to local `openai/math` HEAD pin
  `25d68c071b4859f800ddbe07a3d51f37830104d2` (`I:\openai-math` verified at that
  HEAD; older `d8a83e95f2784781115951f4e26343f0de305676` retained as the
  commit quoted in `ExternalCitations.lean` docstrings), with exact preprint
  directories and theorem labels and precise Lean-status prose replacing its
  `\todo`.  It is now `\cite{...}`-cited at the placement-functional remark
  and in §7.3 / Appendix D.
* Birkar Thm 1.14 / quasi-finiteness todo (old item 2) resolved: Thm 1.14 is
  `Birkar-Moduli` (`arXiv:2211.11237`, new `\bibitem{BirkarModuli}`) for the
  projective coarse moduli space `M_slc(Ξ)` (Birkar lines 980, 1504); quasi-finiteness
  of `ρ_R` is finite Torelli on finite-type coarse spaces in **§3.3, lines
  1350–1356** (compactification in §3.4), not a claim of Thm 1.14.
* `sum_sym_rank` and `sum_sym_det_exp` (old body item 3) inserted verbatim in
  mathematical form from `Rules/PrincipalPartsAndForms.lean` lines 87–98
  (`∑_{l=0}^m C(d−1+l, d−1) = r_{d,m}` and `∑_{l=0}^m C(d−1+l, d) = c_{d,m}`,
  with `sym_det_exp_identity` corrected to `d·C(d−1+l, d) = l·C(d−1+l, l)`),
  added to App. C and marked `P` in `TheoremsInventory.tex`.
* Downstream `klt` scope todo (old body item 5) resolved in `rem:klt-honesty`
  by explicitly classifying codimension-1 threshold results versus
  higher-codimension geometric `lct` results; also fixed pre-existing text-mode
  `\log-discrepancy`.
* Audit-count todo (old body item 10) updated to the verified snapshot and its
  red `\todo` replaced by a `%` comment.  Latest numbers (updated again in
  this README on 2026-12-25): **104 Lean files scanned / 799 audited
  declarations, 18 axiom-free, 781 using only subsets of
  `[propext, Classical.choice, Quot.sound]`**, gate run **`51731661038`**,
  merge commit **`c61f6f380d9a16a402ee04d496b3eb8c6cac9454`** (merge of **PR #51**, which also fixed the gate `gate.sh` axiom-line regex so names containing an apostrophe are parsed: count 798 → **799**) —
  phrased **as of commit `c61f6f38` (PR #51 gate fix; PR #48 and #49 just before)**.
  Stale `517 / 11 / 506`, `986d9ae`, `50999157039` remain 0 hits in the three
  files; details for #44–#49 are summarised in the README section
  "Current Lean snapshot" above.
* Pre-existing undefined reference `Proposition~\ref{prop:width-cmp}` (inside
  Lemma `lem:softR` itself) fixed to `Lemma~\ref{lem:softR}` — all `\ref`s in
  `UnifiedDivisorRules.tex` now resolve to existing labels.  Three pre-existing
  `\code{...\_...}` tokens had their redundant backslashes removed so they
  print clean identifiers.  In `TheoremsInventory.tex`, added the ten shared
  macros (`\Cl`, `\Fitt`, `\lct`, `\ord`, `\Pic`, `\PP`, `\sO`, `\ZZ`, `\coker`,
  `\Var`) that were used without definitions and broke standalone compilation.

**Resolved by direct verification (previously listed as a todo; line numbers
left unchanged throughout)**: the line numbers and labels of Birkar's
`prop-rule-natural-transformation` (1071), `lem-mumford-divisors-fibrewise`
(1185), `prop-rule-numerical-data` (1232), `prop-rule-moduli-morphism` (1299),
`prop-reconstruction-criterion` (1402), `prop-determinantal-divisor` (1846),
`prop-determinantal-divisors-families` (2071),
`thm-relative-cokernel-div-with-boundary` (2166),
`thm-cokernel-functorial-div-rules` (2451), `eq-relative-jet-evaluation`
(2818), `prop-relative-jet-divisors` (2969), `lem-wronskian` (6725–6753),
`cor-relative-wronskians` (6858–6897), Problem (6) (514–542, 545–547), the
Hessian example (6567–6581) and the evaluation bundle/Gaussian map
(6653–6717) were all read in
`I:\birkar-2026-paper\.source\src\canonical-marking-modular-compactification-12.tex`.

---

## Known open mathematical gaps (stated in the paper, listed here for the next pass)

* **The strict reading of Problem (6) is open.** No construction here goes
  "beyond the particular jet construction developed in this paper"
  (Birkar lines 545–547). §6.9 argues that the tangent data of the `d = 1`
  elliptic model (`Ω¹_E ≅ Θ_E ≅ O_E`) is unlikely to supply one — with the
  explicit scope restriction that kernels/cokernels of evaluation morphisms are
  *not* excluded — records three concrete `d = 1` obstacles
  (`H⁰(M_A) = 0` commonly, `det M_A = O(−A)`, `Pic⁰(E)` has `r`-torsion), and
  tabulates the candidate sources for `d ≥ 2`; none is claimed.
* Both concrete rules treated (`R₂(L)`; Sylvester `Fitt₀ = ⟨Δ⟩`) are instances
  of Birkar's own §5/§6 machinery.
* No scheme-level `Fitt₀` of a *geometric* evaluation morphism; Layer A is
  proved at the level of rings/stalks.
* No scheme-level identification of the jet cokernel with a jet bundle.
* Only codimension-1 multiplicity thresholds over a finite set of places; the
  scheme-level `logDiscrepancy`/`IsKlt` port (`Vendor/LogPairs`) is not
  connected to the numerical threshold.  The `1/(72m+60) → 0` counterexample
  acts at higher-codimension centres and does not contradict codim-1 bounds.
* HMTC's geometric form is a conjecture; (A3) in general needs the relative
  Picard / Mumford divisor machinery.  For the Weierstrass elliptic rule on
  `𝔉_ell`, (A3) is quantified over `T → S` with `X_T` still in the subfunctor
  (klt is not stable under specialisation), weaker than Birkar's literal
  "(3) for every `T → S`".
* Newer scheme-level Cartier rules have narrower scope than full Problem (6):
  `weierstrassDiscriminantRuleScheme` has `F = S' = yoneda.obj (Spec ℤ)` (over
  `Spec ℤ`, not `weierstrassParamScheme`); `weierstrassSectionDiscriminantRuleFull`
  keeps the `σ` and `Δ` divisor objects on separate ambients inside `SecDiscPair`;
  the `flat` hypothesis of relative Cartier sums is discharged in #48
  (`isRelativeEffectiveCartier_ker_mul'`, via `flat_ker_mul_subschemeι_comp`;
  old `isRelativeEffectiveCartier_ker_mul` keeps `flat` only for compatibility
  and existing callers have not all been rewired).  Demarking now comes in a
  minimal-core form too (`DemarkingCore` in `StringTheory/WeierstrassDemarkingCore.lean`,
  #49, `weierstrass_cy3_demarking_core` via `DemarkingCore.toDemarkingInput`),
  but the remaining 22 `Prop` fields of `DemarkingCore` and `DemarkingInput`
  itself are still not discharged geometrically; its `demarkingInputModel`
  gives satisfiability only (`σ'=σ` in the model, `demarkingInput_sigma_ne_impossible`),
  and the external formalisation survey is in `demark-core-notes.md`.  The HMTC
  bridge instantiated for these rules is the ℤ-model instance only
  (`weierstrass_snf_simultaneous_comparison`, #46 `weierstrass_total_mult_le`).
  On `page0-option2-elliptic-rule.md` the sharp value of `δ₃ > 0` and the
  `Φ_c`/`Φ_{c'}` matching remain open (natural-language side).
* `R₂(L)` is not packaged as a full Birkar §3.1 rule: the seesaw bridge is
  proved at group level only; Riemann–Roch, cohomology base change, the
  projection formula, the seesaw theorem, Kollár's local stability criterion and
  `Pic(X/S) ↪ MCl(X/S)` are cited external inputs.
* `D_{α,β}` is parked.
* The ledger records `theorems_proved = 0/61`: we re-prove none of Birkar's
  headline theorems.

---

## Suggested next steps

1. Compile both files, fix any label typos, then trim for the page budget
   (§§ 3–4 are the technical core; §6.7–6.8 and Appendix C are the parts that
   would move to an appendix or supplementary material).
2. Resolve the remaining `\todo` markers in order; the highest-risk ones are
   the ledger numbers (item 8 in the updated list) and the `72m+60` ↔ height
   link (item 3, which needs new mathematics connecting a presentation height
   to the collision family).  The audit-count snapshot (old item 10) has now
   been updated to the verified commit `c61f6f38` snapshot.
3. Decide the target venue: a formalisation / computer-mathematics venue
   (*Formalized Mathematics*, *Journal of Formalized Reasoning*) or a Q4
   general mathematics journal. No quartile claim is made here — check the
   current year's partition at submission.
