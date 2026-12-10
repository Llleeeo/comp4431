# QB5 — Bayesian Network（16 marks）

已核对 PDF 第五题的原始数据。这道题主要考察 Joint Probability、Marginalization 和 Bayesian Inference。

## (a) Factorization [2 marks]

**Question:** Write down the factorization of the complete joint probability distribution.

根据每个 Node 及其 Parents：

| Node | Parents | Probability |
|--------|--------|--------|
| F | None | $P(F)$ |
| H | None | $P(H)$ |
| A | F, H | $P(A\mid F,H)$ |
| T | A | $P(T\mid A)$ |
| D | A | $P(D\mid A)$ |

最终答案：

$$
\boxed{
\begin{aligned}
P(F,H,A,T,D)={}&P(F)P(H)\\
&\cdot P(A|F,H)\\
&\cdot P(T|A)P(D|A)
\end{aligned}
}
$$

---

## (b) Joint Probability [2 marks]

**Question:** Calculate

$$
P(F=True,H=False,A=True,T=True,D=True)
$$

直接根据 (a) 的 Factorization：

$$
\begin{aligned}
P(F,\neg H,A,T,D)
={}&P(F)P(\neg H)\\
&\cdot P(A|F,\neg H)\\
&\cdot P(T|A)P(D|A)
\end{aligned}
$$

从 CPT 中读取对应概率：

| Probability | Value |
|--------|--------|
| $P(F)$ | 0.20 |
| $P(\neg H)$ | 0.70 |
| $P(A\mid F,\neg H)$ | 0.70 |
| $P(T\mid A)$ | 0.80 |
| $P(D\mid A)$ | 0.75 |

$$
=0.2\times0.7\times0.7\times0.8\times0.75
$$

$$
\boxed{=0.0588}
$$

---

## (c) Identify Variables [1 mark]

**Question:** Given $T=True,D=True$, identify the Query, Evidence and Hidden Variables when calculating:

$$
P(F=True|T=True,D=True)
$$

**标准答案：**

| Variable Type | Variables |
|--------|--------|
| Query Variable | F |
| Evidence Variables | T=True, D=True |
| Hidden Variables | H, A |

由于有两个 Binary Hidden Variables，因此接下来需要分别枚举：

$$
2^2=4\text{ combinations}
$$

---

## (d) Marginalization [6 marks]

**Question:** Calculate

$$
P(T=True,D=True|F=True)
$$

以及

$$
P(T=True,D=True|F=False)
$$

这就是之前 Lecture 9 中我们重点练习过的计算题。

### Step 1 — 推导通用公式

根据 Joint Probability：

$$
P(F,H,A,T,D)
$$

$$
=P(F)P(H)P(A|F,H)P(T|A)P(D|A)
$$

由于 F 已经是 Given Variable：

$$
P(H,A,T,D|F)=\frac{P(F,H,A,T,D)}{P(F)}
$$

约掉 $P(F)$，得到：

$$
P(H,A,T,D|F)
$$

$$
=P(H)P(A|F,H)P(T|A)P(D|A)
$$

最后对两个 Hidden Variables 进行 Marginalization：

$$
\boxed{
\begin{aligned}
P(T,D|F)=\sum_h\sum_a &P(h)P(a|F,h)\\
&\cdot P(T|a)P(D|a)
\end{aligned}
}
$$

注意，这一小问不需要乘 $P(F)$。

### Step 2 — Given F=True

首先固定 F=True，然后枚举 H 和 A 的四种情况。

**F = True**

```svg

```

**Case 1 — H=True, A=True**

$$
0.3\times0.9\times0.8\times0.75
=\boxed{0.1620}
$$

**Case 2 — H=True, A=False**

$$
0.3\times0.1\times0.1\times0.2
=\boxed{0.0006}
$$

**Case 3 — H=False, A=True**

$$
0.7\times0.7\times0.8\times0.75
=\boxed{0.2940}
$$

**Case 4 — H=False, A=False**

$$
0.7\times0.3\times0.1\times0.2
=\boxed{0.0042}
$$

考试时可以直接使用下面的表格展示计算过程：

| H | A | $P(h)$ | $P(a\mid F,h)$ | $P(T\mid a)$ | $P(D\mid a)$ | Product |
|--------|--------|--------|--------|--------|--------|--------|
| T | T | 0.3 | 0.9 | 0.8 | 0.75 | 0.1620 |
| T | F | 0.3 | 0.1 | 0.1 | 0.20 | 0.0006 |
| F | T | 0.7 | 0.7 | 0.8 | 0.75 | 0.2940 |
| F | F | 0.7 | 0.3 | 0.1 | 0.20 | 0.0042 |
| **Total** |  |  |  |  |  | **0.4608** |

$$
\boxed{P(T,D|F)=0.4608}
$$

### Step 3 — Given F=False

完全相同的计算过程，只是这一次固定 F=False。

**Case 1 — H=True, A=True**

$$
0.3\times0.6\times0.8\times0.75
=\boxed{0.1080}
$$

**Case 2 — H=True, A=False**

$$
0.3\times0.4\times0.1\times0.2
=\boxed{0.0024}
$$

**Case 3 — H=False, A=True**

$$
0.7\times0.1\times0.8\times0.75
=\boxed{0.0420}
$$

**Case 4 — H=False, A=False**

$$
0.7\times0.9\times0.1\times0.2
=\boxed{0.0126}
$$

| H | A | $P(h)$ | $P(a\mid\neg F,h)$ | $P(T\mid a)$ | $P(D\mid a)$ | Product |
|--------|--------|--------|--------|--------|--------|--------|
| T | T | 0.3 | 0.6 | 0.8 | 0.75 | 0.1080 |
| T | F | 0.3 | 0.4 | 0.1 | 0.20 | 0.0024 |
| F | T | 0.7 | 0.1 | 0.8 | 0.75 | 0.0420 |
| F | F | 0.7 | 0.9 | 0.1 | 0.20 | 0.0126 |
| **Total** |  |  |  |  |  | **0.1650** |

$$
\boxed{P(T,D|\neg F)=0.1650}
$$

---

## (e) Bayesian Inference [3 marks]

### (i) Calculate Evidence Probability

**Question:** Calculate $P(T=True,D=True)$.

根据 Law of Total Probability：

$$
P(T,D)=P(T,D|F)P(F)
$$

$$
+P(T,D|\neg F)P(\neg F)
$$

代入 (d) 的计算结果：

$$
=0.4608\times0.2+0.1650\times0.8
$$

$$
=0.09216+0.132
$$

$$
\boxed{P(T,D)=0.22416}
$$

### (ii) Calculate Posterior Probability

**Question:** Calculate $P(F=True|T=True,D=True)$.

直接使用 Bayes' Theorem：

$$
P(F|T,D)=\frac{P(T,D|F)P(F)}{P(T,D)}
$$

$$
=\frac{0.4608\times0.2}
{0.4608\times0.2+0.1650\times0.8}
$$

$$
=\frac{0.09216}{0.22416}
$$

$$
\boxed{P(F|T,D)=0.4111}
$$

### (iii) More likely faulty or not faulty?

因为 F 只有 True 和 False 两种状态：

$$
P(\neg F|T,D)=1-0.4111
$$

$$
\boxed{P(\neg F|T,D)=0.5889}
$$

**Prior vs Posterior Probability**

Before observing evidence

20%

80%

After observing T=True, D=True

41.11%

58.89%

Faulty

Not Faulty

**标准答案：**

The machine is more likely to be not faulty, since its posterior probability of being faulty is only 0.4111.

虽然观察到 Evidence 后，机器发生故障的概率从 20% 提升到了 41.11%，但仍然没有超过 50%。

---

## (f) Revised Bayesian Network [2 marks]

**Question:** Extend the network by introducing:

- Poor Maintenance (M), which directly influences Machine Fault (F).
- High Ambient Temperature (C), which directly influences Overheating (H).

因此增加两条 Directed Edges：

$$
M\rightarrow F
$$

$$
C\rightarrow H
$$

同时保留所有原有的 Edges。

橙色节点和箭头为新增的 Variables 和 Dependencies。

如果老师进一步要求写出新的 Factorization（本题没有要求），则为：

$$
\begin{aligned}
P(M,C,F,H,A,T,D)={}&P(M)P(C)\\
&\cdot P(F|M)P(H|C)\\
&\cdot P(A|F,H)\\
&\cdot P(T|A)P(D|A)
\end{aligned}
$$

---

# QB5 最终答案速查表

| Question | Final Answer | Marks |
|--------|--------|--------|
| (a) | $P(F)P(H)P(A\mid F,H)P(T\mid A)P(D\mid A)$ | 2 |
| (b) | 0.0588 | 2 |
| (c) | Query: F; Evidence: T,D; Hidden: H,A | 1 |
| (d) | $P(T,D\mid F)=0.4608$ |  |
|  | $P(T,D\mid\neg F)=0.1650$ | 6 |
| (e)(i) | 0.22416 |  |
| (e)(ii) | 0.4111 |  |
| (e)(iii) | More likely not faulty | 3 |
| (f) | Add $M\rightarrow F,\ C\rightarrow H$ | 2 |
| **Total** |  | **16** |

## 考前记住 Bayesian Network 的四步计算流程

**本题最容易出错的地方是 (d) 不乘 Prior Probability $P(F)$，而 (e) 必须乘 Prior Probability $P(F)$。** 区分这两步，整个 Bayesian Network 的计算流程就基本掌握了。
