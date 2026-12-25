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

**Final Lean snapshot sync (2026-12-25, frozen `main`).** All current Lean-snapshot numbers in `UnifiedDivisorRules.tex`, `TheoremsInventory.tex` and this `README.md` have been advanced to final frozen `main` = **`72f16d9b515d`** (full merge commit `72f16d9b515dc3ce13f2c6995fa39a3690121410`, PR #69), CI gate run **`51784571081`** (`success`): **119 Lean files scanned / 1437 declarations audited (51 axiom-free, 1386 using only subsets of `[propext, Classical.choice, Quot.sound]`)**, `51 + 1386 = 1437`. **PRs #27–#69 are all merged**; PR #18 was closed unmerged on 2026-12-25 and there are **no open PRs**. Representative rows for PRs #50 and #52–#69 were added to the module tables, and every declaration name in those new rows was verified programmatically against that PR's added `#print axioms` entries on `main`'s first-parent chain and against final `Audit.lean`. `flat` of relative sums is derived (PR #48, not an open hypothesis). Details below.

**Earlier docs consistency pass (2026-12-25, historical pass description).** Birkar section pointers, the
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
| `UnifiedDivisorRules.tex` | 6019 lines | Main paper source: abstract, 8 sections, 4 appendices, inline `thebibliography` (14 bibitems). Lean module tables (`tab:modules` and App. C) cover PRs #27–#69 at the final `72f16d9b` / 119 / 1437 snapshot. |
| `TheoremsInventory.tex` | 457 lines | Standalone theorem → module → audit inventory (longtable; newer-module rows cover the historical `#27–#49` / `PRs #27--#49` batch labels plus a new block for PRs #50 and #52–#69 through final `main`, plus shared preamble macros), plus the consolidated residual `\todo` list. Current audit snapshot refreshed to `72f16d9b` (full `72f16d9b515dc3ce13f2c6995fa39a3690121410`, PR #69) / 119 / 1437 (51 axiom-free, 1386 standard-subset), gate run `51784571081`. |
| `Problem6-novelty-notes.md` | 119 lines | Novelty-audit evidence file (written by the parent agent, not by this draft pass): exact Birkar line ranges for what the paper already contains, and the resulting positioning rules. Read it alongside the paper. |
| `flat-notes.md` | notes | Port log for #48 and line-by-line TauCeti (Apache-2.0) attribution for `flat_ker_mul_subschemeι_comp` / `isRelativeEffectiveCartier_ker_mul'` (author notes of #48). |
| `demark-core-notes.md` | notes | `DemarkingCore` (#49) design, minimality and survey of external Lean formalisations (Kodaira vanishing, Néron–Severi, Fano rigidity) (author notes of #49). |
| `README.md` | this file | Draft notes, current Lean snapshot and #27–#69 module coverage, structure map, compile instructions, residual `\todo` list, open/blocked items. |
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

## Current Lean snapshot and what is / is not formalised (PRs #27–#69, final frozen snapshot)

**Current audit snapshot (`main` HEAD, final frozen).** Lean `main` is frozen at PR #69, full merge commit
**`72f16d9b515dc3ce13f2c6995fa39a3690121410`** (short hash `72f16d9b` / `72f16d9b515d`); PR #67's merge `54248893fa0d...` is immediately before it on `main`'s first-parent chain. **PRs #27–#69 are all merged**; PR #18 (`agent/flex-universal`) was closed **unmerged** on 2026-12-25 (recorded in repo PR #68), so there are **zero open PRs**.

* **`main` gate result: 119 Lean files scanned / 1437 audited declarations (51 axiom-free, 1386 using only subsets of `[propext, Classical.choice, Quot.sound]`)**
  (`51 + 1386 = 1437`; matches exact strings `OK: Scanned 119 Lean files; zero sorry/admit/axiom/implemented_by/extern in code.` and `OK: Audited 1437 declarations (51 axiom-free, 1386 using only subsets of ['Classical.choice', 'Quot.sound', 'propext']).`).
* **CI gate run: `51784571081`** (post-merge `main` run for PR #69, `conclusion = success`, head SHA `72f16d9b515dc3ce13f2c6995fa39a3690121410`).
* **What 119 files means:** `gate.sh` scans `BirkarProblem6/**/*.lean` plus root `BirkarProblem6.lean`. On final `main`, `BirkarProblem6.lean` has 118 unique `import` lines matching the 118 modules under `BirkarProblem6/` (none missing, none extra), so `118 + 1 = 119` files are scanned. `Audit.lean` (1437 distinct `#print axioms` directives after stripping comments) is not in the lexical scan list but is executed and cross-checked by `gate.sh`.
* **Historical progression (superseded, kept as history only):**
  - PR #44: 103 files / 735 declarations (merge `afdf53b653e122e45ab7703ff3a80badda06295c`, main run `51649609986`).
  - PR #45 / #46 / #47 (existing files only): 103 files throughout; audits 736 / 737 / **739** (PR #47 `103 / 739` = 13 + 726, merge `12d976e4ac5e441127851b77d533c53555493fb5`, main run `51653710545`). All 739 PR-#47 declarations remain in the final 1437.
  - PR #49 merged before PR #48 on `main` first-parent: PR #49 (`e433867d1dde`, run `51725223229`) added `WeierstrassDemarkingCore.lean` (+55 audited entries) → 104 files / 794; PR #48 (`c669051ac7f4ab9e499a08555ab845e585591990`, run `51725969783`) appended to `Rules/CartierZeroDivisorSum.lean` (+5 audited entries out of 12 new in-file lemmas) → 104 files / **799**.
  - PR #51 (`c61f6f380d9a16a402ee04d496b3eb8c6cac9454`, main run `51731661038`) changed `gate.sh` regex only (at that time 799 directives, old regex parsed 798); count stayed 104 / 799 (18 axiom-free + 781 standard-subset then). *(Older README text mistakenly labelled run `51731661038` as "#48's run"; it is PR #51's main run — corrected above.)*
  - Linear first-parent path from 104 / 799 to final 119 / 1437: #52 (105/831), #50 (106/884), #53 (107/890), #61 (107/890, CI cache), #57 (108/957), #56 (109/1064), #55 (110/1131), #54 (111/1212), #60 (112/1237), #58 (113/1281), #59 (114/1306), #62 (115/1336), #64 (116/1356), #63 (117/1381), #65 (117/1381, hygiene), #66 (117/1384), #68 (117/1384, docs), #67 (118/1406), #69 (**119/1437**). Net change after PR #51: **15 new modules** (`104 + 15 = 119` scanned files) and **+638 audited declarations** (`799 + 638 = 1437`; relative to PR #47's 739 it is **+698**). All these per-PR node numbers were computed by reading `Audit.lean` and the tree at each first-parent commit on `main` via `gh api`. Final values `119 / 1437` (`51`/`1386`) and run `51784571081` supersede all of them and were also refreshed into `UnifiedDivisorRules.tex` (§7.1 and App. C) and `TheoremsInventory.tex`.

**Module tables pointers (and what those tables currently list).**

* `UnifiedDivisorRules.tex` §7.2 module architecture longtable (`tab:modules`) and Appendix C `tab:audit` list the original formalisation modules, the historical **#27–#49** batch (with batch subheaders retained and labelled), and the **new rows for PRs #50 and #52–#69** (modules `WeierstrassDemarkingDischarge`, `WeierstrassDivisionPoly`, `Ports/Adjunction`, `WeierstrassCommonAmbientRule`, `WeierstrassOpenSubfunctorA3`, `WeierstrassDemarkingGen`, `Ports/Intersection`, `WeierstrassReconstructibility`, `GeneralHMTCBridge`, `WeierstrassNumericalAlignment`, `Ports/Kodaira`, `Cy3CodimTwoCollision`, `WeierstrassQuasiFinite`, `WeierstrassDemarkingDischarge2`, `WeierstrassRelativeStructure`, plus the PR #66 additions in `Cy3CodimTwoCollision`), plus the zero-audit-delta merges PR #61 / #65 / #68. The old `isRelativeEffectiveCartier_ker_mul` row marks `hflat` as **derivable (PR #48), not an open hypothesis**; snapshot numbers are `72f16d9b` (PR #69) / 119 / 1437 (51 axiom-free, 1386 standard-subset) and run `51784571081`.
* `TheoremsInventory.tex` standalone longtable likewise carries the historical newer-module blocks (`PRs #27--#49`, `PRs #45--#49` — kept as labelled historical batch names) and a new block `Modules and declarations merged after PR #51 up to final frozen main (PRs #50, #52–#69; ...)`, the updated audit Fact row with `72f16d9b` / 119 / 1437 / 51 / 1386 / run `51784571081`, and `hflat` derivable (PR #48). Status cells in the new block use `P / I` where both proved theorems and structures/interfaces appear (with `PriceInput`, `DemarkingGen`, `CodimTwoLctLowerInput` etc. explicitly described as hypothesis bundles / skeletons).
* This README summary (covering **#27–#69**) and the `.tex` tables now agree on the final snapshot and on which PRs belong to which historical batch.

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
  `c669051ac7f4ab9e499a08555ab845e585591990`; main run `51725969783`):** (merged immediately after PR #49 `e433867d...` on `main`'s first-parent chain; the later PR #51 gate-regex merge `c61f6f38...` is no longer HEAD)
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

**What landed in PRs #50 and #52–#69 (final snapshot sync; PRs #27–#69 all merged).**

Exact audited counts below are verified first-parent deltas in `Audit.lean` on `main` (more accurate than PR-description estimates in a few PR bodies). Listed in `main` first-parent merge order:

* **PR #52 (`StringTheory/WeierstrassDemarkingDischarge.lean`, merge `c3c5a88baab7`, main run `51739712073`, +32 audited; node 105/831):** builds `demarkingDischargeCore` / `demarkingDischargeInput` on the point set `dcBase k` of Aglib's `ℙ²_k` and ruled set `dcTotal k = dcBase k × k`, proving all 22 fields on that model (`weierstrass_cy3_demarking_discharge`) with non-constant `h0` and non-trivial `LinearlyEquivalent`. *Source-verified caveat (merged file docstring):* total space is **not** an elliptic CY3, model has `π=π'` and `σ=σ'` so `hsecond` is vacuous, and `h0`/`h0ω` are combinatorial functions in this file (identification with sheaf cohomology explicitly not proved there).
* **PR #50 (`StringTheory/WeierstrassDivisionPoly.lean`, merge `957dc5436efe`, main run `51743159063`, +53 audited; node 106/884):** `psiThree`/`psiFourBody`/`psiFive` expansions, derivatives, degrees and leading coefficients; symbolic `discr_psiThree_mv` (`disc ψ₃ = −6912 Δ²`) and resultant chain over `MvPolynomial (Fin 2) ℤ` and all integer pairs; `(3,a²)` non-principality (`psiThreeCoeffIdealZ_not_principal`); slice identity `weierstrass_rfold_IIstar_slice` (`Δ|_{s=t^m} = 108 t^{12m+10}`) and volume identities. **Boundary:** `ψ₅` closed-form discriminant `2^88·5^11·Δ^22` is **not formalized** in Lean (11-step subresultant chain exceeded heartbeat budget; CAS reference only per module docstring); `ψ₅` coefficient-ideal non-principality also prose/CAS only.
* **PR #53 (`Ports/Adjunction.lean`, merge `349bdcdad6b0`, main run `51743959808` `cancelled` due to supersession by later merges — not a proof failure, +6 audited; node 107/890):** ports MMP canonical adjunction `i^*(ω_{P/S} ⊗ O(T)) ≅ ω_{D/S}` (Apache-2.0) via Aglib purity isomorphisms (`smoothClosedImmersionCanonicalIso`, `derivedClosedImmersionRightAdjointCartierIso`) without `StacksFrontier`; local Noetherian ambient assumed. Included in subsequent green main runs through `51784571081`.
* **PR #61 (CI workflow + `lakefile.toml`, merge `05b465c67223`, main run `51761149528`, 0 audit delta; node 107/890):** Aglib official native artifact cache (`lean-native-1943d6ee...`), `LAKE_CACHE_DIR`/`actions/cache@v4`.
* **PR #57 (`Rules/WeierstrassCommonAmbientRule.lean`, merge `301b30ec6e5c`, main run `51762448306`, +67 audited; node 108/957):** unconditional common-ambient linear combinations `kD₁ + mD₂` (`commonAmbientLinearCombObj`, `isRelativeEffectiveCartier_mul_pow`, `linearComb_scaling_and_ample_iff`), universal discriminant ideal `weierstrassDiscIdealUniv` pulled back along coefficient points (`weierstrassDiscIdealUniv_comap_coeffPoint` gives `⟨4f_R³+27g_R²⟩` on `Spec R` — fixes old `SecDiscPair` structure-map pullback mismatch), `weierstrassCommonAmbientRule`, `weierstrassUnivCombRule`, and `weierstrassSmoothLocusCombRule` over `D(Δ)` in `CartierZeroDivisorObj`. *Remaining:* global `d`-fold `Proj` scheme model over general base `B`, relative Cartier of `Δ_S` over arbitrary `S` itself, `divPullback`/`MCl`/geometric `smmObj` alignment.
* **PR #56 (`Rules/WeierstrassOpenSubfunctorA3.lean`, merge `660fea5e0a58`, main run `51764717113`, +107 audited — verified count, PR body said 108; node 109/1064):** `D(Δ)` open parameter scheme (module abbreviation `weierstrassSmoothParamSchemeA3`, disambiguated from PR #57's `weierstrassSmoothParamScheme`, isomorphic to `Spec ℤ[f,g][1/Δ]`), unit-discriminant factorisation criterion, open-subfunctor base-change closure and reduced/locally Noetherian instances, `OpenKltMinLocus` (explicit `kltOpens`/`minOpens` open inputs) with literal A3 closure `OpenKltMinLocus.baseChange_isUnit_discriminant` on `totalOpens` for all `g : T → S`, characteristic-free `(4,6)` closed non-minimality loci (`isClosed_zeroLocus_nonMinimalIdeal46`), ideal-kernel/`DivIso` equalities, `strictIdealSheafRule`, upgraded target rule `weierstrassOpenUpgradedRuleNoInput`, groupoid naturality and `G_m` scaling (`gmScaleSmoothAut`). *Remaining:* `kltOpens`/`minOpens` are explicit inputs (not derived from general MMP klt-openness on a flat `Q̄`-Gorenstein family), and literal A3 equality on the full moduli functor in `MCl` is open.
* **PR #55 (`StringTheory/WeierstrassDemarkingGen.lean` + `gate.sh`, merge `41cab245de1f`, main run `51766719671`, +67 audited; node 110/1131):** parameterized `DemarkingGen` skeleton (`weierstrass_gen_demarking`, `DemarkingCore.toDemarkingGen`), `DelPezzoFamily` (all 10 smooth del Pezzo numerical families), `sigmaPoly` volume polynomials (`c=1/4` values such as `171 t³`, `152 t³`, `4160 t⁴`) and `weierstrass_higher_dim_demarking` (`d≥4`), sharpness/boundary theorems `delPezzo_b2_no_contradiction`, `non_1b_polarization_counterexample`, `distinct_bb_fibrations_counterexample`, `torsion_hsecond_strictly_weaker`. Also folds in the `gate.sh` `mktemp` fix for E2BIG (audit output written to temp file and read by path). *Boundary:* skeleton needs geometric scheme instances; non-`(1,b)` results are counterexamples, not positive recovery.
* **PR #54 (`Ports/Intersection.lean`, merge `4ac20cd55586`, main run `51768211227`, +81 audited; node 111/1212):** self-contained port of PaperLib `NeronSeveri.lean` (Apache-2.0; no TauCeti dep) and OAI Euler-characteristic intersection: `IsHyperbolicSectionFibrePair` (`B(ξ,ξ)=d`, `B(ξ,F)=1`, `B(F,F)=0`, Gram det `-1`), `projBundleNeronSeveriDirectSumEquiv`, `lineDegree`/`picInter`, Aglib curve bridge `aglibLineDegreeEuler_eq_curveDegree`, concrete `ℙ²` and `Bl_p ℙ²` Euler models (`blowup_isHyperbolicSectionFibrePair`) and `SectionFibreIntersectionFacts` (5 numerical Prop shapes `hsigF`, `hkBF'`, `hnef`, `hproj`, `hdeg`) with `blSectionFibreIntersectionModel`. **Honest weakening:** bi-additivity is explicit field `PicEulerSurface.inter_add_right`, and models are not CY3 intersection theory.
* **PR #60 (`StringTheory/WeierstrassReconstructibility.lean`, merge `9b189e5eeeb2`, main run `51769183459`, +25 audited; node 112/1237):** `Core.reconstruction_criterion` instantiated on a numerical `(1,b)`-bound model (`weierstrassBound_reconstruction_iff`, `weierstrassBound_reconstructs`), `b = A·σ − σ²`, `f=0` two-to-one fibres (`ncard = 2` when `g≠0`, `2≠0`, `27≠0`, domain; `ZMod 3`/`ZMod 8` counterexamples), decoupled polarisation counterexample `weierstrassDecoupled_reconstruction_fails`. *Boundary:* numerical-class model, not scheme `MCl` Torelli.
* **PR #58 (`TensorGeometry/GeneralHMTCBridge.lean`, merge `b33a6ce8318e`, main run `51770009038`, +44 audited; node 113/1281):** general/ramified DVR Smith and `diagLoss` derivative theorems (`dvr_smith_maxMinorIdeal_and_mult`, `dvr_ramification_baseChange_compat`), explicit hypothesis structure `PriceInput` (places, exponents, height, width, comparison; **not an axiom and not a proof of G/A**) with `PriceInput.toSimultaneousComparisonBound`, `UniformFamilyHeightBound` and `uniform_family_codim1_klt_threshold` (`exists_bounded_weierstrass_priceInput` witness), unconditional `2×2×2` Cayley hyperdeterminant comparison (`tensor222_hyperdet_simultaneous_comparison`, `nondiagTensor3_beyond_flattenings`), all-prime coverage and `iiStarSylvester` / `30H` vs `12H` slack results, and `codim1_cannot_imply_codim2_lct`. *Remaining:* general non-DVR family HMTC bridge to `D_c` with `Ξ`-controlled height.
* **PR #59 (`StringTheory/WeierstrassNumericalAlignment.lean`, merge `a6d1fd693009`, main run `51770820454`, +25 audited; node 114/1306):** `Φ_{1/k}` grid membership and `k<12` threshold `sectionRule_ample_iff_inv_grid`, target `NumericalData` instance `weierstrassTargetNumericalData`, exact `ord`/`fiberLct`/`deltaLct` for 10 Kodaira fibre classes and `weierstrass_ten_delPezzo_target_spec` for 10 del Pezzo families at `c=1/4`. *Boundary:* numerical `NumericalData`/rational level, not scheme `IsAmple` or geometric `S_{Ξ'}` membership.
* **PR #62 (`Ports/Kodaira.lean`, merge `56b653dba8fd`, main run `51772066662`, +30 audited; node 115/1336):** real Zariski sheaf cohomology `CategoryTheory.Sheaf.H` (`projectiveCohomologyDim`): `kodaira_vanishing_projectiveSpace_omega_twist` on `ℙⁿ` over **any commutative ring** (`d>0`, `q≠0`), `projectiveCanonicalSerreDuality` and `projectiveCanonicalSerrePairing_isPerfPair` with canonical sheaf over a field, `p2H0ω` from real cohomology (`p2H0ω_succ`, not combinatorial `rfl`), `demarkingCoreKodairaFano` (`h0ω` cohomological, `h0` still combinatorial `dcH0` in this definition) and `weierstrass_cy3_demarking_kodaira_fano`. *Boundary:* `ℙⁿ`/`ℙ²` model only; arbitrary-`X` Kodaira vanishing not claimed.
* **PR #64 (`StringTheory/Cy3CodimTwoCollision.lean`, merge `4508484a56e4`, main run `51772144002`, +20 audited; node 116/1356):** codim-2 `(4,6)` failure at height-2 `originIdeal` with exact order 11 and **no height-1 prime witness** (`codimOne_height_one_minimal46`); weights `(2(6m+5),3(6m+5),6m,6)` (`Σw − w(F) = 1`), log discrepancy `1−(72m+60)u` (`codimTwoPairLogDisc_eq`), analytic integrability bound `cy3_codimTwo_collision_analytic_pair_bound`, exact threshold ceiling `weierstrass_codimTwo_delta3_threshold` (`δ₃ ≤ 1/(72m+60)`) and uniform `1/636` for `m≤8` (`weierstrass_codimTwo_bounded_degree_klt_control`). *Boundary:* does not instantiate `Vendor.LogPairs` scheme `IsKlt` or family slc.
* **PR #63 (`StringTheory/WeierstrassQuasiFinite.lean`, merge `3297108c2c3c`, main run `51772900732`, +25 audited; node 117/1381):** exact `Module.finrank` of homogeneous submodules giving `91, 190, 703` and parameter dimension `281` (`weierstrass_p2_h0_values`, `weierstrass_param_finrank_281`), linear-map non-surjectivity and existence of non-injective maps (`weierstrass_linearMap_exists_not_injective` — `281 < 703` does not imply injectivity), injective-fibre quasi-finiteness and rule-component extensions, `reconstruction_criterion_quasifinite`, `b_eq_inter_sigma_sub` (`b = I(A,σ) − I(σ,σ)` under `I(kB,σ)=1`), discriminant homogeneity (degree 36) and weighted homogeneity, fixed-`f` fibre `ncard ≤ 2`, and explicit `f≠0` pair collision `(1,1)` and `(−17,27)` both giving `Δ = 31` (`weierstrassDiscriminant_fNeZero_not_injective`). *Boundary:* combinatorial/linear-algebra core done; geometric quasi-finiteness on coarse moduli for `f≠0` not proved.
* **PR #65 (hygiene/attribution, merge `a8ee0a471dfe`, main run `51774817220`, 0 audit delta; node 117/1381):** ColdPrice provenance clarification in `ExternalCitations.lean`, `openai/math` toolchain correction note (`v4.34.1` + Mathlib `d13f23b7...`; `v4.36.0` only `atlas-lean`/`AxiomMath/MMP`) in `ExternalCitations.lean` and `OpenAISync2026.lean` docstrings, `NOTICE` addition for AxiomMath/MMP (Apache-2.0, commit `53e5ba1a...`) covering `Ports/Adjunction` and `Ports/Kodaira`, docstring pointers to unconditional `isRelativeEffectiveCartier_ker_mul'`. No theorem/proof/signature changes.
* **PR #66 (`Cy3CodimTwoCollision.lean` extension, merge `6942fba50896`, main run `51775882848`, +3 audited; node 117/1384):** `CodimTwoLctLowerInput` (`structure ... : Prop` with `0 < δ₃` and `δ₃ ≤ 1/(72m+60)`), `codimTwo_klt_control_of_lctInput`, `codimTwo_no_uniform_lct_lower_bound` (no `m`-uniform positive `δ₃`); cites `openai/math` BSD lemmas (`Statement.lean`, `RADCOM.lean`, `WeakBSD.lean`, `Assembly.lean` `of_bounds`, `Good.lean`, etc., Apache-2.0) rather than importing, with non-applicability analysis (unit discriminant / smooth model hypotheses incompatible with our codim-1-degenerate `f=0` family). Cites ATG 5.8 / Cor 5.9 / SimAdelic Thm 1.3 as preprints only (not formalized in `openai/math`).
* **PR #68 (docs only, merge `80bbff0e17f8`, main run `51776522032`, 0 audit delta; node 117/1384):** records PR #18 (`agent/flex-universal`) closed unmerged on 2026-12-25 in Lean repo `README.md` and `docs/FTheoryEllipticRuleAndLctAudit.md` (field-level content covered by `WeierstrassFlexProjective.lean`'s `projectiveFlex_isRelativeEffectiveCartier` for fields `k` with `3≠0`; packaged non-field statement over `Spec ℤ[1/3][f,g]` stays in frozen `d=1` archive).
* **PR #67 (`StringTheory/WeierstrassDemarkingDischarge2.lean`, merge `54248893fa0d`, main run `51777621751`, +22 audited; node 118/1406):** `p2CohH0` = literal `Module.finrank` of degree-0 `CategoryTheory.Sheaf.H` of twisting sheaves on `ℙ²_k` (`p2CohH0_eq` proves binomial formula from sheaf cohomology), `projectiveCohomologyDim_h0_le_of_shortExact` from actual Aglib cohomology exactness; `h0ω = p2H0ω` from #62; `DemarkingCore2` with 11 data fields and **only 9 numerical `Prop` fields** (`hb`, `hA`, `hA'`, `hDnef_def`, `hsigF`, `hkBF'`, `hnef`, `hproj`, `hdeg`), **13 `Prop` fields** discharged as theorems in `DemarkingCore2.toDemarkingCore`; Euler-characteristic intersection from #54's `Bl_p ℙ²` model (`blowupSectionFibreIntersectionFacts`); concrete `demarkingCore2Full` proves all **22/22** `Prop` fields, giving hypothesis-free `weierstrass_cy3_demarking_discharge2` (`(k : Type) [Field k]`). *Boundary:* model ambient is still `dcBase k × k` (`ℙ²_k × 𝔸¹_k` point set), not a Weierstrass CY3 scheme, and `σ'=σ` in model data makes `hsecond` vacuous.
* **PR #69 (`StringTheory/WeierstrassRelativeStructure.lean`, merge `72f16d9b515dc3ce13f2c6995fa39a3690121410`, 31 public declarations all audited in `Audit.lean`, imported mid-file in `BirkarProblem6.lean`; PR CI run `51783410898` `success`, main run `51784571081` `success` — current HEAD):** **Of the four relative structural identities, three have chart-level Lean proofs** (via `Ports.Adjunction` from #53 for adjunction): (1) `σ|_σ ≅ ω_B` on the smooth infinity chart — `infinitySmoothSection_normal_nonempty_iso_canonical` (`N_{σ/X} ≅ ω_{B/B}`), `infinitySmoothSection_normal_iso_unit`, `infinitySmoothSection_normal_classOf_eq_zero`; (2) chart `3σ` divisor version: ring identity `shortCurve_chartV_mul_factor` (`v*(1-fuv-gv²)=u³`), section ideal `(u,v)` (`infinitySmoothEval_ker`), and on the affine neighborhood `D(h)` of `σ` ideal/Cartier identities `Ideal.span {v} = (Ideal.span {u})³` (equivalently Cartier kernel cubes `iv.ker = iu.ker^3` and `iv.ker = iσ.ker^3`: `shortCurveLocalDivV_ker_eq_pow`, `shortCurveLocalDivV_ker_eq_sigma_ker_pow`, expressing `div(v)=3 div(u)` and `div(z)=3σ`); (3) `K_{X/S}=0` on the smooth infinity chart: `smoothChart_omega_iso_unit` and `smoothChart_relativeCanonical_classOf_eq_zero` (`classOf = 0` in `PicardGroup`). **Left as remark/prose (explicit boundary):** the global `PicardGroup` identity `3•[σ] = [O(1)]` is **only a remark** (Aglib at this pin has no global `O(1)` for `Proj (grading W)`); global smooth-locus gluing of `K_{X/S}=0` is **prose**; and **item (4), the pushforward decomposition `π_*O(1) ≅ O ⊕ L^{-2} ⊕ L^{-3}`, remains docstring prose** (needs relative `Proj` pushforward; Aglib `twistingSheaf` is for `ProjectiveSpace`). Global `Proj` `3σ` line-bundle class, scheme `IsAmple` and `MCl`/geometric A1(b) remain open.

**What is not formalised / blocked items (honesty summary).**

* **Demarking geometric hypotheses on a real CY3 still open (model discharge now complete):** in `DemarkingInput` (25 `Prop`) and `DemarkingCore` (22 `Prop`) the geometric hypotheses are not discharged **on a real Weierstrass CY3 scheme**. However, on structured/concrete models all 22 are now proved by Lean theorems: PR #52 (`demarkingDischargeCore`, combinatorial `h0`/`h0ω` in that file), PR #62 (`demarkingCoreKodairaFano`, cohomological `h0ω = p2H0ω`), and PR #67 (`DemarkingCore2` with **only 9 numerical `Prop` fields** and 13 theorem-discharged; `demarkingCore2Full` 22/22; hypothesis-free `weierstrass_cy3_demarking_discharge2`, with real `Sheaf.H` `p2CohH0` and `p2H0ω` and `Bl_p ℙ²` Euler intersection). *Caveats:* all these models use the ruled set `dcBase k × k` (not a CY3 scheme) and model data with `σ'=σ` (so `hsecond` is vacuous). Real-CY3 geometric sources of the 9 numerical fields (global `hnef`, intersection without `inter_add_right` assumed, non-vacuous geometric `hsecond` and scheme-level `Set`/closed-subscheme upgrade) remain open. The survey in `demark-core-notes.md` is historical pre-port context; several ported ingredients now exist in-tree under `Ports/` (PRs #53, #54, #62) with the scopes noted above.
* **Old `SecDiscPair` keeps two separate ambients, while common-ambient assembly exists only at curve/abstract level:** PR #42's `SecDiscPair` still pairs `(k, p, σ_S, Δ_S)` on different ambients (smooth chart and `Spec ℤ[f,g]`) with fourth component pulled back along `S → Spec ℤ` — unchanged for compatibility. PR #57 adds common-ambient linear combination objects (`commonAmbientLinearCombObj`) and corrected coefficient-point pullback (`weierstrassDiscIdealUniv_comap_coeffPoint`), but its global carrier is the `d=1` universal curve (or `CommonAmbientSecDisc` closed subscheme / smooth locus `D(Δ)` rules). The global `d`-fold `Proj` scheme model over general `B` and `MCl` alignment remain open.
* **A3 quantifier still restricted on `𝔉_ell` (partial open-locus progress in PR #56):** on `𝔉_ell`, (A3) is stated for `T → S` with `X_T` still in the subfunctor (klt is not stable under specialisation), weaker than Birkar's literal "(3) for every `T → S`". PR #56 proves literal A3 base-change closure on `totalOpens` of `OpenKltMinLocus` for arbitrary `g : T → S` and closure of `D(Δ)` (`weierstrassSmoothParamSchemeA3`), but `kltOpens`/`minOpens` are supplied open data and full-moduli literal A3 in `MCl` remains open.
* **`weierstrassDiscriminantRuleScheme` functor is `Spec ℤ`:** its `F` and `S'` are both
  `yoneda.obj (Spec ℤ)` (via `cartierZeroRuleOfUniversal`), **not**
  `yoneda.obj weierstrassParamScheme` (the parameter-space variant is
  `weierstrassSectionDiscriminantRuleFull`).
* **HMTC bridge to the Weierstrass `D_c` rule still not general/family-level:** the Weierstrass rule instances `weierstrass_snf_simultaneous_comparison` and `weierstrass_total_mult_le` are still the ℤ Sylvester presentation instances; PR #58 additionally proves general/ramified DVR Smith and `diagLoss` derivative identities, defines `PriceInput` as an explicit hypothesis bundle and proves `uniform_family_codim1_klt_threshold` under `UniformFamilyHeightBound`, plus unconditional `2×2×2` hyperdeterminant comparison. Supplying the `PriceInput` height uniformly from `Ξ` and connecting to `D_c` as a relative Mumford divisor on general families remains open. External G (ATG Cor 5.9) and A (SimAdelic Thm 1.3) are cited as preprint premises and are **not formalized in `openai/math`** (whose toolchain is `v4.34.1`, not `v4.36.0`; `openai/math`'s own ERH/abc/Beal/BSD proofs use weaker price mechanisms).
* **Other standing boundaries (with codim-2 and structure updates):** codimension-1 HMTC thresholds do not imply full klt/slc (the `1/(72m+60) → 0` counterexample acts at higher-codimension centres). PRs #64/#66 prove the codim-2 local log discrepancy `1−(72m+60)u`, exact ceiling `δ₃ ≤ 1/(72m+60)`, uniform `1/636` for `m≤8` and `codimTwo_no_uniform_lct_lower_bound` — so no `m`-uniform positive `δ₃` exists on that unbounded family and only bounded-degree/fixed-numerical-class subclasses (or explicit `δ` parameters) can have uniform positive bounds. PR #69 proves smooth-chart `σ|_σ ≅ ω_B`, `3σ` and `K_{X/S}=0` versions, while scheme `IsAmple`, `Vendor/LogPairs` `IsKlt` connection and family-level slc remain open. §3.3 combinatorial quasi-finiteness core is done (PR #63) while geometric Torelli on coarse moduli is open. Full relative Mumford-divisor machinery and strict Problem (6) reading open; `D_{α,β}` parked; full-text ledger still reports `theorems_proved = 0/61` (external snapshot).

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
The expected set of labels is listed in `TheoremsInventory.tex`.

> **Standalone compile caveat (verified 2026-12-25 during final snapshot sync; left unchanged per no-package / no-renumber scope).**
> Standalone `pdflatex UnifiedDivisorRules.tex` currently stops on a pre-existing line around
> `\item[Functorial divisor rule; \cite[\S 3.1]{Birkar2026}]` (an optional `\cite[...]` bracket inside an unbraced `\item[...]` optional argument; needs `\item[{...}]` to fix).
> Standalone `pdflatex TheoremsInventory.tex` currently stops on two pre-existing issues in its own preamble/earlier rows:
> (i) its longtable uses `\toprule`/`\midrule`/`\bottomrule` but `booktabs` is not in its own `\usepackage` list; and
> (ii) an earlier PR #49 model row uses `\NN` while the preamble defines only `\PP`, `\QQ`, `\ZZ`, etc.
> We did **not** add packages, macros or theorem environments in this sync. All new rows/blocks added for the final snapshot were compiled separately in isolated test harnesses (`pdflatex`, 2 passes): **0 `!` errors, 0 undefined refs/cites**.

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
| 7 | The Lean 4 formalisation | Toolchain (`v4.34.1`, Mathlib `d13f23b7...`), zero-custom-axiom discipline, `gate.sh` (apostrophe regex cross-check and `mktemp` E2BIG fix), module architecture table (covering #27–#69 modules at final snapshot `72f16d9b` / 119 files / 1437 declarations; README section "Current Lean snapshot" above records full PR coverage and per-PR first-parent progression), audit snapshot as of final commit `72f16d9b515dc3ce13f2c6995fa39a3690121410` (PR #69; 119 files scanned / 1437 declarations: 51 axiom-free, 1386 standard-subset; gate run `51784571081`), what the audit does **not** say, the full-text ledger snapshot (`0/61`), reproduction, and an explicit list of things the formalisation does not prove. |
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
   files checked locally).  The newer #50 and #52–#69 declaration names added in the final sync were checked
   programmatically against `Audit.lean` at final commit `72f16d9b` (each taken from that PR's added
   `#print axioms` entries on `main`'s first-parent chain), not transcribed unchecked.  Identifiers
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
    leaving a minimal 22 fields that on a real Weierstrass CY3 — together with `DemarkingInput` itself —
    are still not discharged geometrically.  PR #67's `DemarkingCore2` (built on #52/#62/#54 ports)
    further reduces the structured-model premise to 9 numerical `Prop` fields and proves all 22 on
    `demarkingCore2Full` (hypothesis-free `weierstrass_cy3_demarking_discharge2`), but that model is a
    ruled set with `σ'=σ` (vacuous `hsecond`), not a CY3 scheme.  `InfinitySectionCartierInput` and Aglib's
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
  red `\todo` replaced by a `%` comment. Latest numbers (final sync on 2026-12-25): **119 Lean files scanned / 1437 audited
  declarations, 51 axiom-free, 1386 using only subsets of
  `[propext, Classical.choice, Quot.sound]`** (`51+1386=1437`), gate run **`51784571081`** (`success`),
  merge commit **`72f16d9b515dc3ce13f2c6995fa39a3690121410`** (short `72f16d9b`, merge of **PR #69**, current frozen `main` HEAD; PRs #27–#69 all merged, PR #18 closed unmerged) —
  phrased **as of final commit `72f16d9b` (PR #69)**.
  Historical values from earlier syncs (`103/739` at `12d976e4` run `51653710545` for PR #47; `104/799`, 18/781 at `c61f6f38` run `51731661038` for PR #51, when PR #51 fixed the gate apostrophe regex so 798 parsed became 799 directives checked then) are superseded by the final figures above.
  Stale `517 / 11 / 506`, `986d9ae`, `50999157039` remain 0 hits in the three
  files; details for #44–#69 are summarised in the README section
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
  and existing callers have not all been rewired).  Demarking now has
  `DemarkingCore` (#49, 22 `Prop` fields) and `DemarkingCore2` (#67, only 9 numerical `Prop` fields;
  13 theorem-discharged) with model-level proofs `weierstrass_cy3_demarking_discharge` (#52) and
  `weierstrass_cy3_demarking_discharge2` (#67, hypothesis-free on `demarkingCore2Full`), and cohomological
  `h0ω` via `demarkingCoreKodairaFano` (#62); but none of these is a geometric instance on a real
  Weierstrass CY3 scheme (`σ'=σ` in model data makes `hsecond` vacuous, and the ruled ambient is not a CY3).
  `flat` is derived (#48) and PR #57 supplies common-ambient linear combinations plus corrected
  coefficient-point pullback on the universal curve / `D(Δ)`, while the global $d$-fold `Proj` scheme
  model over general base $B$ is still open. HMTC bridge instantiated directly for these rules remains
  the ℤ-model instance (`weierstrass_snf_simultaneous_comparison`, #46 `weierstrass_total_mult_le`), with
  PR #58 adding general DVR and `PriceInput` interface components (`PriceInput` is an explicit hypothesis
  bundle, not a proof of G/A) — the general family bridge with `Ξ`-controlled height is still open. PRs #64/#66
  give exact codim-2 local control and prove no $m$-uniform positive `δ₃` on the unbounded family; PR #63
  gives §3.3 dimension/combinatorial core (`91/190/703/281`, `b=I(A,σ)−I(σ,σ)`) while geometric Torelli on
  coarse moduli remains open. Sharp `δ₃(B)` for unbounded classes and literal A3 on full `MCl` remain open.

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
   been updated to the verified final commit `72f16d9b` snapshot (119 files / 1437 declarations, run `51784571081`).
3. Decide the target venue: a formalisation / computer-mathematics venue
   (*Formalized Mathematics*, *Journal of Formalized Reasoning*) or a Q4
   general mathematics journal. No quartile claim is made here — check the
   current year's partition at submission.
