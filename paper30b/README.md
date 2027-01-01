# paper30b：判别式的三个侧面（主稿）

主稿（重写版）把全文围绕一个对象组织：判别式 $\Delta=4f^3+27g^2$ 的**三个侧面** —— 几何侧面（$\pi^*\Delta\subset X$）、代数侧面（Sylvester 矩阵的行列式与 Fitting 理想）、算术侧面（同一张整张量的价格损失与 Frobenius 高度）。前两者由恒等式相连（$\det\Phi=\Delta$、$w(\Delta)=w(\det\Phi)$、$v_p(\Delta)=\sum_j v_p(d_j)$），第三者只给出单向界（接口常数精确、实例松弛、跨中心盲点）。规则 $D_c=\sigma+c\,\pi^*\Delta$、三条公理、十个 Kodaira 类的精确阈值、余维 2 的 $(4,6)$ 天花板 $1/(72m+60)$、去标记唯一性、射流/余核零规则与算例都是这条主线的取值或推论。

## 文件
- `main.tex`（导言区与 `\input` 顺序）、`sec0.tex`–`sec7.tex`（正文九节）、`appendixA.tex`（审计表）、`refs.tex`（11 条内联参考文献）
- `main.pdf`：XeLaTeX 三遍编译成品，**92 页**（Round 3 是 75 页），0 error / 0 undefined / 0 `LaTeX Warning` / 0 overfull / 0 缺字 / 0 字形替换警告（`Underfull` 176 条，全部来自附录 `\tiny` 表格与 `\sloppy` 段，无害）
- `sync-notes.md`：逐轮同步记录（Round 1–4）；`w1/w2/w3-notes.md` 是工作笔记，不上传

## 编译
```bash
cd paper30b
xelatex main.tex   # 三遍（含目录与交叉引用）
```
中文需 **XeLaTeX**；仅依赖 `amsmath, amssymb, amsthm, booktabs, hyperref, microtype`。

## 与形式化仓库的对应
Lean 仓库 `id5463/birkar-2612-25799-problem6`：`main` = `a0e437c4`（PR #27–#118 全部合并，**开 PR 数为 0**；#100 与 #107 在上一快照之后并入，故本轮首次计入本文计数），门禁运行 `53022355049` 在此提交上通过，输出
`OK: Scanned 478 Lean files; zero sorry/admit/axiom/implemented_by/extern in code.` / `OK: Audited 3412 declarations (119 axiom-free, 3293 standard)`；
`479` 个 `.lean` 文件 = 自写 `134` + 移植 `44` + 第三方引入 `301`（扫描 `478` = `BirkarProblem6/` 下 `477` + 根 `BirkarProblem6.lean`，不含 `Audit.lean`）。附录 A 给出 134 个自写模块的按目录角色分布（结果型 95 / 脚手架 26 / 退役 13）、退役清单、第三方来源与许可、正文定理与已审计声明的对照，以及 PR #94–#99、#101–#114 与本轮（#100、#107、#115、#116）新增 27 个结果型模块的两张对照表。

上一轮（PR #101–#114）落地：T1-a 完成（`Residual4`：`Residual3` 的 7 条开放 `Prop` 在 `ℤ²` Snapper–Kleiman 格上降到 **3** 条，`hA'`/`hsigF`/`hkBF'`/`hnef` 变成定理，余 3 条各自独立）、T1-b 完成（`1/3444` 抬到理想与方案层：`wIdeal`、`cy3_v7_t41_scheme_certificate`；全局 `g₃₄₄₄` 仍 prose）、T2-a 下游（仿射基下降 + 纤维 `h⁰` 上半连续 + 两卡 Čech `H¹` 有限性；`R¹π_*`/Leray 仍开放）、T2-b 完成（任意曲线底 `C(B)` 的导子输入无条件；Mordell–Weil 有限生成仍开放）、T3-b 部分完成（A3 开轨迹修正与极大性、七个短式 Kodaira 分层的深度轨迹；`kltOpens`/`IsSlc`/`Flat(X→B)` 仍开放）、T3-a 交叉核对（Wall CY3 相交契约原生重述并被我们的数据满足，`calabiYauRiemannRochEuler = weierstrassCY3EulerChi` 无 1/2 因子）、Tier 4 部分（del Pezzo 格 `I_{1,r}` 的 `E(r)`/`Φ(r)` 计数表与 `DelPezzoFamily` 对齐；几何实例化未做）、以及 `f≠0` 抵消情形的**否定结论**（无一致比值下界；D1 `1/4` 对 D2 `3/14`）。仓库已由 `MITNC-1.0` 重许可为 **Apache-2.0**（commit `34f5ed59`，其后沿用）。

本轮（Round 4，快照 `a0e437c4`，PR #100、#107、#115、#116、#117、#118）落地：仓库新增 **11 个自写 `.lean` 模块**（`Bl1SchemeGlued`、`Bl1LineBundleH0`、`P1xP1LineBundleH0`、`WeierstrassFibreGluedIrred`、`WeierstrassRelativeCanonicalSmooth`、`GaussianIntSplitting`、`WeierstrassCY3DemarkingResidual5`、`WeierstrassResidualGeometricBridge`、`MathQ1Q2Q3Certificates`、`FunctionFieldCBLangNeronSketch`、`WeierstrassLerayPicSketch`），审计声明 3227 → **3412**（StringTheory +177、TensorGeometry +8），并把 `docs/tier4-proofs/`（8 份 Tier-4 条件证明汇编）并入仓库。论文侧招标四条新内容：① `R¹π_*𝒪_X ≅ 𝒪_B(−3)` 的**数值强制**——已证欧拉特征闭式在 `a=0` 的线性 `3b` 与 `R⁰` 分解的二次项之差恰是 `−χ(𝒪_B(b−3))`，唯一强迫 `m=3`；两列 Leray 长正合 ⇒ `h^i(𝒪_X)=(1,0,0,1)`、`χ(𝒪_X)=0`（PR #107 已给条件形式：`WeierstrassHigherPushforwardInput`、`LerayTwoRowData`）；② 光滑轨迹 `U` 上 `h^{1,1}=2`、`h^{2,1}=272`、`b₂=2`、`b₃=546`、`e=2(2−272)=−540`，逐层纤维求和（`|C|=216` 个尖点、`p_a(Δ)=595`、`g(νΔ)=379`、`e(Δ∖C)=−972`）与模空间计数 `91+190−8−1=272` 两条独立路吻合，后者同时给「一般成员处 versal」；③ 两个否定结论——`Pic(X_{f,g})→⁺ℤ²` 的**满射**作为无量化词陈述为假（`k=ℂ`、`f=0`、`g=cq³` 时等纤维平凡而 `rank Pic ≥ 3`）、真正被消费的是**收缩** `r(P)=(P·F, P·ℓ+3P·F)`；一致 `δ₃` 在全体 `(f,g)` 上为假，两条机制均在核内钉死到权比值层（`f=0` 的 `g_m=s⁵t⁵(s+tᵐ)` 给 `1/(72m+60)`；抵消族 `(−3s²+sᵐ, 2s³)` 在权 `(2,3,2,0)` 上给 `1/(8+2m)` 且处处 `(4,6)`-极小，其纤维型 `I*_{m−2}` 的 `(1/2)/(n+6)` 逐字相等），且 HMX 的 ACC 不蕴含 `δ₃>0`；④ §9 的 Tier-4 账本改写为**条件定理**（七行表：条件命题／假设条数／结论强度 C0–C3／状态；`48→14` 条共用假设；四个「零」——几何实例化、族层、Hodge、三重 Torelli；七项中只有两项不需要新库：收缩与 `R¹` 的数值强制路线），并排印附录 B 的三段（条件定理形态 `\label{sec:t4-conditional}`、假设清单 `\label{rem:t4-hypotheses}`、状态声明）——**只排一处**：`sec7.tex`（编译 §9）第 99 行段之后，**不**同时排进 `sec5.tex`（编译 §7，是算术侧面，Tier 账本不在那里）。另有：`Residual4` 的三条残余字段被化成更弱等价物并接到 `Residual5`/`Residual6`（PR #115、#116）；`Bl_1 ℙ²` 的粘合概形 `bl1Scheme`、`L^m` 真线束与 `h⁰(Bl_1,L)=9`、`ℙ¹×ℙ¹` 的 `𝒪(a,b)` 真线束与 `h⁰` 公式、光滑轨迹上 `ω` 的无条件平凡性、每根纤维的拓扑不可约性、`ℤ[i]` 素理想分裂均已落地并计入本文。
