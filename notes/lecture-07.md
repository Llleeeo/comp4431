# Lecture 7. Neural networks

### Neural network structure

- **Input layer** receives input features.
- **Hidden layer** processes intermediate representations.
- **Output layer** produces the final prediction.
- **Weight** controls the contribution of an input.
- **Bias** shifts the weighted sum.
- **Activation function** transforms the weighted sum.

**Features of neural networks**

- Learn by adjusting weights.
- Can take a long time to train.
- Can tolerate some noisy or incomplete data.

### Training process

Initialization → **forward propagation** → compute error → **backward propagation** → **gradient descent** → repeat

- **Stochastic gradient descent** → 1 training sample per update.
- **Batch gradient descent** → all training samples per update.
- **Mini-batch gradient descent** → a small batch of samples per update.

**补充 · 参数初始化** 多个隐藏神经元通常用不同的随机初始权重打破对称，使它们可以学到不同的特征。

### Single neuron and sigmoid

An artificial neuron has two components, a weighted sum and an activation function. For the notation in the single-neuron example, $s$ is the weighted sum including the bias and $A$ is the output after activation.

$$
s=\sum_i w_i x_i+b,\qquad A=\sigma(s)
$$

**Sigmoid function**

$$
\sigma(s)=\frac{1}{1+e^{-s}},\qquad \sigma'(s)=\sigma(s)(1-\sigma(s))=A(1-A)
$$

**补充 · 课件 p. 8** Sigmoid 的输出在 $(0,1)$ 内连续变化，例如 $\sigma(0)=0.5$。做二分类时，另设阈值才会得到离散类别。

![Sigmoid](figures/sigmoid.png)

![Sigmoid derivative](figures/sigmoid-derivative.png)

**Loss function** Half squared error for one example with one output, where $Y$ is the target and $A$ is the prediction.

$$
E=\tfrac12(Y-A)^2,\qquad \frac{\partial E}{\partial A}=A-Y
$$

![Squared error](figures/squared-error.png)

### Learning rate and gradient descent

**Learning rate** $\alpha$ controls the size of a parameter update.

- Too small → training progresses slowly.
- Appropriate → loss decreases effectively.
- Too large → may overshoot the optimum or diverge.

$$
\theta_{\mathrm{new}}=\theta_{\mathrm{old}}-\alpha\frac{\partial E}{\partial\theta}
$$

**补充例题 · 单神经元训练一步（课件 pp. 10–15）**

给定 $x_1=0,\ x_2=1,\ Y=0$，初始 $w_1=w_2=b=0$，学习率 $\alpha=0.1$。这是 AND 的一个训练样本。AND 的正负样本可用直线 $x_1+x_2=1.5$ 分开，因此能用单个 sigmoid 神经元配合分类阈值实现。

1. **Forward** → $s=0,\ A=\sigma(0)=0.5$。
2. **Loss** → $E=\tfrac12(0-0.5)^2=0.125$。
3. **Backward** → 先用链式法则算 $\delta=\frac{\partial E}{\partial s}=(A-Y)A(1-A)=0.5\times0.25=0.125$。因此 $\frac{\partial E}{\partial w_1}=\delta x_1=0$，$\frac{\partial E}{\partial w_2}=\delta x_2=0.125$，$\frac{\partial E}{\partial b}=\delta=0.125$。
4. **Update** → $w_1'=0,\ w_2'=-0.0125,\ b'=-0.0125$。用新参数重跑 forward，$s'=-0.025$，$A'=\sigma(-0.025)\approx0.494$。课件 p. 15 正文多写了一个负号，图中的 $0.494$ 正确。

### 补充 · 多层网络手算

**Forward** → 从输入层向输出层走，每个神经元先算 $s$，再算激活值 $A$，并保留各层的激活值。

**Backward** → 令 $\delta_j=\partial E/\partial s_j$。用 sigmoid 且总 loss 为各输出节点的 half squared error 之和时，输出节点 $k$ 的 $\delta_k=(A_k-Y_k)A_k(1-A_k)$。对隐藏节点 $j$，将下一层每个相连节点反馈的梯度乘以对应的权重，再相加，并乘本节点的激活函数导数。

$$
\delta_j=A_j(1-A_j)\sum_k w_{j\to k}\delta_k
$$

**Update** → 对 $i\to j$ 的连接，$\partial E/\partial w_{i\to j}=A_i\delta_j$，其中输入层的 $A_i=x_i$。偏置的梯度为 $\partial E/\partial b_j=\delta_j$。先用旧权重算完本步梯度，再更新所有要更新的参数。

### Quick review

**What is a neural network?** A network of interconnected processing units with weights and activation functions.

**What is forward propagation?** Computing the predicted output by propagating input values through the network.

**What is backward propagation?** Computing gradients of the loss with respect to network parameters using the chain rule.

**What is gradient descent?** An optimization algorithm that updates parameters in the opposite direction of the loss gradient.

**Why use sigmoid rather than a sign function?** The sigmoid function is differentiable, allowing gradient-based learning.

**What is the learning rate?** A hyperparameter that controls the magnitude of each parameter update.

**What is a limitation of gradient descent?** It may get stuck in a local optimum.
