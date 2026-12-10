# Lecture 6. Machine learning and decision trees

### Machine learning and classification

- **Supervised learning** learns from labelled input-output examples.
- **Unsupervised learning** discovers patterns without known outputs.
- **Reinforcement learning** learns actions to maximize long-term reward.

**补充 · Classification** Classification predicts a categorical label for an unseen sample. Evaluate generalization on held-out data. With imbalanced classes, also check false positives and false negatives. A classifier could get 99% accuracy on data with 1% fraud by predicting every case as non-fraud.

### Decision tree, ID3 and entropy

**补充 · Decision tree** Internal node → test on an attribute. Branch → outcome of that test. Leaf → predicted class or class distribution. To classify a new sample, follow the tests from the root to a leaf.

**ID3** is a greedy heuristic search → choose the attribute with maximum information gain at the current node, then repeat on each branch. If all samples at a node have the same label, make it a leaf.

**Entropy** measures the uncertainty of the class labels at a node.

$$
H(C)=-\sum_i p_i\log_2 p_i,\qquad p_i=\frac{\text{count of class }i\text{ in }C}{|C|}
$$

**补充 · 手算** 纯节点的熵为 $0$，二分类各占一半时熵为 $1$ bit。$p_i=0$ 的项按 $0$ 处理。在 D82MS 上用 $\log_2 p=\log(p)/\log(2)$ 换底。

![Entropy](figures/entropy.png)

**Information gain** is the expected reduction in entropy caused by partitioning on this attribute.

$$
\mathrm{Gain}(C,a)=H(C)-\sum_{v\in\mathrm{Values}(a)}\frac{|C_v|}{|C|}H(C_v)
$$

**补充 · 手算顺序** 先数当前节点的 class labels 求父节点熵，再按候选属性分组，用每组自己的标签比例求子节点熵，按样本数加权后相减。往下递归时，所有计数和权重都用当前分支的数据。

**补充例题 · Credit risk（课件 pp. 15, 29–40）**

- **父节点** 14 笔资料，High 6、Moderate 3、Low 5。$H(C)\approx1.5306$ bits。
- **按 Income 分组** 三组样本数为 $4,4,6$，标签分布分别是 $4H$、$2H+2M$、$5L+1M$，所以熵分别为 $0,1,0.6500$。
- **加权并相减** 分裂后熵 $=\frac{4}{14}(0)+\frac{4}{14}(1)+\frac{6}{14}(0.6500)\approx0.5643$。$\mathrm{Gain}(\mathrm{Income})\approx0.9663$ bits。
- **选根节点** 按 p. 15 原始数据重算，Credit History、Debt、Collateral 的增益分别约为 $0.2657,0.0629,0.2060$，因此选择 **Income**。pp. 31–32 展开熵时漏了负号。p. 33 的 Debt 和 Collateral 数字与原表重算结果有出入，Income 的 $0.967$ 来自先把中间数值四舍五入。
- **在分支重复** $0–15k 的 4 笔全是 High，直接成为 High Risk 叶节点。$15–35k 分支只用该组的 4 笔继续算，Credit History 的增益 $=1-[\frac{2}{4}(1)+\frac{1}{4}(0)+\frac{1}{4}(0)]=0.5$，高于 Debt 和 Collateral，故选 Credit History。

### Clustering and K-means

**补充 · Clustering** Clustering groups similar samples without class labels. In K-means, each centroid is the mean of the points in its cluster.

**K-means** → initialization → assignment → update → convergence check

1. Initialize $K$ centroids.
2. Assign each point to its nearest centroid. Squared Euclidean distance gives the same assignment as Euclidean distance.
3. Update each centroid by taking the coordinate-wise mean of its assigned points.
4. Repeat assignment and update until cluster assignments no longer change.

**补充例题 · K-means 第一轮（课件 pp. 63–65）**

起始质心是 $\mu_1=(2,1)$、$\mu_2=(4,3)$。先用这两个质心分配所有点，再一起更新质心。

| Point | Squared distance to $\mu_1$ | Squared distance to $\mu_2$ | Cluster |
| --- | --- | --- | --- |
| $(1,2)$ | 2 | 10 | 1 |
| $(4,5)$ | 20 | 4 | 2 |
| $(7,8)$ | 74 | 34 | 2 |

更新后 $\mu_1=(1,2)$，$\mu_2=(5.5,6.5)$。再分配一轮，三个点都留在原来的 cluster，因此收敛。

### SSE, elbow method and limitations

**SSE (sum of squared errors)** measures the result of clustering. Sum each point’s squared distance to its own cluster centroid. K-means aims to minimize this within-cluster SSE. 上面例题用更新后质心算 SSE，得到 $0+4.5+4.5=9$。

$$
\mathrm{SSE}=\sum_{j=1}^{K}\sum_{x\in C_j}\lVert x-\mu_j\rVert^2
$$

**Elbow method** helps decide the value of $K$, i.e. how many clusters to use.

The elbow method plots SSE against different values of $K$ and selects the elbow point, where further increases in $K$ yield diminishing reductions in SSE. It is a heuristic method. In the lecture example (p. 72), the elbow is at $K=5$.

**Limitations of K-means** $K$ must be specified. K-means can struggle with clusters of different sizes or densities, or with non-globular shapes. It is sensitive to outliers.

Increasing K generally reduces SSE, but too many clusters may lead to meaningless partitioning. The elbow method balances clustering quality and the number of clusters by selecting the point beyond which further reductions in SSE become marginal.
