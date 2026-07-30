# HyperSnips V2 LaTeX 配置

一套面向 VS Code [HyperSnips V2](https://github.com/Oskar-Idland/hsnips) 的 LaTeX 数学片段配置。配置文件为 [`latex.hsnips`](./latex.hsnips)，触发规则按数学写作流程分为 28 组。

## 一、语法说明

### 1. 安装与加载

1. 在 VS Code 中安装 HyperSnips V2。
2. 打开命令面板，运行 `HyperSnips: Open Snippets Directory`。
3. 将本仓库的 `latex.hsnips` 复制到打开的目录。
4. 保存后扩展通常会自动重载；也可运行 `HyperSnips: Reload Snippets`。

> [!IMPORTANT]
> 为避免扩展命令、配置目录和片段触发相互冲突，建议只保留 HyperSnips V2，不要同时安装其他分支或旧版 HyperSnips。

`latex.hsnips` 只作用于语言 ID 为 `latex` 的文档。若要在 Markdown 中使用，需要另建 `markdown.hsnips`。

### 2. 片段结构

普通片段的格式为：

```text
snippet 触发词 "说明" 标志
替换内容
endsnippet
```

例如：

```text
snippet RR "Real numbers" mA
\\mathbb{R}
endsnippet
```

- 触发词必填，普通触发词不能包含空格。
- 说明和标志可以省略；不要使用空说明 `""`。
- 以 `#` 开头的行是注释，本配置也用它们划分章节。

### 3. 标志

本配置主要使用以下组合：

| 写法 | 行为 |
| --- | --- |
| `A` | 在任意环境自动展开。 |
| `mA` | 仅在数学环境自动展开。 |
| `iAm` | 可出现在任意字符之后，仅在数学环境自动展开。 |
| `m` | 仅在数学环境生效，需要从补全列表选择或按 `Tab`。 |

其中 `A` 表示自动展开，`m` 表示数学环境，`i` 允许普通触发词出现在其他字符之后。

存在多个可匹配片段时，可在目标片段前使用 `priority 100` 提高优先级；该设置只作用于紧随其后的一个片段。本配置以此保证 `iden3` 等单位矩阵触发词先于通用数字下标规则展开。

### 4. 正则与 JavaScript 插值

正则触发器使用反引号，不使用 `/正则/` 或 `r` 标志：

```text
snippet `([A-Za-z])(\d)` "Auto subscript" mA
``rv = m[1]``_{``rv = m[2]``}
endsnippet
```

HyperSnips 会在正则末尾自动添加 `$`。`m[0]` 是完整匹配，`m[1]`、`m[2]` 是捕获组；两对反引号之间的 JavaScript 通过 `rv` 返回插入文本。

### 5. 制表位与选区

| 写法 | 作用 |
| --- | --- |
| `$1`、`${1}` | 第一个编辑位置。 |
| `${1:默认值}` | 带默认内容的编辑位置。 |
| `$2`、`${3}` | 后续位置，按编号用 `Tab` 跳转。 |
| `$0` | 最终光标位置。 |
| `${VISUAL}` | 最近一次选中的文本。 |

使用选区包装时，应先选中公式，再立即触发片段。HyperSnips 只会短暂保存选区。

### 6. LaTeX 依赖

HyperSnips 只插入源码，不会自动加载宏包。若要使用本配置的全部功能，请在导言区加入：

```latex
\usepackage{amsmath}
\usepackage{amssymb}
\usepackage{mathrsfs}
\usepackage{esint}
\usepackage{physics}
\usepackage{mhchem}
\usepackage{siunitx}
\usepackage{cancel}
\usepackage[no-math]{fontspec}
```

并定义：

```latex
% 微分符号
\def\d{\dd}

% dbar
\newcommand{\dbar}{\text{\dj}}

% 显示样式求和与求积
\newcommand{\dsum}{\mathop{\sum}\limits}
\newcommand{\dprod}{\mathop{\prod}\limits}

% 自然常数与虚数单位
\newcommand{\e}{\mathrm{e}}
\def\i{\mathrm{i}}
```

| 宏包 | 本配置中的用途 |
| --- | --- |
| `amsmath` | 提供 `align`、`gather`、`cases`、矩阵环境、`\boxed`、`\text`、`\dfrac`、`\boldsymbol`、`\implies`、`\impliedby` 等。 |
| `amssymb` | 提供 `\mathbb`、`\varkappa`、`\nexists`、`\square` 等扩展数学符号。 |
| `mathrsfs` | 提供 `\mathscr`；傅里叶变换片段 `FF` 使用 `\mathscr{F}`。 |
| `esint` | 提供闭合曲面积分符号 `\oiint`。 |
| `physics` | 提供 `\dd`、`\bra`、`\ket`、`\braket` 等微分与量子记号。 |
| `mhchem` | 提供化学式与同位素命令 `\ce`。 |
| `siunitx` | 提供数值与物理单位命令 `\SI`；本配置使用 `unit` 触发。 |
| `cancel` | 提供选区包装使用的 `\cancel` 和 `\cancelto`。 |
| `fontspec` | 使用 Unicode 字体，并通过 TU 编码提供 `\dj`，用于自定义 `\dbar`；`no-math` 避免调整默认数学字体设置，仅支持 XeLaTeX 和 LuaLaTeX。 |

> [!WARNING]
> 上述定义会覆盖 LaTeX 原有的 `\d` 和 `\i` 命令。

## 二、配置文件中的设置

未特别标注时，片段会在数学环境中自动展开；标注“按 `Tab`”的片段需要手动确认。

### 目录

| 编号 | 分组 | 编号 | 分组 |
| ---: | --- | ---: | --- |
| 1 | [创建环境](#1-创建环境) | 15 | [希腊字母](#15-希腊字母) |
| 2 | [创建数学环境](#2-创建数学环境) | 16 | [数学字体与特殊字母](#16-数学字体与特殊字母) |
| 3 | [分段与公式框](#3-分段与公式框) | 17 | [下标](#17-下标) |
| 4 | [集合与数集](#4-集合与数集) | 18 | [公式内文字](#18-公式内文字) |
| 5 | [大小与等价关系](#5-大小与等价关系) | 19 | [重音](#19-重音) |
| 6 | [箭头与逻辑推导](#6-箭头与逻辑推导) | 20 | [共轭与复数](#20-共轭与复数) |
| 7 | [常用运算符](#7-常用运算符) | 21 | [向量](#21-向量) |
| 8 | [分数](#8-分数) | 22 | [矩阵与数组](#22-矩阵与数组) |
| 9 | [幂次与根式](#9-幂次与根式) | 23 | [括号、范数与定界符](#23-括号范数与定界符) |
| 10 | [特殊函数](#10-特殊函数) | 24 | [物理](#24-物理) |
| 11 | [求和与求积](#11-求和与求积) | 25 | [量子力学](#25-量子力学) |
| 12 | [极限](#12-极限) | 26 | [化学](#26-化学) |
| 13 | [导数与微分算子](#13-导数与微分算子) | 27 | [选区包装](#27-选区包装) |
| 14 | [积分](#14-积分) | 28 | [通用正则改写](#28-通用正则改写) |

### 1. 创建环境

| 触发词 | 输出或用途 |
| --- | --- |
| `beg` | 生成联动编辑名称的 `begin` / `end` 环境。 |

### 2. 创建数学环境

| 触发词 | 输出或用途 |
| --- | --- |
| `mk` | 行内公式 `$...$`。 |
| `dmg` | `gather` 环境。 |
| `dma` | `align` 环境。 |

### 3. 分段与公式框

| 触发词 | 输出或用途 |
| --- | --- |
| `cases` | `cases` 分段结构。 |
| `box` | `\boxed{...}` 公式框；光标先位于框内，按 `Tab` 跳到框外。 |

### 4. 集合与数集

| 类别 | 触发词 | 输出或用途 |
| --- | --- | --- |
| 集合运算 | `and`、`or`、`minus`（按 `Tab`） | `\cap`、`\cup`、`\setminus`。 |
| 属于 | `in`、`notin`（按 `Tab`） | `\in`、`\not\in`。 |
| 包含关系 | `sub=`、`sup=` | `\subseteq`、`\supseteq`。 |
| 集合模板 | `eset`、`set` | 空集、花括号集合。 |
| 常用数集 | `CC`、`RR`、`ZZ`、`NN` | `\mathbb{C}`、`\mathbb{R}`、`\mathbb{Z}`、`\mathbb{N}`。 |

### 5. 大小与等价关系

| 触发词 | 输出 |
| --- | --- |
| `parallel` | `\parallel` |
| `===`、`!=` | `\equiv`、`\neq` |
| `>=`、`<=` | `\geq`、`\leq` |
| `>>`、`<<` | `\gg`、`\ll` |
| `similar`、`similar=` | `\sim`、`\simeq` |
| `prop` | `\propto` |

### 6. 箭头与逻辑推导

| 触发词 | 输出 |
| --- | --- |
| `<->` | `\leftrightarrow` |
| `->`、`to`（`to` 按 `Tab`） | `\to` |
| `!>` | `\mapsto` |
| `=>` | `\implies` |
| `=<` | `\impliedby` |

### 7. 常用运算符

| 触发词 | 输出 |
| --- | --- |
| `+-`、`-+` | `\pm`、`\mp` |
| `...` | `\dots` |
| `cdot`、`times` | `\cdot`、`\times` |
| `o+`、`ox` | `\oplus`、`\otimes` |

### 8. 分数

| 触发词 | 输出或用途 |
| --- | --- |
| `frac` | `\frac` 模板。 |
| `dfrac` | `\dfrac` 模板。 |
| `1dfrac` | 分子固定为 1 的 `\dfrac` 模板。 |

### 9. 幂次与根式

| 触发词 | 输出或用途 |
| --- | --- |
| 正则 ` \^` | 匹配一个 ASCII 空格和 `^`；删除该空格并生成通用幂次。示例：`x ^` → `x^{...}`。 |
| 正则 ` sr`、` cb`、` invs` | 匹配一个 ASCII 空格和对应后缀；删除该空格并生成平方、立方、负一次方。 |
| `sqrt`、`nrt` | 平方根、指定次数根式。 |

### 10. 特殊函数

| 类别 | 触发词 | 输出或用途 |
| --- | --- | --- |
| 三角函数正则 | <code>(^&#124;[^A-Za-z\\])sin </code>、<code>(^&#124;[^A-Za-z\\])cos </code>、<code>(^&#124;[^A-Za-z\\])tan </code>、<code>(^&#124;[^A-Za-z\\])cot </code> | 函数名前不能紧邻字母或反斜杠，末尾空格用于避开双曲函数前缀。 |
| 双曲函数 | `sinh`、`cosh`、`tanh`、`coth` | 双曲函数模板。 |
| 反三角函数 | `arcsin`、`arccos`、`arctan` | 反三角函数模板。 |
| 其他三角函数 | `csc`、`sec` | 余割、正割。 |
| 对数与指数 | `log`、`ln`、`lg`、`exp`、`Exp` | 对数与两种指数写法。 |
| 普通函数间距正则 | <code>\\(arcsin&#124;sin&#124;arccos&#124;cos&#124;arctan&#124;tan&#124;csc&#124;sec&#124;cot)([A-Za-gi-z])</code> | 在函数命令与后接字母之间插入空格；后接字母排除小写 `h`。 |
| 双曲函数间距正则 | <code>\\(sinh&#124;cosh&#124;tanh&#124;coth)([A-Za-z])</code> | 在双曲函数命令与后接字母之间插入空格。 |

### 11. 求和与求积

| 触发词 | 输出或用途 |
| --- | --- |
| `sum`、`dsum`、`prod`、`dprod` | 插入对应符号。 |
| `\sum`、`\dsum`、`\prod`、`\dprod`（按 `Tab`） | 带上下限和主体的完整模板。 |

### 12. 极限

| 触发词 | 输出或用途 |
| --- | --- |
| `infty` | `\infty`。 |
| `lim` | `\lim`。 |
| `\lim` | 带默认条件 `n \to \infty` 的完整模板。 |

### 13. 导数与微分算子

| 触发词 | 输出或用途 |
| --- | --- |
| `d/d` | 全导数分式。 |
| `pard` | 偏导数分式。 |
| `nabla`、`del` | `\nabla`。 |

### 14. 积分

| 触发词 | 输出或用途 |
| --- | --- |
| `int`、`dint` | 不定积分、定积分模板。 |
| `oint`、`oiint` | 闭合曲线积分、闭合曲面积分。 |
| `iint`、`iiint` | 二重、三重积分。 |
| `0infint`、`infint` | 从 0 或负无穷积分到正无穷。 |

### 15. 希腊字母

#### 15.1 小写字母

| 字母 | 触发词 | 输出 | 字母 | 触发词 | 输出 |
| --- | --- | --- | --- | --- | --- |
| Alpha | `@a` | `\alpha` | Beta | `@b` | `\beta` |
| Gamma | `@g` | `\gamma` | Delta | `@d` | `\delta` |
| Epsilon | `@e` | `\epsilon` | Zeta | `@z` | `\zeta` |
| Eta | `@h` | `\eta` | Theta | `@th` | `\theta` |
| Iota | `@i` | `\iota` | Kappa | `@k` | `\kappa` |
| Lambda | `@l` | `\lambda` | Mu | `@m` | `\mu` |
| Nu | `@n` | `\nu` | Xi | `@x` | `\xi` |
| Pi | `@p` | `\pi` | Rho | `@r` | `\rho` |
| Sigma | `@s` | `\sigma` | Tau | `@ta` | `\tau` |
| Upsilon | `@u` | `\upsilon` | Phi | `@f` | `\phi` |
| Chi | `@c` | `\chi` | Psi | `@y` | `\psi` |
| Omega | `@o` | `\omega` | | | |

Omicron 直接使用拉丁字母 `o`。

#### 15.2 大写字母

| 字母 | 触发词 | 输出 | 字母 | 触发词 | 输出 |
| --- | --- | --- | --- | --- | --- |
| Alpha | `@A` | `A` | Beta | `@B` | `B` |
| Gamma | `@G` | `\Gamma` | Delta | `@D` | `\Delta` |
| Epsilon | `@E` | `E` | Zeta | `@Z` | `Z` |
| Eta | `@H` | `H` | Theta | `@Th` | `\Theta` |
| Iota | `@I` | `I` | Kappa | `@K` | `K` |
| Lambda | `@L` | `\Lambda` | Mu | `@M` | `M` |
| Nu | `@N` | `N` | Xi | `@X` | `\Xi` |
| Pi | `@P` | `\Pi` | Rho | `@R` | `P` |
| Sigma | `@S` | `\Sigma` | Tau | `@Ta` | `T` |
| Upsilon | `@U` | `\Upsilon` | Phi | `@F` | `\Phi` |
| Chi | `@C` | `X` | Psi | `@Y` | `\Psi` |
| Omega | `@O` | `\Omega` | | | |

没有独立 LaTeX 命令的大写希腊字母输出对应拉丁字形；Omicron 直接使用 `O`。

#### 15.3 变体字母

| 触发词 | 输出 | 触发词 | 输出 |
| --- | --- | --- | --- |
| `@vare` | `\varepsilon` | `@varth` | `\vartheta` |
| `@vark` | `\varkappa` | `@varpi` | `\varpi` |
| `@varr` | `\varrho` | `@vars` | `\varsigma` |
| `@varphi` | `\varphi` | | |

### 16. 数学字体与特殊字母

| 触发词 | 输出或用途 |
| --- | --- |
| `bf`、`rm`、`cal` | `\mathbf{...}`、`\mathrm{...}`、`\mathcal{...}`。 |
| `LL`、`HH` | `\mathcal{L}`、`\mathcal{H}`。 |
| `FF` | `\mathscr{F}`，傅里叶变换。 |
| `TT` | `\mathcal{T}`，拓扑。 |

### 17. 下标

| 触发方式 | 输出或用途 |
| --- | --- |
| `_`（按 `Tab`） | 通用下标模板。 |
| 正则 `([A-Za-z])(\d)`，如 `x1` | `x_{1}`。 |
| 正则 `\\hat\{([A-Za-z])\}(\d)`，如 `\hat{x}1` | `\hat{x}_{1}`。 |
| 正则 `\\boldsymbol\{([A-Za-z])\}(\d)`，如 `\boldsymbol{x}1` | `\boldsymbol{x}_{1}`。 |
| 正则 `\\mathbf\{([A-Za-z])\}(\d)`，如 `\mathbf{x}1` | `\mathbf{x}_{1}`。 |

光标位于数字后、右花括号前，按 `Tab` 跳到下标外。

这里的 `[A-Za-z]` 表示一个拉丁字母，正则中的 `\d` 表示一位数字，与 LaTeX 的 `\d` 命令无关。

### 18. 公式内文字

| 触发词 | 输出或用途 |
| --- | --- |
| 正则 `\\text(?![a-zA-Z])` | 匹配后面不再跟字母的 `\text`，生成 `\text{...}`。 |
| `text` | 在数学环境任意位置生成 `\text{...}`。 |

### 19. 重音

| 类别 | 触发词 | 输出或用途 |
| --- | --- | --- |
| 通用模板 | `hat`、`bar`、`dot`、`ddot`、`tilde`、`und` | 对占位内容添加重音或下划线。 |
| 拉丁字母后缀正则 | `([a-zA-Z])hat`、`([A-Za-ce-gi-z])bar`、`([a-zA-Z])dot`、`([a-zA-Z])ddot`、`([a-zA-Z])tilde`、`([a-zA-Z])und` | 捕获一个拉丁字母并应用对应格式。 |
| 希腊字母命令后缀正则 | 第 28 节希腊字母候选组分别后接 ` hat`、` bar`、` dot`、` ddot`、` tilde`、` und` | 捕获一个已带反斜杠的希腊字母命令，并应用对应格式。 |

这些正则复用第 28 节“希腊字母名称补反斜杠”的第二捕获组，结构为“反斜杠 + 希腊字母命令 + ASCII 空格 + 后缀”。`bar` 的拉丁字母正则使用 `[A-Za-ce-gi-z]`，因此排除小写 `d` 和 `h`，不会误匹配 `dbar`、`hbar`。

### 20. 共轭与复数

| 触发词 | 输出 |
| --- | --- |
| `conj` | `^{*}` |
| `Re`、`Im` | `\mathrm{Re}`、`\mathrm{Im}` |

### 21. 向量

| 触发词 | 输出或用途 |
| --- | --- |
| `bm` | `\boldsymbol{...}` 模板。 |
| 正则 `([a-zA-Z])vec` | 捕获一个拉丁字母并生成粗体向量。 |
| 希腊字母向量正则 | 第 28 节希腊字母候选组后接 ` vec`；捕获已带反斜杠的希腊字母命令并生成粗体向量。 |
| `vec` | `\overrightarrow{...}` 模板。 |

### 22. 矩阵与数组

| 触发词 | 输出或用途 |
| --- | --- |
| `det` | `\det(...)` 模板。 |
| `trace` | `\mathrm{Tr}`。 |
| `pmat`、`bmat`、`Bmat` | 圆括号、方括号、花括号矩阵。 |
| `vmat`、`Vmat` | 单竖线、双竖线矩阵。 |
| `matrix`、`array` | 无定界矩阵、数组。 |
| 高优先级正则 `iden(\d)` | 捕获一位数字并生成对应阶数的单位矩阵。 |

### 23. 括号、范数与定界符

| 类别 | 触发词 | 输出或用途 |
| --- | --- | --- |
| 括号量 | `avg`、`norm`、`Norm` | 角括号、单竖线、双竖线。 |
| 取整与绝对值 | `ceil`、`floor`、`mod` | 上取整、下取整、绝对值。 |
| 普通定界符 | `(`、`{`、`[` | 包装最近选区或提供占位符。 |
| 自适应定界符 | `lr(`、`lr{`、`lr[`、<code>lr&#124;</code>、`lra` | `\left` / `\right` 定界符。 |

### 24. 物理

| 触发词 | 输出或用途 |
| --- | --- |
| `kbt` | `k_{B}T`。 |
| `unit`（按 `Tab`） | `\SI{数值}{单位}` 模板。 |

### 25. 量子力学

| 触发词 | 输出或用途 |
| --- | --- |
| `dag` | 上标 `^{\dagger}`。 |
| `bra`、`ket`、`braket`、`brakets`（按 `Tab`） | Bra、Ket 和内积模板。 |
| `outer` | `\ket{...}\bra{...}` 外积模板。 |

### 26. 化学

| 触发词 | 输出或用途 |
| --- | --- |
| `ce`（按 `Tab`） | `\ce{^{质量数}_{原子序数}元素}` 同位素模板。 |

### 27. 选区包装

| 触发词 | 输出或用途 |
| --- | --- |
| `U`（按 `Tab`） | `\underbrace` 包装并在下方添加说明。 |
| `O`（按 `Tab`） | `\overbrace` 包装并在上方添加说明。 |
| `B`（按 `Tab`） | `\underset` 下方标注。 |
| `C`（按 `Tab`） | `\cancel` 删除线。 |
| `K`（按 `Tab`） | `\cancelto` 带目标删除线。 |
| `S`（按 `Tab`） | `\sqrt` 包装。 |

先选中公式，再立即输入触发词并按 `Tab`。

### 28. 通用正则改写

#### 希腊字母名称补反斜杠

```regex
(^| |\\\(|\\\[|\$)(alpha|beta|gamma|delta|epsilon|varepsilon|zeta|eta|theta|vartheta|iota|kappa|varkappa|lambda|mu|nu|xi|pi|varpi|rho|varrho|sigma|varsigma|tau|upsilon|phi|varphi|chi|psi|omega|Gamma|Delta|Theta|Lambda|Xi|Pi|Sigma|Upsilon|Phi|Psi|Omega)
```

第一组匹配当前输入行开头、一个 ASCII 空格，或数学起始定界符 `$`、`\(`、`\[`；第二组匹配希腊字母名称。展开时保留第一组，并为第二组补上反斜杠。

#### 特殊符号名称补反斜杠

```regex
(^| |\\\(|\\\[|\$)(parallel|perp|partial|nabla|hbar|dbar|ell|infty|oplus|ominus|otimes|oslash|square|star|dagger|vee|wedge|subseteq|subset|supseteq|supset|emptyset|exists|nexists|forall|implies|impliedby|iff|setminus|neg|lor|land|bigcup|bigcap|cdot|times|simeq|approx)
```

边界规则与希腊字母相同，再为匹配到的特殊符号名称补上反斜杠。

#### 希腊字母命令后分隔

```regex
\\(alpha|beta|gamma|delta|epsilon|varepsilon|zeta|eta|theta|vartheta|iota|kappa|varkappa|lambda|mu|nu|xi|pi|varpi|rho|varrho|sigma|varsigma|tau|upsilon|phi|varphi|chi|psi|omega|Gamma|Delta|Theta|Lambda|Xi|Pi|Sigma|Upsilon|Phi|Psi|Omega)([A-Za-z])
```

当已经带反斜杠的希腊字母命令后紧跟拉丁字母时，在两者之间插入空格，例如 `\alphax` → `\alpha x`。

第 19、21 节复用第一条正则的希腊字母候选组。前两条补反斜杠规则只允许公式开头或 ASCII 空格后的名称触发，因此不会改写 `coexists` 等单词内部内容；捕获到的空格或数学定界符会原样保留。
