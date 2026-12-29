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
