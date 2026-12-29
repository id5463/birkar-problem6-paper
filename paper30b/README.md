# paper30b：判别式的三个侧面（主稿）

主稿（重写版）把全文围绕一个对象组织：判别式 $\Delta=4f^3+27g^2$ 的**三个侧面** —— 几何侧面（$\pi^*\Delta\subset X$）、代数侧面（Sylvester 矩阵的行列式与 Fitting 理想）、算术侧面（同一张整张量的价格损失与 Frobenius 高度）。前两者由恒等式相连（$\det\Phi=\Delta$、$w(\Delta)=w(\det\Phi)$、$v_p(\Delta)=\sum_j v_p(d_j)$），第三者只给出单向界（接口常数精确、实例松弛、跨中心盲点）。规则 $D_c=\sigma+c\,\pi^*\Delta$、三条公理、十个 Kodaira 类的精确阈值、余维 2 的 $(4,6)$ 天花板 $1/(72m+60)$、去标记唯一性、射流/余核零规则与算例都是这条主线的取值或推论。

## 文件
- `main.tex`（导言区与 `\input` 顺序）、`sec0.tex`–`sec7.tex`（正文八节）、`appendixA.tex`（审计表）、`refs.tex`（11 条内联参考文献）
- `main.pdf`：XeLaTeX 三遍编译成品，63 页，0 error / 0 undefined / 0 overfull / 0 缺字

## 编译
```bash
cd paper30b
xelatex main.tex   # 三遍（含目录与交叉引用）
```
中文需 **XeLaTeX**；仅依赖 `amsmath, amssymb, amsthm, booktabs, hyperref, microtype`。

## 与形式化仓库的对应
Lean 仓库 `id5463/birkar-2612-25799-problem6`：`main` = `34f5ed59`（PR #27–#99 全部合并；`34f5ed59` 仅重许可，门禁运行 `52619115095` 在此提交上通过），门禁输出
`OK: Scanned 417 Lean files` / `OK: Audited 2236 declarations (58 axiom-free, 2178 standard)`；
`418` 个 `.lean` 文件 = 自写 `114` + 移植 `3` + 第三方引入 `301`。附录 A 给出 114 个自写模块的按目录角色分布（结果型 77 / 脚手架 24 / 退役 13）、退役清单、第三方来源与许可、正文定理与已审计声明的对照，以及 PR #94–#99 新增 9 个模块的对照表。

本轮（PR #94–#99）落地：T2-a 已做完（`WeierstrassLineBundles` / `WeierstrassAffPoleBound` / `WeierstrassPushforwardIso`：真层同构 `π_* O_X(dσ+nH)`、`H⁰(X, O_X(dσ)) ≃ₗ k`、`ℤ² ↪⁺ Pic(X)` 单射；满射与 `R¹π_*` 仍开放）、T3-a 部分做完（`WeierstrassSnapperNS`：一般 `N¹`/`N₁` 数值配对、`P²` 精确 Euler 特征、`X_{f,g}` 的 Snapper–Kleiman 三重交 `σ³=9, σ²H=-3, σH²=1, H³=0`；方案层 `Pic(X) →⁺ ℤ²` 满射与 Leray 仍开放）、T2-b 对 `C(P¹)` 闭合、T3-b / T3-c / Tier 4（`M_{1,1}` 粗模双射与 `Residual3` 7 条字段极小性）。仓库另已由 `MITNC-1.0` 重许可为 **Apache-2.0**（commit `34f5ed59`）。
