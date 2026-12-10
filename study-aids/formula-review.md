# COMP4431 Final — 考前公式速记大全

## Lecture 2 — Search Algorithms

### 1. A\* Search（P20–21）

$$
\boxed{f(n)=g(n)+h(n)}
$$

| 符号 | 含义 |
|--------|--------|
| $g(n)$ | Actual cost from start to current node |
| $h(n)$ | Estimated cost from current node to goal |
| $f(n)$ | Estimated total path cost |

**每次选择 Frontier 中 f-value 最小的节点。**

Admissible Heuristic：

$$
\boxed{0\leq h(n)\leq h^*(n)}
$$

不能高估实际剩余成本。

| Algorithm | Selection |
|--------|--------|
| BFS | FIFO Queue |
| DFS | LIFO Stack |
| Greedy Best-first | Minimum $h(n)$ |
| A\* | Minimum $g(n)+h(n)$ |

---

## Lecture 3 — Games

### 2. Minimax

$$
\boxed{V(MAX)=\max_i V(Child_i)}
$$

$$
\boxed{V(MIN)=\min_i V(Child_i)}
$$

从叶子节点向上计算。

### 3. Alpha-beta Pruning（P38–47）

$$
\boxed{\alpha=\max(\alpha,v)}
$$

$$
\boxed{\beta=\min(\beta,v)}
$$

| Node | 更新对象 |
|--------|--------|
| MAX | Alpha |
| MIN | Beta |

初始值：

$$
\alpha=-\infty,\qquad\beta=+\infty
$$

**剪枝条件：**

$$
\boxed{\alpha\geq\beta}
$$

子节点继承 Parent 的 Alpha 和 Beta，而不是重新初始化。

从左到右搜索时，满足剪枝条件就跳过当前节点右侧尚未访问的分支。

---

## Lecture 4 — Optimization, SA & GA

### 4. Simulated Annealing（P22–25）

这是必须区分 Maximization 和 Minimization 的公式。

**Maximization**

$$
\Delta E=f_{next}-f_{current}
$$

$$
P=\min(1,e^{\Delta E/T})
$$

ΔE > 0：Improvement

**Minimization**

$$
\Delta E=f_{next}-f_{current}
$$

$$
P=\min(1,e^{-\Delta E/T})
$$

ΔE \< 0：Improvement

记住：**对于 Worse Move，指数一定是负数，Acceptance Probability 一定小于 1。**

如果给出 Random Number $u$：

$$
u<P\Rightarrow Accept
$$

$$
u\geq P\Rightarrow Reject
$$

Temperature 越高，越容易接受 Worse Move。

### 5. Genetic Algorithm — Selection Probability（P34）

$$
\boxed{P_i=\frac{Fitness_i}{\sum_j Fitness_j}}
$$

适用于非负 Fitness、总 Fitness 大于零的 Fitness-proportionate Selection。

### 6. N-Queens

假设每列恰好放置一个 Queen：

| Calculation | Formula |
|--------|--------|
| Search Space Size | $n^n$ |
| Number of Immediate Successors | $n(n-1)$ |
| Total Pairs of Queens | $\displaystyle\frac{n(n-1)}2$ |
| Non-attacking Pairs | Total Pairs − Attacking Pairs |

对于 8-Queens：

$$
8^8=16,777,216
$$

$$
8(8-1)=56
$$

$$
\frac{8(8-1)}2=28
$$

### 7. Mutation Rate（P32）

讲义给出的典型范围：

$$
p_m\text{ between }\frac1{Population\ Size}
\text{ and }\frac1{Chromosome\ Length}
$$

---

## Lecture 5 — Constraint Satisfaction Problem

这一讲主要记算法顺序，而不是数学公式。

**MRV、Degree 是选择 Variable；LCV 是选择 Value。**

---

## Lecture 6 — Machine Learning

## 8. Entropy（P23–28）

$$
\boxed{H(D)=-\sum_{i=1}^{m}p_i\log_2p_i}
$$

对于 Binary Classification：

$$
H(D)=-p_+\log_2p_+-p_-\log_2p_-
$$

| Distribution | Entropy |
|--------|--------|
| 100% Yes | 0 |
| 50% Yes, 50% No | 1 |
| 75% Yes, 25% No | 0.8113 |
| ⅔ Yes, ⅓ No | 0.9183 |
| 80% Yes, 20% No | 0.7219 |

最大 Entropy：

$$
\boxed{H_{\max}=\log_2m}
$$

其中 $m$ 为 Class 数量。

计算器如果没有 $\log_2$，使用换底公式：

$$
\boxed{\log_2x=\frac{\ln x}{\ln2}}
$$

特别注意：

$$
0\log_20=0
$$

## 9. Information Gain（P29–40）

$$
\boxed{
IG(D,A)=H(D)-\sum_v\frac{|D_v|}{|D|}H(D_v)
}
$$

即：

$$
IG=Parent\ Entropy-Weighted\ Child\ Entropy
$$

ID3 选择 **Information Gain 最大**的 Attribute。

注意：进入下一层 Node 后，必须重新计算当前 Subset 的 Entropy，分母也必须使用当前 Subset 的样本数量。

## 10. K-means — Distance（P47）

Euclidean Distance：

$$
\boxed{d(x,\mu)=\sqrt{\sum_i(x_i-\mu_i)^2}}
$$

Squared Euclidean Distance：

$$
\boxed{d^2(x,\mu)=\sum_i(x_i-\mu_i)^2}
$$

比较距离大小时可以不进行开根号。

## 11. K-means — Update Centroid（P44–65）

$$
\boxed{\mu_k=\frac1{|C_k|}\sum_{x\in C_k}x}
$$

二维情况下：

$$
\mu_k=\left(\frac{\sum_i x_i}{n},
\frac{\sum_i y_i}{n}\right)
$$

先完成所有 Points 的 Assignment，再统一更新 Centroids。

## 12. Sum of Squared Errors（P70）

$$
\boxed{SSE=\sum_{k=1}^{K}\sum_{x\in C_k}
\|x-\mu_k\|^2}
$$

**SSE 使用距离的平方，不开根号。**

Elbow Method：选择 SSE 下降速度明显放缓时对应的 K。

---

## Lecture 7 — Neural Networks

这一讲的公式尤其重要。按照你已经熟悉的记号，**小写代表 Pre-activation，大写代表 Activation Output。**

## 13. Weighted Sum（P7）

$$
\boxed{s=\sum_i w_ix_i+b}
$$

每个 Neuron 只加一次 Bias。

## 14. Sigmoid（P8）

$$
\boxed{A=\sigma(s)=\frac1{1+e^{-s}}}
$$

Sigmoid Derivative：

$$
\boxed{\frac{\partial A}{\partial s}=A(1-A)}
$$

| Input | Sigmoid |
|--------|--------|
| 0 | 0.5 |
| 1 | 0.7311 |
| −1 | 0.2689 |
| 2 | 0.8808 |
| −2 | 0.1192 |

## 15. Loss Function（P10）

$$
\boxed{E=\frac12(Y-A)^2}
$$

对 Activation 求导：

$$
\boxed{\frac{\partial E}{\partial A}=A-Y}
$$

注意是 **A−Y，不是 Y−A**。

## 16. Output Neuron Backpropagation

$$
\frac{\partial E}{\partial w}
=\frac{\partial E}{\partial A}
\frac{\partial A}{\partial s}
\frac{\partial s}{\partial w}
$$

可以简化为以下三个公式：

$$
\boxed{\delta_o=(O-Y)O(1-O)}
$$

$$
\boxed{\frac{\partial E}{\partial w}=\delta_o x}
$$

$$
\boxed{\frac{\partial E}{\partial b}=\delta_o}
$$

这里的 $x$ 是该 Weight 对应的输入。如果是 Hidden Layer 到 Output Layer 的连接，输入就是 Hidden Activation $H$。

## 17. Hidden Neuron Backpropagation（P19–22）

$$
\frac{\partial E}{\partial H}=w_1\delta_1+w_2\delta_2
$$

多条 Backward Paths 的梯度贡献需要相加。

第一步：计算所有下游梯度贡献。

$$
\boxed{\frac{\partial E}{\partial H}
=\sum_jw_j\delta_j}
$$

第二步：乘以当前 Neuron 的 Sigmoid Derivative。

$$
\boxed{\delta_h=
H(1-H)\sum_jw_j\delta_j}
$$

第三步：计算需要更新的参数的 Gradient。

$$
\boxed{\frac{\partial E}{\partial w}=\delta_hx}
$$

$$
\boxed{\frac{\partial E}{\partial b}=\delta_h}
$$

## 18. Gradient Descent Update（P12–14）

$$
\boxed{w'=w-\alpha\frac{\partial E}{\partial w}}
$$

$$
\boxed{b'=b-\alpha\frac{\partial E}{\partial b}}
$$

其中 $\alpha$ 是 Learning Rate。

**所有 Gradient 都使用更新前的参数计算。** 不要用已经更新的 Weight 去计算 Hidden Layer Gradient。

**整个 Neural Network 计算流程**

---

## Lecture 8 — Deep Learning

## 19. Convolution

$$
\boxed{Z_{ij}=\sum_u\sum_v X_{i+u,j+v}K_{uv}+b}
$$

上式为 Stride=1、无 Padding、单 Channel 情况。

对应位置相乘，然后全部相加。按照讲义例题的约定，不翻转 Kernel。

## 20. CNN Output Size

这是你刚才一直在区分的取整公式。

$$
\boxed{O=\left\lfloor\frac{N+2P-K}{S}\right\rfloor+1}
$$

| Symbol | Meaning |
|--------|--------|
| N | Input Size |
| P | Padding |
| K | Kernel Size |
| S | Stride |

**向下取整（Floor）再加 1。**

如果是普通 Pooling，且没有 Padding：

$$
\boxed{O=\left\lfloor\frac{N-K}{S}\right\rfloor+1}
$$

当 $S=K$、$P=0$ 时可以简化为：

$$
O=\left\lfloor\frac NK\right\rfloor
$$

## 21. CNN Trainable Parameters

标准 Convolution Layer（包含 Bias）：

$$
\boxed{Params=(K_hK_wC_{in}+1)C_{out}}
$$

其中：

- $C_{in}$：Input Channels
- $C_{out}$：Number of Filters

Fully Connected Layer：

$$
\boxed{Params=(N_{in}+1)N_{out}}
$$

普通 Pooling 和 ReLU 都没有 Trainable Parameters。

## 22. ReLU（P20）

$$
\boxed{ReLU(x)=\max(0,x)}
$$

负数变成 0，正数保持不变。

## 23. Pooling（P21–23）

| Pooling Type | Formula |
|--------|--------|
| Max Pooling | $\max(x_1,\ldots,x_n)$ |
| Average Pooling | $\displaystyle\frac1n\sum_i x_i$ |
| Sum Pooling | $\displaystyle\sum_i x_i$ |

Pooling 改变 Spatial Dimensions，但普通 Spatial Pooling 不改变 Channel 数量。

## 24. Softmax（P25）

$$
\boxed{P_i=\frac{e^{x_i}}{\sum_j e^{x_j}}}
$$

必须记住：

$$
\boxed{\sum_iP_i=1}
$$

这也是你综合 MC 测试中的错题。

## 25. Epoch, Batch Size, Iteration（P33–35）

保留最后不完整的 Batch：

$$
\boxed{I_{epoch}=\left\lceil\frac NB\right\rceil}
$$

$$
\boxed{I_{total}=\left\lceil\frac NB\right\rceil E}
$$

$N$ 为样本数量，$B$ 为 Batch Size，$E$ 为 Epochs。

**向上取整（Ceiling），不加 1。**

**Batch / Epoch 公式对照**

Samples

[Input value unavailable]

Batch Size

[Input value unavailable]

Epochs

[Input value unavailable]

---

## Lecture 9 — Bayesian Network

## 26. Complementary Probability

$$
\boxed{P(\neg A)=1-P(A)}
$$

Conditional Probability 同样适用：

$$
\boxed{P(\neg A|B)=1-P(A|B)}
$$

## 27. Conditional & Joint Probability（P3–6）

$$
\boxed{P(A|B)=\frac{P(A,B)}{P(B)}}
$$

$$
\boxed{P(A,B)=P(A|B)P(B)}
$$

注意只有在 A、B Independent 时，才可以写：

$$
P(A,B)=P(A)P(B)
$$

## 28. Bayes' Theorem（P6–8）

$$
\boxed{P(A|B)=\frac{P(B|A)P(A)}{P(B)}}
$$

| Component | Probability |
|--------|--------|
| Posterior | $P(A\mid B)$ |
| Prior | $P(A)$ |
| Likelihood | $P(B\mid A)$ |
| Evidence | $P(B)$ |

## 29. Law of Total Probability

$$
\boxed{P(B)=P(B|A)P(A)+P(B|\neg A)P(\neg A)}
$$

因此可以直接使用：

$$
\boxed{
P(A|B)=
\frac{P(B|A)P(A)}
{P(B|A)P(A)+P(B|\neg A)P(\neg A)}
}
$$

## 30. Naive Bayes（P11–24）

Conditional Independence Assumption：

$$
\boxed{P(X_1,\ldots,X_n|C)=\prod_iP(X_i|C)}
$$

完整 Posterior Probability：

$$
\boxed{
P(C|X)=
\frac{P(C)\prod_iP(X_i|C)}
{\sum_cP(c)\prod_iP(X_i|c)}
}
$$

按照你习惯的方式，直接计算这个完整公式即可。

如果只要求 Predicted Class，则只需要比较分子。

## 31. Laplace Smoothing（P26–29）

$$
\boxed{P_{new}=\frac{c+1}{n+m}}
$$

其中：

| Symbol | Meaning |
|--------|--------|
| c | 当前事件出现次数 |
| n | 当前条件下的总样本数量 |
| m | Attribute 的 Possible Values 数量 |

例如原概率为 $0/5$，Attribute 有三个 Possible Values：

$$
P_{new}=\frac{0+1}{5+3}=\frac18
$$

老师 PPT P28 的例子对 **Class Prior 也进行了 Smoothing**。考试按照题目要求处理；如果使用讲义相同方法，二分类 Prior 的分母加 2。

## 32. Bayesian Network Factorization（P40–43）

$$
\boxed{P(X_1,\ldots,X_n)=
\prod_{i=1}^{n}P(X_i|Parents(X_i))}
$$

以老师 PPT 的 Alarm Network 为例：

$$
\boxed{
\begin{aligned}
P(B,E,A,J,M)={}&P(B)P(E)\\
&\cdot P(A|B,E)\\
&\cdot P(J|A)P(M|A)
\end{aligned}
}
$$

每个 Node 只需要考虑它的 Parents。

## 33. Marginalization（P44–49）

$$
\boxed{P(X)=\sum_hP(X,h)}
$$

对于两个 Hidden Variables：

$$
\boxed{P(X)=\sum_{h_1}\sum_{h_2}P(X,h_1,h_2)}
$$

如果有 $k$ 个 Binary Hidden Variables：

$$
\boxed{Number\ of\ Combinations=2^k}
$$

例如：

$$
\boxed{
\begin{aligned}
P(J,M|B)=\sum_e\sum_a &P(e)P(a|B,e)\\
&\cdot P(J|a)P(M|a)
\end{aligned}
}
$$

这里不乘 $P(B)$，因为 B 是已知条件，而且在这个 Network 中 B 是 Root Node，其 Prior 已经被约掉。

## 34. Bayesian Network — Final Inference

$$
\boxed{
P(B|J,M)=
\frac{P(J,M|B)P(B)}
{P(J,M|B)P(B)+P(J,M|\neg B)P(\neg B)}
}
$$

计算顺序：

特别注意：PPT P50–51 使用了假设的近似概率，考试时不要照搬那个数值，应该根据题目 CPT 完整枚举计算。

---

# 最后重点：容易混淆的公式

如果没有时间全部再看一遍，重点看这张表。

| 容易混淆的内容 | 正确公式 |
|--------|--------|
| SA — Maximization | $e^{\Delta E/T}$ |
| SA — Minimization | $e^{-\Delta E/T}$ |
| Entropy | $-\sum p_i\log_2p_i$ |
| Information Gain | Parent − Weighted Children |
| K-means SSE | $\sum d^2$ |
| Sigmoid | $1/(1+e^{-s})$ |
| Sigmoid Derivative | $A(1-A)$ |
| Loss Derivative | $A-Y$ |
| Output Delta | $(O-Y)O(1-O)$ |
| Hidden Delta | $H(1-H)\sum w_j\delta_j$ |
| Weight Update | $w-\alpha\delta x$ |
| Bias Update | $b-\alpha\delta$ |
| CNN Size | Floor + 1 |
| Iterations per Epoch | Ceiling |
| Softmax | $e^{x_i}/\sum_j e^{x_j}$ |
| Laplace Smoothing | $(c+1)/(n+m)$ |
| Bayes | Likelihood × Prior / Evidence |

SA 表中统一定义 $\Delta E=f_{next}-f_{current}$，指数公式用于 Worse Move。


资料说明：以上重新核对了 L2–9 的讲义内容；CNN 通用尺寸、Trainable Parameters、取整公式以及部分 Delta 简写是我们复习过程中使用的补充计算公式，并非全部在 PPT 中直接列出。严格来说，Admissible Heuristic 的核心条件是 $h(n)\leq h^*(n)$，非负是通常采用的搜索代价约定。
