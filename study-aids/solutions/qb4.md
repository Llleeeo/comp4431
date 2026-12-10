# QB4 — Machine Learning & Decision Tree

**Total: 14 marks**

这道题主要考察 ID3 Algorithm。最重要的是，每次选择新的 Attribute 时，都必须根据**当前 Node 包含的数据**重新计算 Entropy 和 Information Gain。

## (a) Classification vs Clustering [2 marks]

**Question:** Identify the type of machine learning used in this problem. Explain the difference between classification and clustering using an appropriate example.

**标准答案：**

This is supervised learning (classification). Classification assigns data to predefined classes using labelled training data, while clustering groups similar unlabelled data without predefined class labels.

For example, predicting whether a customer will purchase a product is classification, while grouping customers based on their purchasing behaviour is clustering.

## (b) Initial Entropy [2 marks]

原始 Dataset：

| Customer | Income | Member | Promotion | Purchase |
|--------|--------|--------|--------|--------|
| C1 | Low | No | No | Yes |
| C2 | Low | No | Yes | Yes |
| C3 | Low | Yes | No | Yes |
| C4 | Low | Yes | Yes | No |
| C5 | High | No | No | No |
| C6 | High | No | Yes | No |
| C7 | High | Yes | No | Yes |
| C8 | High | Yes | Yes | No |

统计 Target Class：

- Yes = 4
- No = 4

因此：

$$
H(D)=-\frac48\log_2\frac48-\frac48\log_2\frac48
$$

$$
\boxed{H(D)=1}
$$

---

## (c) Calculate Information Gain & Select Root Node [4 marks]

Information Gain 的公式：

$$
IG(D,A)=H(D)-\sum_v\frac{|D_v|}{|D|}H(D_v)
$$

现在分别计算三个 Attributes。

### Attribute 1 — Income

**Income**

8 samples: 4 Yes, 4 No

```svg

```

$$
H(Low)=-\frac34\log_2\frac34-\frac14\log_2\frac14
$$

$$
=0.8113
$$

$$
H(High)=-\frac14\log_2\frac14-\frac34\log_2\frac34
$$

$$
=0.8113
$$

Weighted Entropy：

$$
H(D|Income)=\frac48(0.8113)+\frac48(0.8113)
$$

$$
=0.8113
$$

Information Gain：

$$
\boxed{IG(Income)=1-0.8113=0.1887}
$$

### Attribute 2 — Member

**Member**

```svg

```

$$
H(Member=No)=1
$$

$$
H(Member=Yes)=1
$$

Weighted Entropy：

$$
H(D|Member)=\frac48(1)+\frac48(1)=1
$$

Information Gain：

$$
\boxed{IG(Member)=1-1=0}
$$

### Attribute 3 — Promotion

**Promotion**

```svg

```

$$
H(Promotion=No)=0.8113
$$

$$
H(Promotion=Yes)=0.8113
$$

Weighted Entropy：

$$
H(D|Promotion)=\frac48(0.8113)+\frac48(0.8113)
$$

$$
=0.8113
$$

Information Gain：

$$
\boxed{IG(Promotion)=0.1887}
$$

### Select Root Node

| Attribute | Weighted Entropy | Information Gain |
|--------|--------|--------|
| Income | 0.8113 | **0.1887** |
| Member | 1.0000 | 0.0000 |
| Promotion | 0.8113 | **0.1887** |

Income 和 Promotion 的 Information Gain 相同。

根据题目给定的 Tie-breaking Rule：

$$
Income\rightarrow Member\rightarrow Promotion
$$

所以：

$$
\boxed{Root=Income}
$$

---

## (d) Construct the Complete Decision Tree [4 marks]

现在分别处理 Income=Low 和 Income=High 两个 Branches。

### Step 1 — Income = Low

当前 Subset 只包含以下四个 Samples：

| Customer | Member | Promotion | Purchase |
|--------|--------|--------|--------|
| C1 | No | No | Yes |
| C2 | No | Yes | Yes |
| C3 | Yes | No | Yes |
| C4 | Yes | Yes | No |

当前 Node 的 Entropy：

$$
H(D_{Low})=0.8113
$$

**计算 Member 的 Information Gain：**

| Member | Yes | No | Entropy |
|--------|--------|--------|--------|
| No | 2 | 0 | 0 |
| Yes | 1 | 1 | 1 |

$$
IG(Member)=0.8113-\left(\frac24(0)+\frac24(1)\right)
$$

$$
\boxed{IG(Member)=0.3113}
$$

**计算 Promotion 的 Information Gain：**

| Promotion | Yes | No | Entropy |
|--------|--------|--------|--------|
| No | 2 | 0 | 0 |
| Yes | 1 | 1 | 1 |

$$
IG(Promotion)=0.8113-\left(\frac24(0)+\frac24(1)\right)
$$

$$
\boxed{IG(Promotion)=0.3113}
$$

根据 Tie-breaking Rule，选择 **Member**。

Subtree for Income = Low

Member=No 已经是 Pure Node，直接生成 Yes Leaf。

Member=Yes 仍包含 C3、C4，继续使用剩余 Attribute Promotion：

$$
IG(Promotion)=1-\left(\frac12(0)+\frac12(0)\right)=1
$$

最终两个 Leaf 都是 Pure。

### Step 2 — Income = High

当前 Subset：

| Customer | Member | Promotion | Purchase |
|--------|--------|--------|--------|
| C5 | No | No | No |
| C6 | No | Yes | No |
| C7 | Yes | No | Yes |
| C8 | Yes | Yes | No |

当前 Node 的 Entropy：

$$
H(D_{High})=0.8113
$$

**计算 Member 的 Information Gain：**

| Member | Yes | No | Entropy |
|--------|--------|--------|--------|
| No | 0 | 2 | 0 |
| Yes | 1 | 1 | 1 |

$$
IG(Member)=0.8113-\left(\frac24(0)+\frac24(1)\right)
$$

$$
\boxed{IG(Member)=0.3113}
$$

**计算 Promotion 的 Information Gain：**

| Promotion | Yes | No | Entropy |
|--------|--------|--------|--------|
| No | 1 | 1 | 1 |
| Yes | 0 | 2 | 0 |

$$
IG(Promotion)=0.8113-\left(\frac24(1)+\frac24(0)\right)
$$

$$
\boxed{IG(Promotion)=0.3113}
$$

再次根据 Tie-breaking Rule，选择 **Member**。

Subtree for Income = High

Member=No 是 Pure Node，直接生成 No Leaf。

Member=Yes 仍包含 C7、C8，继续选择 Promotion：

$$
IG(Promotion)=1-\left(\frac12(0)+\frac12(0)\right)=1
$$

### Final Decision Tree

以下就是考试需要画出的完整 Decision Tree。

Decision Node

Purchase = Yes

Purchase = No

All six leaf nodes are pure (Entropy = 0).

---

## (e) Classification [2 marks]

使用刚才构建的 Decision Tree 对两个新 Customers 进行分类。

| Customer | Income | Member | Promotion |
|--------|--------|--------|--------|
| C9 | High | Yes | No |
| C10 | Low | Yes | Yes |

**Customer C9**

Income = High

Member = Yes

Promotion = No

# Purchase = Yes

**Customer C10**

Income = Low

Member = Yes

Promotion = Yes

# Purchase = No

$$
\boxed{C9=Yes,\qquad C10=No}
$$

---

# QB4 最终答案速查表

| Question | Final Answer | Marks |
|--------|--------|--------|
| (a) | Supervised Learning — Classification | 2 |
| (b) | Initial Entropy = 1 | 2 |
| (c) | IG(Income) = 0.1887 |  |
|  | IG(Member) = 0 |  |
|  | IG(Promotion) = 0.1887 |  |
|  | Root = Income | 4 |
| (d) | Low Branch: IG(Member) = IG(Promotion) = 0.3113 |  |
|  | High Branch: IG(Member) = IG(Promotion) = 0.3113 |  |
|  | Both select Member, then Promotion for non-pure nodes | 4 |
| (e) | C9 = Yes, C10 = No | 2 |
| **Total** |  | **14** |

## 考前特别注意

这道题有三个容易出错的地方：

- Root Node 的 Entropy 为 1，但第二层 Node 的 Entropy 为 0.8113，不能一直使用最初的 Entropy。
- Weighted Entropy 的分母应当是当前 Subset 的样本数量，而不是原始 Dataset 的样本数量。
- 当一个 Node 的 Entropy 为 0 时，直接生成 Leaf Node，不需要继续计算。

**ID3 的整个过程就是不断重复 Calculate Entropy → Calculate Information Gain → Select Attribute → Split，直到满足停止条件。本题所有 Leaf Nodes 都能达到 Pure。**
