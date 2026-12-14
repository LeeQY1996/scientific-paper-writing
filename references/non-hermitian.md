# 案例一｜非厄米本征值问题

据 NonHermitian 版指南整理。下文英文均为教学改写。图号、公式号和问题编号沿用该案例，供理解写法。引用研究本身前须核对原论文。

## 1. 从科学问题出发

> Can quantum computers efficiently locate physically relevant eigenvalues of non-Hermitian many-body matrices?  
> We combine local eigenvalue detection with adaptive spectral search and establish BQP-completeness for a related decision problem.

研究动机来自开放系统弛豫和对称性破缺。缺口在于适用范围与复杂度保证。复谱、非正交本征矢及演化实现的困难解释了为什么现有厄米算法难以直接推广。把“怎样使用奇异值变换”放到解决方案中，问题本身就能独立成立。

## 2. 完整英文摘要与逐句功能

> Non-Hermitian spectra characterize important phenomena in quantum and classical systems. Yet classical calculations often become prohibitive for large many-body systems, and quantum methods for Hermitian matrices do not directly resolve complex spectra. Here, we develop a quantum algorithm for identifying eigenvalues near a reference line. By linking eigenvalue proximity to singular-value thresholds, we construct a fuzzy detector and combine it with adaptive spectral search. The algorithm has polynomial runtime under suitable access, conditioning, precision, and overlap assumptions. We further establish BQP-completeness for a related spectral decision problem. These results provide a route to studying relaxation gaps and symmetry breaking in quantum and classical systems.

第一句给背景，第二句分别点出规模与方法障碍。第三句交代算法输出。第四句解释局部检测和全局搜索如何配合。第五、六句拆开运行时间与相关判定问题的复杂度。末句落到具体应用。

如果读者还不清楚滤波器的用途，先写功能。

> We detect eigenvalues near a chosen point and use this detector to locate the relevant part of the complex spectrum.

把分块编码和量子奇异值变换（QSVT）的实现留到正文。压缩时优先保留决定算法效率的条件。

## 3. 引言如何比摘要多走一步

**从现象到任务**

> Non-Hermitian physics arises naturally in open systems and engineered platforms. Spectral properties govern phenomena such as relaxation and PT-symmetry breaking. Characterizing these spectra is therefore a central computational task.

**从任务到障碍**

> Classical spectral calculations face exponentially growing Hilbert spaces. Quantum algorithms for Hermitian eigenproblems encounter additional difficulties when the spectrum is complex. Existing approaches often require restrictive spectral assumptions or lack general performance guarantees.

**从障碍到贡献**

> Here, we address the line-gap problem using a local detector and a divide-and-conquer search. The detector tests for nearby eigenvalues, and the search uses each test to narrow the candidate region. We analyze the gate complexity and establish BQP-completeness for a related decision problem.

这里承认已有方法的适用领域，并解释了两个模块之间的信息流。若只写“此前没有算法”，会掩盖实谱方法、变分方法等已有工作的贡献。

## 4. 把直观图像变成可检验的问题

图 1 从实轴能隙过渡到复平面。环形谱到圆心的最小距离可以非零，但到穿过圆心并与谱相交的直线距离为零。读者由此理解为什么点隙和线隙需要不同定义。

令 $A\in\mathbb C^{N\times N}$，$A|v_j\rangle=\lambda_j|v_j\rangle$，$N=2^n$。区分矩阵维数 $N$ 与量子比特数 $n$。参考线 $L$ 的线隙为 $\min_j\operatorname{dist}(\lambda_j,L)$。

**问题 1** 给定谱范数不超过 1 的可对角化矩阵和参考线，在最小距离大于 $\varepsilon$ 的承诺下，以精度 $\varepsilon$ 估计距离参考线最近的一个本征值。案例随后取实轴为参考线且本征值虚部为正。把这一步写成简化设定，避免读者误认为它普遍成立。

对非正规矩阵，本征值和奇异值通常不同。由此引出下一节要解决的问题，怎样用较易检测的奇异值约束到谱的距离？

## 5. 一条不等式怎样写出三层含义

**局部动机**。高效搜索需要一种无需对角化就能识别附近本征值的检验。

**结果**。令 $A=P\Lambda P^{-1}$，$\|P\|\|P^{-1}\|\le K$，$C(\mu)=\sigma_{\min}(A-\mu I)$。案例式 (2) 给出

$$
C(\mu) \le \min_j |\mu-\lambda_j| \le K C(\mu).
$$

**认识**。最小奇异值可用来判断附近是否存在本征值。条件数上界 $K$ 控制定位误差的上界。

**意义**。局部阈值检测可以支撑复平面上的自适应搜索。可把式后的解释写成一句话。

> Equation (2) converts a complex-eigenvalue search into a singular-value threshold test, with conditioning controlling the uncertainty of localization.

在相应输入与重叠假设下，图 2(a) 用内外圆说明模糊检测器 FQED 的保证。内半径 $\varepsilon_{\rm th}$ 内有本征值时，以高概率返回真。除小概率失败外，返回真意味着外半径 $2K\varepsilon_{\rm th}$ 内有本征值。中间环带允许两种输出。图 2(b,c) 再解释如何更新并收缩候选区域。图展示保证的含义，保证本身来自论证。

## 6. 哪些结论需要分开写

- **效率**。案例给出的门复杂度为 $\widetilde O(K^2\varepsilon^{-1}\gamma^{-1}[K\varepsilon^{-1}(C_{\rm be}+n)+C_{\rm sp}])$。$\gamma$ 是初态与低奇异值子空间重叠的下界，两个成本项涉及输入访问和态制备。说明 $K,1/\varepsilon,1/\gamma$ 与输入成本如何随 $n$ 增长，再写关于 $n$ 的多项式时间结论。
- **困难性**。BQP 完全性针对相关的承诺判定问题 2。归约支持困难性，另一方向需说明量子算法的成员性保证。案例引理 2 连接本征矢重叠与低奇异值子空间重叠。不能把问题 2 的结论直接用作问题 1 所有实例的经典下界。
- **证据类型**。指南将图 1–3 分别用于定义、机制和应用，未报告数值或硬件验证。避免把理论优势写成已测得的加速。

## 7. 收束全文

> Our results identify singular-value thresholding as a route to quantum algorithms for complex spectral problems. The efficiency depends on spectral conditioning and access to suitable input states. Extensions to defective matrices and application-specific implementations remain important directions.

正文保留关键不等式和检测机制。案例把逆矩阵范数推导、引理证明及阈值滤波实现放入 End Matter。讨论可由线隙联系弛豫时间，明确哪些应用仍待实现。

指南标注的案例来源为 X.-M. Zhang, Y. Zhang, W. He, and X. Yuan, *Exponential Quantum Advantages for Practical Non-Hermitian Eigenproblems*, Physical Review Letters **135**, 140601 (2025). [DOI 10.1103/3n8f-k8pl](https://doi.org/10.1103/3n8f-k8pl)。
