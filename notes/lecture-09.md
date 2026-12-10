# Lecture 9. Bayes’ theorem and Bayesian networks

### Joint and conditional probability

- **Joint probability** $P(A,B)$ is the probability that both events occur.
- **Conditional probability** $P(A\mid B)$ is the probability of $A$ given that $B$ occurred.

**补充 · 读竖线** 竖线右边决定先筛哪一群。先筛出 $B$，再看里面有多少也满足 $A$。如果题目直接给人数，就用「同时符合 $A,B$ 的人数 ÷ 符合 $B$ 的人数」。反过来，求两件事都发生的概率时，用 $P(A,B)=P(B)P(A\mid B)$。

### Bayes’ theorem

$$
\underbrace{P(C\mid X)}_{\text{posterior}}
=\frac{\overbrace{P(X\mid C)}^{\text{likelihood}}\times\overbrace{P(C)}^{\text{prior}}}
{\underbrace{P(X)}_{\text{evidence}}}
$$

**补充 · 读公式** $C$ 是想判断的类别，$X$ 是已知的证据。先验 $P(C)$ 从全部记录里数类别。似然 $P(X\mid C)$ 在类别 $C$ 里面数符合 $X$ 的记录。分子是两者都满足的比例，分母是符合 $X$ 的比例。

![Bayes theorem](figures/bayes-theorem.png)

**Law of total probability** → 全概率公式

$$
P(X)=\sum_c P(X\mid C=c)P(C=c)
$$

**补充 · 什么时候加** 把类别分成互不重叠、合起来覆盖所有情况的几组。每组先算「属于这组且符合 $X$」的概率，再把各组相加。

![Total probability](figures/total-probability.png)

**补充例题 · Walks / Drives（课件 pp. 14–19）**

$X$ 是新样本的已知特征，图里用 Age 和 Salary 判断哪些记录跟它相似。30 条记录中有 10 条 Walks、20 条 Drives。圈出的 4 条相似记录中，3 条 Walks、1 条 Drives。

| 类别 | 先验 | 在该类别里符合 $X$ 的比例 | 两者都满足的比例 |
| --- | --- | --- | --- |
| Walks | $10/30$ | $3/10$ | $3/30$ |
| Drives | $20/30$ | $1/20$ | $1/30$ |

两类分数相加是 $P(X)=4/30$。Walks 的后验是 $(3/30)/(4/30)=3/4=75\%$，Drives 是 $(1/30)/(4/30)=1/4=25\%$，所以选 **Walks**。人数已知时，直接在圈出的 4 条里数即可。

### Naive Bayes classifier

**Naive Bayes classifier** is a supervised classification algorithm. Its key assumption is that the features are conditionally independent given the class label.

**补充 · 手算步骤** 每个类别写一行。先从全表算类别先验，再在该类别内逐一数各个特征，最后相乘。特征有几个，就乘几个条件概率。

$$
s(c)=P(C=c)\prod_i P(X_i=x_i\mid C=c)
$$

**Normalization** converts scores to probabilities. 只问预测类别时，选分数最大的一行。要写后验时，用该行分数除以所有类别的分数之和。

$$
P(C=c\mid X)=\frac{s(c)}{\sum_{c'}s(c')}
$$

**补充例题 · PlayTennis（课件 pp. 20–24）**

已知新样本是 Sunny、Cool、High、Strong。训练数据有 9 条 Yes、5 条 No。

- Yes → $\frac{9}{14}\times\frac29\times\frac39\times\frac39\times\frac39\approx0.00529$。
- No → $\frac{5}{14}\times\frac35\times\frac15\times\frac45\times\frac35\approx0.02057$。
- 所以预测 **No**。用原始分数归一化，$P(\text{No}\mid X)\approx79.54\%$。课件 p. 24 用先取近似值的分数得到 $80.5\%$，手算时保留分数到最后即可。

### Zero probability and Laplace smoothing

**Zero probability problem** 一个特征值在某类别里从未出现时，频率估计为 0，整行相乘的分数也会变成 0。

**M-estimate** adjusts estimated probabilities to avoid zero counts. **Laplace smoothing** adds 1 to the count of each possible value of an attribute.

$$
P_{\mathrm{Laplace}}(X_i=x_i\mid C=c)=\frac{c_{\mathrm{match}}+1}{n+m}
$$

![Laplace smoothing](figures/laplace-smoothing.png)

- $c_{\mathrm{match}}$ → number of matching observations within the given class（原笔记的 $c$）。
- $n$ → total observations within the given class.
- $m$ → number of possible values of the attribute.
- $k$ → additive count per possible value. Laplace smoothing uses $k=1$. If the question says to add $k$ to each value, the denominator is $n+km$.

**补充例题 · PlayTennis 加一平滑（课件 pp. 25–29）** No 类有 5 笔，Overcast 出现 0 次。Outlook 有 Sunny、Overcast、Rain 三个可能值，因此 $P(\text{Overcast}\mid\text{No})=(0+1)/(5+3)=1/8$。分母加 3，因为每个可能值都加了 1。课件这题也平滑了类先验，Yes 和 No 变成 $10/16$ 和 $6/16$。用新概率乘出两类分数约为 $0.01148$ 和 $0.00478$，所以预测 **Yes**。

### Bayesian network (BN)

- **Naive Bayes** assumes that features are conditionally independent given the class.
- **Bayesian network** can represent explicit dependencies among variables using a directed acyclic graph.
- **Nodes** represent random variables.
- **DAG** represents direct dependencies.
- **Conditional probability table (CPT)** gives each node’s probability distribution conditioned on its parents.

**Construction of a Bayesian network**

Identify variables → determine relationships → draw the graph → define CPTs.

**补充 · CPT 怎么查（课件 pp. 37–39）** 箭头从谁指进来，谁就是条件。$B$（盗窃）和 $E$（地震）是根节点，直接读 $P(B)=0.001$、$P(E)=0.002$。$B,E$ 都指向 $A$（警报），所以在 Alarm 表里用 $B$ 和 $E$ 的状态选一行。

**补充 · CPT 的数怎么来** 课件直接给了表格。有原始记录时，先筛出符合父节点条件的记录，再用其中目标事件发生的次数除以这组的总次数。比如 $P(A\mid\neg B,\neg E)=0.001$ 描述在「没盗窃、没地震」这组里，警报响的比例。

### 补充 · 联合概率和推断

当每个节点的状态都指定了，按下面的公式把各节点的概率相乘。根节点直接用自己的概率。

$
P(x_1,\ldots,x_n)=\prod_i P(x_i\mid\mathrm{parents}_i)
$

**补充例题 · 所有节点都指定（课件 p. 43）**

题目问「没盗窃、没地震、警报响，且 John 和 Mary 都来电」的概率。先固定五个节点的状态，每个节点用它的父节点查一次表，再把五个数乘起来。

$$
\begin{aligned}
P(\neg B,\neg E,A,J,M)
&=P(\neg B)P(\neg E)P(A\mid\neg B,\neg E)P(J\mid A)P(M\mid A)\\
&=0.999\times0.998\times0.001\times0.90\times0.70\\
&=0.00062811126.
\end{aligned}
$$

**这三个因子各算什么** $0.999\times0.998$ 先算「没盗窃、没地震」占全部情况的比例。再乘 $0.001$，保留这组里警报响的那一部分。p. 43 写了 $0.00062$，通常四舍五入到小数点后五位是 $0.00063$。

**补充例题 · 有节点没给状态（课件 pp. 45–51）**

求 $P(B\mid J,M)$ 时，只知道两人都来电。对 $B=T$ 和 $B=F$ 各算一遍。每遍把 Alarm 和 Earthquake 的四种组合都列出来，每种组合内相乘，四种组合之间相加。例如 $B=F$、$E=F$、$A=T$ 时，这一项是 $0.998\times0.001\times0.90\times0.70=0.00062874$，这里已固定 $B=F$，最后乘类先验时再乘 $P(\neg B)$。

| 已知 $E,A$ 的状态 | 对 $P(J,M\mid B)$ 的贡献 | 对 $P(J,M\mid\neg B)$ 的贡献 |
| --- | --- | --- |
| $E=T,\ A=T$ | 0.001197 | 0.0003654 |
| $E=T,\ A=F$ | 0.00000005 | 0.00000071 |
| $E=F,\ A=T$ | 0.5910156 | 0.00062874 |
| $E=F,\ A=F$ | 0.00002994 | 0.000498501 |
| Total | 0.59224259 | 0.001493351 |

$$
P(B\mid J,M)=
\frac{0.001\times0.59224259}
{0.001\times0.59224259+0.999\times0.001493351}
\approx28.42\%
$$

**课件数值说明** p. 50 额外假设 $P(J,M\mid\neg B)\approx0.0001$，p. 51 用这个假设算出约 $85.7\%$。分母中 $P(\neg B)$ 按根节点给定的先验应写 $0.999$。按原 CPT 枚举四种组合，得到上面的 $28.42\%$。

### Advantages of the Bayesian approach

- Can handle incomplete observations by reasoning over possible values of unobserved variables.
- Can represent causal relationships when the model’s causal assumptions are justified.
- Facilitates the use of prior knowledge.

### Quick review

**What is conditional probability?** The probability of an event given that another event has occurred.

**What is posterior probability?** The updated probability of a hypothesis after observing evidence.

**What is the key assumption of Naive Bayes?** All features are conditionally independent given the class label.

**Why use Laplace smoothing?** To avoid zero probabilities that eliminate an entire class score.

**What is a Bayesian network?** A probabilistic graphical model using a directed acyclic graph to represent dependencies among variables.

**What are the components of a BN?** Nodes, a directed acyclic graph, and conditional probability tables.

**What is inference?** Computing probabilities of query variables given evidence using a Bayesian network.

**How does a BN differ from Naive Bayes?** A BN can represent explicit dependencies among variables. Naive Bayes assumes class-conditional independence among features.
