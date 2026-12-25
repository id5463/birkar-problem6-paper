# Manuscript: Weierstrass Elliptic Calabi–Yau 上的截面–判别式除子规则

本目录包含由 `I:\birkar-paper-draft\paper-draft.md` 转换并按当前 `main`（PR #69 合并后最终冻结状态，`PRs #27–#69` 全部合入）与数学修正重写后的完整 LaTeX 手稿，**已在本机用 XeLaTeX 实际编译通过**。

当前审计快照：合并提交（HEAD）`72f16d9b515dc3ce13f2c6995fa39a3690121410`（短哈希 `72f16d9b515d`，PR #69；PRs #27–#69 全部合入，PR #18 已关闭未合并），门禁运行号 `51784571081`（`success`），119 个 Lean 文件扫描、1437 条声明审计（51 条无公理依赖，1386 条仅使用 `propext`/`Classical.choice`/`Quot.sound` 子集，`51+1386=1437`）。

## 文件

| 文件 | 作用 |
| --- | --- |
| `main.tex` | 主文件（标题、中文摘要、英文摘要、目录、第 1–8 节、`\input{refs}`）。含 preamble 与所有定理环境与宏定义。 |
| `refs.tex` | 内联自包含参考文献（`thebibliography` + `\bibitem`），由 `main.tex` 末尾的 `\input{refs}` 引入；不需要 `.bib` 文件，也不需要 BibTeX/Biber。 |
| `README.md` | 本编译说明。 |
| `../manuscript-notes.md` | 相对 `paper-draft.md` 的逐项修改记录、修正理由、快照更新记录与尚未解决事项（位于上一级目录 `I:\birkar-paper-draft\manuscript-notes.md`）。 |
| `main.pdf` 及 `main.aux/.log/.out/.toc` | 实测编译生成的 PDF（当前为 165 页）与辅助文件。可删除后用下面两次命令重新生成。 |

## 编译方法（必须使用 XeLaTeX）

中文正文使用 **`ctexart`** 文档类（`\documentclass[11pt]{ctexart}`），**必须用 XeLaTeX 编译**，不能用 `pdflatex`。

在本目录（`I:\birkar-paper-draft\manuscript`）下运行：

```bash
xelatex main.tex
xelatex main.tex
```

严格验证时也使用 `-interaction=nonstopmode -halt-on-error`（遇到错误立即停止，返回非零退出码）：

```bash
xelatex -interaction=nonstopmode -halt-on-error main.tex
xelatex -interaction=nonstopmode -halt-on-error main.tex
```

- 只需这两次 `xelatex`：第一次更新 `.aux` 中的 `\ref` 与 `\cite` 数据，第二次解析全部交叉引用、文献编号、目录与书签。无需运行 `bibtex` / `biber`。我们的实测第二次运行中 `main.out` 校验和不变（书签已收敛），无 `Rerun` 请求。
- 所有源文件均为 **UTF-8** 编码。中文排版依赖标准中文 TeX 环境（TeX Live 完整发行版或带 `ctex`/`xeCJK` 与 CJK 字体的发行版）。
- 若换到其他机器而中文配置特殊，可在 `\documentclass` 选项中按本机字体安装指定 `ctex` 的 `fontset`（本文件未硬编码 `fontset`，使用 `ctexart` 默认自动选择）。

## 宏包（严格限制在允许范围内）

文档类：`ctexart`。显式 `\usepackage` 只有以下 6 个：

- `amsmath`（数学环境、`aligned`、`\binom`、`\operatorname`、`\DeclareMathOperator` 等）
- `amssymb`（`\mathbb`、`\mathfrak`、`\nmid` 等 AMS 符号）
- `amsthm`（定理/命题/引理/推论/定义/例/注记/猜想/问题环境，以及无编号环境 `\newtheorem*{externaltheorem}{外部定理}`）
- `booktabs`（表格的 `\toprule`、`\midrule`、`\bottomrule`）
- `hyperref`（选项 `hidelinks`；提供书签、`\url`、`\href`、`\path`、`\texorpdfstring`、`\phantomsection`）
- `microtype`（XeLaTeX 下标准微调）

**没有**使用 `geometry`、`longtable`、`array`、`mathtools`、`enumitem`、`xcolor`、`caption` 等额外宏包。版面只使用了 TeX/LaTeX 内核参数与命令：`\pagestyle{plain}`（页码居中置底，避免长节标题进入页眉造成横向溢出）、`\setlength{\emergencystretch}{5em}`、`\tolerance=2000`、`\setlength{\parskip}{0pt}`（零段间距，保证分段小表拼接时外观连续）。

## 表格、长代码与路径的防溢出处理

1. **可跨页的小表格组**：为不使用 `longtable` 又避免“整张不可分 `tabular` 比一页还高、把内容挤出页面底部”，所有表格都用普通 `tabular` 的 `p{...}` 定宽列，并拆成 **81 个可独立分页的小型 `tabular`**（每组 1–2 行或约 950 源字符以内；表组 G/H 为保持短行每组 1 行，组间以段落分隔）。非末组底部带 `\midrule`、首组顶部带 `\toprule`、末组底部带 `\bottomrule`；由于组间段距为 0，同页上的小组连续时外观与原长表一致，跨页处则可在行间干净断开。
2. **Lean 声明名**：以 `\texttt{…}` 排印，下划线写为 `\_`；其中希腊字母（如 `subschemeι` 的 `ι`、`h0ω_vanish` 的 `ω`）用 `\ensuremath{…}` 内数学命令排印。避免在窄表格单元格的 `$…$` 数学公式里嵌入长 `\texttt`（数学 hbox 不易折行），相应位置改写为文本模式 `\texttt` 加短数学片段。
3. **软换行提示 `\allowbreak{}`**：在 `\texttt{…}` 内部的组件边界（下划线、点、驼峰边界、斜杠、连字符以及 40 位哈希内部）插入 `\allowbreak{}`：
   - 它是 penalty 0 加空组，**不打印任何字符、不加连字符**，只允许在需要时换行；
   - 写成带 `{}` 的形式是为了在 `\allowbreak` 后紧跟英文字母时终止控制词；
   - 核对标识符或哈希的连续拼写时，删除所有 `\allowbreak{}` 即逐字符还原（已通过脚本断言这一点）。
4. **长路径与长网址**：不超过 40 字符的路径用 `\path{…}`；更长的路径写成带上述换行提示的 `\texttt{…}`（所有下划线已转义）。`refs.tex` 中 OpenAI 预印本的超长 PDF URL 用短显示文本的 `\href{完整URL}{[PDF 链接]}` 给出，旁边紧邻该预印本的完整目录路径（可折行的 `\texttt`），既保留完整可点击链接又不撑破行宽。
5. **标题与署名宽度**：`ctexart` 的 `\maketitle` 把 `\author`/`\date` 放进不可折行的单行表单元，因此这两行保持简短；完整 40 位当前 merge commit 哈希与门禁 run 号在摘要和 §7.1 的当前快照框中完整给出。
6. **数学公式分行**：较宽的等式链和类型公式用 `amsmath` 的 `aligned` 手动分成 2–3 行，保证显示公式不超出文本宽度。
7. **书签清理**：含数学或 `\texttt` 的小节标题用 `\texorpdfstring` 提供纯文本 PDF 书签；PDF 书签字符串不含 TeX 上标 `^`。
8. **外部定理与旧书目合并**：ATG Corollary 5.8 与 SimAdelic Theorem 1.3 用无编号 `externaltheorem` 环境排印；旧稿 `Birkar2026`/`BirkarSecond` 合并为一个条目；Kollár 的 CT 231（`KollarModuli`）与 CT 200（`KollarMMP`）分开。

## 本机实测编译验证结果

最初任务书假定离线无 LaTeX 编译器；后续在本机找到了已安装的 TeX Live 2025 XeLaTeX（路径 `I:\texlive\2025\bin\windows\xelatex.exe`，另有并行代理曾试跑过一次），随即在最终源文件上实际运行了两遍 `xelatex -interaction=nonstopmode -halt-on-error main.tex`。

最终一遍 `main.log` 的核验结果（全部通过）：

- 两遍 `xelatex` 进程退出码均为 **0**；
- 以 `!` 开头的 LaTeX 错误数为 **0**（使用 `-halt-on-error` 也无中断）；
- 输出 `main.pdf`：**165 页**（实测 1,054,534 字节，约 1029 KB，随微调可能略有字节变化）；
- 未定义的 `\ref` 或 `\cite` 数为 **0**（无 `Reference ... undefined` / `Citation ... undefined` / `There were undefined references`）；
- 缺字警告 `Missing character` 数为 **0**（中文、数学符号与 `\ensuremath` 希腊字母全部有字形渲染）；
- `Overfull \hbox` 数为 **0**，`Overfull \vbox` 数为 **0**（横向与纵向均无溢出版心的盒子）；
- `rerunfilecheck` 报告 `main.out` 校验和与上一遍相同（目录与书签已收敛，无需第三遍）；
- 日志中剩余的仅有 **3 行良性字体形状替代提示**：`Font shape TU/SimSun(0)/b/it undefined`、`Font shape TU/lmtt/bx/it ... not available` 以及汇总行 `Some font shapes were not available, defaults substituted.`。它们来自定理标题/粗斜体位置请求的粗斜中文或粗斜等宽字体在本机字体集中无独立字形而自动替换默认形状；由于 `Missing character = 0`，**没有任何文字或符号丢失**。若将来想消除这三行日志提示，可在导言区配置相应粗斜字体替代形状，但不影响当前 PDF 的内容完整性。

此外，源文件在写稿过程中也通过了独立脚本静态检查（环境栈与花括号配对、数学模式闭合、`\texttt` 内部命令白名单、每个 `tabular` 每行的 `&` 数等于 `列数−1`、`\label` 无重复、`\ref`/`\cite` 闭合、`\allowbreak` 全部带 `{}` 等）。以实测编译结果为准时，以上零错误、零未定义引用、零缺字、零 Overfull 均已由真实 TeX 引擎确认。
