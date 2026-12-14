# 科研论文写作 · Scientific Paper Writing

`$scientific-paper-writing` 是一个用于中英文科研论文写作的 Codex Skill。你可以从一组研究结果出发，选择论文主线、安排图表和章节，也可以带着已有稿件来润色、比较版本或模拟审稿。

它围绕三个问题组织论文。**研究回答了什么问题？哪些证据支持这个答案？这个答案改变了什么认识？** 通用规范适用于不同学科，另有量子计算专项检查和两篇物理论文的写作案例。

## 先看一个例子

假设你比较了两种量子算法，想知道摘要里的结论能写多强。安装后，可以把下面这段话直接发给 Codex。

```text
使用 $scientific-paper-writing 检查这句英文摘要。
原句：Our algorithm achieves an exponential quantum speedup.
已知结果：在 12、16、20、24 比特的测试实例中，相同采样预算下，
量子算法 A 的成功率均高于量子算法 B。没有经典算法对照或渐近复杂度证明。
请给出当前证据能支持的英文改写，并用中文解释修改理由。
```

一种有据可依的改写是

> At the same sampling budget, quantum algorithm A achieved a higher success rate than quantum algorithm B on the tested 12-, 16-, 20-, and 24-qubit instances.

这组数据支持的是给定预算下两种量子算法的成功率比较。它没有比较达到同一成功率所需的运行时间，也没有经典基准或渐近分析，因此无法推出指数级量子加速。

## 功能

| 你正在做什么 | 可以得到什么 |
| --- | --- |
| [确定主线与创新点](references/narrative.md) | 比较候选科学问题、直接证据和最强反驳，推荐主线并说明取舍。 |
| [规划章节与图表](references/sections.md) | 说明每节或每张图回答的问题、支撑的结论和与下一节的联系。 |
| [起草论文](SKILL.md) | 根据现有材料撰写摘要、引言、理论框架、结果或讨论，把待补信息与成稿分开。 |
| [翻译与分级修改](references/language.md) | 按指定范围调整文字和结构，保留限定条件、公式编号、LaTeX 命令及引文键。 |
| [比较多版稿件](references/narrative.md) | 按段落功能对齐版本，指出哪些内容值得保留、移动或补充。 |
| [模拟审稿](references/review.md) | 按影响程度列出问题，定位原句和证据，给出最小改法及保留更强结论所需的验证。 |
| [检查量子计算论文](references/quantum.md) | 核对复杂度、资源开销、成功概率、有限规模拟合、机制解释，以及数值模拟与硬件实验的区别。 |

## 安装到 Codex

以下方式任选一种。私有仓库需要 GitHub 访问权限。技能本身只包含 Markdown 和 YAML 文件，无需安装 Python 包或其他运行依赖。

### 用 Git 安装

在已配置 GitHub 访问权限的终端中运行。下面的命令适用于 Windows PowerShell、macOS 和 Linux，将技能安装到个人目录，供不同项目使用。

```sh
git clone https://github.com/LeeQY1996/scientific-paper-writing.git "$HOME/.agents/skills/scientific-paper-writing"
```

以后可以在同一台设备上更新。

```sh
git -C "$HOME/.agents/skills/scientific-paper-writing" pull --ff-only
```

### 下载 ZIP 安装

1. 在仓库首页选择 **Code → Download ZIP**，解压文件。
2. 将直接包含 `SKILL.md` 的文件夹改名为 `scientific-paper-writing`，保留其中的 `agents/` 和 `references/`。
3. 将整个文件夹放入个人目录 `~/.agents/skills/`。如果只想在一个项目中使用，放入该项目根目录下的 `.agents/skills/` 即可。

### 验证安装

在 Codex 中输入 `$`，查找 `scientific-paper-writing`，或直接试用上面的示例。如果技能没有出现，检查目录是否多套了一层。个人安装的入口应为 `~/.agents/skills/scientific-paper-writing/SKILL.md`。必要时重启 Codex。详见 [OpenAI 技能安装与发现说明](https://developers.openai.com/codex/skills/)。

如果你已在 `~/.codex/skills/` 等位置安装过同名技能，并且 Codex 能识别它，请更新已有副本，避免同时维护两份。

## 常用提示词

把研究材料附在提示词后，或指明当前项目中的文件。可以用中文提出要求、用英文交付论文正文。只需说明希望修改的范围，无需记住等级名称。

### 从结果确定主线

```text
使用 $scientific-paper-writing 阅读我提供的定理、数值结果和三张图。
比较“放宽理论假设”和“降低计算成本”两条主线。
分别列出直接证据、适用条件和可能的反驳，推荐一条作为全文主线。
再规划每张图要回答的问题。如果某条主线证据不足，请明确指出。
```

### 起草英文摘要

```text
使用 $scientific-paper-writing 根据下面的结果写一篇不超过 150 词的英文摘要。
面向相邻领域的读者，说明关键困难、解决思路、主要发现及其意义。
保留主定理的适用条件和实验比较基准。缺失信息单独列在摘要后。
```

### 控制修改幅度

| 级别 | 修改范围 | 适合的请求 |
| --- | --- | --- |
| L1 | 语言 | 只改语法和搭配，保留句序与主张强度。 |
| L2 | 段落 | 调整句序和衔接，让证据与解释更容易对应。 |
| L3 | 章节 | 重排段落，突出章节内的主次关系。 |
| L4 | 全文 | 重新定位贡献，联动调整标题、摘要和章节组织。 |

```text
使用 $scientific-paper-writing 修改 introduction.tex。
前两段只做 L1 英文润色，最后一段按 L2 调整句序，让贡献直接回应前文的挑战。
保留所有 \cite、\ref、自定义命令和数学符号。只返回修改后的 LaTeX。
```

### 比较两版引言

```text
使用 $scientific-paper-writing 比较下面的引言 A 和 B，暂不重写。
分别指出读者在哪一句首次理解核心问题、已有方法的局限和本文贡献。
推荐一版作为底稿，列出另一版值得保留的句子及建议插入位置。
```

### 投稿前模拟审稿

```text
使用 $scientific-paper-writing 审读这份论文，重点核对摘要和结论中的主张。
按严重程度列出问题，每条标明原文位置、直接证据、缺失条件和最小修改方案。
对需要补实验的地方，分别说明现有材料能支持什么，以及新增实验要区分哪些解释。
```

## 写作案例

- [非厄米本征值问题](references/non-hermitian.md)展示如何从物理图像引出数学定义，组织完整英文摘要，并写清算法效率所依赖的条件。
- [微扰量子模拟（PQS）](references/pqs.md)展示如何从成本公式提炼资源权衡，用图表组织结果，并区分目标系统规模、模拟资源与实际硬件规模。

案例中的英文段落是教学改写。案例的数据和结论只适用于各自的研究。只提供论文节选时，审读范围也限于可见材料，不能据此确认全文证明、实验复现或文献优先权。
