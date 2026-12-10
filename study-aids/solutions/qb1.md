# QB1 — Neural Networks, Deep Learning & Hyperparameters

**Total: 20 marks**

以下按照 PDF 第一题的原始数据逐小问给出答案，方便你对照。所有计算均保留中间精度，最终结果保留四位小数。

## (a) Forward Propagation [4 marks]

已知：

$$
x_1=1,\quad x_2=0.5,\quad Y=1
$$

### Step 1 — Hidden Layer

First neuron:

$$
h_1=1(0.3)+0.5(-0.2)+0.1
$$

$$
\boxed{h_1=0.3}
$$

$$
H_1=\frac{1}{1+e^{-0.3}}
=\boxed{0.5744}
$$

Second neuron:

$$
h_2=1(-0.4)+0.5(0.6)+0.2
$$

$$
\boxed{h_2=0.1}
$$

$$
H_2=\frac{1}{1+e^{-0.1}}
=\boxed{0.5250}
$$

### Step 2 — Output Layer

$$
o=H_1w_5+H_2w_6+b_3
$$

$$
=0.574443(0.5)+0.524979(-0.3)-0.1
$$

$$
\boxed{o=0.0297}
$$

$$
O=\frac{1}{1+e^{-o}}
=\boxed{0.5074}
$$

### Step 3 — Loss

$$
E=\frac12(Y-O)^2
$$

$$
=\frac12(1-0.507431)^2
$$

$$
\boxed{E=0.1213}
$$

Final forward propagation results

$$
E=0.1213
$$

---

## (b) Output Layer Backpropagation [4 marks]

**Question:** Calculate the gradients and updated values of $w_5,w_6,b_3$.

### Step 1 — Calculate $\delta_o$

$$
\frac{\partial E}{\partial O}=O-Y
$$

$$
\frac{\partial O}{\partial o}=O(1-O)
$$

因此：

$$
\delta_o=\frac{\partial E}{\partial o}
$$

$$
=(O-Y)O(1-O)
$$

$$
=(0.507431-1)(0.507431)(1-0.507431)
$$

$$
\boxed{\delta_o=-0.1231}
$$

### Step 2 — Calculate Gradients

对于 $w_5$：

$$
\frac{\partial E}{\partial w_5}
=\delta_oH_1
$$

$$
=-0.123115(0.574443)
$$

$$
\boxed{=-0.0707}
$$

对于 $w_6$：

$$
\frac{\partial E}{\partial w_6}
=\delta_oH_2
$$

$$
=-0.123115(0.524979)
$$

$$
\boxed{=-0.0646}
$$

对于 Bias：

$$
\frac{\partial E}{\partial b_3}
=\delta_o
=\boxed{-0.1231}
$$

### Step 3 — Update Parameters

Learning rate $\alpha=0.2$。

$$
w_5'=0.5-0.2(-0.070722)
$$

$$
\boxed{w_5'=0.5141}
$$

$$
w_6'=-0.3-0.2(-0.064633)
$$

$$
\boxed{w_6'=-0.2871}
$$

$$
b_3'=-0.1-0.2(-0.123115)
$$

$$
\boxed{b_3'=-0.0754}
$$

**Final Answers**

| Parameter | Gradient | Updated value |
|--------|--------|--------|
| $w_5$ | −0.0707 | **0.5141** |
| $w_6$ | −0.0646 | **−0.2871** |
| $b_3$ | −0.1231 | **−0.0754** |

---

## (c) Hidden Layer Backpropagation [3 marks]

**Question:** Calculate the gradients and updated values of $w_1,w_2,b_1$.

### Step 1 — Calculate $\delta_{h_1}$

首先计算：

$$
\frac{\partial E}{\partial H_1}
=\delta_ow_5
$$

$$
=-0.123115(0.5)
$$

$$
=-0.0615575
$$

然后：

$$
\delta_{h_1}=
\frac{\partial E}{\partial H_1}
H_1(1-H_1)
$$

$$
=-0.0615575(0.574443)(1-0.574443)
$$

$$
\boxed{\delta_{h_1}=-0.0150}
$$

注意：Backward Propagation 使用原来的 w₅=0.5，而不是更新后的 0.5141。

### Step 2 — Calculate Gradients

$$
\frac{\partial E}{\partial w_1}
=\delta_{h_1}x_1
$$

$$
=-0.015048(1)=\boxed{-0.0150}
$$

$$
\frac{\partial E}{\partial w_2}
=\delta_{h_1}x_2
$$

$$
=-0.015048(0.5)=\boxed{-0.0075}
$$

$$
\frac{\partial E}{\partial b_1}
=\delta_{h_1}
=\boxed{-0.0150}
$$

### Step 3 — Update Parameters

$$
w_1'=0.3-0.2(-0.015048)
=\boxed{0.3030}
$$

$$
w_2'=-0.2-0.2(-0.007524)
=\boxed{-0.1985}
$$

$$
b_1'=0.1-0.2(-0.015048)
=\boxed{0.1030}
$$

**Final Answers**

| Parameter | Gradient | Updated value |
|--------|--------|--------|
| $w_1$ | −0.0150 | **0.3030** |
| $w_2$ | −0.0075 | **−0.1985** |
| $b_1$ | −0.0150 | **0.1030** |

---

## (d) Convolution [4 marks]

Given:

$$
X=\begin{bmatrix}
2&1&0&3\\
1&3&2&1\\
0&2&1&4\\
3&1&2&0
\end{bmatrix}
\quad
K=\begin{bmatrix}
1&-1\\
-1&1
\end{bmatrix}
$$

Stride = 1, Padding = 0.

Output size：

$$
\frac{4-2}{1}+1=3
$$

因此输出为 $3\times3$ Matrix。

### Calculation

**Convolution Calculation**

/9

$$
z_{}=()+()+()+()
$$

$$
=\boxed{}
$$

[Previous] [Next]

考试只要求展示至少两个 Elements 的计算过程：

$$
z_{11}=2(1)+1(-1)+1(-1)+3(1)
=\boxed3
$$

$$
z_{12}=1(1)+0(-1)+3(-1)+2(1)
=\boxed0
$$

完整计算结果：

$$
\boxed{
Z=\begin{bmatrix}
3&0&-4\\
0&0&4\\
-4&2&-5
\end{bmatrix}
}
$$

---

## (e) ReLU & Max Pooling [2 marks]

### Step 1 — ReLU

$$
ReLU(x)=\max(0,x)
$$

将所有负数替换为 0：

$$
\boxed{
A=\begin{bmatrix}
3&0&0\\
0&0&4\\
0&2&0
\end{bmatrix}
}
$$

### Step 2 — Max Pooling

Kernel size = 2 × 2，Stride = 1。

最终结果：

$$
\boxed{
P=\begin{bmatrix}
3&4\\
2&4
\end{bmatrix}
}
$$

---

## (f) Hyperparameters [3 marks]

### (i) Total Training Iterations

Given：

$$
N=1250,\quad Batch\ Size=100
$$

$$
Epochs=20
$$

Iterations per epoch：

$$
\left\lceil\frac{1250}{100}\right\rceil=13
$$

Total iterations：

$$
\boxed{13\times20=260}
$$

注意最后一个 Batch 有 50 个 Samples，题目明确要求包含该 Batch。

### (ii) Consequence of excessively high learning rate

**标准答案：**

An excessively high learning rate may cause the optimization process to overshoot the minimum, leading to oscillation or divergence.

Suitable learning rate

Excessive learning rate

### (iii) Identify the problem and suggest a solution

**标准答案：**

This indicates overfitting. Increasing the dropout rate appropriately can reduce overfitting and improve generalization.

```svg

```

其他可接受的方法包括：

- Increase the regularization coefficient appropriately.
- Reduce the number of training epochs (early stopping).

---

# QB1 最终答案速查表

| Question | Final Answer | Marks |
|--------|--------|--------|
| (a) | $h_1=0.3,\ H_1=0.5744$ |  |
|  | $h_2=0.1,\ H_2=0.5250$ |  |
|  | $o=0.0297,\ O=0.5074,\ E=0.1213$ | 4 |
| (b) | $w_5'=0.5141$ |  |
|  | $w_6'=-0.2871$ |  |
|  | $b_3'=-0.0754$ | 4 |
| (c) | $w_1'=0.3030$ |  |
|  | $w_2'=-0.1985$ |  |
|  | $b_1'=0.1030$ | 3 |
| (d) | $\begin{bmatrix}3&0&-4\\0&0&4\\-4&2&-5\end{bmatrix}$ | 4 |
| (e) | $\begin{bmatrix}3&0&0\\0&0&4\\0&2&0\end{bmatrix}\rightarrow\begin{bmatrix}3&4\\2&4\end{bmatrix}$ | 2 |
| (f)(i) | 260 iterations | 1 |
| (f)(ii) | Overshooting / Oscillation / Divergence | 1 |
| (f)(iii) | Overfitting; Dropout | 1 |
| **Total** |  | **20** |

**这道题最容易出错的地方：** (c) 必须使用更新前的 $w_5$ 计算 Hidden Layer Gradient；所有参数应基于同一次 Forward Propagation 的结果计算梯度，再进行更新。
