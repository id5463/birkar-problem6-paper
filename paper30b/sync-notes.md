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
