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
