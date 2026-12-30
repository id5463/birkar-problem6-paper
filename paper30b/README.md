# paper30b：判别式的三个侧面（主稿）

主稿（重写版）把全文围绕一个对象组织：判别式 $\Delta=4f^3+27g^2$ 的**三个侧面** —— 几何侧面（$\pi^*\Delta\subset X$）、代数侧面（Sylvester 矩阵的行列式与 Fitting 理想）、算术侧面（同一张整张量的价格损失与 Frobenius 高度）。前两者由恒等式相连（$\det\Phi=\Delta$、$w(\Delta)=w(\det\Phi)$、$v_p(\Delta)=\sum_j v_p(d_j)$），第三者只给出单向界（接口常数精确、实例松弛、跨中心盲点）。规则 $D_c=\sigma+c\,\pi^*\Delta$、三条公理、十个 Kodaira 类的精确阈值、余维 2 的 $(4,6)$ 天花板 $1/(72m+60)$、去标记唯一性、射流/余核零规则与算例都是这条主线的取值或推论。

## 文件
- `main.tex`（导言区与 `\input` 顺序）、`sec0.tex`–`sec7.tex`（正文九节）、`appendixA.tex`（审计表）、`refs.tex`（11 条内联参考文献）
- `main.pdf`：XeLaTeX 三遍编译成品，**75 页**，0 error / 0 undefined / 0 overfull / 0 缺字 / 0 字形替换警告

## 编译
```bash
cd paper30b
xelatex main.tex   # 三遍（含目录与交叉引用）
```
中文需 **XeLaTeX**；仅依赖 `amsmath, amssymb, amsthm, booktabs, hyperref, microtype`。

## 与形式化仓库的对应
Lean 仓库 `id5463/birkar-2612-25799-problem6`：`main` = `9e26e878`（PR #27–#114 全部合并；**#100 与 #107 仍为开放未合并**，本文不计入），门禁运行 `52736921775` 在此提交上通过，输出
`OK: Scanned 467 Lean files` / `OK: Audited 3227 declarations (114 axiom-free, 3113 standard)`；
`468` 个 `.lean` 文件 = 自写 `123` + 移植 `44` + 第三方引入 `301`。附录 A 给出 123 个自写模块的按目录角色分布（结果型 86 / 脚手架 24 / 退役 13）、退役清单、第三方来源与许可、正文定理与已审计声明的对照，以及 PR #94–#99 与 #101–#114 新增 18 个模块的对照表。

本轮（PR #101–#114）落地：T1-a 完成（`Residual4`：`Residual3` 的 7 条开放 `Prop` 在 `ℤ²` Snapper–Kleiman 格上降到 **3** 条，`hA'`/`hsigF`/`hkBF'`/`hnef` 变成定理，余 3 条各自独立）、T1-b 完成（`1/3444` 抬到理想与方案层：`wIdeal`、`cy3_v7_t41_scheme_certificate`；全局 `g₃₄₄₄` 仍 prose）、T2-a 下游（仿射基下降 + 纤维 `h⁰` 上半连续 + 两卡 Čech `H¹` 有限性；`R¹π_*`/Leray 仍开放）、T2-b 完成（任意曲线底 `C(B)` 的导子输入无条件；Mordell–Weil 有限生成仍开放）、T3-b 部分完成（A3 开轨迹修正与极大性、七个短式 Kodaira 分层的深度轨迹；`kltOpens`/`IsSlc`/`Flat(X→B)` 仍开放）、T3-a 交叉核对（Wall CY3 相交契约原生重述并被我们的数据满足，`calabiYauRiemannRochEuler = weierstrassCY3EulerChi` 无 1/2 因子）、Tier 4 部分（del Pezzo 格 `I_{1,r}` 的 `E(r)`/`Φ(r)` 计数表与 `DelPezzoFamily` 对齐；几何实例化未做）、以及 `f≠0` 抵消情形的**否定结论**（无一致比值下界；D1 `1/4` 对 D2 `3/14`）。仓库已由 `MITNC-1.0` 重许可为 **Apache-2.0**（commit `34f5ed59`，其后沿用）。
