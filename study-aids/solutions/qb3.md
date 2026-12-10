# QB3 — Games: Minimax & Alpha-beta Pruning

**Total: 12 marks**

## (a) Apply Minimax without pruning [4 marks]

首先从最底层开始，按照 MAX → MIN → MAX 的顺序向上计算。

### Step 1 — Bottom MAX Nodes

| Node | Calculation | Minimax Value |
|--------|--------|--------|
| $A_1$ | max(3,5) | 5 |
| $A_2$ | max(6,9) | 9 |
| $B_1$ | max(2,4) | 4 |
| $B_2$ | max(9,8) | 9 |
| $C_1$ | max(7,6) | 7 |
| $C_2$ | max(8,2) | 8 |

### Step 2 — MIN Nodes

$$
A=\min(5,9)=\boxed5
$$

$$
B=\min(4,9)=\boxed4
$$

$$
C=\min(7,8)=\boxed7
$$

### Step 3 — Root MAX Node

$$
R=\max(5,4,7)=\boxed7
$$

**Final Answer:**

- Minimax Value = **7**
- Optimal First Move = **C**

---

## (b) Apply Alpha-beta Pruning [5 marks]

按照题目要求，严格从左到右搜索。

首先记住 Pruning Condition：

$$
\boxed{\alpha\geq\beta}
$$

- MAX Node 更新 $\alpha$。
- MIN Node 更新 $\beta$。

初始状态：

$$
\alpha=-\infty,\quad\beta=+\infty
$$

### Step 1 — Evaluate Subtree A

**Evaluate $A_1$：**

$$
A_1=\max(3,5)=5
$$

返回给 MIN Node A：

$$
\beta_A=\min(+\infty,5)=5
$$

**Evaluate $A_2$：**

继承：

$$
\alpha=-\infty,\quad\beta=5
$$

首先访问 $L_3=6$：

$$
\alpha_{A_2}=\max(-\infty,6)=6
$$

此时：

$$
\alpha=6\geq\beta=5
$$

因此：

$$
\boxed{\text{Prune }L_4}
$$

原因：A 是 MIN Node，已经有一个值为 5 的选择。由于 $A_2$ 是 MAX Node，其最终值至少为 6，因此 A 不可能选择 $A_2$。

A 返回 5 给 Root：

$$
\boxed{\alpha_R=5}
$$

### Step 2 — Evaluate Subtree B

B 从 Root 继承：

$$
\alpha=5,\quad\beta=+\infty
$$

**Evaluate $B_1$：**

$$
B_1=\max(2,4)=4
$$

返回给 MIN Node B：

$$
\beta_B=\min(+\infty,4)=4
$$

此时：

$$
\alpha=5\geq\beta=4
$$

因此整个 $B_2$ Subtree 都可以被 Prune：

$$
\boxed{\text{Prune }L_7,L_8}
$$

原因：Root 已经可以通过 A 得到 5，而 B 是 MIN Node，其最终值最多为 4。因此 Root 不可能选择 B。

Root 的 $\alpha$ 保持不变：

$$
\boxed{\alpha_R=5}
$$

### Step 3 — Evaluate Subtree C

C 从 Root 继承：

$$
\alpha=5,\quad\beta=+\infty
$$

**Evaluate $C_1$：**

$$
C_1=\max(7,6)=7
$$

返回给 MIN Node C：

$$
\beta_C=\min(+\infty,7)=7
$$

此时：

$$
\alpha=5<\beta=7
$$

不能剪枝，继续搜索 $C_2$。

**Evaluate $C_2$：**

继承：

$$
\alpha=5,\quad\beta=7
$$

首先访问 $L_{11}=8$：

$$
\alpha_{C_2}=\max(5,8)=8
$$

此时：

$$
\alpha=8\geq\beta=7
$$

因此：

$$
\boxed{\text{Prune }L_{12}}
$$

C 返回 7 给 Root：

$$
\alpha_R=\max(5,7)=\boxed7
$$

### 完整 Alpha-beta Pruning 结果

Evaluated

Pruned

| Pruning Location | $\alpha$ | $\beta$ | Pruned Leaves |
|--------|--------|--------|--------|
| $A_2$ | 6 | 5 | $L_4$ |
| $B$ | 5 | 4 | $L_7,L_8$ |
| $C_2$ | 8 | 7 | $L_{12}$ |

$$
\boxed{\text{Pruned Leaves: }L_4,L_7,L_8,L_{12}}
$$

注意：在 Alpha-beta Pruning 中，由于 $A_2$、$C_2$ 没有被完整搜索，我们只能确定它们的下界，不需要知道其准确 Minimax Value。

---

## (c) Terminal Evaluation Sequence [1 mark]

**Question:** Write down the sequence of evaluated terminal nodes and calculate how many evaluations are saved.

---

Minimax

# 12

Alpha-beta

# 8

Saved

# 4

Evaluation Sequence：

$$
\boxed{L_1,L_2,L_3,L_5,L_6,L_9,L_{10},L_{11}}
$$

对应的 Utility Values：

$$
3\rightarrow5\rightarrow6\rightarrow2
$$

$$
\rightarrow4\rightarrow7\rightarrow6\rightarrow8
$$

Number of saved evaluations：

$$
\boxed{12-8=4}
$$

---

## (d) Short Answer [2 marks]

### (i) Why does Alpha-beta Pruning not change the final Minimax value?

**标准答案：**

Alpha-beta pruning eliminates branches that cannot influence the final minimax decision. Therefore, it returns the same minimax value as ordinary minimax.

### (ii) How does the order of evaluating children affect pruning efficiency?

**标准答案：**

Better move ordering allows tighter alpha and beta bounds to be established earlier, resulting in more pruning and fewer node evaluations.

简单来说，越早找到好的选择，就越容易剪掉其他不值得搜索的 Branches。

---

# QB3 最终答案速查表

| Question | Final Answer | Marks |
|--------|--------|--------|
| (a) | $A_1=5,A_2=9$ |  |
|  | $B_1=4,B_2=9$ |  |
|  | $C_1=7,C_2=8$ |  |
|  | $A=5,B=4,C=7$ |  |
|  | Root = 7, Select C | 4 |
| (b) | Prune $L_4,L_7,L_8,L_{12}$ | 5 |
| (c) | Evaluate 8 leaves, save 4 evaluations | 1 |
| (d) | Same minimax value; better ordering leads to more pruning | 2 |
| **Total** |  | **12** |

## 考前记住这三个规则

| Node | Update Rule | Pruning Condition |
|--------|--------|--------|
| MAX | $\alpha=\max(\alpha,v)$ | $\alpha\geq\beta$ |
| MIN | $\beta=\min(\beta,v)$ | $\beta\leq\alpha$ |

**最容易犯的错误是进入一个新的 Node 时，将 $\alpha$ 和 $\beta$ 重新初始化。** 只有 Root 才初始化为负无穷和正无穷，其他 Nodes 都应该继承搜索到该节点时 Parent Node 当前的 $\alpha$ 和 $\beta$。
