# paper30b：判别式的三个侧面（60 页主稿）

主稿（重写版）把全文围绕一个对象组织：判别式 $\Delta=4f^3+27g^2$ 的**三个侧面** —— 几何侧面（$\pi^*\Delta\subset X$）、代数侧面（Sylvester 矩阵的行列式与 Fitting 理想）、算术侧面（同一张整张量的价格损失与 Frobenius 高度）。前两者由恒等式相连（$\det\Phi=\Delta$、$w(\Delta)=w(\det\Phi)$、$v_p(\Delta)=\sum_j v_p(d_j)$），第三者只给出单向界（接口常数精确、实例松弛、跨中心盲点）。规则 $D_c=\sigma+c\,\pi^*\Delta$、三条公理、十个 Kodaira 类的精确阈值、余维 2 的 $(4,6)$ 天花板 $1/(72m+60)$、去标记唯一性、射流/余核零规则与算例都是这条主线的取值或推论。

## 文件
- `main.tex`（导言区与 `\input` 顺序）、`sec0.tex`–`sec7.tex`（正文八节）、`appendixA.tex`（审计表）、`refs.tex`（11 条内联参考文献）
- `main.pdf`：XeLaTeX 三遍编译成品，60 页，0 error / 0 undefined / 0 overfull / 0 缺字

## 编译
```bash
cd paper30b
xelatex main.tex   # 三遍（含目录与交叉引用）
```
中文需 **XeLaTeX**；仅依赖 `amsmath, amssymb, amsthm, booktabs, hyperref, microtype`。

## 与形式化仓库的对应
Lean 仓库 `id5463/birkar-2612-25799-problem6`：`main` = `f98bb82b`（PR #27–#93 全部合并），门禁输出
`OK: Scanned 408 Lean files` / `OK: Audited 2074 declarations (57 axiom-free, 2017 standard)`；
`409` 个 `.lean` 文件 = 自写 `105` + 移植 `3` + 第三方引入 `301`。附录 A 给出 105 个自写模块的角色表（表内 92 行 + 表后附注 13 条；结果型 68 / 脚手架 24 / 退役 13）、退役清单、第三方来源与许可、以及正文定理与已审计声明的对照。
