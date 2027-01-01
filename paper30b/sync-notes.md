# paper30b 同步记录：Lean 快照 `f98bb82b`（PR #27–#93）

同步日期：2026-12-27。目标仓库 `id5463/birkar-2612-25799-problem6`，论文仓库 `id5463/birkar-problem6-paper`（`paper30b/`）。

## 1. 目标快照（用 `gh api` 现场核对，不是抄任务书）

| 事实 | 值 | 核对方式 |
| --- | --- | --- |
| `main` | `f98bb82b205c54d34256e3f8a104cf6231e908f5`（`Merge pull request #92`；树内含 PR #93 的合并 `c7702708`） | `gh api repos/…/commits/main` |
| 已合并 PR | #27–#93 | `gh api repos/…/pulls?state=closed` 列表到 #92/#93 |
| main CI run | `52078947046`，`conclusion=success`（job `161030852333`） | `gh api repos/…/actions/runs/52078947046` |
| 门禁输出 1 | `OK: Scanned 408 Lean files; zero sorry/admit/axiom/implemented_by/extern in code.` | `gh run view 52078947046 --log` 原文 |
| 门禁输出 2 | `OK: Audited 2074 declarations (57 axiom-free, 2017 using only subsets of ['Classical.choice', 'Quot.sound', 'propext']).` | 同上 |
| `.lean` 总数 | **409** = 自写 **105** + `Ports/` 3 + `Vendor/` 301 | `git/trees/main?recursive=1` 逐路径统计 |
| 自写 105 分解 | StringTheory 51、Rules 23、TensorGeometry 12、UsageB 10、Core 5、根 4（`Audit.lean`、`BirkarProblem6.lean`、`ExternalCitations.lean`、`Problem6Instance.lean`） | 同上 |
| 扫描 408 分解 | `BirkarProblem6/` 下 407 + 根 `BirkarProblem6.lean` = 408 = 409 − `Audit.lean` | 同上 |
| `Audit.lean` 前缀分解 | `BirkarProblem6.*` 1993（StringTheory 1128、Rules 363、TensorGeometry 212、Ports 117、UsageB 91、Core 66、Vendor 11、Problem6Instance 5）+ `OAI.*` 79 + Aglib 2 = **2074**（57 + 2017 = 2074） | 下载 `Audit.lean` 后按 `#print axioms` 行统计（Aglib 2 = `ExteriorAlgebra.one_mem_exteriorPower`、`exteriorPower.mapSemilinear`） |

新增的 11 个自写模块（本轮全部判为结果型）都在树里核过：`StringTheory/WeierstrassSigmaH0Sheaf.lean`、`ScalarDiscConverseFunctionField.lean`、`TensorGeometry/HMTCNumberFieldInstances.lean`、`StringTheory/P1xP1Scheme.lean`、`WeierstrassDemarkingHdeg.lean`、`WeierstrassRelativeCanonicalGlobal.lean`、`WeierstrassFibreIrreducible.lean`、`WeierstrassCY3DemarkingResidual3.lean`、`Cy3LctFNeZeroFamilies.lean`、`Cy3LctExhaustive3444.lean`、`BlrScheme.lean`。

## 2. 改了哪些文件（`I:\birkar-paper-draft\paper30b\`）

| 文件 | 改动 | 行 diff（相对远端旧版） |
| --- | --- | --- |
| `appendixA.tex` | 全量换快照数字；表后附注由 2 个模块扩成 13 个（旧 2 + 新 11）；计数行、角色计数、末节标题与节号统计；对照表的去标记代表声明换 `…of_residual3`；未形式化项里的 `1/3444` 条目改写 | −17 / +17 |
| `sec6.tex` | 条件去标记定理改引 `Residual3`（5 数据 / 7 命题）；证明要点的数据/命题计数改为 16+15 与 5+7；注记 `rem:residual` 增补 `Residual2 → Residual3`（九条降七条）、`hdeg` 不可变定理、诚实边界四条 | −7 / +11 |
| `sec7.tex` | 新增：方案层落地与 partial（#86/#93）、`1/3444` 已形式化（#92）、`f≠0` 显式阈值（#90）、`ω_{X/B}` 卡架粘合 partial（#88）、纤维整性 partial（#89）、优先级账本（Tier 1–4）；改写延期记录四条与节首句 | −3 / +13 |
| `sec0.tex` | 主线定理 `thm:demark` 里的残余接口名改 `WeierstrassCY3DemarkingResidual3`，并注「开放 7 条命题与 5 个数据字段」 | −1 / +1 |
| `main.tex` | 只改文件头注释：`55 个结果型模块` → `68 个结果型模块`；`两遍` → `三遍` | −2 / +2 |
| `refs.tex` | 只改 `BirkarRepo` 条目里的提交号与门禁运行号：`72f16d9b`/`51784571081` → `f98bb82b`/`52078947046`；仍是 **11 条** | −1 / +1 |
| `README.md` | 标题与正文页数、快照数字、refs 条数（12 → 11）、角色表口径 | −6 / +7 |
| `main.pdf` | XeLaTeX 三遍重编，60 页 | 二进制 |

未改：`sec1.tex`–`sec5.tex`（本地 `git hash-object` 与远端 blob sha 逐字节相同）、`w1-notes.md`/`w2-notes.md`/`w3-notes.md`（工作笔记，未上传）。

## 3. 替换计数

`appendixA.tex`（旧 → 新，出现次数）：

| 旧 | 次数 | 新 |
| --- | --- | --- |
| `398` | 2 | `409`（仓库文件数；另 `397≠398` → `408≠409`） |
| `397` | 3 | `408`（两处正文 + `Scanned 408 Lean files`） |
| `396` | 1 | `407`（`BirkarProblem6/` 下文件数） |
| `1785` | 6 | `2074` |
| `1732` | 2 | `2017` |
| `1704` | 2 | `1993` |
| `864` | 1 | `1128`（StringTheory 前缀） |
| `187` | 1 | `212`（TensorGeometry 前缀） |
| `$94$` | 1 | `$105$`（目录数 `5+23+51+12+10+4`） |
| `$92$` | 2 | `$92$` 保留（表内 92 行未变），另新增 1 处（附注行「表内 92 行加此 13 条」） |
| `$57$` | 1 | `$68$`（结果型） |
| `0a87ab00` | 1 | `f98bb82b` |
| `51954289899` | 1 | `52078947046` |
| `#27--\#82` | 1 | `#27--\#93` |
| 「两个新加入的自写结果型模块」 | 1 | 13 条清单 |
| 末节「为什么 94 个里只有约 57 个进正文」 | — | 「为什么 105 个里只有约 68 个进正文」，节号处数 70 → 84（`53+14+1=68`，`53×1+14×2+1×3=84`） |
| 角色计数 `57/24/13` | — | `68/24/13`（`68+24+13=105`；表内 55 + 附注 13） |

新增数字token（新文件出现次数）：`409`×2、`408`×3、`2074`×6、`1993`×2、`2017`×2、`1128`×1、`212`×1、`$105$`×2、`$68$`×1、`f98bb82b`×1、`52078947046`×1、`#93`×1。

其它文件：`sec6` 9→7、18+20 → 5+7；`sec7` 新增 `1/3444`、`1/756`、`11/252`、`1/396`、`1/12`、`7/36`、`19/168`、`1/1140` 等阈值与 `162{,}392` 节点穷举的替换（穷举不再是「未形式化且搁置」，而是被 `newton_edge_3444_le` 顶替）。

## 4. 编译结果

命令（工作目录 `I:\birkar-paper-draft\paper30b`）：`I:\texlive\2025\bin\windows\xelatex.exe -interaction=nonstopmode main.tex`，连续三遍。

| 指标 | 值 |
| --- | --- |
| 退出码 | 三遍均 0 |
| `! ` error | **0** |
| undefined reference / citation | **0** |
| Missing character | **0** |
| Overfull `\hbox` | **0**（新增长 `\texttt` 名字已补 `\allowbreak{}`） |
| Underfull `\hbox` | 50（仅版面松弛提示） |
| 页数 | **60 页**（上一版 56 页，+4 来自 sec6/sec7 新段与附录附注） |

非致命提示一条：`LaTeX Font Warning: Font shape 'TU/SimSun(0)/b/it' undefined`（中文粗斜体代入为粗正体，非缺字）。

小坑记一笔：把 `-halt-on-error=false` 之类的无效选项传给 xelatex 会让它中止而不重写 log/pdf，此时读到的「页数」其实是上一版留下的旧 log（56 页）。三遍编译必须用合法参数重跑。

## 5. 上传（`id5463/birkar-problem6-paper`，分支 `main`，路径 `paper30b/…`）

先用 `gh api "repos/…/git/trees/main?recursive=1"` 取远端 blob sha（`contents?ref=main` 不稳定），再 `gh api -X PUT repos/…/contents/paper30b/<file> --input payload.json`（payload 由 PowerShell 落盘，避开命令行长度限制）。

| 路径 | 远端旧 blob sha | 新 blob sha（= 本地 `git hash-object`） | 提交 |
| --- | --- | --- | --- |
| `paper30b/README.md` | `18c4a53ae4…` | `62d5ba6b1f045130e58a61e26fdfa3242a0f814c` | `38382d47c5b8a2bf6436a06ec49f7393271f4975` |
| `paper30b/appendixA.tex` | `67226bb6eb…` | `716ff12759fdf84bcb37fee74eca950f23a933b0` | `6b032a247364d8b8c65b41076734fce3e778cb3d` |
| `paper30b/main.pdf` | `ff4246d49a…` | `0624c3a0240a80c788da93a57a7d738033936fbc` | `99c85f1f39d6a94943895e4c538901a5fb1b887a` |
| `paper30b/main.tex` | `154df2ab8d…` | `f3f8252f2ffcebe2f4585a1da2aaf629607a3de7` | `ce719ad149b0cd9e9b0f636bae4f53491cd6b639` |
| `paper30b/refs.tex` | `51086bc6b2…` | `6222542b333d7fe90af3b79d16236d7555408506` | `2e466ae6d5053d3e62132a683b13d82b9f030fe3` |
| `paper30b/sec0.tex` | `d47c4be3f9…` | `b479ff6791684db5741d52093d1f647ceba0ae21` | `0badcbe711e542aa784996147e4a54ff19c4ad8e` |
| `paper30b/sec6.tex` | `59e95822e6…` | `b5637a4a10085f998c78fde7aab91d73e6759488` | `4f0d78d54348790be6e31ec806b4b0a1a55c3988` |
| `paper30b/sec7.tex` | `16fea0ecd4…` | `5dbaa4fe9f15bcad376ead03177a1591a1fe2840` | `cbde89bc469df4e46bbe50cef911efa6b825ea4d` |
| `paper30b/sync-notes.md` | （新文件） | 自记录（本文件不写自己的 blob sha，避免循环依赖；最终值见本文件最后一次上传的提交） | 同上 |

上传后复核：重新拉 `git/trees/main?recursive=1` 的 13 个 `paper30b/` 路径，逐个与本地 `git hash-object` 比对，**全部一致**（`sec1`–`sec5` 本来就一致）。`main` 的 HEAD 落在最后一次上传提交上。

## 6. 仍有的旧数字残留

- `*.tex`、`README.md` 中已无旧快照数字：`398`、`1785`、`1732`、`1704`、`864`、`397`、`396`、`402`、`1868`、`1814`、`405`、`1930`、`406`、`1977`、`407`、`2027`、`0a87ab00`、`ebc9425e`、`b8e7cbc7`、`c7702708`、`72f16d9b`、`51954289899`、`51784571081` 全部 0 命中。
- 一处容易误判的「残留」：`sec7.tex` 里的 `1/396` 是族 B 的新阈值，不是旧门禁数 396。
- `appendixA.tex` 里保留的 `$92$` 是表内 92 行（未变），不是旧快照数。
- 论文正文不涉及的历史提交号（`d13f23b7` Mathlib、`4f65be4e` Aglib、`25d68c07` 上游 `openai/math`）不是本快照的一部分，保留。

---

# Round 2 同步记录：Lean 快照 `34f5ed59`（PR #27–#99）

同步日期：2026-12-30。目标仓库 `id5463/birkar-2612-25799-problem6`，论文仓库 `id5463/birkar-problem6-paper`（`paper30b/`，branch `main`）。上一轮（Round 1）的快照是 `f98bb82b`（408 扫描 / 2074 审计）；本轮同时接手了被打断的润色轮遗留的本地改动（中文摘要 + `\keywords`/`\keywordsen` 宏 + 英文摘要、`appendixA.tex` 压缩到 92 行、`sec0`/`sec1` 各一处单行改）。

## R2.1 目标快照（全部 `gh api` 现场核对）

| 事实 | 值 | 核对方式 |
| --- | --- | --- |
| `main` | `34f5ed59c5f3227dea30270a649272567cd2426a`（父 `75dd84a21a81959ccefdc0b574d133b0653fa22d`） | `gh api repos/…/commits/34f5ed59` |
| 该提交只改了什么 | `LICENSE` +201/−88、`NOTICE` +16/−25、`README.md` +8/−8（原创部分由 `MITNC-1.0` 重许可为 Apache-2.0，`NOTICE` 写 `SPDX-License-Identifier: Apache-2.0`） | 同上 |
| 已合并 PR | #27–#99（新增 #94、#95、#96、#97、#98、#99） | `gh pr view 9x --json title,mergeCommit,mergedAt` |
| main CI run | `52619115095`，`headSha=34f5ed59…`，`status=completed`，`conclusion=success` | `gh run list --branch main --limit 2` + `gh run view 52619115095` |
| 门禁输出 1 | `OK: Scanned 417 Lean files; zero sorry/admit/axiom/implemented_by/extern in code.` | `gh run view 52619115095 --log` 原文 |
| 门禁输出 2 | `OK: Audited 2236 declarations (58 axiom-free, 2178 using only subsets of ['Classical.choice', 'Quot.sound', 'propext']).` | 同上 |
| `.lean` 总数 | **418** = 自写 **114** + `Ports/` 3 + `Vendor/` 301 | `git/trees/main?recursive=1` 逐路径统计 |
| 自写 114 分解 | StringTheory 58、Rules 25、TensorGeometry 12、UsageB 10、Core 5、根 4 | 同上（与 Round 1 比：StringTheory +7、Rules +2） |
| 扫描 417 分解 | `BirkarProblem6/` 下 416 + 根 `BirkarProblem6.lean` = 417 = 418 − `Audit.lean` | 同上，与 CI 的 417 一致 |
| `Audit.lean` 前缀分解 | `BirkarProblem6.*` **2155**（StringTheory 1255、Rules 398、TensorGeometry 212、Ports 117、UsageB 91、Core 66、Vendor 11、Problem6Instance 5）+ `OAI.*` 79 + Aglib 2 = **2236**（58 + 2178 = 2236） | 下载 main 的 `Audit.lean`（175,012 B）按 `#print axioms` 行统计；较上一轮 +162，全部落在 StringTheory +127 与 Rules +35 |
| Aglib 2 条 | `ExteriorAlgebra.one_mem_exteriorPower`、`exteriorPower.mapSemilinear`（未变） | 同上 |

PR #94 的 `--json body` 是空串（只有标题），所以它的模块名与声明名取自 `compare/<old>...<merge>` 的 `Audit.lean` patch：

| PR | 合并提交 | `.lean` 变化（新增文件） |
| --- | --- | --- |
| #94 T3-a Snapper–Kleiman / `N¹`–`N₁` / `P²` Euler | `b0e5c7148cc332fd4a53d8fd48b28b56c5fcac89` | `StringTheory/WeierstrassSnapperNS.lean`（+810 行） |
| #95 feat/roi backlog closures | `1c510a5f35299a85f2a1b4cb431b4b15ca4d6720` | `Rules/WeierstrassMultStratification.lean`、`Rules/WeierstrassNodalSLC.lean`、`StringTheory/ScalarDiscConverseRatFunc.lean`、`StringTheory/WeierstrassModuliAndHigherDim.lean`、`StringTheory/WeierstrassResidual3Minimality.lean` |
| #96 docs sync | `f738dfad582620321675efd9be23ba723542afae` | 只改 `docs/FutureWork.md` |
| #97 T2-a 其一 | `bc110882e74231a672853610ce051a57dfec312c` | `StringTheory/WeierstrassLineBundles.lean` |
| #98 T2-a 其二 | `7bfd6b0fec2741d45258db73500e7644f2c7049a` | `StringTheory/WeierstrassAffPoleBound.lean`、`StringTheory/WeierstrassPushforwardIso.lean` |
| #99 docs sync | `75dd84a21a81959ccefdc0b574d133b0653fa22d` | 只改 `docs/FutureWork.md` |

模块内部命名空间（与文件名不同者）：`WeierstrassMultStratification.lean` → `BirkarProblem6.Rules.MultStratification`；`WeierstrassNodalSLC.lean` → `BirkarProblem6.Rules.NodalSLC`；`WeierstrassModuliAndHigherDim.lean` → `…StringTheory.ModuliAndHigherDim`；`WeierstrassResidual3Minimality.lean` → `…StringTheory.WeierstrassScheme`；`WeierstrassAffPoleBound.lean` 与 `WeierstrassPushforwardIso.lean` 共用 `…StringTheory.WeierstrassPushforward`；`ScalarDiscConverseRatFunc.lean` 用 `…StringTheory` 根命名空间；其余四个用同名命名空间。

9 个新模块全部判为**结果型**（各自带已登记在 `Audit.lean` 的主声明，且都在正文有对应节号），于是角色计数 结果型 68 → **77**、脚手架 24、退役 13（77+24+13 = 114）；结果型节号 84 → **93**（新增 9 个各对 1 节：`\S\ref{sec:demark}` 4 个、`\S\ref{sec:boundary}` 5 个）。

`docs/FutureWork.md` 里**开放 `Prop` 条数没变**：`WeierstrassCY3DemarkingResidual3` 仍是 **7** 条（`hA'`、`hsigF`、`hkBF'`、`hnef`、`hdeg`、`hsec'`、`hsecond`）+ 5 个数据字段；#95 只是把这 7 条的**极小性**补齐（`residual3_hdeg_independent`、`residual3_hsec'_independent`、`residual3_hsecond_independent`），没有减少字段数。所以论文里"开放 7 条"保持不动。

## R2.2 本轮改了哪些文件

| 文件 | 改动 |
| --- | --- |
| `main.tex` | 中英文摘要快照数字：`408/2074/57/2017` → `417/2236/58/2178`（各 1 处）；摘要其余措辞未动 |
| `appendixA.tex` | 快照 `f98bb82b`→`34f5ed59`、PR `#27–#93`→`#27–#99`、门禁运行 `52078947046`→`52619115095`；`409`→`418`、自写 `105`→`114`、扫 `407/408`→`416/417`、`408≠409`→`417≠418`；门禁两行输出改 `417` / `2236 (58, 2178)`；前缀核对改 `1993→2155`（StringTheory `1128→1255`、Rules `363→398`，其余不变，并写明 +162 的来源）；角色表 Rules `23→25`（`12→14` 结果型）、StringTheory `51→58`（`35→42` 结果型）、合计 `105→114`／`68→77`；新增"PR #94–#99 新增的 9 个结果型模块"9 行对照表（模块 / 任务代号 / 代表声明 / 正文节）+ 命名空间前缀说明；许可段改写为"提交 `34f5ed59` 由 MITNC-1.0 整体重许可为 Apache-2.0，第三方保留原版权"；"在 2074 条内"→"在 2236 条内"；`105 行逐模块表`→`114 行` |
| `sec6.tex` | 残余字段第 1 条（`R⁰π_*`）与第 2 条（NS 配对 / `I`）改写为 T2-a/T3-a 落地后的状态；新增"PR #95 补齐 7 条字段极小性"段（含 `residual3_p0_ne_p1`、`residual3NonSigmaPt` 三条新证书 + 四条 `snapper_*` 强制唯一性）；新增"$X$ 侧层：T2-a 已落地（PR #97、#98）"专段（`weierstrassPushforwardIso`、`weierstrassH0_equiv_pushSheafH0`、`weierstrassH0_eq_one`、`weierstrassPicHom_injective` 等，并写明"仍不是 `π_* O_X(dσ) ≅ O_B` 的字面断言"）；"诚实边界四条"重写（其二从"独立性未做"改为已做完，其三改为"满射 / `R¹π_*` / 高阶 `H^q` / Leray 仍未做"） |
| `sec7.tex`（另加 7 处 `\upshape` 归一） | 节首句补 PR #94–#99 的 Tier 2–4 落地提要；延期记录第 (3) 条改为"`C(P¹)` 已闭合、一般亏格 ≥1 未证"（列 `fracRingDerivation`、`ratFuncDeriv_eq_zero_iff_exists_C`、`cBBaseDerivationInput_ratFunc` 等）；"优先级账本"段整体改写（T2-a/T2-b/T3-a/T3-b/T3-c/Tier 4 的状态与各自的诚实缺口，并注明账本快照随 #99 同步）；新增两段：T3-a 落地内容（`N¹(X)`/`N₁(X)`、`p2_eulerChar_twisting_int`、`weierstrassSnapper_sig_cube` 等 σ³=9/σ²H=−3/σH²=1/H³=0、`weierstrassCurvePairing_det`、`weierstrass_nef_iff`/`ample_cone_iff` 并注明"不是一般三维 Nakai–Moishezon"、`weierstrass_hslice_hodge_index` sig=(1,1)、`weierstrassShiodaTatePairing`）与 T3-b/T3-c/Tier 4 落地内容（`WeierstrassNodalSLC`、`WeierstrassMultStratification`、`WeierstrassModuliAndHigherDim` 的别名清单 + 仍未做项）；第三方来源句补重许可（`34f5ed59`，全仓库单一 Apache-2.0） |
| `sec2.tex`（另加 2 处 `\upshape` 归一） | `rem:pushforward-general` 里"`X_{f,g}` 上推前未闭合"改为指向 `\S\ref{sec:demark}`：具体模型（m=3、B=ℙ²）已闭合，一般 B / 一般 d 未闭合 |
| `sec0.tex` | `thm:axioms` 里 `\textbf{受限量词}` → `\textbf{\upshape 受限量词}`（见 R2.6）；`table` 的 `[h]` → `[ht]`（消除 `h float specifier changed to ht` 提示，位置不变） |
| `sec1.tex` | 只加了 `\upshape`（`thm:A3` 里 `\textbf{仅当}`） |
| `sec4.tex` / `sec5.tex` | **只**做 `\textbf{中文}` → `\textbf{\upshape 中文}` 的机械归一（sec4 1 处、sec5 8 处），无其它改动；全篇归一合计 20 处 = sec0 1 + sec1 1 + sec2 2 + sec4 1 + sec5 8 + sec6 1 + sec7 7 |
| `refs.tex` | `BirkarRepo` 条目：`f98bb82b`→`34f5ed59`、`52078947046`→`52619115095`，并注 Apache-2.0；仍是 **11 条**，未新增引用 |
| `README.md` | 标题去掉写死的"60 页"；`main.pdf` 行改 **63 页**；快照段改 `34f5ed59` / `417` / `2236 (58, 2178)` / `418 = 114+3+301`；附录描述改为"按目录角色分布（结果型 77 / 脚手架 24 / 退役 13）+ 9 个新模块对照表"；新增一段"本轮（PR #94–#99）落地：T2-a 已做完、T3-a 部分做完、T2-b 对 C(P¹) 闭合、T3-b/T3-c/Tier 4，仓库重许可为 Apache-2.0" |
| `main.pdf` | 三遍重编，**63 页**（Round 1 是 60 页，本地上一版是 58 页） |
| `sync-notes.md` | 本文件（Round 2 追加） |

未改：`sec3.tex`（本地 `git hash-object` 与远端 blob sha 逐字节相同：`a39802ef05aaafb675d6bfd8b7b9a1d19cdb92ef`）。

## R2.3 接手并核对过的上一轮本地改动

- `main.tex`：中文摘要 + `\keywords`/`\keywordsen` 宏 + `\begingroup\renewcommand{\abstractname}{Abstract}…\endgroup` 英文摘要——结构正常，两段摘要内容互补（中文给关键数字，英文给对应句子），保留并只改数字。
- `appendixA.tex` 压缩版（70 行 → 本轮加到 92 行）：内容自洽（角色表 5+25+58+12+10+4=114、77+24+13=114），压缩掉的是旧的"一行一模块"逐模块表；因此 Round 1 记录里"`appendixA.tex` 保留 `$92$`"那条注记已不适用（`$92$` 现 0 命中）。
- `sec0.tex`、`sec1.tex` 各一处单行改：都是把"射流/余核机制在 d≥2、`(1,b)`-极化类上恒给零规则"的理由写细（`A·F=1` ⇒ 沿纤维 `h⁰(mA|_F)=m<m+1` ⇒ `m`-射流评估不满射 ⇒ `Fitt₀=(0)`），与正文其余段落一致，判定**合理**，保留。

## R2.4 编译（XeLaTeX，三遍）

`cd I:\birkar-paper-draft\paper30b; I:\texlive\2025\bin\windows\xelatex.exe -interaction=nonstopmode main.tex` × 3，三遍 `exit=0`。

| 指标 | 值 |
| --- | --- |
| `!` 错误 | **0** |
| undefined ref / undefined cite | **0** |
| `Missing character` | **0** |
| `Overfull \hbox` | **0**（Sec6 新增段里 `residual3NonSigmaPt_not_mem_sigma` 曾超 5.63pt，已在该标识符内加 `\allowbreak{}` 修掉；两段长技术段用 `{\sloppy … \par}` 包住，未引入 overfull） |
| 字体形状 warning | **0**（见 R2.6） |
| `LaTeX Warning` / `Citation` / `Reference undefined` | **0** |
| 页数 | **63**（`Output written on main.pdf (63 pages)`） |

## R2.5 上传（`id5463/birkar-problem6-paper`，`paper30b/`，branch `main`）

每个文件一个 contents PUT（payload JSON 落盘到临时文件，文本与 PDF 都用 base64），上传后逐个比对 `content.sha` == 本地 `git hash-object`，**13/13 全部一致**。

| 路径 | 远端旧 blob sha | 新 blob sha（= 本地 `git hash-object`） | 提交 |
| --- | --- | --- | --- |
| `paper30b/appendixA.tex` | `716ff12759fdf84bcb37fee74eca950f23a933b0` | `3a1107ead08436e25c723028bab33a0ca9a7beeb` | `ef36ad23e8071d10f8d81ef5413d7b1b88cc5d1e` |
| `paper30b/main.tex` | `f3f8252f2ffcebe2f4585a1da2aaf629607a3de7` | `6cfa35facfb53b6885bee2f6ae48b4f0167f81bf` | `622d7d3c9f901c72a6a84ac814fbc91395d6d575` |
| `paper30b/README.md` | `62d5ba6b1f045130e58a61e26fdfa3242a0f814c` | `73397269fbe53a05a249423f21b3131f076c28e1` | `7c6e611de7a30f98580cc689c63423c7182614c4` |
| `paper30b/refs.tex` | `6222542b333d7fe90af3b79d16236d7555408506` | `8da95c556e9926ba0762ef641e78a728bdc4a10b` | `2893accf58a51893ab96126834fd1080b4fa8a6c` |
| `paper30b/sec0.tex` | `b479ff6791684db5741d52093d1f647ceba0ae21` | `7f571d84f50c547d09d0c747cd9cf645fd9baf81` | `6e0a01c85b05aa56f76bfc2e295628b8c11567bb` |
| `paper30b/sec1.tex` | `c4e0494972…`（旧版） | `560fb3be503bb6d45a8eadb97ec6f67ea6d126a4` | `b7a0ce7b3c44845845e607e198faeb7ee28df901` |
| `paper30b/sec2.tex` | `df69fe2609…`（旧版） | `549242e008a2c34163f3c26fac3d35f13c2b8cf3` | `8397f1ad2786054bf950147c7dedcdb6d22f71b4` |
| `paper30b/sec4.tex` | `1343287862…`（旧版） | `a8f3da89a0de2ac8cb743be3591040d67feb4294` | `26cb9dab20130e4ba2fe783c839d3c8ea251e765` |
| `paper30b/sec5.tex` | `f951714524…`（旧版） | `6e40541971ce43c0ea90d1e39e6560329e2b849b` | `524a093eae5f67ebc30c381b27cf00748b1853d6` |
| `paper30b/sec6.tex` | `b5637a4a10085f998c78fde7aab91d73e6759488` | `3e956c221a46ff8c8321069ee2e62454739b4529` | `ba320e36d5b3ea44d34a82d7d62de92f5d0daa94` |
| `paper30b/sec7.tex` | `5dbaa4fe9f15bcad376ead03177a1591a1fe2840` | `4cb8601b332e3f57bf0dfe6fe6566ee39ad85937` | `1b4e72ec575a774c81cf8e428092270e7ab9778f` |
| `paper30b/main.pdf` | `0624c3a0240a80c788da93a57a7d738033936fbc` | `03282063cc9c210cf38beb6c5e21ef6b75cf50c3` | `3ad5ecf93fe1aab4cd475f11697a679e04758bb2` |
| `paper30b/sync-notes.md` | `852a3da3d3c2c64b8c548cbd02309e74d1b8d76b` | 自记录（本文件不写自己的 blob sha，避免循环依赖；本轮最后一次 PUT 即本文件） | 最后一次 PUT |

未动：`paper30/`、`manuscript/`、`docs/`（按规则一律不碰）；`sec3.tex` 本地与远端相同故未上传；`w1-notes.md`/`w2-notes.md`/`w3-notes.md` 是工作笔记，不上传；`main.aux`/`main.log`/`main.out`/`main.toc` 与临时目录 `_rt/` 不上传（`_rt/` 在收尾时已删）。

## R2.6 修掉的两个真 bug（本轮唯一的技术性修复）

1. **`appendixA.tex` 第 14 行两处 `\texttt{…\allowbreak{*}` 缺右花括号**。`\allowbreak{*}` 语法上合法（`\allowbreak` 无参数、`{*}` 是分组），但 `\texttt{` 的右括号没写，于是参数一路吞到文件尾 → `Runaway argument? … File ended while scanning use of \texttt`（`xelatex` 报错并 `exit=1`，**但仍产出 PDF**）。这是被打断的润色轮留下的潜在错误：本地 58 页 PDF 的编译（`main.log` 5:20）早于 `appendixA.tex` 的最后修改（5:23），所以从未暴露。已补成 `\texttt{Birkar\allowbreak{}Problem6.\allowbreak{*}}` / `\texttt{OAI.\allowbreak{*}}`，并逐文件核过花括号净差全为 0。
2. **缺字体形状 `TU/SimSun(0)/b/it`（粗斜体宋体）**。`plain` 风格的定理/命题/引理/推论正文是斜体，里面写 `\textbf{中文}` 就要粗斜体；ctex 只给到 `b/n`，LaTeX 静默替换并**只对每个缺失形状报一次** warning——所以上一版日志里那 1 条"`undefined`"其实掩盖了全篇 **20 处**（sec0 1、sec1 1、sec2 2、sec4 1、sec5 8、sec6 1、sec7 7；Round 1 的日志报在 "input line 63"，本轮修掉 sec0 后就跳到了 sec1 的 "line 86"，正好暴露这个"只报一次"的性质）。修法：机械地把定理类环境体内的 `\textbf{` 换成 `\textbf{\upshape `，视觉结果与 LaTeX 原本的替换（`b/n`）**完全相同**，只是不再触发替换警告。没有加任何新宏包，没有改 `\textit`/`\emph`（`refs.tex` 里那 8 处不含 `\textbf`）。

## R2.7 仍有的旧数字、仍未做的东西

- `*.tex` 与 `README.md` 里 `f98bb82b`、`52078947046`、`409`、`408`、`2017`、`#27–#93`、`105` 全部 **0 命中**（`refs.tex` 的 `f98bb82b`/`52078947046` 也已更新）。
- 唯一保留的 `2074` 在 `appendixA.tex` 第 14 行，是**明写的对照基线**（"较上一快照 2074 条增 162 条"），不是当前快照数；`60 页` 之类写死页数也已从 `README.md` 标题删掉（正文给 63 页）。
- 论文里"开放 7 条"（`Residual3`）保持不变；`docs/FutureWork.md` 到 `main` 为止没有减少这个数。
- 论文明确记为**仍未做**的（与 `FutureWork.md` 一致）：`Residual3` 那 7 条对一般 `(π',σ')` 的证明（要等 `Pic(X_{f,g}) →+ ℤ²` 的满射）；`Pic(X)` 满射、`R¹π_*`、`q>0` 的 `H^q`、Leray 谱序列；残余接口里的 `I` 仍是 ℤ³ 上显式单模格配对（`#94` 的 Snapper–Kleiman 三重交是并列模型，仍非三维 `NS(X)` 相交积）；一般亏格 ≥1 的 `C(B)` Lang–Néron（`#95` 只闭合 `C(P¹)`）；Kollár Def–Thm 4.7 一般高维族局部稳定性与一般 klt 开性；字面量词 A3 超出 `minOpens46`/`multBaseOpens`；全维双有理/赋值 `lct` 构造性与 HMX 的 ACC；几何有限 Torelli 与一般 `d`-重粗模空间。

---

# Round 3：Lean 快照 `9e26e878`（PR #27–#114，其中 #100／#107 仍未合并）

同步日期：2026-12-30。**注**：本文件第 1 节起的 Round 1/Round 2 记录是 `f98bb82b`／`34f5ed59` 的旧快照，其数字**不是**当前值；当前值只看本节。

## R3.1 目标快照（用 `gh api` 现场核对，不是抄任务书）

| 事实 | 值 | 核对方式 |
| --- | --- | --- |
| `main` | `9e26e878016d9a6f01a59268fe1effe218b30221` | `gh api repos/…/branches/main --jq .commit.sha` |
| 已合并 PR | #27–#114；**#100（`feat/small-medium-formalizations`）与 #107（`feat/bl1-mathq123-sketches`，stacked 在 #100 上）状态 `open`、`merged_at=null`** | `gh api repos/…/pulls/99..114` 逐个查 |
| main CI run | `52736921775`，`conclusion=success`，`head_sha=9e26e878…` | `gh api repos/…/actions/runs?per_page=6` |
| 门禁输出 1 | `OK: Scanned 467 Lean files; zero sorry/admit/axiom/implemented_by/extern in code.` | `gh run view 52736921775 --log` 原文（`^OK: ` 两行） |
| 门禁输出 2 | `OK: Audited 3227 declarations (114 axiom-free, 3113 using only subsets of ['Classical.choice', 'Quot.sound', 'propext']).` | 同上 |
| `.lean` 总数 | **468** = 自写 **123** + `Ports/` **44** + `Vendor/` **301** | `git/trees/main?recursive=1` 逐路径统计 |
| 扫描 467 分解 | `BirkarProblem6/` 下 **466** + 根 `BirkarProblem6.lean` = 467 = 468 − `Audit.lean` | 同上（depth=1 有 2 个根文件，depth=2 有 2 个） |
| 自写 123 分解 | StringTheory **64**、Rules **28**、TensorGeometry 12、UsageB 10、Core 5、根 4（`Audit.lean`、`BirkarProblem6.lean`、`ExternalCitations.lean`、`Problem6Instance.lean`） | 同上 |
| `Audit.lean` 前缀分解 | `BirkarProblem6.*` **3102**（StringTheory 1466、**Ports 649**、Rules 602、TensorGeometry 212、UsageB 91、Core 66、Vendor 11、Problem6Instance 5）+ `OAI.*` **79** + Aglib 命名空间 **46**（`AlgebraicGeometry.*` 42、`TopologicalSpace.*` 2、`ExteriorAlgebra.*` 1、`exteriorPower.*` 1）= **3227**（114 + 3113 = 3227） | 下载 `Audit.lean`（252186 字节 / 3592 行）后按 `#print axioms` 行统计，行数 = 指令数 |
| 相对上一快照 | 文件 418 → **468**（自写 114→**123**、Ports 3→**44**、Vendor 301 不变）；审计声明 2236 → **3227**（**+991** = Ports +532、StringTheory +211、Rules +204、Aglib 命名空间 +44；TensorGeometry／UsageB／Core／Vendor／Problem6Instance 与 `OAI.*` 均不变） | 同上 `Audit.lean` 统计 |

`f98bb82b → main` 共 **59** 个新增 `.lean`、**0** 删除（409 → 468）：其中 **9** 个是 #94–#99 的（Round 2 已写进论文），**50** 个是 #101–#114 的。

## R3.2 本轮新合并的模块（#101–#114，共 50 个 `.lean`）

| PR | 路径 | 数量 | `Audit.lean` 登记声明 |
| --- | --- | --- | --- |
| #101 | `Ports/GlnGlobalSections.lean` | 1 | 6 |
| #102 | `Ports/Gln/Kodaira/*` | 12 | 222 |
| #103 | `Ports/Gln/Resolution/*`（含 `Blowup/*`、`Coordinates/SNC`、`ForMathlib/*`、`Statement`、`BlowupBridge`） | 19 | 287 |
| #104 | `Rules/WeierstrassA3Loci.lean` | 1 | 86 |
| #105 | `Ports/GlnLocallyClosedLocus.lean` + `Rules/WeierstrassA3Maximality.lean` | 2 | 19 + 9 |
| #106 | `Ports/Gln/FibreSections/*` | 8 | 42 |
| #108 | `StringTheory/WallCY3Intersection.lean` | 1 | 28 |
| #109 | `StringTheory/WeierstrassCY3DemarkingResidual4.lean` | 1 | 45 |
| #110 | `StringTheory/Cy3Lct3444Scheme.lean` | 1 | 25 |
| #111 | `StringTheory/ScalarDiscConverseLangNeronFull.lean` | 1 | 12 |
| #112 | `Rules/WeierstrassKodairaStrata.lean` | 1 | 109 |
| #113 | `StringTheory/Cy3LctFNeZeroCancellation.lean` | 1 | 35 |
| #114 | `StringTheory/DelPezzoLatticeCounts.lean` | 1 | 81 |

合计 41 个 `Ports/` + 9 个自写（Rules 3、StringTheory 6）= **50**。自写的 9 个全部判为**结果型**，故角色计数：结果型 77 → **86**、脚手架 24、退役 13（86 + 24 + 13 = 123）；正文节号 93 → **102**（新增 9 个各对 1 节：`sec:axioms` 2、`sec:threshold` 2、`sec:demark` 1、`sec:boundary` 4）。

**未合并、故不入论文任何计数**：#100（含 `WeierstrassRelativeCanonicalSmooth.lean`、`Bl1LineBundleH0` 的相关件）与 #107（含 `docs/g3444_certified.json` 的 116 个整数条目与 `Bl1LineBundleH0.lean`）。两者在 `appendixA` 与 `sec7` 里都明写为“开放、未合并”。

## R3.3 实质内容（只写已核对的精确名字）

- **T1-a `Residual3` 7 → `Residual4` 3**（#109）：在 ℤ² Snapper–Kleiman 格（`I = weierstrassCurvePairing k`）上，`hA'`／`hsigF`／`hkBF'`／`hnef` 成定理（`residual4_hA'`、`residual4_hsigF`、`residual4_hkBF'`、`residual4_hnef`，打包 `residual4_numeric_block`），靠 `residual4_normal_form`；剩 `hdeg`／`hsec'`／`hsecond` 且**各自独立**（`residual4_hdeg_independent`／`residual4_hsec'_independent`／`residual4_hsecond_independent`）；`Residual4.toResidual3`、`weierstrass_cy3_demarking_of_residual4`、`Residual4.toDemarkingCore`（第一份完整 ℤ² `DemarkingCore`）、自模型 `q=3`（`weierstrassCY3DemarkingResidual4Self`、`weierstrass_cy3_demarking_self4`）；排除分支见证 `snapper_numeric_block_nef_free_witness`（`H·F' = −1`）、`residual4_hdeg_iff_nonCurveB`、`snapper_numeric_block_not_three_le`。诚实：`H·F' ≥ 0` 是额外输入；ℤ² 与 `Residual3` 的 ℤ³ 未统一；一般 `(π',σ')` 到 `N¹×N₁` 的联系仍未做。
- **A3 两处修正**（#104／#105／#112）：**`minOpens46 F G = multBaseOpens F 4 ⊓ multBaseOpens G 6` 是假的**——只证 `multBaseOpens_inf_le_minOpens46`（≤）与 `minOpens46_ne_inf_multBaseOpens`（严格）；正确等式是 `minOpens46_eq_depthBaseOpens`（`depthBaseOpens F G 4 6`）；`Uslc = depthBaseOpens F G 2 3` 且 `depthBaseOpens_one_one_lt_uslc`、`uslc_lt_minOpens46` 两边都严格；朴素“⋂(bad_T)ᶜ”恰等于深度 (1,1)（`depthBaseClosed_iUnion_bad_eq`）。A3 极大性：`exists_opens_forall_preimage_eq_of_opens`、`exists_comp_ι_eq_iff_preimage_eq_univ`、`opens_le_of_forall_range_subset_spec`、`multBaseOpens_maximal`；契约 `A3OpenLocus`、`literalA3_iff_restrictedA3`。
- **Kodaira 分层**（#112）：七个短式类型 `kodairaII…kodairaIIstar` 局部闭（7 条）＋两两不交（21 条）＋`kodaira_exhaustion`＋`kodaira_residual_subset`。**未做**：`I_n`／`I_n*` 需 `π∤b₂`，split／non-split 细分被丢，`kltOpens` 未立。
- **Wall CY3 契约**（#108）：`IsWallCalabiYauIntersection` 原生重述（`PaperLib` 钉 Lean v4.37.0，与本仓 v4.34.1 不兼容故不能导入），`isWallCalabiYauIntersection_weierstrass` 证我们 #94 的数据满足它：`weierstrassTripleForm_eq_snapperTriple`（σ³=9／σ²H=−3／σH²=1／H³=0）、`weierstrassSecondChern`（c₂σ=−6／c₂H=36）、`weierstrassRiemannRochEuler_eq`（`calabiYauRiemannRochEuler = weierstrassCY3EulerChi`，**无 1/2 因子**）。**无 Hodge 菱形**。
- **f≠0 抵消情形**（#113，重要否定结论）：判据 `weightedOrd_disc_eq_min_of_initialForm_ne`／`weightedOrd_disc_gt_min_of_initialForm_eq`／`weightedOrd_disc_ge_min`；**`fNeZero_cancellation_ratio_unbounded`**（对任意 K 有抵消对 `(−3s²+sᵐ, 2s³)`，差异 1、`ord Δ > K`）⇒ **不存在一致 C 使 `a(E)/ord_E(Δ) ≥ 1/C`**；归约 `fNeZero_ratio_of_disc_le`（松弛 `ν ≤ λ·min(3 ord f, 2 ord g)` ⇒ `≥ (4(α+β)−αβ)/(12αβλ)`，`(7,9)` 处 `1/(756λ)`）；D1 `f=−3u²,g=u³` 锐 **1/4** 对 D2 `f=3u²(u−1),g=2u³` 锐 **3/14**（同 `(ord f, ord g)`，`cancellation_changes_answer_D`，朴素引擎高估 6/7）；`NoLeadingCancel`。
- **1/3444 方案层**（#110）：`wIdeal w N`、`mem_wIdeal_iff`（`p ∈ I_w(N) ↔ N ≤ weightedOrd w p`）、`cy3_v7_t41_wIdeal_boundary`、`weightedBlowupProj_isBlowup`／`_isProper`／`_unique`、`exists_weightedBlowup_isProper`、`cy3_v7_t41_scheme_certificate`。**未**作环面正规化、**未**组装 `BlowupSeq` 塔、**未**给全局 `lct = 1/3444`。
- **任意曲线底 C(B)**（#111）：`CBFunctionField k L → CBBaseDerivationInput k L` ⇒ `∃ dd, ScalarDiscBoundaryAt k L dd σ Δ₀`（`scalarDiscBoundaryAt_of_cBFunctionField`，含 k=ℂ）。**不声称** Mordell–Weil 有限生成；vendoring `FunctionFieldBSD` 仍被否（1595 个 `.lean`、char p）。
- **del Pezzo 格计数**（#114）：`I_{1,r}` 分类**重新陈述**（非移植）；`minusOneFinset`／`rootFinset` 双向判定 `mem_minusOneFinset_iff`／`mem_rootFinset_iff`；`card_minusOneFinset_table` E(r)=0,1,3,6,10,16,27,56,240；`card_rootFinset_table` Φ(r)=0,0,2,8,20,40,72,126,240；`minusOneFinset_six_decomp`（27=6+15+6）、`sum_minusOneFinset_six`（−9K₆）、`anticanonicalDeg_eq_nine_sub_index`。**未实例化几何**（`NS(Bl_r ℙ²) = I_{1,r}` 未证）。
- **Ports 移植层**：`Gln/Kodaira`（`toKodairaFiber : Kodaira → KodairaFiber`，`Kodaira.components`、`IsType.unique`、`tate_exists`、`index_eq_of_tate`）；`Gln/Resolution`（`IsBlowup`、`BlowupSeq`、`blowupIsProper`、`isProper_of_isBlowup`、`exists_isBlowup`、`BlowupBridge.exists_blowup_isProper`）；`GlnGlobalSections`（`bijective_app_of_forall_isAffineOpen` 等 6 条）；`GlnLocallyClosedLocus`（19 条）；`Gln/FibreSections`（`isClosed_setOf_le_fibreDim`、`fibreH0_add_finrank`、`isClosed_setOf_le_fibreH0`、`ResidueSurjectiveLocusOpen`、`exists_linearEquiv_sectionsOf_H0`、`finite_H1_of_chartFinite`）——**`R¹π_*`／Leray 仍完全未做**。上游 `constantterm/gln`，提交 `9924a353b78b2920c20fdf585ae0e302d6206451`，Apache-2.0。

## R3.4 本轮改了哪些文件

| 文件 | 改动 |
| --- | --- |
| `main.tex` | 中英文摘要：`467`／`3227`／`114`（无公理）／`3113`；`22 → 7` 之后补“ℤ² 上 4 条数值字段成定理、剩 3 条各自独立”；几何侧面句补“抵消情形无一致界的否定结论” |
| `sec0.tex` | §1.1 把 Problem (6) 明确为**纲领而非判定问题**（只有否定式要求、无判据），并列出本文把它做成的四件事；`thm:demark` 补 `Residual4`（7 条 + 4 条数值字段成定理 → 3 条）；§1.4 贡献句改为“对新几何构造这一要求最精确的回应……而不是声称已把 Problem (6) 判完” |
| `sec1.tex` | 新增两个注记：`rem:a3-corrections`（`≤` 而非 `=`；`minOpens46_eq_depthBaseOpens`；`Uslc` 严格夹逼；`depthBaseClosed_iUnion_bad_eq`）与 `rem:a3-maximality`（函子点表示定理 + `multBaseOpens_maximal`，并写明 `IsSlc`/`IsKlt`/`Flat(X→B)`/`kltOpens` 未立）；`rem:jet-coker` 措辞对齐 §1.4 |
| `sec3.tex` | §5.2 加"特征无关的 Kodaira 类型层（移植）+ 深度分层"整段（`toKodairaFiber` 桥、`minOpens46_eq_depthBaseOpens`、七个短式分层 7+21 条、`Uslc`、$I_n$/$I_n^*$/split 未做）；§5.5 加"del Pezzo 格计数"整段（`E(r)`/`Φ(r)` 两张表、27=6+15+6、`−9K₆`、`anticanonicalDeg = 9−r`、几何实例化未做） |
| `sec6.tex` | `thm:C-model` 加 `Residual4` 分支；`rem:residual` 增三段：`Residual3 → Residual4`（7→3，含独立性/见证/自模型/诚实边界三条）、方案层吹起语言（`IsBlowup`/`BlowupSeq`/`exists_blowup_isProper`）、`1/3444` 方案层（`wIdeal`/`mem_wIdeal_iff`/`cy3_v7_t41_scheme_certificate`），再加 $X$ 侧下游（仿射基下降 + 纤维 h⁰ 上半连续 + 两卡 Čech H¹ 有限性，并注明 `R¹π_*`/Leray 未做）；"诚实边界四条" → **五条** |
| `sec7.tex` | 节首句按新落地改写；§9.1 第 (3) 条改为"任意曲线底 C(B) 输入已闭合、Mordell–Weil 有限生成未证"；§9.2 A3 量词段补两处修正与极大性；新增 f≠0 **抵消情形**整段（判据／无一致界／归约／D1 1/4 对 D2 3/14／仍未做）；`1/3444` 段补方案层；第三方来源段 `Ports/ 3 → 44`（含 `constantterm/gln` @ `9924a353`）；**优先级账本整段重写**；新增 Wall CY3 契约段与"T3-b/Tier 4 后续"段 |
| `sec2.tex`／`sec4.tex`／`sec5.tex` | **未改**（本地 `git hash-object` 与远端 blob 逐字节相同：`549242e008a2c34163f3c26fac3d35f13c2b8cf3`／`a8f3da89a0de2ac8cb743be3591040d67feb4294`／`6e40541971ce43c0ea90d1e39e6560329e2b849b`） |
| `appendixA.tex` | 快照 `34f5ed59`→`9e26e878`、PR `#27–#99`→`#27–#114`（并写明 #100/#107 开放未合并）、运行 `52619115095`→`52736921775`；`418`→`468`、自写 `114`→`123`、Ports `3`→`44`、扫描 `416/417`→`466/467`；两条门禁输出改 `467`／`3227 (114, 3113)`；前缀核对改 `3102 (StringTheory 1466, Rules 602, Ports 649)`＋`OAI 79`＋Aglib `46`，基线 `2074`→`2236`、增量 `+162`→`+991` 并写明四个来源；角色表 Rules 25→28（14→17）、StringTheory 58→64（42→48）、合计 114→123／77→86；节号 93→102（含新 9 个的 4 个落点）；模块对照表**新增 9 行**（#101–#114 的 9 个自写模块），表字体 `\scriptsize`→`\tiny` + `arraystretch 0.94`（否则整表超页 100.66pt）；命名空间前缀段补 9 条；许可段 `304`→`345 = 301 + 44`（Ports 三批 `3 + 2 + 39`）；"在 2236 条内"→"在 3227 条内"；对照表加 A3、Kodaira/f≠0 两行与新短名；末尾未形式化项改写（一般 C(B) 已闭合、Mordell–Weil 仍开放、#100/#107 未合并） |
| `refs.tex` | 只改 `BirkarRepo` 条目：`34f5ed59`／`52619115095` → `9e26e878`／`52736921775`；仍是 **11 条**，未新增引用 |
| `README.md` | 页数改 **75 页**；快照段改 `9e26e878`／`467`／`3227 (114, 3113)`／`468 = 123 + 44 + 301`／`#27–#114`（并标 #100/#107 未合并）；附录描述改 123 个自写模块 + 18 个模块对照表；"本轮（PR #101–#114）落地"整段重写 |
| `main.pdf` | 重编，**75 页**（Round 2 是 63 页，Round 1 是 60 页） |
| `sync-notes.md` | 本文件（Round 3 追加） |

## R3.5 编译（XeLaTeX，三遍）

`cd I:\birkar-paper-draft\paper30b; I:\texlive\2025\bin\windows\xelatex.exe -interaction=nonstopmode main.tex`，末遍 `exit=0`。

| 指标 | 值 |
| --- | --- |
| `!` 错误 | **0** |
| undefined ref / undefined cite / `LaTeX Warning` | **0**（已无 "There were undefined references"） |
| `Missing character` | **0** |
| `Overfull \hbox` / `Overfull \vbox` | **0** |
| 字体形状 warning（`TU/SimSun(0)/b/it` 等） | **0** |
| 页数 | **75**（`Output written on main.pdf (75 pages)`） |

本轮修掉的编译问题（4 类）：① `\iota` 误写在 `\texttt{}` 里 → 改 `$\iota$`；② `\emph{无}` 嵌在 `\textbf{}` 内 → 拆成 `\textbf{…}\emph{无}\textbf{…}`（避免粗斜体宋体）；③ 两处内联公式过宽 → 改行间公式；④ 附录模块表加 9 行后整表超页 100.66pt → 字体降 `\tiny` + `\arraystretch 0.94`，并给两个超宽模块名补 `\allowbreak{}`。（`Underfull` 124 条是无害的附录 `\tiny` 表格拉伸，Round 2 也有同类。）

## R3.6 上传（`id5463/birkar-problem6-paper`，`paper30b/`，branch `main`）

上传前核对：论文仓库 `main` 仍是 `07792312f6457016453dc9bc566086436fc4a227`（未移动），14 个本地产物与远端 blob 逐个 `git hash-object` 比对后确定 **10 个需要更新**（`sec2/sec4/sec5` 三个不变故不上传）。每个文件一个 contents PUT（payload JSON 落盘到 `_rt/`，文本与 PDF 都 base64；`sha` 用远端旧 blob sha），上传后逐个比对返回的 `content.sha` == 本地 `git hash-object`，**10/10 全部一致**。

| 路径 | 远端旧 blob sha | 新 blob sha（= 本地 `git hash-object`，已核对） | 提交 |
| --- | --- | --- | --- |
| `paper30b/appendixA.tex` | `3a1107ead08436e25c723028bab33a0ca9a7beeb` | `729934556912070f043c5a170f800ac735857e0c` | `39dd176c74274b9ddad7848e0153afcc9582ca59` |
| `paper30b/main.pdf` | `03282063cc9c210cf38beb6c5e21ef6b75cf50c3` | `15940a593f91058cb134cb9d02e9300ae3d135e4` | `73d665c3cc7c7196cab7e3168e03262bab9ac2df` |
| `paper30b/main.tex` | `6cfa35facfb53b6885bee2f6ae48b4f0167f81bf` | `6ff0a50c4e77ea1ac6ce1275c93b49aaa092f6ec` | `bd6b9da892a1fd5a1f324586db739922aa549ed6` |
| `paper30b/README.md` | `73397269fbe53a05a249423f21b3131f076c28e1` | `65fc281c6b1aea8609d601931dd692a0bcf0d5ad` | `429a0fb0a4ebe8f8ad442e5363505264c5b2d4d8` |
| `paper30b/refs.tex` | `8da95c556e9926ba0762ef641e78a728bdc4a10b` | `28a5b29e27edbeb07cd6c98b4d447af1b84664f9` | `73d0a436709c4682a0e10c0b32fb4327939142c5` |
| `paper30b/sec0.tex` | `7f571d84f50c547d09d0c747cd9cf645fd9baf81` | `4a2d309e4bd0efcb41fe9b89f3104e6a1c9fdbb4` | `f952d6fa368961a29012796b996404233e6ec1b0` |
| `paper30b/sec1.tex` | `560fb3be503bb6d45a8eadb97ec6f67ea6d126a4` | `5af38757c623a44d3ec415c3b246eac3a2f7b387` | `47068515ad38103cb25f03ef8cf29c65d3c6f20e` |
| `paper30b/sec3.tex` | `a39802ef05aaafb675d6bfd8b7b9a1d19cdb92ef` | `9c9300b882114feb783c1547853aa2e8d3885ef9` | `bb1941b49459b74a3fbd6b7c1d94bc84900a92b0` |
| `paper30b/sec6.tex` | `3e956c221a46ff8c8321069ee2e62454739b4529` | `f6cb52cb2d6eff5530582c5906679a1a0f67ad71` | `cc5ef20f5c05c2f3f02483726b61880681537284` |
| `paper30b/sec7.tex` | `4cb8601b332e3f57bf0dfe6fe6566ee39ad85937` | `c88f4170b9e7db9d82a8e09ee1d954006e6db8d3` | `3081b14d7bf1c656e5bf1897da0c4ce46fdfea1d` |
| `paper30b/sync-notes.md` | `eb7c9a86fd243d86e5380458ef42bcaa61e6d868` | 自记录（本文件不写自己的 blob sha，避免循环依赖；本轮最后一次 PUT 即本文件） | 最后一次 PUT |

未动：`paper30/`、`manuscript/`、`docs/`（按规则一律不碰）；`sec2.tex`／`sec4.tex`／`sec5.tex` 本地与远端相同故未上传；`w1-notes.md`／`w2-notes.md`／`w3-notes.md` 是工作笔记，不上传；`main.aux`／`main.log`／`main.out`／`main.toc` 与临时目录 `_rt/` 不上传（收尾时删 `_rt/`）。

## R3.7 仍有的旧数字、仍未做的东西

- `*.tex`／`README.md` 里 `f98bb82b`、`52078947046`、`52444695097`、`75dd84a21a`、`409`、`408`、`418`、`417`、`2074`、`2017`、`2178`、`2155`、`52619115095` 全部 **0 命中**。
- 有意保留的两个旧值：`34f5ed59`（Apache-2.0 重许可那次提交，3 处：`sec7`、`appendixA`、`README`，是**历史事实**不是快照号）与 `2236`（`appendixA` 第 14 行“较上一快照 2236 条增 991 条”，是**明写的对照基线**）。`#94–#99`、`#96`、`#99` 出现在“哪批 PR、由谁记入账本”的叙述里，属历史分期而非当前范围。
- $\ZZ^2$ 与 $\ZZ^3$ 的统一、$H\cdot F'\ge0$、`Pic(X_{f,g}) →+ ℤ²` 的**满射**、`R¹π_*`／$q>0$ 的 $H^q$／Leray、`kltOpens`／`IsSlc`／`IsKlt`／`Flat(X→B)`、`I_n`／`I_n*` 与 split／non-split、一致 $\delta_3$（全维双有理/赋值 `lct`、HMX 的 ACC）、几何有限 Torelli 与一般 `d`-重粗模空间、一般 $f\ne0$ 带抵消的 $\delta$-lct 上界、全局 $g_{3444}$ 证书与全局 `lct = 1/3444`、Mordell–Weil／Néron–Severi 有限生成、`NS(Bl_r ℙ²) = I_{1,r}` 的几何实例化、Wall 契约的 Hodge 菱形——均**明写为仍未做**。
- `#100`／`#107` 是开放未合并分支，论文里**不作引用、不入计数**。

# Round 4：Lean 快照 `a0e437c4`（PR #27–#118，**全部合并、开 PR 数 0**）

同步日期：2027-01-01。**注**：本文件第 1 节起的 Round 1／2／3 记录是 `f98bb82b`／`34f5ed59`／`9e26e878` 的旧快照，其数字**不是**当前值；当前值只看本节。

## R4.1 目标快照（用 `gh api` 现场核对，不是抄任务书）

| 事实 | 值 | 核对方式 |
| --- | --- | --- |
| `main` | `a0e437c43ed1e5047c95935456142c12e69e7b10` | `gh api repos/…/git/ref/heads/main --jq .object.sha` |
| 已合并 PR | **#27–#118 全部合并**；`pulls?state=open` 返回 **0**（开 PR 数为 0）。#100（`feat/small-medium-formalizations`）与 #107（`feat/bl1-mathq123-sketches`）在 `9e26e878` 之后并入，本轮**首次**计入 | `gh api repos/…/pulls?state=all --paginate`（min=1、max=118，本文口径从 #27 起）与 `pulls?state=open` |
| #117／#118 | #117 只改 `.github/workflows/lean_action_ci.yml`（CI oleans artifact）；#118 只加 `docs/tier4-proofs/`（**docs only**） | `compare/9e26e878...a0e437c4` 文件表 |
| main CI run | `53022355049`，`conclusion=success`，`head_sha=a0e437c43e`，`2026-12-31T19:06:05Z` | `gh api repos/…/actions/runs?per_page=8` |
| 门禁输出 1 | `OK: Scanned 478 Lean files; zero sorry/admit/axiom/implemented_by/extern in code.` | `gh run view 53022355049 -R id5463/birkar-2612-25799-problem6 --log`（`^OK: ` 两行） |
| 门禁输出 2 | `OK: Audited 3412 declarations (119 axiom-free, 3293 using only subsets of ['Classical.choice', 'Quot.sound', 'propext']).` | 同上 |
| `.lean` 总数 | **479** = 自写 **134** + `Ports/` **44** + `Vendor/` **301** | `git/trees/main?recursive=1` 逐路径统计（507 个 blob，其中 479 个 `.lean`） |
| 扫描 478 分解 | `BirkarProblem6/` 下 **477** + 根 `BirkarProblem6.lean` = 478 = 479 − `Audit.lean` | 同上 |
| 自写 134 分解 | StringTheory **74**、Rules 28、TensorGeometry **13**、UsageB 10、Core 5、根 **4**（`Audit.lean`、`BirkarProblem6.lean`、`ExternalCitations.lean`、`Problem6Instance.lean`） | 同上 |
| `Audit.lean` 前缀分解 | `BirkarProblem6.*` **3287**（StringTheory **1643**、Ports 649、Rules 602、TensorGeometry **220**、UsageB 91、Core 66、Vendor 11、Problem6Instance 5）+ `OAI.*` **79** + Aglib 命名空间 **46**（`AlgebraicGeometry.*` 42、`TopologicalSpace.*` 2、`ExteriorAlgebra.*` 1、`exteriorPower.*` 1）= **3412**（119 + 3293 = 3412） | 下载 `Audit.lean`（`Accept: application/vnd.github.raw`，3794 行）后按 `#print axioms` 行统计，行数 = 指令数（3412） |
| 相对上一快照 | 文件 468 → **479**（自写 123→**134**、Ports 44、Vendor 301 均不变）；审计声明 3227 → **3412**（**+185** = StringTheory **+177**、TensorGeometry **+8**；Rules／Ports／UsageB／Core／Vendor／Problem6Instance／`OAI.*`／Aglib 命名空间**全部不变**） | 同上 `Audit.lean` 统计 |

`9e26e878 → a0e437c4`（`compare` API）：**28** 个文件变化 = **22 新增**（11 个 `.lean` + 11 个非 `.lean`：`docs/tier4-proofs/00..07` 与其中的 `README.md`、`docs/NaturalLanguageProofs_CB_Leray_MathQ1Q3.md`、`docs/g3444_certified.json`）+ **6 修改**（`Audit.lean`、`BirkarProblem6.lean`、`StringTheory/P1xP1Scheme.lean`、`.github/workflows/lean_action_ci.yml`、`docs/FutureWork.md`、`docs/FTheoryEllipticRuleAndLctAudit.md`），**0 删除**。

## R4.2 本轮新并入的 `.lean`（#115、#116、#100、#107，共 11 个自写模块）

| PR | 路径 | 备注 |
| --- | --- | --- |
| #115 | `StringTheory/WeierstrassCY3DemarkingResidual5.lean` | 904 行，T1-a 第三趟：`Residual4` 的三条几何 `Prop` 字段 |
| #116 | `StringTheory/WeierstrassResidualGeometricBridge.lean` | 168 行，`Residual6` 运输 + 赋伴随拉回 = Snapper–Kleiman 三重交 |
| #100 | `StringTheory/Bl1SchemeGlued.lean` | `bl1Scheme` 粘合概形、`L^m` 转移单位、吹落相容 |
| #100 | `StringTheory/P1xP1LineBundleH0.lean` | 2000 行，`p1x1OabLineBundle` 与 `p1x1Oab_h0_eq` |
| #100 | `StringTheory/WeierstrassFibreGluedIrred.lean` | 1204 行，任意剩余域下每根纤维拓扑不可约 |
| #100 | `StringTheory/WeierstrassRelativeCanonicalSmooth.lean` | 2904 行，光滑轨迹上 `ω` 无条件平凡（此前未跟踪） |
| #100 | `TensorGeometry/GaussianIntSplitting.lean` | 383 行，`ℤ[i]` 素理想分裂 + 剩余域权乘积公式 |
| #107 | `StringTheory/Bl1LineBundleH0.lean` | 1264 行，`blLmLineBundle`、`blLm_h0_eq`、`blLm_h0_one_eq_nine` |
| #107 | `StringTheory/MathQ1Q2Q3Certificates.lean` | 565 行，Math Q1–Q3 条件证书 + 精确格定理 |
| #107 | `StringTheory/FunctionFieldCBLangNeronSketch.lean` | 483 行，`ℂ(B)` 导子闭合与 Lang–Néron 的条件形式 |
| #107 | `StringTheory/WeierstrassLerayPicSketch.lean` | 355 行，`R^q π_*`／Leray／`Pic ≅ ℤ²` 的条件形式 |

拆分：**5 个来自 #100**（前五个）、**4 个来自 #107**、**1 个来自 #115**、**1 个来自 #116**；全部为自写（`Ports/` 与 `Vendor/` 本轮**零变化**）。角色：**9 个结果型**（`Bl1SchemeGlued`、`Bl1LineBundleH0`、`P1xP1LineBundleH0`、`WeierstrassFibreGluedIrred`、`WeierstrassRelativeCanonicalSmooth`、`GaussianIntSplitting`、`WeierstrassCY3DemarkingResidual5`、`WeierstrassResidualGeometricBridge`、`MathQ1Q2Q3Certificates`，其中 2 个对 §8、7 个对 §9）+ **2 个脚手架**（`FunctionFieldCBLangNeronSketch`、`WeierstrassLerayPicSketch`，两者是条件形式，几何定理作为 `structure` 假设包）。故角色计数：结果型 86 → **95**、脚手架 24 → **26**、退役 13（95 + 26 + 13 = 134）；正文节号 102 → **111**。

**另记**：#109–#114 的模块（`WeierstrassCY3DemarkingResidual4`、`Cy3Lct3444Scheme`、`ScalarDiscConverseLangNeronFull`、`Rules/WeierstrassKodairaStrata`、`Cy3LctFNeZeroCancellation`、`DelPezzoLatticeCounts`）**已在 `9e26e878` 的树里**，故它们的 `.lean` 不在本轮的 11 个里；本轮计入的增量是上表 11 个 + `docs/tier4-proofs/`。

## R4.3 实质内容（只写已核对的精确名字）

- **`R¹π_*𝒪_X ≅ 𝒪_B(−3)` 的数值强制**（本轮第 1 条新结果）：设 `R¹π_*𝒪_X = 𝒪_B(−m)`，则 `2χ(X,bH) = (b+2)(b+1) − (b−m+2)(b−m+1) = 2mb − m² + 3m`；与已证闭式 `2χ = 3a³−3a²b+ab²−a+6b` 在 `a=0` 的 `6b` 比较**唯一强迫 `m=3`**（常数项 `−9+9=0`）。故 `a=0` 处 `χ(X,bH)=3b` 的**线性**（而非二次）恰是 `R¹≠0` 的指纹：`R⁰` 分解单独只给二次的 `(b+2)(b+1)/2`，差项正是 `χ(B,R¹π_*𝒪_X⊗𝒪(b)) = χ(𝒪_B(b−3))`（`a=0` 分支**必须含** `−χ(𝒪_B(b−3))`）。第四独立路线：`ℙ²`-丛 Hilbert 多项式比对给 `r=1`、`c₁=−3`、`χ(F)=1`。`E₂` 页只有 `E₂^{0,0}=k` 与 `E₂^{2,1}=H²(ℙ²,𝒪(−3))=k`，两列 Leray 给 `hⁱ(𝒪_X)=(1,0,0,1)`、`χ(𝒪_X)=0`。**仓库侧的诚实状态**：`R¹π_*` 的**层**定理仍是**零条**声明；但本轮的 `WeierstrassLerayPicSketch`（#107）已把**条件形式**落地——假设包 `WeierstrassHigherPushforwardInput`（规定 `q≥2` 为零、`R⁰`／`R¹` 取预测值）给 `weierstrass_leray_total_euler`（`χ(R⁰)−χ(R¹)=χ(X)`，对一切 `d,n`）；假设包 `LerayTwoRowData`（秩–零度数据）加四个 `E₂` 数字 `h^{0,0}=1`、`h^{2,0}=0`、`h^{0,1}=0`、`h^{2,1}=1` 给 `weierstrass_structure_sheaf_cohomology`；另有 `weierstrass_positive_d_cohomology`、`leray_euler_conservation` 与无条件的 `weierstrass_serre_duality_euler_match`、`p2_eulerChar_serre`、`weierstrassR1NegEulerChi(_eq_R0)`。**Aglib（钉版）已有** `(Scheme.Modules.pushforward f).rightDerived n`、`higherDirectImageFlatBaseChangeMap_isIso_app`、`Sheaf.H`、`SerreLeray(.Edge)`，本仓**一格未用**。欠的两处措辞已写进论文：`WeierstrassSnapperNS.lean:42–44` 的 docstring 缺「`R¹π_*𝒪_X(aσ+bH)=0`（`a≥1`）」一句；`a=0` 分支必须含 `−χ(𝒪_B(b−3))`（落在 `sec2.tex` 注记 `rem:r1-leray`、`sec6.tex` L99、`sec7.tex` T3-a 段与 §9 账本）。
- **Hodge 菱形与 `e = −540`**（第 2 条）：光滑轨迹 `U` 上 `h^{1,1}=h^{2,2}=2`、`h^{2,1}=h^{1,2}=272`、`h^{p,0}=(1,0,0,1)`、`b₂=2`、`b₃=546`、`e=2(2−272)=−540`、`χ_top = 1−0+2−546+2−0+1 = −540`。两条独立路吻合：逐层纤维求和（`p_a(Δ)=C(35,2)=595`、`|C|=12·18=216` 个尖点、`g(νΔ)=595−216=379`、`e(Δ)=−756`、`e(Δ∖C)=−972`、`e(C)=216`、光滑纤维 `e=0` ⟹ `e(X)=−972+432=−540`）与模空间计数 `C(14,2)+C(20,2)−8−1 = 91+190−9 = 272`（**同时给「一般成员处 versal」**；`281<703` 只排除线性满射）。**诚实**：仓库不声称任何 `h^{p,q}`（`WallCY3Intersection.lean:81–84`）；三条边由 #107 的条件形式给出，中间两行是条件推导（C1）。
- **`Pic` 的收缩而非满射**（第 3 条）：**满射 `(S-surj)` 作为无量化词陈述为假** —— `k=ℂ`、`f=0`、`g=cq³`（`q` 无重因子六次、`c≠0`）满足 `(4,6)`-极小与 `Δ=27c²q⁶ ≢ 0`（仍在源类 `𝔉_ell` 内），但等纤维平凡而 `rank Pic(X) ≥ 3`；带「very general、`k=ℂ`、解消后的光滑模型」才是开放命题。被消费的是**收缩** `r(P) = (P·F, P·ℓ + 3P·F)`（`r∘weierstrassPicHom = id`），即 #94 的 Snapper–Kleiman 数值类映射；`residual5_hA'_of_pic_retraction`（#115）正是它的消费者。**C3**，两项「不需要新库」之一。
- **一致 `δ₃` 在全体与仅极小类上为假**（第 4 条）：两条独立机制都在核内钉死到权比值层 —— (M1) `f=0`、`g_m=s⁵t⁵(s+tᵐ)` 给 `1/(72m+60)→0`（`codimTwo_no_uniform_lct_lower_bound`）；(M2) 抵消族 `(−3s²+sᵐ, 2s³)` 在权 `(2,3,2,0)` 上 `Σw=7`、`w(P)=6`（对数差异 `1`）、`ord_w Δ ≥ 8+2m` 给 `1/(8+2m)→0`，且该族在原点 `(ord f, ord g)=(2,3)`、沿 `s=0` 亦 `(2,3)`、沿其余曲线 `ord_C f=0`，故 **`(4,6)`-极小性处处成立**（`fNeZero_cancellation_ratio_unbounded`）。一致性自检：原点纤维型 `I*_n` 且 `n=m−2`，Kodaira 表 `(1/2)/(n+6) = 1/(2m+8)` 与核内权比值逐字相等。次数界把两族截住（`m≤8` 给 `1/636`、`m≤12` 给 `1/32`），但那是算术；有界类 `δ₃>0` 仍是期望（C1）。**HMX 的 ACC 不蕴含正下界**（固定维数与固定系数集下 `lct(xᵈ+yᵈ)=2/d→0`）。
- **§9 的 Tier-4 账本改写为条件定理**：七行表（条件命题／假设条数 7,8,6,7,6,6,8／强度 C2,C1,C2,C3,C1,C1,C0／状态）——强度读数来自 `00-conditional-proofs.md` §0 总表；`48` 条假设去重为 **14 条共用假设**（A1–A14，三档：已证零代价 3 条、Aglib 已有只差接线 1 条（A4）、真缺口 10 条）；**四个零**（几何实例化 0／族层 0／Hodge 0／三重 Torelli 0）；**只有两项不需要新库**（`Pic` 的收缩、`R¹` 取值的数值强制路线）。附录 B 三段**只插一处**：`sec7.tex` 第 99 行段之后（条件定理形态 `\label{sec:t4-conditional}` → 假设清单 `\label{rem:t4-hypotheses}` → 状态声明），**不**插 `sec5.tex`（编译 §7，是算术侧面，Tier 账本不在那里）——此点已写进 `README.md` 与本节。
- **族层 `slc` 定位**（`sec7.tex` §9.2）：纤维层几何证书几近齐备 —— `KodairaFiber.fiberLct` 恰在 `I_n (n≥0)` 取 `1`、其余七类取 `5/6,3/4,2/3,1/2,1/3,1/4,1/6`，与「`(ℙ²,E_b)` 在 `t=1` 处 lc ⟺ `(E_b,0)` slc ⟺ 型 ∈ `{I_n}`」逐行一致；缺的是 scheme 级谓词（汇编记 `IsSlc` 全仓零命中；`Vendor/LogPairs.IsKlt` 挂在**无实例**的 `HasModelCalculus` 上；`kltOpens` 是 `OpenKltMinLocus` 的输入字段）。两条自纠：一维 `slc` **不**等于「半正规就够」（`IV` 的三重点半正规但 `Diff` 极点阶 `2`）；`t=1` 处 `(ℙ²,E_b)` **从不** klt（尖点 `5/6<1`）。最便宜的三条缺口：`Flat weierstrassPiP2`（九卡逐卡自由：`α=2` 秩 2、`α=1` 秩 3、`α=0` 用 `x₃` 可逆化到秩 2）、`LocallyOfFinitePresentation(π)`、`π_*𝒪_X ≅ 𝒪_B`；三个 `Flat` 不可互推。
- **T1-a 第三趟**（`sec6.tex` 新增一段）：`residual5_hsecond_iff_subset`／`residual4_hsecond_iff_subset` 证 `hsecond ≡ σ'⊆σ`；`residual4_hdeg_iff_fibre_compat` 把 `hdeg` 接到纤维相容；`residual5_hsec'_of_surj` 给 `hsec'` 单射半边；等价包 `Residual5`／`Residual6` 上 `residual6_InjOn_of_fibre_compat` 把单射半边**变成定理**，独立性完整（`residual5_{hdeg,hsec',hsub'}_independent`、`residual6_{hdeg,hsurj,hsub'}_independent`）；#116 的桥 `residual5_pullback_picHom_eq_triple`／`residual5_hA'_triple_degrees`／`residual5_snapperTriple_sig_H`。
- **`Bl_1 ℙ²` 与 `ℙ¹×ℙ¹` 的层**（§9 上段改写）：`Bl1SchemeGlued` 证 `blGlueSpec_hcocycle` 并组装 `Scheme.GlueData`（`blGlue`）与 `bl1Scheme k`；`Bl1LineBundleH0` 给 `blLmLineBundle`、`blLm_h0_eq`、`blLm_h0_one_eq_nine`（`h⁰(Bl_1,L)=9`）；`P1xP1LineBundleH0` 给 `p1x1OabLineBundle`、`p1x1OabH0EquivBihomogeneous`、`p1x1Oab_h0_eq`。**剩余**：`r≥2` 的 `Bl_r ℙ²` 无粘合概形与 `L^m` 层；`blPullbackLinearMap` 等同于吹起真实拉回仍未主张。
- **其余新模块**（§9 各段补写）：`WeierstrassFibreGluedIrred`（`weierstrass_fibre_isIrreducible`，任意剩余域 `κ(p)`）；`WeierstrassRelativeCanonicalSmooth`（`weierstrass_smoothLocus_Omega_iso_unit`、`weierstrass_smoothLocus_isLocallyRankOne`、`weierstrass_smoothLocus_omega_classOf_eq_zero`）；`GaussianIntSplitting`（`gaussian_split_of_mod_four_eq_one`、`gaussian_inert_of_mod_four_eq_three`、`gaussian_two_ramified`）；`MathQ1Q2Q3Certificates`（`mathQ1_universal_lct_ge_1_3444`、`mathQ2_g3444_global_lct_eq`、`mathQ3_regime1_delPezzo_forced_kB_zero` 等，入口仍是假设包 `G3444Certificate`）；`FunctionFieldCBLangNeronSketch`（`discDerivation_of_sepLift`、`scalarDiscBoundaryAt_of_sepLift`、`elliptic_langNeron_dichotomy`，Mordell–Weil 仍在假设包之下）。
- **`docs/tier4-proofs/` 并入仓库**（#118，docs only）：`00-conditional-proofs.md`（295 KB，七项 §1–§7 + 附录 A 去重 48→14 + 附录 B 三段 LaTeX + 附录 C 更正）与 `01`–`07` 七个分项 + `README.md`。论文**不**重排逐步推导，只排条件定理 + 假设清单 + 状态声明（§9）。
- **两处按本轮快照更正的旧口径**：(a) 附录 B 的 (A8) 原写「`weierstrass_smoothLocus_omega_iso_unit` 所在文件**尚未并入 main**」→ 已改为「已在 main 上（PR #100），整体化仍未做」；(b) 附录 B 的 (A13) 原写「`Bl_1 ℙ²` 只有卡层、**粘合概形未组装**」→ 已改为「粘合概形与 `L^m` 层已在 main 上（PR #100、#107）；`r≥2` 全缺」。另：(c) `t4-proofs` 汇编按本地克隆 `f5f6f026` 记「`R¹π_*` 零条声明」，本轮实测为「**层**定理零条，但 #107 已给**条件形式**（`WeierstrassLerayPicSketch`，18 条 `#print axioms` 登记）」，论文按实测写。

## R4.4 本轮改了哪些文件

| 文件 | 改动 |
| --- | --- |
| `main.tex` | 中英文摘要：`467`／`3227`／`114`／`3113` → `478`／`3412`／`119`／`3293`；并在两段摘要里各补**四条新内容**（`R¹` 数值强制与两列 Leray、Hodge 菱形 `(2,272)`／`e=−540` 与 versal、两个否定结论（`Pic` 满射假 + 收缩；一致 `δ₃` 假 + 两机制）、Tier-4 账本改写与 `docs/tier4-proofs/`） |
| `sec0.tex` | §1.4 新增**第五点贡献句**（四条新内容 + 把七项状态记为条件定理 + 仍不声称解决 Problem (6)）；§1.5 结构安排补 `docs/tier4-proofs/`（八份，正文只排条件定理、假设清单与状态声明） |
| `sec1.tex` | 新增注记 `rem:hodge`（Hodge 菱形 + 两条独立路 + `e=−540` + 诚实边界：仓库不声称任何 `h^{p,q}`；`U` 之外需解消） |
| `sec2.tex` | 新增注记 `rem:r1-leray`（`R¹π_*𝒪_X=𝒪_B(−3)` 的数值强制 `m=3`、`a=0` 必须含 `−χ(𝒪_B(b−3))`、Hilbert 多项式比对 `r=1`／`c₁=−3`、`E₂` 两项、PR #107 条件形式、Aglib 已有未接线、docstring 缺句）；两个新公式 `eq:leray-r1`（改 `gathered` 两行避免超宽）与 `eq:forced-m` |
| `sec3.tex` | 新增注记 `rem:delta3-zero`（两条坍缩机制、`I*_{m−2}` 一致性自检、次数截断是算术、HMX 的 ACC 不蕴含正下界、不要夸大） |
| `sec6.tex` | `rem:residual` 第 99 行条补 `a=0` 分支 `−χ(𝒪_B(b−3))` 一句；`X` 侧段与「诚实边界」改口径（满射为假／要的是收缩；`R¹` 取值被闭式唯一强迫）；新增一段 `Residual5`／`Residual6` 与 #116 的桥 |
| `sec7.tex` | §9 大改：节首句、`Bl_1`／`ℙ¹×ℙ¹` 方案层段（#100／#107 已落地，`r≥2` 仍缺）、延期记录补三条不再延期、§9.2 量词段的族层定位（`fiberLct` 十类表、两条自纠、三条最便宜缺口、三个 `Flat` 不可互推）、族层 `slc` 段补定位、**优先级账本整段按新快照改写**（`479`／`478`／`3412`／`119`／`a0e437c4`／`#27–#118`／开 PR 0、#100／#107 已合并、四条新结果落点）、T3-a 段「仍未做」改写（满射假 + 收缩 + `R¹` 数值强制）、`f≠0` 段 `#107` 口径、§9.1 补 `FunctionFieldCBLangNeronSketch`、新增 `MathQ1Q2Q3Certificates` 段、**L99 之后插入**：七行条件定理账本表（`\scriptsize`）+ 三个读数段 + 附录 B 三段（`\label{sec:t4-conditional}`／`prop:t4-r1`／`rem:t4-hypotheses`，七条 `\begin{enumerate}`） |
| `sec4.tex`／`sec5.tex` | **未改**（本地 `git hash-object` 与远端 blob 逐字节相同：`a8f3da89a0de`／`6e40541971ce`，故不上传） |
| `appendixA.tex` | 快照段 `9e26e878` → `a0e437c4`、`#27--#114` → `#27--#118`（并写明全部合并、开 PR 数 0、#100／#107 本轮首次计入）、运行 `52736921775` → `53022355049`；`468`→`479`、自写 `123`→`134`、扫描 `466/467`→`477/478`；两条门禁输出改 `478`／`3412 (119, 3293)`；前缀核对改 `3287 (StringTheory 1643, TensorGeometry 220)`＋`OAI 79`＋Aglib `46`，基线 `2236`→`3227`、增量 `+991`→`+185`（StringTheory +177、TensorGeometry +8）；角色表 StringTheory `64→74`（48→56 结果型、4→6 脚手架）、TensorGeometry `12→13`（12→13 结果型）、合计 `123→134`／`86→95`／`24→26`；节号 `102→111`（新增 9 个结果型各对 1 节：§8 两个、§9 七个，**见次表**）；**新增第二张 `\tiny` 表格**（本轮 9 个结果型模块 + PR + 代表声明 + 正文，全部为 `Audit.lean` 已登记短名且**逐名核对唯一**）；命名空间段补本轮 11 个模块的命名空间与「两个 `Sketch` 按脚手架计入」；表后附注 `3227`→`3412`；许可段 `468`→`479`；对照表 `3227`→`3412` 并**新增三行**（`R¹`／Leray 与收缩、Hodge 与 `δ₃` 否定结论、`Residual5`／`Residual6` 与 `Bl_1`／`ℙ¹×ℙ¹` 的层）；末尾未形式化项删去「#100／#107 两个未合并分支」并补本轮已合并的清单与真正仍未形式化的五项 |
| `refs.tex` | 只改 `BirkarRepo` 条目：`9e26e878`／`52736921775` → `a0e437c4`／`53022355049`，并加一句「Tier~4 条件证明汇编见其 `docs/tier4-proofs/`，八份」；仍是 **11 条**，未新增引用 |
| `README.md` | 页数 **75 → 92**；编译指标句加 `LaTeX Warning` 一项，并注明 `Underfull` 176 条无害；新增 `sync-notes.md`／`w*-notes.md` 一行；快照段改 `a0e437c4`／`478`／`3412 (119, 3293)`／`479 = 134 + 44 + 301`／`#27–#118`／开 PR 0；附录描述改 134 个自写模块 + 95／26／13 + 27 个结果型模块两张表；上轮段落改标「上一轮」并**新增本轮（Round 4）落地整段**（11 个新模块、四条新内容、附录 B 只插 `sec7.tex` 一处、其余落地） |
| `main.pdf` | 三遍重编，**92 页**（Round 3 是 75 页，Round 2 是 63 页） |
| `sync-notes.md` | 本文件（Round 4 追加） |

## R4.5 编译（XeLaTeX，三遍）

`cd I:\birkar-paper-draft\paper30b; I:\texlive\2025\bin\windows\xelatex.exe -interaction=nonstopmode main.tex`，三遍均 `exit=0`。

| 指标 | 值 |
| --- | --- |
| `!` 错误 | **0** |
| undefined ref / undefined cite / `LaTeX Warning` | **0** |
| `Missing character` | **0** |
| `Overfull \hbox` / `Overfull \vbox` | **0** |
| 字体形状 warning（`TU/SimSun(0)/b/it` 等） | **0** |
| 页数 | **92**（`Output written on main.pdf (92 pages)`） |
| `Underfull \hbox` | 176 条（附录 `\tiny` 表与 `\sloppy` 段，Round 3 为 124 条，同类） |

本轮修掉的编译问题（4 类）：① `eq:leray-r1` 单行超 13.9pt → 改 `\begin{gathered}` 两行；② 长 `\texttt` 标识符不可断行（`higherDirectImageFlatBaseChangeMap_isIso_app`、`residual5_*`／`residual6_*` 系列、附录的五个 `Input` 假设包）→ 按本文既有惯例在 `\_` 后加 `\_\allowbreak{}`（并在 `Robust` 处补 `\allowbreak{}`）；③ `appendixA` 命名空间段一次 20.1pt 超宽 → 给五个假设包名加 `\allowbreak{}`；④ `sec2.tex` 注记内 `(pushforward f).rightDerived n`／`higherDirectImage…` 组合超 56.8pt → 同上处理（在 `higher`／`Direct`／`Image`／`Flat`／`BaseChange` 处再加 `\allowbreak{}`，余 1.2pt 超宽随之消失）。**未**加任何新宏包，**未**改定理环境编号。

## R4.6 上传（`id5463/birkar-problem6-paper`，`paper30b/`，branch `main`）

上传前核对：论文仓库 `main` **已移动**到 `e7487c81018243aacac9c4fc942852882af41f49`（Round 3 是 `289135143e7f`；多出来的一个提交是 `docs: tier4 proofs (01–07 + 00 compendium)`，顶层目录现在是 `docs` `draft` `manuscript` `paper30` `paper30b` `tier4-proofs`）。本轮**只** PUT `paper30b/` 下 12 个文件，**未**碰 `paper30/`、`manuscript/`、`docs/`、`tier4-proofs/`（新出现的 `tier4-proofs/` 由别的 agent 镜像，原样保留）。上传前用 `git hash-object` 逐个与远端 blob 比对，确定 **11 个需要更新**（`sec4.tex`／`sec5.tex` 相同故不上传，`sync-notes.md` 留到最后一次 PUT）。每个文件一个 contents PUT（payload JSON 落盘到 `_rt/`，文本与 PDF 都 base64；`sha` 用远端旧 blob sha），上传后比对返回的 `content.sha` == 本地 `git hash-object`，**11/11 全部一致**。

| 路径 | 远端旧 blob sha | 新 blob sha（= 本地 `git hash-object`，已核对） | 提交 |
| --- | --- | --- | --- |
| `paper30b/README.md` | `65fc281c6b1a…` | `2f5893efa5e7…` | `f87fc511b4f6…` |
| `paper30b/appendixA.tex` | `729934556912…` | `e84f1abc6ec4…` | `2b2935c4f7a2…` |
| `paper30b/main.pdf` | `15940a593f91…` | `7bf3333f6595…` | `2c5cb40be518…` |
| `paper30b/main.tex` | `6ff0a50c4e77…` | `7c9ffcfbd569…` | `0fb46a65cde6…` |
| `paper30b/refs.tex` | `28a5b29e27ed…` | `6dc6a7bbd3f0…` | `d6fe7db459ad…` |
| `paper30b/sec0.tex` | `4a2d309e4bd0…` | `90c40f1ecca0…` | `f6d5913630c3…` |
| `paper30b/sec1.tex` | `5af38757c623…` | `dd87ee4a0928…` | `34876eb22abb…` |
| `paper30b/sec2.tex` | `549242e008a2…` | `5ca35d19f6cc…` | `b05127ac102a…` |
| `paper30b/sec3.tex` | `9c9300b88211…` | `77efd4ca0915…` | `0d79291e5baf…` |
| `paper30b/sec6.tex` | `f6cb52cb2d6e…` | `206807f3d035…` | `b1410aeea9d4…` |
| `paper30b/sec7.tex` | `c88f4170b9e7…` | `8a1da96e7ddf…` | `d4d32012c263…` |
| `paper30b/sync-notes.md` | `ecb4d4c86aae…`（未变） | 自记录（本文件不写自己的 blob sha，避免循环依赖；本轮最后一次 PUT 即本文件） | 最后一次 PUT |

11 个 PUT 完成后的论文仓库 `main` = `d4d32012c263a09438fa275e5f67bb1fd00f1ab7`；**追加本文件后**的 `main` 是承载本文件的那个提交（见交付报告）。

未动：`paper30/`、`manuscript/`、`docs/`、`tier4-proofs/`（按规则一律不碰）；`sec4.tex`／`sec5.tex` 本地与远端相同故未上传；`w1-notes.md`／`w2-notes.md`／`w3-notes.md` 是工作笔记，不上传；`main.aux`／`main.log`／`main.out`／`main.toc`、本轮临时文件 `_r4_*` 与临时目录 `_rt/` 不上传（收尾时删除）。

## R4.7 仍有的旧数字、仍未做的东西

- `*.tex`／`README.md` 里 `9e26e878`、`52736921775`、`467`、`3113`、`468`、`2236`、`52619115095`、`#27--#114` 全部 **0 命中**（`#27–#114` 只作为历史分期叙述出现在 `sync-notes` 的 Round 1–3 旧节里）。
- 有意保留的两个旧值：`34f5ed59`（Apache-2.0 重许可那次提交，历史事实）与 `3227`（`appendixA.tex` 第 14 行「较上一快照 $3227$ 条增 $185$ 条」——**明写的对照基线**，与 Round 3 保留 `2236` 同理）。`#94–#99`、`#101–#114`、`#114`、`#112` 等出现在“哪批 PR、由谁记入账本”的叙述里，属历史分期而非当前范围。
- 仍未做（论文里均**明写**）：$\ZZ^2$ 与 $\ZZ^3$ 的统一、$H\cdot F'\ge0$、`Pic(X_{f,g}) →+ ℤ²` 的**收缩**（**满射已写为假**，不再是「开放」项）、`R¹π_*` 的**层**定理与 Leray 谱序列本身（#107 只有条件形式）、`kltOpens`／`IsSlc`／`IsKlt` 谓词与 klt 开性本体、`Flat(X→S)`（族层）与 `I_n`／`I_n*`、split／non-split、有界次数类上的一致 `δ₃>0`（**全体类已写为假**）、几何有限 Torelli 与粗模空间、`NS(Bl_r ℙ²) = I_{1,r}` 的几何实例化（`r≥2`）、一般 $f\ne0$ 带抵消的 $\delta$-lct 上下界、全局 $g_{3444}$ 证书与全局 `lct = 1/3444`、Mordell–Weil／Néron–Severi 有限生成、Tier-4 七项的条件定理（**状态记为 conditional，不是 open，也不是未做**）。
- `#100`／`#107` **已合并**，故论文里已按合并计入（`479`／`478`／`3412`）。

## R4.8 补记（agent `711991e1` 的两条外部更正，已并入本轮）

两条都只动 §5／§9 的文字与引文口径，**`refs.tex` 仍是 11 条、未加任何 `\bibitem`**（新引的三条按「作者 + 题目 + 线」在正文点名，并按任务要求写明「未联网核对编号」）。

1. **`rem:delta3-source` 的引文被引错了对象**。原句把「$\lct$ 在平坦族上构造性、下半连续」挂在 `\cite{KollarModuli}` 上，但 Kollár《Families of varieties of general type》Def–Thm 4.7 一线讲的是**平坦族中 slc／klt 的开性（局部稳定性）**，给的是**开性**而不是**构造性**。已重写为三件分开写清、逐条声明本文未形式化：
   - **(a) 构造性／下半连续** —— de Fernex–Ein–Mustaţă 与 Hacon–Xu–Zhang 一线（按数学内容列出，编号未联网核对）；**本步唯一承重**的一条：参数空间有界 ⇒ 有限个闭层覆盖，$\lct$ 下半连续 ⇒ 下确界在某个闭层上取到，闭层上各点 $\lct>0$ ⇒ 正下确界。
   - **(b) $\lct$ 值集的 ACC** —— Hacon–McKernan–Xu（编号同属未联网核对）。在有界族上它是 (a) 的**推论**；反向，**单靠 ACC 不给正下界**（固定维数与固定系数集下 $\lct(x^{d}+y^{d})=2/d\to0$ 完全被 ACC 允许），此处指向 `rem:delta3-zero` 的两条坍缩机制。
   - **(c) 平坦族中 klt／slc 对的开性** —— `\cite{KollarModuli}` Def.--Thm.~4.7 一线（`\cite` 现在只挂在这一条上）。并加一句「(c) 的未形式化、未接入另见 §9」。
   全文其余 `\cite{KollarModuli}` 用法（`sec1.tex:92,111` 的 Mumford／开轨迹、`sec7.tex:54` 的 Kollár 判据未接入、`appendixA.tex:125` 的未形式化项）本来就是**开性／局部稳定性**语境，不再改。
2. **权分量的顺序核对**：`tangentIIstarWeight m` 的分量顺序是 **$(x,y,s,t)$**（不是 $(s,t,x,y)$）。按此顺序 $w(y^{2})=w(x^{3})=w(g_m)=36m+30$、$\sum_i w_i=36m+31$、$A(w)=1$、$w(\DD_m)=2w(g_m)=72m+60$，碰撞族的数值块**自洽**。论文侧已把顺序写进 `rem:delta3-zero` 第 1 项（`$w=(w_x,w_y,w_s,w_t)=(2(6m+5),3(6m+5),6m,6)$`，并指出本稿在此重导、不依赖外部报告）；`prop:codim2-lct`（`sec3.tex` L95）与 `sec5.tex` L77 本来就把顺序写作「$(x,y,s,t)$ 的权」／「权 $w=(2(6m+5),3(6m+5),6m,6)$（基权 $(6m,6)$）」，无需改动。**不涉及** `Σ_{E(6)}` 型细化数（`sum_minusOneFinset_six` 的 $-9K_6$ 等）——只动这一个族的权。
3. **后续分项的指向**（只加一句、不引编号）：§9 新增一小段，指向 `docs/tier4-proofs/` 的后续五个分项 `08-newton-edge-general`、`09-delta3-standard-source`、`10-pic-retraction-nl`、`11-external-inputs-G-A`、`12-delpezzo-hodge-table`，并写明**本快照的仓库树里只有 `00`–`07` 与 `README.md`**，这五个尚未并入（随下一轮提交），届时 `rem:delta3-source` 的 (a)(b)(c) 三分解可改引 `09-delta3-standard-source`（875 行）的对应小节。
4. **忽略项**：`hmtc-notes.md` **不存在**（本地只有 `hmtc-instances-notes.md`），论文与笔记里均未提它，无需处理。

本轮改动文件（3 个，均在补记后重编重传）：

| 文件 | 改动 |
| --- | --- |
| `sec3.tex` | `rem:delta3-source` 整段重写为 (a)(b)(c) 三件（引文只挂 (c)）；`rem:delta3-zero` 第 1 项补权顺序与自洽重导 |
| `sec7.tex` | §9「表的三个读数」之后新增「后续分项的指向」一小段（`08`–`12`，写明未并入） |
| `main.pdf` | 三遍重编，**92 页**（不变），指标仍全 0（`Underfull` 176 → 180，无害；无 `Missing character`，`Mustaţă` 的 ţ／ă 在 TU/lmr 下正常） |

补记上传（论文仓库 `paper30b/`，`main`）：

| 路径 | 旧 blob | 新 blob（= 本地 `git hash-object`，已核对） | commit |
| --- | --- | --- | --- |
| `paper30b/sec3.tex` | `77efd4ca0915…` | `9e24f5e2952d…` | `a2bb7da2bd16` |
| `paper30b/sec7.tex` | `8a1da96e7ddf…` | `8562da2c7780…` | `271cd8de7b7e` |
| `paper30b/main.pdf` | `7bf3333f6595…` | `16cf087b64b9…` | `b54c513a3235` |
| `paper30b/sync-notes.md` | `71207a654979…` | 自记录（最后一次 PUT 即本文件） | 最后一次 PUT |

3 个 PUT 完成后 `main` = `b54c513a3235fa08e84204fbaa87e517aad09093`；再追加本补记后 `main` 是承载本文件的提交（见交付报告）。`refs.tex` 未改（仍 11 条），`sec0`／`sec1`／`sec2`／`sec4`／`sec5`／`sec6`／`appendixA`／`main.tex`／`README.md` 未改。

## R4.9 补记二（agent `8e4d75a9` 的更正，已并入本轮；`refs.tex` 仍 11 条）

来源：该 agent 的自然语言证明 `10-pic-retraction-nl.md`（711 行，本地 `I:\birkar-paper-draft\t4-proofs\`；**未**并入本快照的仓库树，故论文只按内容改、不引编号）。

1. **`Pic` 满射反例的正确形态（原来写的 `rank Pic ≥ 3` 是错的）**。那族不是「秩变大」，而是**常族** $E_0:y^{2}=x^{3}+c$ 被 **K3 双覆盖** $C=\{u^{2}=q\}$ 挠出来的（$K_C\cong\OO_C$、$\operatorname{Alb}(C)=0$）⇒ 每条截面必为常截面 ⇒ $MW=E_{0}[2]\cong(\ZZ/2)^{2}$ **有限全挠**。正确表述：$\operatorname{rank}\operatorname{Pic}(X)$ **仍为 $2$**，而 $[\OO_X(P_{x_0})]\notin\operatorname{im}\iota$——$r([\OO_X(P_{x_0})])=(1,9)$、$[\OO_X(P_{x_0})]-\iota(1,9)\in\ker r\setminus\{0\}$（非零 $2$-挠），故 $\ker r\ne0$、$\operatorname{Pic}(X)\not\cong\ZZ^{2}$（秩 $2$ 加 $(\ZZ/2)^{2}$ 挠）、满射失败。**三句禁止写**：「$\operatorname{rank}\operatorname{Pic}\ge3$」「$MW\supseteq E_0(\mathbb C)$ 而无限」「$X$ 双有理于 $E_0\times\PP^{2}$」。已改的落点：`main.tex` 中文摘要与英文摘要各一处、`sec6.tex`（`rem:residual` 的「满射性」句）、`sec7.tex` 附录 B 第 (4) 条、`README.md` 的 Round 4 段。`sec7.tex` 账本/§9 里那几句只写「满射为假（反例见 §8／反例已给）」、不含秩断言的，**未动**（本身已正确）。
2. **$\chi$ 的 Hilbert 多项式常数项**：正确式是 $\chi(\PP^{2},E(b))=r\,\chi(\OO(b))+c_{1}b+\chi(E)-r$（原写漏了 $-r$）。比对 $(b^{2}-3b+2)/2$ 仍得 $r=1$、$c_{1}=-3$、$\chi(E)=1$（结论不变），已改 `sec2.tex` 注记 `rem:r1-leray`，并写明 $r\,\chi(\OO)$ 的常数项 $r$ 与 $-r$ 相消。
3. **「缺库」清单大面积过期（钉版 Aglib `4f65be4e` 源码在盘）**：Aglib 已有 `Cohomology/Proper/{Grauert,LocalCriterion,EulerCharacteristic,Semicontinuity,RankOneOpen,FiberVanishing}`（Grauert 常 $h^{0}\Rightarrow R^{0}$ 自由、相干与基变换、$\chi$ 局部常、$h^{q}$ 上半连续）、`Modules/Fibers`、`FormalFunctions/Local`、`MayerVietoris/AffineComparison`、`FirstCohomology`，以及 `rightDerived`、`derivedPushforwardPlus`、`SerreLeray(.Edge)`。**本仓库侧**：我在 `Audit.lean` 的登记名上复核了一遍 —— `rightDerived`、`SerreLeray`、`higherDirectImage`、`derivedPushforwardPlus`、`moduleCohomologyBaseChangeMap`、`relativeFlat` **全 0 命中**，`Sheaf.H` **2 处**、`projectiveCohomologyDim` **4 处**（与本 agent 的「469 文件全 0 命中、`Sheaf.H` 例外」一致；本快照的 `.lean` 总数是 479／扫描 478，故论文按「`Audit.lean` 登记名 0 命中」写，不引文件数）。**成本口径改成**：`R¹π_*`／Leray 一层估 **$6$--$10$ 周**、风险在相对 `Proj` 桥与纤维读法，**不再**写「自建 2--4 月／无库支撑」。已改 `sec2.tex`（`rem:r1-leray` 的 Aglib 清单与成本句）、`sec7.tex` 附录 B 的 (A4) 条（补同一清单并指向该注记）、`sec7.tex` §9「表的三个读数」新增**其四·成本要分开说**（三堵墙不可近期闭合；$R^{1}$／Leray 现成件几乎齐备）。
4. **纤维次数机器的小事实**（`sec6.tex` 新增一小段）：`curveDegree`／`picardDegree` 对**奇异**曲线不可用（分别要 `Smooth` 与闭点 DVR 茎）；`properCurveProductFormula` 是定理，但只给**因子类群**的次数，接到 `PicardGroup` 仍需 `divisorPicardEquiv` 的 DVR 茎。三条出路已写：(i) 走光滑泛纤维；(ii) 改用 $\chi(F,L)-\chi(F,\OO_F)$ 版次数；(iii) $\DD\equiv0$ 的退化情形退到 (ii)。两处特征提醒：$p=2$ 时该模型每根纤维几何奇异（$\partial W/\partial y\equiv0$）；$p=3$ 时 $\DD(b)\ne0\iff f(b)\ne0\iff$ 光滑，而 $\sigma(b)=[0:1:0]$ 处 $\partial W/\partial z=1\ne0$，故零截面恒光滑、**收缩与特征无关**。
5. **行号更正（论文目前不引这些行号，故只记录，供后续轮次）**：`shortCurveScheme_isProper` 在 `WeierstrassProjective.lean:123`（不是 125）；`projectiveEulerChar` 在 Aglib `Cohomology/Projective/HilbertPolynomial/EulerCharacteristic.lean:65`（已把该路径写进 `sec2.tex` 的清单）；`weierstrassCubicPoly_quotient_flat` 是**公开**的（`CartierDivisorRuleInstance.lean:691`），`:662` 的 `isFlat_monicQuotient` 是 **private**；`weierstrassR0EulerChi_eq_poly`（`WeierstrassSnapperNS.lean:433`）是 **private** 且需 `1 ≤ a`。
6. **顺带修掉的编译警告**：改文字后分页移动，`sec3.tex` L29 的 `\begin{table}[h]` 触发 1 条 ``LaTeX Warning: `h' float specifier changed to `ht'``；已把该处 `[h]` 改为 `[ht]`，恢复 `LaTeX Warning` = 0。页数 92 → **94**（新增的三段正文与两次重排）。

本轮（补记二）改动文件（8 个，全部重编重传）：

| 文件 | 改动 |
| --- | --- |
| `main.tex` | 中英文摘要：`Pic` 满射反例改为正确形态（常族 + K3 双覆盖、$MW=E_0[2]$ 有限全挠、秩仍 $2$、$r([\OO_X(P_{x_0})])=(1,9)$、$\ker r\ne0$） |
| `sec2.tex` | `rem:r1-leray`：Hilbert 多项式补 $-r$；Aglib 清单与 0-命中核查、成本 $6$--$10$ 周；长 `\texttt` 加 `\allowbreak{}` |
| `sec3.tex` | 只把 `\begin{table}[h]` 改 `[ht]`（消掉 float specifier 警告） |
| `sec6.tex` | `rem:residual` 的满射反例句改正确形态；新增「收缩的三条出路与两处特征提醒」段 |
| `sec7.tex` | 附录 B 第 (4) 条反例改写；(A4) 条补 Aglib 清单与指向；§9「表的三个读数」加「其四·成本要分开说」 |
| `README.md` | 页数 92→**94**、`Underfull` 176→188；Round 4 段的反例改正确形态；新增「Round 4 补记（两批外部更正）」整段 |
| `main.pdf` | 三遍重编，**94 页**，指标全 0（`Underfull` 188，无害） |
| `sync-notes.md` | 本文件（R4.9 追加，最后一次 PUT） |

编译（三遍，均 exit 0）：`errors=0`／`undefined=0`／`LaTeX Warning=0`／`Missing character=0`／`Overfull=0`／`Underfull=188`／`Output written on main.pdf (94 pages)`。`refs.tex` 仍 11 条未改；`sec0`／`sec1`／`sec4`／`sec5`／`appendixA` 未改。

## R4.10 收尾核对（Round 4 全部交付后的现场复查）

- **Lean 仓库 `main` 在本轮收尾期间移动**：`a0e437c4…` → **`59951044f575e1b4d5cc2f91f7db63ebe3d988c0`**。新增的两次提交**全是 docs**：PR **#119** `docs/novelty-evidence`（`34db76d9` 加 `docs/NOVELTY.md` + `docs/EVIDENCE.md` + docs index，`465cd666` 合并）与 `59951044` 的 `docs: append pointer to docs/NOVELTY.md and docs/EVIDENCE.md in FutureWork.md`。**零 `.lean` 变化** ⟹ `479`／`478`／`3412`（`119` + `3293`）与全部前缀分解**不变**，Round 4 的快照口径（`a0e437c4` + 运行 `53022355049`）仍然逐字正确；下一轮（Round 5）按 `59951044` 起算，PR 范围上限变 `#119`。
- **`docs/tier4-proofs/` 在 Lean 仓库仍是 9 个 blob**（`00`–`07` + `README.md`）——所以 §9 里那句「本快照的仓库树里只含 `00`–`07` 与 `README.md`、`08`–`12` 随下一轮并入」在新 HEAD 上**依然成立**，不需要改。
- **论文仓库的 `tier4-proofs/` 由 8 → 10 个 blob**（别的 agent 镜像了 `EVIDENCE.md`、`NOVELTY.md`）；本轮**未碰**该目录，也未碰 `docs/`、`paper30/`、`manuscript/`、`draft/`。
- **一处文字去重**：`sec6.tex` 那句「（非零 $2$-挠），即 $\ker r\ne0$（非零 $2$-挠）」删掉重复的一次，改「（非零 $2$-挠），即 $\ker r\ne0$，故…」。
- 复检：`*.tex` + `README.md` 里 `rank\operatorname{Pic}\ge3` 只出现在 sec6.tex 的「**不要**读成」警示句中（有意保留），`等纤维平凡` **0 命中**；`paper30b/` **14/14** blob 与本地逐字节相同；`sec0`／`sec1`／`sec4`／`sec5`／`appendixA`／`refs.tex` 本轮末次未改；临时文件（`_rt/`、`_r4b_audit.lean`）已删除。

## R4.11 补记三（agent `28b75fed`：外部前提 G／A 的原文定位；`refs.tex` 仍 11 条）

来源：`I:\birkar-paper-draft\t4-proofs\11-external-inputs-G-A.md`（697 行）。**我自己复核了**（`gh api` 取 `openai/math` 在提交 **`a2bbc6fd79ca59f967fa6599169d1e688ca75185`** 下的两份 `build/main.tex`，逐行看）：

| 断言 | 我的核对结果 |
| --- | --- |
| G = `ATG` Corollary 5.9，`\label{modular:cor:hilbert}`，`preprints/Arithmetic-tensor-geometry-December-11-2026/build/main.tex` **第 1297 行** | **已核**：第 1297 行正是 `\begin{corollary}[Invariant Hilbert-space functionals]\label{modular:cor:hilbert}`；第 1304 行起是它的 `proof`，开句即引 `\cite[Theorem~6.1]{OGeometry}` 与 5.8 给的齐次模泛函 |
| Theorem 5.8 = `modular:thm:flat`，**第 1279 行** | **已核**：第 1279 行 `\begin{theorem}[Euclidean flats for modular comparison]\label{modular:thm:flat}`，陈述**只有一句**「For every positive integer $d$ there is a modular spectral $d$-flat」 |
| 两误差二进预序 = **Definition 5.1** `modular:def:modorder`，**第 938 行** | **已核**：第 938 行 `\begin{definition}\label{modular:def:modorder}`，内容就是 $X\preceq_{\rm M}Y$ 的两误差定义 ⟹ **`sec5.tex:177` 原句「Theorem 5.8 的输入是两误差二进预序」是错挂**，已改 |
| 5.8 的 proof（1282–1296）是维度归纳、`modular:def:modorder` 全文出现 4 次 | **已核**（支撑「预序是 5.1 不是 5.8 的陈述」） |
| A = `SimAdelic` Theorem 1.3，`\label{thm:A3}`，`preprints/Simultaneous-adelic-comparison-and-arithmetic-tensor-geometry-December-14-2026/build/main.tex` **第 215 行** | **已核**：第 215 行 `\begin{theorem}[Simultaneous adelic comparison]\label{thm:A3}`，216–219 行逐字与我写入 §9 的句子一致 |
| 其前 Definition 1.1 `def:restriction` 第 137 行、Definition 1.2 `def:A-price` 第 174 行 | **已核**（两行逐字） |

**论文侧两处改动**：

1. `sec5.tex`（§7）`externaltheorem[G]` 修口径：支撑改为 **Definition~5.1 + Lemma~5.6 + Proposition~5.7 + Theorem~5.8**；写明两误差二进预序 $X^{n}=P_n+G_n+L_n$ 是 **Definition~5.1**（`modular:def:modorder`）、**不是** Theorem~5.8 的陈述（5.8 只断言「对每个正整数 $d$ 存在一个模谱 $d$-flat」），两条一并是 5.9 的输入；并加一句指向 §9 的原文定位与行号。
2. `sec7.tex`（§9）在「第三方来源一句说明」段之后新增 `\paragraph{两条外部前提 G 与 A：原文已定位，仍未被任何一方形式化。}`：两条**逐字级**陈述（G 的六项内容；A 的 $H$、每个素数一条与张量无关的 Borel 律、支撑上 $P_\lambda(T)\le H(T)$ 对一切 $T,\lambda$ **同时**、$\sum_p\mathbb E_{\lambda,p}[H-P_\lambda]\le\lambda h_\infty(T)$）、两处 `build/main.tex` 的行号与提交 `a2bbc6fd`、**两稿同名标题词的区分**（Dec 11 的 *Arithmetic tensor geometry* vs Dec 14 的 *Simultaneous adelic comparison and arithmetic tensor geometry*）、未形式化与「不作公理注入」（`ExternalCitations.lean` 明写不引入 `axiom`/`sorry`）、**接口编码**（`PriceInput` `GeneralHMTCBridge.lean:392–406`、`UniformFamilyHeightBound` `:422–424`、`uniform_family_codim1_klt_threshold` `:435–449`（$t_0=(1-\beta)/(b\beta+qH_0)$ 在 `:443`）、接口上锐（`HMTCSharpness.lean`）、`WeakSimAdelicInput` `ATGFiveGaps.lean:487–513`、`toPriceInput` `:516–527`、`weakSimAdelic_implies_uniform_codim1_threshold` `:531–546`、**`exists_bounded_weierstrass_weakSimAdelicInput` `:610–616` 是有占的实例**）⟹ 外部只剩「一般族的样本律」、不是阈值算术；`ColdPrice.exists_pf` 单独不能例示 `WeakSimAdelicInput` 的缺口在 `:482–486` 的注里。**新批次**：12 月 31 日 family 389（*The arithmetic tensor curve*）的 `guide/guide.tex:2979–2981` 只把 `SimAdelic` 列为 `\bibitem{AdelicTensorComparison}`（并出现 "preprint dated December 9, 2026, December 11 edition" 双日期线索，与 ATG 的日期字段 December 9／目录名 December 11 吻合），**未**见对 Theorem 1.3 的重述或加强；「三十篇 `paper.tex` 一篇也不引或改写」这一**强断言未核**（未逐篇下载），故论文只按 `guide`／`README` 层面陈述。
3. **`refs.tex` 未改（仍 11 条）**：只用既有键 `ATG`、`SimAdelic`、`OpenAIMath`、`BirkarRepo`；批注 `Adelic` 键（前身 *Adelic comparison…* 的 `thm:Aprices`）**未加**（新增 bib 键需谨慎，本轮不加）。
4. **两条「低风险建议改写」本轮不做**：`GeneralHMTCBridge.lean:54,387` 的 docstring 把 Dec 14 的 *Simultaneous adelic comparison…* 简称成「ATG Dec 14 Theorem 1.3」；这是 **Lean 侧**措辞，本轮**不改 Lean 文件**（亦不改 `I:\birkar-local`），故论文里也**不**声称已改，只在 README 与本文件记录。

本轮改动（5 个文件，全部重编重传）：`sec5.tex`（`externaltheorem[G]` 修口径）、`sec7.tex`（§9 新增 G／A 定位段；长路径补 `\allowbreak{}`）、`main.pdf`（三遍重编，**96 页**，`errors=0`／`undefined=0`／`LaTeX Warning=0`／`Missing character=0`／`Overfull=0`／`Underfull=188`）、`README.md`（页数 94→**96** + 补记三整段）、`sync-notes.md`（本节）。`refs.tex`／`sec0`／`sec1`／`sec2`／`sec3`／`sec4`／`sec6`／`appendixA`／`main.tex` 未改；临时下载的 `_r4c_atg.tex`／`_r4c_sim.tex` 已删除。

## R4.12 收尾核对（二）：Round 4 上传完成后 Lean 上游又推进了（留给 Round 5）

**Lean 仓库 `main`** 在 Round 4 期间与之后连续移动：`a0e437c4`（本轮快照）→ `59951044`（PR #119 docs/novelty-evidence，纯 docs）→ `da55f5b1`（PR **#121** `agent/proposition-group-builds`：构建拆成 9 个 proposition 组，新增 `BirkarProblem6/Props/{AxiomsA3,CY3Geometry,DeMarking,DelPezzo,External,KodairaStrata,Ports,Price,Thresholds}.lean` 9 个 `.lean`）→ **`ed16dc0063ac`**（PR **#120** `agent/t4-flat-lfp`，实际交付 = `StringTheory/WeierstrassPushforwardZero.lean` +128 行 + `WeierstrassSnapperNS.lean` 的 docstring 修正）。故新 HEAD 上 **`.lean` = 489**（`a0e437c4` 是 479，**+10** = Props 9 + `WeierstrassPushforwardZero` 1），PR 范围上限变 **#121**。**本轮论文的统一快照口径仍是 `a0e437c4` + run `53022355049` + `479`／`478`／`3412`／`119`／`3293`**，全文都明写「本快照」，故无需回改；Round 5 换快照时要重算。

**新 HEAD 上有两处会让 Round 4 的两句「缺口」句过期（都是先记下来，不改论文）**：

1. `rem:r1-leray` 里「`WeierstrassSnapperNS` 的模块 docstring …**缺**「$R^{1}\pi_{*}\OO_X(a\sigma+bH)=0$（$a\ge1$）」这一句」——**PR #120 已修**：新 HEAD 的 docstring 第 43–48 行逐字写着「The $R^{1}$ row is **not** empty: $R^{1}\pi_{*}\OO_X(nH)=\OO_B(n-3)$, $R^{1}\pi_{*}\OO_X(a\sigma+bH)=0$ whenever $a\ge1$, and $R^{q}\pi_{*}\OO_X=0$ for every $q\ge2$. Consequently the $a=0$ branch is $\chi(\OO_B(b))-\chi(\OO_B(b-3))$…」，与本注记的推导**一致**（= 我们此前的数值强制结论被上游采纳为文档口径）。Round 5 应把「缺一句」改成「已补（PR #120）」。
2. 「最便宜的三条缺口是 `Flat weierstrassPiP2`、`LocallyOfFinitePresentation π` 与 $\pi_{*}\OO_X\cong\OO_B$」——第三件现在是**新增模块** `StringTheory/WeierstrassPushforwardZero.lean`（Tier-4 #02「$\pi_{*}\OO_X=\OO_B$（$d=0$ 推前特化）」，+128 行，我**未读**其内容，故不确定是否无条件）；分支名 `t4-flat-lfp` 暗示 `Flat`／lfp 是目标，但 PR #120 的 5 个文件里**没有** flat／lfp 模块 ⟹ `Flat weierstrassPiP2` 与 `LocallyOfFinitePresentation(π)` **仍应是缺的**（Round 5 先核）。

**另外两条现场事实**：(a) `docs/tier4-proofs/` 在 **Lean** 仓库**仍是 9 个 blob**（`00`–`07` + `README.md`）⟹ §9 那句「本快照的树里只含 `00`–`07` 与 `README.md`」在新 HEAD 也仍成立；(b) **论文仓库**的 `tier4-proofs/` 被别的 agent 并发推到 **16 个 blob**（`08`–`12` + 索引 `README.md` + `EVIDENCE.md`／`NOVELTY.md`），12:41Z 连推 6 个 docs 提交——我这边那次 `sync-notes.md` PUT 因此撞上 **HTTP 409**（sha 陈旧），**已用 `contents/…?ref=main` 重取当前 blob sha 重传成功**（`c7480543` → `7f0515b6`），并在 4 个文件 PUT 完成后逐文件核对 `content.sha == git hash-object`。**我全程未碰 `tier4-proofs/`、`docs/`、`paper30/`、`manuscript/`、`draft/`**。

**Round 4 最终状态**：论文仓库 `main` = **`13f89a216092a876b5e811dc3bf63e9fe381d523`**；`paper30b/` **14/14** blob 与本地逐字节相同（0 mismatch）；`main.pdf` **96 页**、`errors=0`／`undefined=0`／`LaTeX Warning=0`／`Missing character=0`／`Overfull=0`／`Underfull=188`；`refs.tex` 仍 **11** 条；`openai/math` `main` = `a2bbc6fd79ca59f967fa6599169d1e688ca75185`（本轮引用的那条，未移动）。

---

# Round 5：Lean 快照 `604cc403`（PR #27–#129，**全部合并、开 PR 数 0**）

## R5.1 快照核对（编辑时与上传时各一次）

| 项 | 值 | 依据 |
|---|---|---|
| 论文仓库 `main` | `a1eb15da810247e82d5273d407517c7f5406f7c6`（Round 4 之后别的 agent 又推了 `tier4-proofs/` 的镜像与 `PROPOSITIONS.md` 更正） | `gh api repos/id5463/birkar-problem6-paper/commits/main` |
| Lean `main` | **`604cc403a1ac5dbdc5bdf70499d3aa7a1db9f8ea`** = `Merge pull request #129 from id5463/agent/trim-vendor`，2027-01-01T15:20:04Z | `gh api …/commits/main` |
| PR #129 | `state=MERGED`、`mergedAt=2027-01-01T15:20:04Z` ⟹ 走**已合并**那一支：用 post-trim 数字（不等 15 分钟轮询） | `gh pr view 129 --json state` |
| 合并主干 CI | run **`53157835092`**，`conclusion=success`，head `604cc403a1`，约 140 秒 | `gh run view 53157835092 --json status,conclusion` |
| 上一刻 CI（#129 前） | run `53156626113` @ `a629e9e72cbc`：`Scanned 489` / `Audited 3439 (119 axiom-free, 3320 standard)` | `gh run view … --log` |
| 门禁输出（本快照） | `OK: Scanned 452 Lean files; zero sorry/admit/axiom/implemented_by/extern in code.` ／ `OK: Audited 3376 declarations (119 axiom-free, 3257 using only subsets of ['Classical.choice', 'Quot.sound', 'propext']).` | `gh run view 53157835092 --log \| Select-String 'OK: '`（两行，`gate` 作业 `2027-01-01T15:23:09Z`／`15:23:15Z`） |
| 开 PR | **0**；`agent/delta3-lock`、`agent/handoff-package` 在上传时**都不存在**（`gh api git/ref/heads/agent/delta3-lock` 404） | 同 |
| `gh api` 读取方式 | `gh api -H @('Accept: application/vnd.github.raw') …/contents/<f>?ref=<sha>`（**不要**用 `--jq .content` + `FromBase64String`，逐行管道会炸成上千条 MethodException） | 本轮踩过 |

## R5.2 数字重算（自己在树上数，不照抄任务预案）

**任务预案写的是「451 / 3355、`.lean` 489→452」；实测是「452 / 3376、`.lean` 490→453」**，差 1 来自「扫描 vs 总数」的口径：`gate.sh` 只扫 `BirkarProblem6/**/*.lean` + 根 `BirkarProblem6.lean`，**不含 `Audit.lean`**，所以「扫描数 = `.lean` 总数 − 1」。本轮的三个数：

| 量 | `a0e437c4`（R4） | `a629e9e7`（#129 前） | **`604cc403`（本快照）** |
|---|---|---|---|
| `.lean` 总数 | 479 | 490 | **453** = 自写 **145** + `Ports/` **44** + `Vendor/` **264** |
| 门禁**扫描** | 478 = `BirkarProblem6/` 下 477 + 根 1 | 489 = 488 + 1 | **452** = `BirkarProblem6/` 下 **451** + 根 1 |
| 门禁**审计** | 3412（119 + 3293） | 3439（119 + 3320） | **3376**（119 + 3257） |

- 目录分布（`.lean`，post-trim）：`Vendor/` **264**、`StringTheory/` **76**、`Ports/` **44**、`Rules/` **28**、`TensorGeometry/` **13**、`UsageB/` **10**、`Props/` **9**、`Core/` **5**、`BirkarProblem6/` 直下 **2**（`ExternalCitations`、`Problem6Instance`），加根 `BirkarProblem6.lean` 1 与 `Audit.lean` 1。`Vendor/` 264 = `Vendor/OAI/` **259**（`NumberTheory/Transcendence` 195 + `NumberTheory/ExtendedRiemannHypothesis` 64）+ 根下 5（`AffineLogThresholds`、`ExteriorPowerGrading`、`LogPairs`、`LogPairsWitness`、`OpenAILocalMultiplier`）。
- `Audit.lean` 前缀分解（下载 `Audit.lean` 后按 `#print axioms` 行统计，行数 = 指令数 = **3376**）：`BirkarProblem6.*` **3314**（StringTheory **1670**、Ports 649、Rules 602、TensorGeometry 220、UsageB 91、Core 66、Vendor 11、Problem6Instance 5）+ `OAI.*` **16**（`CartierSections` 8 + `NumberTheory` 8）+ Aglib 命名空间 **46**（`AlgebraicGeometry.*` 42、`TopologicalSpace.*` 2、`ExteriorAlgebra.*` 1、`exteriorPower.*` 1）= 3376。
- 相对 R4 的增量分解：**+27**（StringTheory：`WeierstrassPushforwardZero` **6** + `WeierstrassFamilyBaseFlat` **21**；这两个是 #120／#127 的产物，已出现在 `a629e9e7`）**−63**（`OAI.*` 79→16，`#129` 删掉的 `#print axioms` 指令）= **−36**（3412 → 3376）。
- `compare/a0e437c4...604cc403`：**20 新增 blob** = 11 `.lean`（9 个 `Props/*` 加法根 + `WeierstrassPushforwardZero` + `WeierstrassFamilyBaseFlat`）+ 9 非 `.lean`（`docs/EVIDENCE.md`、`docs/NOVELTY.md`、`docs/PROPOSITIONS.md`、`docs/README.md`、`docs/tier4-proofs/08`–`12`）；**37 删除**全是 `Vendor/OAI/`（`AlgebraicGeometry/` 31 + `ExtendedRiemannHypothesis/` 6），**0 个自写模块被删**。`BirkarProblem6.lean` 减 31 条 import、`Audit.lean` 减 63 条指令、`Props/External.lean`（`Props (External) sync`）同步。
- **props 拼矩阵**（#121）：`.github/workflows/lean_action_ci.yml` 的 `props` 作业分 9 个 group（`AxiomsA3`、`KodairaStrata`、`Thresholds`、`DeMarking`、`DelPezzo`、`CY3Geometry`、`Price`、`Ports`、`External`），每组 `lake build --rehash BirkarProblem6.Props.<Group>`；`gate` 作业（全量构建 + `gate.sh` + `lean-oleans-<sha>` 产物）仍是唯一权威门禁。`Props/CY3Geometry.lean` 在 #125 里加入 `WeierstrassPushforwardZero`。
- 仓库侧 dossier（以 **Lean 仓库**为准）：`docs/tier4-proofs/` **14** 份（`00`–`12` + `README.md`）；`docs/` 另有 `NOVELTY.md`（N1–N14）、`EVIDENCE.md`（§4 起 10 条独立交叉核对、§5 未验证清单、§5.6「Aglib 已有/本仓没接」、§6 裁判配方）、`PROPOSITIONS.md`（**56** 条 P 编号：**41** PROVED／**5** CONDITIONAL／**4** FALSE／**4** OPEN／**2** INPUT；17 行带多标签）、`README.md` 索引 ⟹ **17 份汇编与账本**（论文仓库的 `tier4-proofs/` 镜像把这 17 份放在同一目录）。**`13-delta3-final-value.md` 不在 Lean 树里**（只在本机 `I:\birkar-paper-draft\t4-proofs\`，其形式化在尚未推送的 `agent/delta3-lock`）。

## R5.3 本轮论文改动（按文件）

| 文件 | 改动 |
|---|---|
| `sec3.tex` | **新增小节 5.5**（`\label{sec:delta3-value}` + 新公式 `\label{eq:delta3-class}`）：类 $\mathcal C$ 的定义、两条乘法界（`ord₀g≤5 ⇒ n≤5c`、`ord₀f≤3 ⇒ x≤3c`；`A ≥ c+d−m/6`、`A ≥ 1+n/30`、`A ≥ 1+x/12`）、无抵消支的两条严格下界（`1/60+1/(2n)`、`1/36+1/(3x)`）、抵消支截于 `1/32` + 一条 `[H]`、显式取到族（`f≡0`、过原点 5 直线 + 13 条一般位置直线、`w_j=(10j,15j,1,6j)`、`m=n=30j`、`Σw=31j+1`、`A=j+1`、`ν=60j`、`σ=(j+1)/(60j)↓1/60`）、**权层严格下确界 / 纤维层 `II*` 精确取到**、**五格表**（含新行「有界但不极小 ⇒ 0」：`f=0, g=s¹⁸+t¹⁸, w_c=(6c,9c,c,2c+1)`、`A=1`、`ν=36c`）、**旧排序 `1/72>1/636>1/3444` 作废**、状态与代价（L1–L5 约 350–670 行、1–2 周；L6 再 1–2 周；与 $R^1$／Leray 的 6–10 周分开记）；另在 `thm:B-bounded` 后加「$1/636$ 是天花板不是下确界」、`rem:delta3-source` 段末加「值已由两条乘法界定出」、`rem:delta3-zero` 的 (M1) 与自检段各加一句（含新行） |
| `main.tex` | 中英摘要：`478/3412/3293` → **`452/3376/3257`**（`119` 不变）；「本轮新增四条」→「前一轮的四条增量仍是本文骨架」；「八份汇编」→ **17 份**；新增**本轮条目**（$\delta_3(\PP^2)=1/60$ 全套：$\mathcal C$、两条界、取到族、取到方式、作废排序、新行、瘦身、`PROPOSITIONS.md` 56 条） |
| `sec0.tex` | `thm:threshold-table` (i) 后加「$1/60$ 是十类唯一最小者，在 $\mathcal C$ 上被取到，故 $\delta_3(\PP^2)=1/60$」；(iii) 的「$(4,6)$ 极小性判据失效」后加「（该族因此不在 $\mathcal C$ 内）」；§1.4 第五点改写 17 份汇编与账本 + 补本轮事实；§1.5 结构段加「极小有界类上 $\delta_3$ 的值」与 14+3 份的指向 |
| `sec2.tex` | `rem:r1-leray` 三处过期句修正：`π_*𝒪_X ≅ 𝒪_B` 已证（#120）、`LocallyOfFinitePresentation` 只结**环层核心**（#127）、`WeierstrassSnapperNS` docstring **已补**该句（#120）；成本句的「四件」改「三件」 |
| `sec5.tex` | 「`10⁻¹³⁴⁷` 与 `1/60`」段加一句：这个 `1/60` 就是 $\delta_3(\PP^2)$ 的值（指向 `\S\ref{sec:delta3-value}` 与账本行）；「$1/60$ 是 $II^*$ 的精确 $\delta$-lct」的括注改成「在 $\mathcal C$ 内是十类唯一最小者；更小的逐权比值只在 $\mathcal C$ 之外」 |
| `sec7.tex` | `$1/3444$` 段加「它在 $\delta_3$ 里的位置」（`v⁷+t⁴¹` 的 `ord₀g=7≥6` ⟹ 在 `minOpens46` 之外）；**三档改写**（`Flat`／有限表现／`π_*𝒪_X≅𝒪_B`；`sec7:52`、`:109`、`:124` 表行）；`$1/3444$` 未形式化项与第三方来源段（`Vendor/` 301→**264**、`OAI` 296→**259**、#129 删 37 个）；`§9` 的七行账本行「（一致 δ₃）」加「补」句 + 新 `\paragraph{极小有界类上 $\delta_3(\PP^2)$ 的值是 $1/60$，不是 Newton 边地板。}`（13 行的 13 号文档 §5.1 版，加 P 编号与代价段）；七行账本后加 **P 编号对应段**；dossier 句「八份」→ **17 份**；「后续分项的指向」改成 08–12 **已并入**、`13` 仍在 `agent/delta3-lock`；优先级账本的快照句 `478/3412/3293/a0e437c4/#27–#118` → **`452/3376/3257/604cc403/#27–#129`**（并写 `489→452`、`3439→3376`、`490→453`）；节首句「八份汇编」→ 17 份 |
| `appendixA.tex` | 快照段（`604cc403`、`#27–#129`、run `53157835092`、`.lean` 453 = 145+44+264、扫描 452、前缀核对 `3314 + 16 + 46 = 3376` 与 `+27/−63` 分解）；两条门禁输出串；角色表加 `Props/` 9 行、StringTheory 76（58 结果型）、合计 **145 = 97+35+13**；节号 111→**113**；第三张 `\tiny` 表（#120／#127／#121 的 11 个模块 + 命名空间差异：`WeierstrassFamilyBaseFlat` → `…WeierstrassFamilyBase`）；许可段（`Vendor/` **264**、`Vendor/OAI/` **259**、第三方 `345→308`、NOTICE trim 段的 259/265、78,176/79,387、57/60）；对照表 Hodge/δ₃ 行加「否定结论针对无界类与非极小类，$\mathcal C$ 上是 1/60」；未形式化项段加本轮补记（#119–#129）与「$\mathcal C$ 上 1/60 是 [D]+一条 [H]，尚未进内核」 |
| `refs.tex` | 只改 `BirkarRepo`：`a0e437c4`／run `53022355049` → **`604cc403`／run `53157835092`**，dossier「八份」→ **17 份**清单；**仍 11 条** |
| `main.pdf` | 三遍重编，**106 页**（R4 96 页，+10 页来自 5.5 新小节、摘要条目、附录第三表与各处改写） |
| `README.md` | 页数 96→**106**、`Underfull` 188→215、Round 1–5、快照段换 `604cc403`/`452`/`3376`/`453=145+44+264`、附录 A 描述换 145 个模块与三张表；**新增 Round 5 整段**（含 13 号文档排序错误的更正记录） |

**一处主动纠错（素材文档有算术笔误）**：`t4-proofs/13-delta3-final-value.md` §4.2 把 $\mathcal C$ 内的正确排序写成 `1/12 > … > 1/36 > 1/32（抵消）> 1/60`，但 `1/36 ≈ 0.0278 < 1/32 = 0.03125`。论文按正确的 **`1/24 > 1/32（抵消支）> 1/36 > 1/60`** 排；「旧排序 `1/72 > 1/636 > 1/3444` 作废」这一条本身成立（三者都在 $\mathcal C$ 外）。

## R5.4 编译（三遍）

`I:\texlive\2025\bin\windows\xelatex.exe -interaction=nonstopmode main.tex`，三个退出码 0/0/0；pass 3 后：`errors=0`、`undefined=0`、`LaTeX Warning=0`、`Overfull=0`、`Missing character=0`、`Font Warning=0`、`Underfull=215`；`Output written on main.pdf (106 pages)`；`main.pdf` = 954,468 字节。过程中修掉 4 处**本轮自己引入**的 overfull：`eq:delta3-class` 单行太宽（改 `gathered` 两行）、`A(w) ≥ …` 长行（改 `gathered`）、`sec7` 账本行的 `\texttt{weierstrassPushforwardSelfIso}`（加 `\allowbreak{}`）、`appendixA` 命名空间句的 `\texttt{…WeierstrassPushforwardZero}`（分块打断）。新小节编号落在 **§5.5（第 37 页）**，`del Pezzo` 顺延为 §5.6；全文内部引用都用 `\ref`，无硬编码节号（已核）。

## R5.5 上传与冻结

11 个文件（`main.tex`、`sec0`、`sec2`、`sec3`、`sec5`、`sec7`、`appendixA`、`refs`、`README.md`、`sync-notes.md`、`main.pdf`）逐文件 `contents PUT`（`sha` 取自当时 `git/trees/main?recursive=1`，**base64 无 BOM 的 JSON body + `gh api --input`**），每个响应的 `content.sha` 与本地 `git hash-object -t blob` **逐字节相同**；上传后抓全树复核 `paper30b/` **14/14** blob 与本地一致（`sec1`／`sec4`／`sec6` 未改、由旧 blob 保留）。**踩过的坑**：(a) `[IO.File]::WriteAllText(..., [Text.Encoding]::UTF8)` 会写 **BOM**，GitHub 回 `Problems parsing JSON (HTTP 400)`——要用 `New-Object System.Text.UTF8Encoding($false)`；(b) `git hash-object` 在**非 git 目录**里也能算 blob sha（本轮用它做逐文件校验）；(c) `gh api …/git/refs/tags` 在本环境返回 404，查 tag 要用 `git/matching-refs/tags`（当时两仓皆空）。

**上传时的现场漂移（重要）**：快照 `604cc403` 之后 Lean `main` 又走了 5 个**纯 docs** 提交到 `a5dca424526e2c5e5842c84af2c17a94d35b95fc`：**PR #131 `docs/handoff-package`**（15:52:06Z 合并，加 `docs/HANDOFF.md`、`docs/LEVEL3-AGENDA.md`、**`docs/tier4-proofs/13-delta3-final-value.md`**）与 **PR #132 `docs/trim-numbers`**（改 `README.md`、`docs/FutureWork.md`）。`.lean` 零变化 ⟹ `Scanned 452`／`Audited 3376`／`453 = 145+44+264` **不变**（但 `a5dca424` 的 gate 当时 `in_progress`，我**未**等它跑完，故论文记的是已验证的 `604cc403` + run `53157835092`）。因此 `13-delta3-final-value.md` 现在**已在 live main 树里**（论文 §5.5 的素材），而论文按快照口径写「随开放 PR #131 提出」——在被 tag 的那棵树上成立。**风险**：`docs/HANDOFF.md` 记了 **PR #130（`revert-trim`）** 在飞，若合并则 `#129` 的数字整套作废，下一轮务必重算。**后话（R5.7）**：#130 **会 CLOSED、不合并**（用户已授权删除），故 `#129` 的数字站得住。

**冻结**：`submission-v1` 两仓各打一个轻量 tag（`gh api -X POST repos/<repo>/git/refs -f ref=refs/tags/submission-v1 -f sha=<sha>`），Lean 侧打论文所记的 `604cc403a1ac5dbdc5bdf70499d3aa7a1db9f8ea`，论文侧打 R5 上传后的 `main`（含本文件与 `README.md` 漂移段的那次提交）；打前用 `git/ref/tags/submission-v1` 确认 404（不存在）。**tag 不跟随 main 前移。**

## R5.6 遗留与诚实边界

1. `13-delta3-final-value.md` **不在** Lean 仓库树里 ⟹ 论文只按内容引、**不引其编号**；`\S9` 明写这一句。上传时它属于**开放 PR #131**（`docs/handoff-package`，标题 `docs: handoff package + Level-3 agenda (HANDOFF.md, LEVEL3-AGENDA.md) + dossier 13-delta3-final-value`），而 `agent/delta3-lock` 分支仍不存在（`git/ref/heads/agent/delta3-lock` 404）；论文侧措辞已按这一事实写成「随开放 PR #131 提出、L1–L5 在 `agent/delta3-lock`」。
2. 命题账本 `docs/PROPOSITIONS.md` 停在 **P56** ⟹ 本轮 $\delta_3$ 的值（$\mathcal C$ 上 1/60）与新行「有界但不极小 ⇒ 0」**尚无 P 编号**，`\S9` 明写「尚无 P 编号」。
3. 该值是 **`[D]`（初等推导，可手核）+ 抵消支一条 `[H]`**；P52（有界类 $\delta_3>0$）仍 `[OPEN]`，P51 仍 `[FALSE]`。锁定值的形式化 L1–L5（约 350–670 行、1–2 周）与闭抵消支的 L6（1–2 周）**未做**。
4. 全局取到族（过原点 5 直线之积）的 **klt 性只核了纤维型与原点处加权 `A=7`**，未逐点作三维判别式检查；引理 L1–L4 未在 Lean 内核验。
5. 未改的 `.tex`：`sec1`、`sec4`、`sec6`；未碰论文仓库的 `tier4-proofs/`、`docs/`、`paper30/`、`manuscript/`、`draft/`。

## R5.7 trim 数字对账（`#129` 定案说明到达之后的一次订正上传）

**依据**：委托方通知 **PR #129 合并并保持合并**（删除已授权）、**PR #130（`revert-trim`）会 CLOSED 不合并** ⟹ post-trim 数字是最终口径。我在实树上**自己重数**（不照抄通知里的中间数）：通知写「`Vendor/OAI` 296 → 265」，与实树不符——`Vendor/OAI` 的 296 是 `NumberTheory 265 + AlgebraicGeometry 31`，trim 后 AG 归零、NumberTheory 265→**259**，故 **`Vendor/OAI` 296 → 259**（不是 265）；`Vendor/` 合计 **264** = OAI 259 + 根下 5；第三方合计 **308 = 264 + 44**。

| 量 | trim 前（`a629e9e7`） | 本快照（`604cc403`） | 依据 |
|---|---|---|---|
| `.lean` 总数 | 490 | **453** | `git/trees?recursive=1` |
| 门禁扫描 | 489 | **452** | run `53157835092` 日志 |
| 门禁审计 | 3439（119／3320） | **3376（119／3257）** | 同上 |
| `Vendor/` | 301 | **264**（`Vendor/OAI/` 259 + 根下 5） | 实树 |
| `Vendor/OAI/AlgebraicGeometry/**` | 31 文件 / 3,131 行 | **0** | `NOTICE` trim 段 + 实树 |
| `Vendor/OAI/NumberTheory/**` | 265 文件 / 79,387 行 | **259 文件 / 78,176 行**（`Transcendence` 195 + `ERH` 64） | `NOTICE` + 实树 |
| `ERH/Price` 模块 | 60/60 | **57/60**（删 3 个 `Price/Geometry` + 3 个 `Pressure/PL`，共 6 文件 / 1,211 行） | `NOTICE` |
| `import` 行 | — | 删 **31 + 37**：`BirkarProblem6.lean` 214→183 条（31 条 `Vendor.OAI`，其后 `Vendor.` 导入只剩 5 条）；`Props/External.lean` 303→266 条（37 条）⟹ vendored 导入 **264** 条 | 逐文件 diff `a629e9e7` vs `604cc403` |
| `#print axioms` | `OAI.*` 79 | **16**（删 63 条，全为 `OAI.AlgebraicGeometry.*`） | 下载 `Audit.lean` 后统计 |
| trim 合计 | — | **37 文件 / 4,342 行**（3,131 + 1,211）、`NOTICE` 两段署名、`README`／`FutureWork` 刷新 | `NOTICE` trim 段 |

**论文侧订正**（本轮此前**混了状态**：附录已 post-trim，而 `sec7:78` 还是 pre-trim）：

| 文件:行 | 原（pre-trim） | 改（post-trim） |
|---|---|---|
| `sec7.tex:78`（§9.2 第三方来源句） | `Vendor/` 301、`Vendor/OAI/` 296、`ERH/Price` 60/60、AG 31 个、31 条 import | `Vendor/` **264**、`Vendor/OAI/` **259**（trim 前 296 = 265 + 31）、**57/60**；删 37 文件 / **4,342** 行（AG 31 / 3,131 + ERH 6 / 1,211）、**31 + 37** 条 `import`（`Props/External` 的 vendored 导入降到 **264**）、**63** 条 `#print axioms`、`NOTICE` 两段署名 |
| `sec5.tex:173`（§7 第一层） | `ERH/Price` **60/60** 个模块（连同依赖共 **265** 个纯 Mathlib 文件） | **57/60**（60 个里 57；删 3 个 `Price/Geometry` + 3 个 `Pressure/PL`）、连同依赖现 **259** 个（trim 前 265） |
| `sec5.tex:191`（§7 三层边界） | 第一层「**60/60** 闭包」 | **57/60** 闭包 |
| `sec0.tex:78`（§1.4 第三点） | 「引入并审计其 **60/60** 价格机制」 | **57/60**（写明 60 里删 3 个，`#129`） |
| `appendixA.tex:14`（前缀核对段末） | — | 新增**#129 瘦身记录**：37 文件 / 4,342 行 / 31+37 条 `import` / 63 条审计指令 / `NOTICE` 两段署名、`OAI.*` 79→16；门禁 `489→452`、`3439→3376`、`490→453` |
| `appendixA.tex:114`（许可段） | `ERH/Price` **60/60**、只记 AG 的 31 条 import | **57/60**（+1,211 行）、AG 31 个 / **3,131** 行、`BirkarProblem6.lean` 31 条 + `Props/External.lean` **37** 条 `import`（vendored 264）、trim 合计 **37 文件 / 4,342 行** |
| `sec7.tex:93`（优先级账本） | 「删 37 个文件 ⟹ 489→452、3439→3376、490→453」 | 补 4,342 行、31+37 条 import、63 条审计指令、`OAI.*` 79→16，并写明门禁前后两行（`a629e9e7` 的 489/3439/119/3320 ↔ `604cc403` 的 452/3376/119/3257） |

**未改**：`docs/`（Lean 仓库侧由 trim agent 的 docs-only PR 负责；§9 不引其新计数）；`main.tex`、`sec1`、`sec2`、`sec3`、`sec4`、`sec6`、`refs.tex` 在本订正轮未改。

**编译**：三遍 `xelatex`，退出码 0/0/0；`errors=0`、`undefined=0`、`LaTeX Warning=0`、`Overfull=0`、`Missing character=0`、`Font Warning=0`、`Underfull=214`；**`Output written on main.pdf (107 pages)`**（957,413 字节；页数 106→107 来自附录新加的 trim 记录与 `sec0`/`sec5`/`sec7` 的补句）。

**上传与 tag**：本轮改 7 个文件（`sec0`、`sec5`、`sec7`、`appendixA`、`main.pdf`、`README.md`、`sync-notes.md`），逐文件 `contents PUT`（`content.sha == git hash-object`），再抓全树复核 `paper30b/` **14/14** 与本地一致。**论文侧 `submission-v1` 重指到本节提交之后的 `main`**（`DELETE` + `POST`，`sha` 与 GET 校验；该 tag 是本轮我自己建的、无第三方冲突）；**Lean 侧 `submission-v1` 不动**——仍是论文所记的 `604cc403a1ac5dbdc5bdf70499d3aa7a1db9f8ea`。

# Round 6：Lean 快照 `57f69410`（PR #27–#133，**开 PR 数 1**）

## R6.1 目标快照（全部 `gh api` 现场核对，不是抄任务书）

- `git/ref/heads/main` = **`57f694102a3830565d614ef161d76ba1fa5177f4`**（与任务书一致，未再前移）。
- 冻结前状态：Lean 侧 `git/ref/tags/submission-v1` = `604cc403a1ac5dbdc5bdf70499d3aa7a1db9f8ea`（**commit 类型**，即论文 Round 5 记的提交）；论文仓 `main` = `364ba62bddd0525de63749452fdc0244ab397647`，其 `submission-v1` 同一 sha。
- PR 现场：`pulls?state=open` 只有 **#134**（`docs: post-#129 trim counts in docs/ + record that revert PR #130 was closed unmerged`）⟹ **开 PR 数 1**（只动 `docs/`，本轮不碰 `docs/`）；`closed` 侧 **#133** merged `16:10:25Z`、**#130** `merged_at = null`（关闭未合并，瘦身保留）、#132 `15:55:43Z`、#131 `15:52:06Z`。⟹ **PR 范围 `#27–#133`**。
- 门禁：run **`53163822679`**（Lean Action CI，`head_sha = 57f69410`，`conclusion = success`），gate 作业 `164630198083`，日志两行**逐字**（自己从作业日志抓的，不是抄通知）：
  `OK: Scanned 453 Lean files; zero sorry/admit/axiom/implemented_by/extern in code.`
  `OK: Audited 3413 declarations (120 axiom-free, 3293 using only subsets of ['Classical.choice', 'Quot.sound', 'propext']).`
- 树（`git/trees/57f69410?recursive=1`，494 blob、`truncated=false`）**自己重数**：`.lean` **454** = 自写 **146**（StringTheory 77 + Rules 28 + TensorGeometry 13 + UsageB 10 + Props 9 + Core 5 + 根 4）+ `Ports/` 44 + `Vendor/` 264；扫描 453 = 454 − `Audit.lean`（`BirkarProblem6/` 下 452 + 根 `BirkarProblem6.lean`）；`Audit.lean` 3795 行、**3413 条 `#print axioms`**：`BirkarProblem6.*` **3351**（StringTheory **1707**、Ports 649、Rules 602、TensorGeometry 220、UsageB 91、Core 66、Vendor 11、Problem6Instance 5）+ `OAI.*` 16 + Aglib 命名空间 46（42+2+1+1）= **3413**（$120+3293$）。相对 Round 5 的 `3376`：**+37，全部落在 StringTheory**。
- `docs/` 26 个 blob：`docs/tier4-proofs/` **15 份**（`00`–`13` + `README.md`），加 `docs/` 下 `NOVELTY.md`／`EVIDENCE.md`／`PROPOSITIONS.md` = **18 份**；另新增 `docs/HANDOFF.md`、`docs/LEVEL3-AGENDA.md`（#131）。

## R6.2 新模块 `Cy3Delta3Value.lean`（**37 条声明**，全部在 `Audit.lean` 里）

- `BirkarProblem6/StringTheory/Cy3Delta3Value.lean`（748 行，命名空间 `BirkarProblem6.StringTheory`，`import Mathlib` + `Cy3LctFNeZeroCancellation` + `BlowupLogDiscrepancy`）。
- 审计核对：37 条 `#print axioms` 逐条命中 **37/37**。**无公理 `119 → 120` 的唯一来源**：门禁日志里 `'BirkarProblem6.StringTheory.wLogDisc' does not depend on any axioms` 是这 37 条里**唯一**的一条无公理行，其余 36 条各只用 `propext`／`Classical.choice`／`Quot.sound` 的子集（如 `six_mul_wLogDisc_add_M_ge`、`A_ge_one_add_n_div_30`、`A_ge_one_add_x_div_12` 只用 `[propext, Quot.sound]`）⟹ 标准公理 `3257 → 3293 = +36`（$+36+1=+37$）。
- 声明清单（4 个 `def` + 33 条定理，按文件小节）：
  - §1 乘法界（L1）：`weightedOrd_le_mul_max_of_ord0`（`ord₀ p ≤ k ⇒ ord_w p ≤ k·max(c,d)`，**对一切权**）、`ood_g_le_five_mul_max`、`ood_f_le_three_mul_max`、`nat_le_of_weightedOrd_le`、`ord0_le_five_imp_ord_le`、`ord0_le_three_imp_ord_le`、`ood_g_five_mul_max_sharp`（`5·max(1,6j) = 30j`）。
  - §2 `A` 的下界（L2）：`wLogDisc`（`def`，`a+b+c+d−M`）、`six_mul_wLogDisc_add_M_ge`（`6(c+d) ≤ 6A+M`）、`A_ge_one_add_n_div_30`（`n+30 ≤ 30A`）、`A_ge_one_add_x_div_12`（`x+12 ≤ 12A`）。
  - §3 比值界（L3）：`ratio_ge_one_sixtieth_add_of_le_two_n`、`ratio_ge_one_over_36_add_of_le_three_x`。
  - §4 组装：`delta3_lower_of_ord0_g_le_five`、`delta3_lower_of_ord0_f_le_three`、`delta3_strict_lower_of_ord0_g_le_five`、`delta3_strict_lower_of_ord0_f_le_three`（两支都**严格** `> 1/60`）。
  - §5 取到族（L4）：`delta3F`（`= 0`）、`delta3G`（`= X 1 ^ 5 = t⁵`）、`weightedOrd_delta3G`、`weightedOrd_disc_delta3G`（`Δ = 27 t¹⁰`）、`delta3G_ord0_le_five`、`delta3_witness_A`（`A = j+1`）、`delta3_witness_n_nu`（`n = 30j ∧ ν = 60j`）、`delta3_witness_ratio`（`σ(w_j) = (j+1)/(60j)`）、`delta3_witness_limit`（`∀ε>0 ∃j≥1, (j+1)/(60j) < 1/60+ε`）。
  - §6 有界但不极小：`delta3NonMinG`（`= s¹⁸+t¹⁸`）、`weightedOrd_delta3NonMinG`、`weightedOrd_disc_delta3NonMinG`（`ν = 36c`）、`delta3NonMin_A`（`A = 1`）、`delta3NonMin_ratio`（`σ = 1/(36c)`）、`delta3NonMin_tendsto_zero`。
  - §7 L5：`ord0_disc_eq_min`（`3x ≠ 2y ⇒ ord₀Δ = min(3x,2y)`，**不用**初形假设）、`ord0_disc_le_ten_of_minimal`（`ord₀f ≥ 4 ∧ ord₀g ≤ 5 ⇒ ord₀Δ = 2·ord₀g ≤ 10`）、`ord0_disc_le_nine_of_ord0_f_le_three_ord0_g_ge_six`（`≤ 9`）、`delta3_fiber_floor`（`= kodaira_delta_lct_ge_one_sixtieth`）、`delta3_II_star_fiber_value`（`= kodaira_delta_lct_eq_one_sixtieth_II_star`）。
- **陈述的真实覆盖（逐条核对过文件头与签名，不是只看 docstring）**：
  1. **没有任何 `Prop` 字段式假设包**，也**没有 `sorry`**（门禁保证）；所有条件都是**定理的显式参数假设**：`c,d ≥ 1`、`1 ≤ wLogDisc …`、`M ≤ 3a`、`M ≤ 2b`、`ν ≤ 2n`／`ν ≤ 3x`、`0 < ν`。
  2. **`𝒞` 的类条件不在语句里，而是假设**：`g` 侧定理假设 `weightedOrd ![1,1] g ≤ 5`（即 `ord₀g ≤ 5`）、`f` 侧假设 `weightedOrd ![1,1] f ≤ 3`（`ord₀f ≤ 3`）；两者合起来覆盖 `¬(ord₀f ≥ 4 ∧ ord₀g ≥ 6)`。
  3. **次数界（`deg f ≤ 12`、`deg g ≤ 18`）在模块里根本不出现**——文件头明写两条乘法界「neither bound needs the degree bound」；因此「对 `𝒞` 成立」的读法只能是「对满足上述假设的一切 `(f,g)` 与一切正权成立」。
  4. **取到族只认证本地模型** `(f,g) = (0, t⁵)`；全局 `ℙ²` 实现（过原点 5 条直线 + 13 条一般位置直线之积、`deg g = 18`、逐点 `(4,6)`-极小）**未形式化**（文件头 §3 自己列明）。
  5. **L6（抵消支）未做**：文件头 §3 原话「the general uniform statement is the open item **L6** and is *not* formalized here」，且给出理由（`fNeZero_cancellation_ratio_unbounded` 使它不能从加权阶演算自动得到）⟹ 比值定理的条件 `ν ≤ 2n`／`ν ≤ 3x` **不自动成立**。
  6. **一处诚实更正**（模块 `A_ge_one_add_x_div_12` 的 docstring）：`13` 号 dossier 的中间结论「`M ≤ 3x/2`」**在一般情形不成立**（`x` 固定而 `a` 变大时 `M` 随之变大），结论 `A ≥ 1 + x/12` 仍真，证明改为两支（`2M ≤ 3x` 直接 `A ≥ c+d−M/6`；否则 `a ≥ M−x`、`b ≥ M/2` 给 `A ≥ c+d+M/2−x ≥ c+d−x/4`）。论文 §5.5 的推导已按两支重写，并写明这一更正。
  7. 全部结论在加权爆破层（`weightedOrd`／`wLogDisc`／`ℚ` 比值），无方案层 `IsKlt`/`IsLc`，无一般除子赋值。

## R6.3 本轮改了哪些文件

| 文件 | 改动 |
|---|---|
| `sec3.tex`（§5.5） | ① 推导句去掉 `m ≤ 3x/2`（改「得 `a ≥ m/3`、`b ≥ m/2`，故」）；② 括注改按两支（`2m ≤ 3x` / `2m > 3x`）+ **诚实更正**句，并把无抵消支的 `ν ≥ min(3x,2n)` 一句补上「`Cy3Delta3Value` 的两条比值定理把它写成显式假设 `ν ≤ 2n`／`ν ≤ 3x`，不在同一证明里推出」；③ 五格表第 4 行证据列加「L1–L5 已形式化（PR #133，37 条声明）」；④ **「状态、代价与诚实边界」整段重写**：「仓库侧尚无锁定该值的形式化……计划是五件……」→ **「已形式化（PR #133）」段**（模块路径、37 条声明、4 `def`+33 定理、无公理唯一来源 `wLogDisc`、逐件 L1–L5 到短名的对应）+ **「仍未做（诚实）」段**（L6 仍 `[H]`、全局 `ℙ²` 未形式化、无次数界语句、类条件是显式假设、P52 仍 `[OPEN]`、`13-delta3-final-value` 已随 #131 并入树） |
| `sec7.tex`（§9） | ① §9 开头 `17 份` → `18 份`；② 七行表后 `17 份……01–12` → `18 份……01–13`；③「后续分项的指向」：`00–12` → `00–13` 共 15 份（加 #131 的 `13` 与两个 `docs/` 文件、#132 改计数），并把「**尚未**并入的是 `13-delta3-final-value`……`agent/delta3-lock` 分支上（本快照 `main` 上两者都还没有）」改成「**两者现都已在 `main` 上**」+ 37 条声明的增量 + 「仍未进内核的是 L6 与全局实现」；④ 账本行「（一致 δ₃）」的「锁定形式化待做」改成「L1–L5 现已形式化（#133，37 条声明），L6 与全局实现仍未进内核」；⑤ `\paragraph{极小有界类上 δ₃=1/60}` 结尾的「五件计划（350–670 行、1–2 周）」改成「已由 #133 完成」+ L6 仍开放 + 全局实现未形式化；⑥ 优先级账本的计数换 `453`／`3413`／`120`／`3293`／`57f69410`／开 PR 数 1，门禁前后两行改 `a629e9e7` 的 489/3439/119/3320 ↔ 本快照 453/3413/120/3293 |
| `main.tex`（摘要中英） | 数字 `452 → 453`、`3376 → 3413`、`119 → 120`、`3257 → 3293`；各加一句**本轮新结果**（`Cy3Delta3Value`，#133，37 条声明，L1–L5 清单 + 取到族 + `II*` 取等 + 「有界但不极小 ⇒ 0」行 + **L6 仍 `[H]`、全局实现未形式化**）；中英各写明**无公理条数 `119→120` 是近几轮首次变化**及其唯一来源 |
| `appendixA.tex` | 快照段（`57f69410`、`#27–#133`、开 PR 数 1、run `53163822679`、`.lean` **454** = 146+44+264、扫描 **453**、`453 ≠ 454`、#130 关闭未合并/#131/#132/#133 一句）；两条门禁输出串（453 / 3413 / 120 / 3293）；前缀核对（`3351 + 16 + 46 = 3413`，StringTheory `1670 → 1707`，`+37`，**无公理首次变化**的来源与 `3257→3293`）；#129 瘦身记录保留并注明它对应的是 `604cc403`，句末补本轮不删文件（`453→454`／`452→453`／`3376→3413`）；角色表 StringTheory `76 → 77`、结果型 `58 → 59`、合计 **146 = 98+35+13**；计数段（`5+28+77+13+10+9+4=146`、节号 `113 → 114`、`…#133 新增的 1 个结果型`）；三表引言（`29 → 30` 个结果型模块）；第三张 `\tiny` 表标题 `#119–#129` → **`#119–#133`** 并**新增 `Cy3Delta3Value` 行**（`#133`、`delta3_witness_limit` / `delta3_lower_of_ord0_g_le_five` / `delta3NonMin_tendsto_zero`、`\S\ref{sec:delta3-value}`）；命名空间段（三个新模块，`Cy3Delta3Value` 取根命名空间 `BirkarProblem6.StringTheory`，加 `\allowbreak{}` 断词避免 overfull）；正文定理↔已审计声明表**新增 `δ₃` 行**；表后附注与对照表引言 `3376 → 3413`；许可段的 `.lean` 计数 `453 → 454`；未形式化项段（`𝒞` 上 1/60 的 L1–L5 已进内核，只剩 L6 与全局实现）+ **新增「本轮补记（#130–#133）」** 一句（含 `17 → 18` 份汇编与账本、`453→454`／`452→453`／`3376→3413`／`119→120`／`3257→3293`） |
| `refs.tex` | 只改 `BirkarRepo` 条目：`604cc403` / `53157835092` → **`57f69410` / `53163822679`**，`17` 份 → **`18`** 份，`00–12` → `00–13`；**仍 11 条**（其余 10 条一字未动） |
| `sec0.tex` | `thm:threshold-table` 的 (i) 补「锁定它的 L1–L5 已形式化，PR #133 `Cy3Delta3Value`，37 条声明，抵消支 L6 仍 `[H]`」；两处汇编计数 `17/14 → 18/15` 份、`01–12 → 01–13` |
| `main.pdf` | 三遍重编，**109 页** |
| `README.md` | 页数 `107 → 109`、`Underfull` `214 → 220`、Round 1–5 → **1–6**、快照段换 `57f69410`/`453`/`3413`/`120`/`3293`/`454=146+44+264`/开 PR 数 1/run `53163822679`、附录 A 描述换 146 模块（98/35/13）与三表 30 个模块；**新增 Round 6 整段** + 上传后补「现场漂移」段 |
| `sync-notes.md` | 本文件新增 Round 6 整段 |

**未改**：`sec1`、`sec2`、`sec4`、`sec5`、`sec6`；Lean 侧一字未动（`Cy3Delta3Value.lean`／`Audit.lean`／`NOTICE` 都没碰）；论文仓库的 `tier4-proofs/`、`docs/`、`paper30/`、`manuscript/` 一律未碰。

## R6.4 编译（三遍）

`xelatex -interaction=nonstopmode main.tex`（`I:\texlive\2025\bin\windows\xelatex.exe`），三个退出码 **0/0/0**；pass 3 后：`errors=0`、`undefined=0`、**`LaTeX Warning=0`**、`Overfull=0`、`Missing character=0`、`Font Warning=0`、`Underfull=220`（首建 221）；`Output written on main.pdf (109 pages)`。**基线对照**（把冻结的 `paper30b/` 11 个 `.tex` 从 `364ba62b` 抓下来在另一目录重编三遍）：**107 页**、`errors=0`、`LaTeX Warning=0`、`Overfull=0`、`Underfull=214`、`Package hyperref Warning=41`；本轮同样 **41** 条 `hyperref` 警告（`Token not allowed in a PDF string (Unicode)`，来自带数学的节标题书签，**与上一轮逐条同数**，为既有现象，非本轮引入）。页数 `107 → 109`（+2：§5.5 的新段落与附录新行）。过程中修掉 **1 处本轮自己引入的 overfull**（14.45549pt）：`appendixA` 命名空间句里新加的 `\texttt{Cy3Delta3Value}` 不可断行，改成带 `\allowbreak{}` 断词的写法后归零。

## R6.5 上传与冻结

9 个文件（`main.tex`、`sec0`、`sec3`、`sec7`、`appendixA`、`refs`、`main.pdf`、`README.md`、`sync-notes.md`）逐文件 `contents PUT`（`sha` 取自当时的 `git/trees/main?recursive=1`，body 用 **base64 + `UTF8Encoding($false)` 无 BOM** 的 JSON 文件 + `gh api --input`），每个响应的 `content.sha` 与本地按 **`sha1("blob <len>\0"+bytes)`** 算出的 blob sha 逐字节相同（本轮不用 `git hash-object`，因为工作区可能带 CRLF）；上传后抓全树复核 `paper30b/` **14/14** blob 与本地一致（`sec1`／`sec2`／`sec4`／`sec5`／`sec6` 未改、由旧 blob 保留）。**重指 tag（两仓都动）**：论文侧 `submission-v1` → 本轮上传后的 `main`；Lean 侧 `submission-v1` → **`57f694102a3830565d614ef161d76ba1fa5177f4`**（`DELETE` + `POST` 后按 `GET` 校验）。**新冻结对**：论文 `main` = 本轮提交 sha，Lean `57f694102a3830565d614ef161d76ba1fa5177f4`（run `53163822679`）。**未碰** `docs/`、`tier4-proofs/`、`paper30/`、`manuscript/`。

## R6.6 遗留与诚实边界

1. **L6（抵消支）仍是 `[H]`**：`Cy3Delta3Value` 的比值定理带显式假设 `ν ≤ 2n`／`ν ≤ 3x`，文件头自己写明该假设不自动成立。论文 §5.5／§9 已如实写「无条件等式还差 L6 这一步」。
2. **全局 `ℙ²` 实现未形式化**：取到族只在本地 `(0, t⁵)` 上认证；模块里**没有**次数界语句，`𝒞` 的类条件在每条定理里是显式假设。论文 §5.5 明写这一读法。
3. **一处中间结论的更正**（`m ≤ 3x/2` 不成立）已写进论文；`13` 号 dossier 的该句**未改**（本轮不碰 `docs/`），下一轮可考虑在 `docs/` 里记一句（本轮按规则不动）。
4. `docs/PROPOSITIONS.md` 仍停在 **P56**：`𝒞` 上 `δ₃ = 1/60` 与新行「有界但不极小 ⇒ 0」**仍无 P 编号**；P52 仍 `[OPEN]`、P51 仍 `[FALSE]`（现在缺的只是 L6 与全局实现）。
5. **`#134` 仍在开放**（只改 `docs/` 的 post-#129 计数）；若它合并，`docs/` 里的计数会再动，但 `.lean`／审计数不变 ⟹ 论文的 `453`／`3413`／`454` 口径不受影响。
6. 内核里的 `weightedOrd_disc_ge_min`（在 `StringTheory/Cy3LctFNeZeroCancellation.lean`，`Audit.lean` 的第 3600 行附近，已核）**没有**被 `Cy3Delta3Value` 接上：新模块的比值定理仍以**假设**形式写 `ν ≤ 2n`／`ν ≤ 3x`。论文 §5.5 已把这一点写明（不使用「已由内核判据推出」的说法）。

## R6.7 上传时现场漂移（**PR #134 在打 tag 后合并**）

**观察到的事实**：在 9 个文件上传完、`paper30b/` **14/14** 复核通过、两个 tag 都已 `DELETE`+`POST`+`GET` 校验之后，Lean 侧 `git/ref/heads/main` 又从 `57f69410` 前移到 **`a11342900b17c10303d4088c9d0c9350e0dd4ac6`**：`commits/a1134290` 的 message = `Merge pull request #134 from id5463/docs/trim-counts`；`compare 57f69410...a1134290` = **2 个提交 / 7 个文件 / 全在 `docs/`**（`EVIDENCE.md` +3−2、`FutureWork.md` +8、`HANDOFF.md` ±7、`LEVEL3-AGENDA.md` ±2、`NOVELTY.md` ±1、`PROPOSITIONS.md` ±1、`README.md` ±1），**`.lean` 文件 0 个**。`actions/runs?head_sha=a1134290` = run **`53164971266`**（`conclusion=success`），gate 作业 `164633825657` 的日志两行与本快照**逐字相同**：`Scanned 453` / `Audited 3413 declarations (120 axiom-free, 3293 …)`（自己抓日志核过）。⟹ 扫描/审计/`.lean` 三个数**一个不变**。

**处置**：(a) 论文记的仍是**被 tag 的那棵树**（`57f69410` + run `53163822679`），`453`／`3413`／`454`／`120`／`3293` 全部成立；(b) Lean 侧 `submission-v1` **不跟着前移**（`POST` 后 `GET` 复核 = `57f694102a3830565d614ef161d76ba1fa5177f4`）；(c) 为避免读者在 live `main` 上看到「开 PR 数 1」而困惑，附录 A 快照句改成「**打此快照 tag 时**开 PR 数 1：#134 只改 `docs/` 的计数，它在该 tag 之后也已合并（7 个 `docs/` 文件、0 个 `.lean`），live `main` 到 `a1134290`，其门禁运行 `53164971266` 的扫描/审计两行与本快照逐字相同」，README 加「Round 6 上传时的现场漂移」段；(d) 改了 `appendixA` 就要**三遍重编**（页数与诊断见下），再上传 `appendixA.tex`／`main.pdf`／`README.md`／`sync-notes.md` 四个文件（`content.sha` 与本地 `sha1("blob "+len+"\0"+bytes)` 逐个比对），再抓全树复核 `paper30b/` 14/14，最后把**论文侧** `submission-v1` 重指到这次（含漂移段的）`main`；(e) `docs/` 仍**不碰**（#134 的 docs-only 分支自己负责）。**重编结果**：仍 **109 页**，`errors=0`／`undefined=0`／`LaTeX Warning=0`／`Overfull=0`／`Missing character=0`、`Underfull=220`、`hyperref=41`（与上面同一份基线逐条同数）。

## R6.8 收尾订正（摘要里一句漏改的话）

**自己抓出来的残留**：中文摘要末尾还留着 Round 5 写的「该值的锁定形式化**仍待做**（约 $1$--$2$ 周的锁值包，加 $1$--$2$ 周闭抵消支）」，与 §5.5／§9 的本轮口径（L1--L5 已进内核）矛盾；英文摘要无对应句（只有 `The closing priority ledger lists what remains…`，仍成立）。**改法**：`main.tex:64` 那句改成「该值的锁定形式化**已由 PR #133 完成**（`Cy3Delta3Value`，37 条声明，L1--L5；`A ≥ 1 + x/12` 的一处中间结论被诚实更正为两支证明），抵消支 L6 仍待做（约 1--2 周，`[H]`），全局 `ℙ²` 实现未形式化」。改完**再三遍重编**：仍 **109 页**，`errors=0`／`undefined=0`／`LaTeX Warning=0`／`Overfull=0`／`Missing character=0`／`Underfull=220`／`hyperref=41`；上传 `main.tex`（`content.sha` = 本地 `sha1("blob "+len+"\0"+bytes)`，MATCH）与 `main.pdf`，再抓全树复核 `paper30b/` **14/14** 一致，最后把**论文侧** `submission-v1` 重指到这次 `main`（`DELETE` → `404` → `POST` → `GET` 校验）。**此后不再改任何文件**；本轮终态见下面的「终态」两行。

**终态（本轮，`GET` 复核）**：论文 `main` = **含本文件的这次提交**（`submission-v1` 与 `main` 同一 sha，自查 `gh api repos/id5463/birkar-problem6-paper/git/ref/tags/submission-v1`；记下两次中间 sha 以免误读：首轮 9 文件上传后是 `dfe8be8d`、漂移段后是 `1120b693`、摘要订正后是 `cbcf3631`，最后只补本节这一条）；Lean `submission-v1` = `57f694102a3830565d614ef161d76ba1fa5177f4`（run `53163822679`，`453`／`3413`／`120`／`3293`）；Lean `main` 已因 docs-only 的 **#134** 前移到 `a11342900b17c10303d4088c9d0c9350e0dd4ac6`（run `53164971266`，同样 `453`／`3413`）。**新冻结对 = 论文侧 `submission-v1` ＋ Lean `57f69410`**（tag 不跟随 main 移动）。

## R6.9 二次订正：把快照记到 live `main` `a1134290`（PR `#27`–`#134`，开 PR 数 0）

**依据与自查**（`gh api`，不是照抄通知）：Lean `git/ref/heads/main` = **`a11342900b17c10303d4088c9d0c9350e0dd4ac6`**；`pulls?state=open` **空 ⟹ 开 PR 数 0**；`pulls/134` = `merged_at 2027-01-01T16:19:47Z`（`docs: post-#129 trim counts in docs/ + record that revert PR #130 was closed unmerged`）、`pulls/133` = `16:10:25Z`、`pulls/130` = `closed` 且 `merged_at: null`。`actions/runs?head_sha=a1134290` = **`53164971266`**，`Lean Action CI`，`conclusion=success`，`created 16:19:50Z`、`updated 16:23:54Z`，gate 作业 `164633825657`，日志两行 **与 `53163822679`（head `57f69410`）逐字相同**：`OK: Scanned 453 Lean files; …` / `OK: Audited 3413 declarations (120 axiom-free, 3293 using only subsets of …)`。`compare 604cc403...a1134290`：**12 个提交 / 12 个文件**，其中 **`.lean` 只有 3 个**——`BirkarProblem6/StringTheory/Cy3Delta3Value.lean`（新增 +748）、`BirkarProblem6.lean`（+1 行 `import`）、`Audit.lean`（+48 行，其中 37 条 `#print axioms`）；其余 9 个是 `README.md` 与 `docs/`（`FutureWork.md` +51/−4、`EVIDENCE.md` +3/−2、`NOVELTY.md`/`PROPOSITIONS.md`/`docs/README.md` 各 ±1、新增 `HANDOFF.md` +431、`LEVEL3-AGENDA.md` +310、`docs/tier4-proofs/13-delta3-final-value.md` +277）。⟹「自 `604cc403` 以来唯一的 `.lean` 增量是 PR #133，#132 与 #134 是 docs-only」逐条成立；扫描/审计/`.lean` 三个数 **`453`／`3413`／`454` 不变**。

**一处口径更正（`docs/tier4-proofs/` 不是 20 份）**：实树 `git/trees/a1134290?recursive=1`（494 blob、`truncated=false`）里 **`docs/tier4-proofs/` = 15 份**（`00`–`13` + `README.md`）；`EVIDENCE.md`、`NOVELTY.md`、`PROPOSITIONS.md`、`HANDOFF.md`、`LEVEL3-AGENDA.md` **都在 `docs/` 下**（`docs/` 直属 10 份 + `docs/archive/` 1 份 + `docs/tier4-proofs/` 15 份 = 26 个 docs blob）。「20」这个数是 15 + 3 份账本 + 2 份交接文档才凑出来的，所以论文统一写「汇编、账本与交接文档 **20 份**」并**把路径写清**，不写「`tier4-proofs/` 20 份」。

**论文侧改动**（本轮只改 `.tex` 与 md，`docs/` 一字未碰）：

| 文件:行 | 改动 |
|---|---|
| `appendixA.tex:10` | 快照段改 **`a1134290`／PR `#27`–`#134`／开 PR 数 `0`**／门禁运行 **`53164971266`**（并写明其两行与 `53163822679`（`57f69410`）逐字相同）；拆掉上一版的「打 tag 时开 PR 数 1／live main 漂移到 a1134290」句；写明 `#133` 是自 `604cc403` 以来**唯一**的 `.lean` 增量（3 个 `.lean` 文件；12 个改动文件里其余 9 个是 `README.md` 与 `docs/`） |
| `appendixA.tex:14` | `#130--#132` → **`#130、#132、#134`** 只动 `docs/`、不增审计条目；瘦身记录末句改「本轮（`#130--#134`）不删 `.lean` 文件（`#132`／`#134` 只改 `docs/`）」 |
| `appendixA.tex:142` | 「本轮补记（`#130--#133`）」→ **`#130--#134`**；「汇编与账本 `17→18` 份」→ **「汇编、账本与交接文档 `17→20` 份**（`tier4-proofs` 的 `00`–`13` 加 `README.md` 共 15 份，加 `docs/` 三份账本与两份交接文档；#134 亦已合并，开 PR 数 0）」 |
| `sec7.tex:93`（§9 优先级账本） | 快照句改 **`a1134290`／PR `#27`–`#134`／开 PR 数 `0`**；「本快照的 `453`／`3413`（`120`／`3293`）」补上运行号 **`53164971266`**；`#130--#132` → `#130、#132、#134` |
| `sec7.tex:134`（§9 后续分项） | 「`#132` 修正 `docs/` 的瘦身后计数」→「**`#132` 与 `#134`** 修正…，**开 PR 数 `0`**」 |
| `sec7.tex:113` / `:7` | `18` 份 → **`20` 份**（并列出两份交接文档 `HANDOFF.md`／`LEVEL3-AGENDA.md`） |
| `sec0.tex:82` / `:86` | `18` 份 → **`20` 份**，§1 补引 `HANDOFF.md`、`LEVEL3-AGENDA.md`（`docs/` 下的路径写清） |
| `main.tex:64` / `:71`（摘要中英） | **上一版漏掉的两处**：摘要里仍写「`17` 份…`00`–`12`…`14` 份」→ 改为 **`20` 份…`00`–`13`…`15` 份**，并写出三份账本 + 两份交接文档 |
| `refs.tex:72` | `BirkarRepo`：`57f69410`／run `53163822679` → **`a1134290`／run `53164971266`**，`18` 份 → **`20` 份**（`00`–`13` 加 `README.md` 共 15，加 `docs/` 下三份账本与 `HANDOFF.md`／`LEVEL3-AGENDA.md`）；**仍 11 条** |
| `README.md` | 顶部「109 页」→ **110 页**、`Underfull` 220 → 216；快照段改 `a1134290`／`#27`–`#134`／开 PR 数 0／run `53164971266`／「`#133` 是唯一 `.lean` 增量」；Round 6 段四处计数同步（`57f69410`→`a1134290`、`#27–#133`→`#27–#134`、开 PR 1→0、run 号、`17→20` 份）；原「现场漂移」段改写为 **「Round 6 二次订正」**（记下两次口径、含 `docs/tier4-proofs/` 15 份的事实更正） |
| `sync-notes.md` | 本节（R6.9） |

**编译**：三遍 `xelatex`，退出码 **0/0/0**；`errors=0`、`undefined=0`、`LaTeX Warning=0`、`Overfull=0`、`Missing character=0`、`Font Warning=0`、`Underfull=216`、`hyperref=41`（与前几版逐条同数）；**`Output written on main.pdf (110 pages)`**（107 → 109 → **110**；多出的一页来自快照段/摘要/§9 的订正句）。无新增 overfull。

**冻结决定（写在明处）**：Lean 侧 `submission-v1` 重指到 **`a11342900b17c10303d4088c9d0c9350e0dd4ac6`**（不是 `57f69410`）。理由：它是 live `main`、自己的门禁运行 `53164971266` 绿且两行与本快照**逐字相同**，而 #134 是 docs-only ⟹ 它承载的 `.lean` 与 `57f69410` **逐字节相同**；论文写的 `453`／`3413`／`454`／`120`／`3293` 对它逐条成立，读者在 live `main` 上自查不会再看到「开 PR 数 1」。`57f69410`（run `53163822679`）作为前一个绿运行在附录里保留一句交叉引用。**tag 不跟随 main 前移**：以后 `main` 再动，论文侧与 Lean 侧都不自动更新。

**上传与复核**：逐文件 `contents PUT`（`sha` 取自当时 `git/trees/main?recursive=1`，base64 + `UTF8Encoding($false)` 无 BOM 的 JSON body + `gh api --input`），每个响应 `content.sha` 与本地 `sha1("blob "+len+"\0"+bytes)` **逐个相同**；上传后抓全树复核 `paper30b/` **14/14** blob 与本地一致；**论文侧 `submission-v1`** `DELETE`→`404`→`POST`→`GET` 校验到本节所在的 `main`；**Lean 侧 `submission-v1`** 同样 `DELETE`→`404`→`POST`→`GET` 校验 = `a11342900b17c10303d4088c9d0c9350e0dd4ac6`。**未碰** `docs/`、`tier4-proofs/`、`paper30/`、`manuscript/`、任何 Lean 文件、`Audit.lean`、`NOTICE`。
