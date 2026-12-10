# Lecture 8. Deep learning

### Deep learning and representation learning

**Disadvantages of hand-crafted features**

- Developing hand-crafted features is tedious and costly.
- Features are application-dependent and cannot be easily transferred to other applications.

**Deep learning** automatically learns rich hierarchical representations through multiple trainable nonlinear feature transformations. Traditional pattern recognition relies on hand-crafted features.

**补充 · 特征层级** 在图像识别中，较早的层可以学习边缘，后续层把低层特征组合成更复杂的形状和物体部件。

### Convolutional neural networks (CNNs)

A **convolutional neural network** can preserve the spatial structure of the input.

- **Convolutional layer** → extract feature maps.
- **Pooling layer** → down-sample and consolidate features.
- **Fully connected layer** → combine features and make predictions.

### Convolution, stride and padding

- **Stride** → kernel 每次移动的距离。
- **Padding** → 在 input image 的边缘添加额外像素，最常见的是 zero padding。

$N$ → input spatial size，$K$ → kernel size，$P$ → padding on each side，$S$ → stride，$O$ → output spatial size

$$
O=\left\lfloor\frac{N+2P-K}{S}\right\rfloor+1
$$

**补充 · 输出尺寸** 高度和宽度各算一次。$N=5,K=3,P=0,S=1$ 时，$O=3$，所以一张 feature map 有 $3\times3$ 个输出位置。

![Convolution output size](figures/convolution-output-size.png)

**补充例题 · 手算 CNN 卷积（课件 pp. 15–17）**

把 $3\times3$ 的 kernel 盖在原图左上角。窗口和 kernel 的 同一位置相乘，再把 9 个乘积求和，得到一个输出值。课件 p. 17 的图就是按这个方法算的。

$$
\begin{bmatrix}1&1&1\\0&1&1\\0&0&1\end{bmatrix}
\odot
\begin{bmatrix}1&0&1\\0&1&0\\1&0&1\end{bmatrix}
=
\begin{bmatrix}1&0&1\\0&1&0\\0&0&1\end{bmatrix}
$$

- **左上角 $z_{11}$** → 逐行求和是 $2+1+1=4$。
- **右移一步得 $z_{12}$** → 取原图第 1–3 行、第 2–4 列。本题 kernel 只有 0 和 1，取窗口四角与中心，得到 $1+0+0+1+1=3$。
- **完整输出** → 以 $S=1$ 扫过九个窗口，得到 $\begin{bmatrix}4&3&4\\2&4&3\\2&3&4\end{bmatrix}$。

**补充 · 行乘列怎么算** 对上面左侧窗口和 kernel 做普通矩阵乘法时，左上角元素由左矩阵第一行和右矩阵第一列点乘，等于 $1\times1+1\times0+1\times1=2$。

- **Filter depth** = number of input channels.
- **Output depth** = number of filters. Each filter produces one feature map.

**补充 · RGB 卷积（p. 18）** 一个 $3\times3\times3$ filter 覆盖 R、G、B 三个通道。各通道分别做对应元素乘积和，再把三个结果相加并加一次 bias，得到该位置的一个值。课件例子是 $161-9+659+1=812$。

### ReLU, pooling and softmax

**ReLU (rectified linear unit)** $\operatorname{ReLU}(x)=\max(0,x)$。对 feature map 逐个元素运算，负数变 0，空间尺寸和通道数保持相同。

**Pooling layer**

- Down-samples the feature maps.
- Compresses or generalizes feature representations.
- Can help reduce overfitting.

**Three types of pooling** Max pooling takes the maximum, average pooling takes the mean, and sum pooling takes the sum. Process each channel separately.

**补充例题 · Pooling（p. 22）** 左上角 $2\times2$ 窗口的数为 $1,1,5,6$。Max $=6$，average $=3.25$，sum $=13$。用 $2\times2$ 窗口、stride 2、padding 0，$4\times4$ 的空间尺寸变为 $2\times2$。

**Softmax function** A normalized exponential function.

$$
p_j=\frac{e^{z_j}}{\sum_i e^{z_i}}
$$

**补充 · 手算** 每个分子用对应类别的分数取指数，所有类别共用同一个分母。输出概率相加为 $1$，最高分对应最高概率。课件 p. 25 中，分数 $4$ 对应的概率是 $e^4/[2(e^1+e^2+e^3)+e^4]\approx0.475$。

![Softmax](figures/softmax.png)

**LeNet / MNIST** Early layers learn features, and later layers are responsible for classification.

### Training and hyperparameters

**Hyperparameters** are settings chosen for the model or training process before training. Examples include the optimizer, learning rate, batch size, number of epochs, regularization coefficient, and dropout rate.

- **Optimizer** → stochastic gradient descent (SGD) uses the loss gradient to update weights.
- **Loss vs. epoch** → check whether training converges and whether overfitting occurs.
- **Overfitting** occurs when a model learns the training data too closely and generalizes poorly to unseen data. A typical sign is training loss decreases while validation loss increases.

### Batch size, iteration and epoch

- **Batch size** → number of training samples processed in one iteration.
- **Iteration** → one batch processed and one parameter update in the lecture's training setup.
- **Epoch** → one complete pass through the training dataset.
- A larger batch size generally requires more memory.

**补充例题 · 10 个样本、batch size 2、训练 3 epochs（p. 35）**

第一轮把样本分成五批 $\{1,2\},\{3,4\},\{5,6\},\{7,8\},\{9,10\}$。每处理完一批更新一次参数。五批都处理完，才完成第 1 个 epoch。因此每轮 $10/2=5$ 次更新，三轮共 $5\times3=15$ 次更新。

**补充 · 算式** 设样本数为 $n$、batch size 为 $B$。保留最后一个不足 $B$ 个样本的小批时，每轮有 $\lceil n/B\rceil$ 个 iterations。再乘 epoch 数得到总 iteration 数。

### Learning rate and regularization

- **补充 · Learning rate** → controls the size of each optimization step. A small rate can make training slow, and a large rate can cause overshooting or divergence.
- **Regularization coefficient** → controls the strength of a penalty such as L1 or L2 to help reduce overfitting.
- **Dropout** → randomly drops selected units during training to help prevent overfitting.

### Quick review

**What is deep learning?** Learning hierarchical representations through multiple trainable nonlinear feature transformations.

**What is the purpose of convolutional layers?** Extract feature maps while preserving spatial structure.

**What is the purpose of pooling?** Down-sample and consolidate feature representations, which can help reduce overfitting.

**What is the purpose of fully connected layers?** Combine extracted features and make final predictions.

**What is softmax?** A differentiable normalized exponential function that converts scores into a probability distribution.

**What are hyperparameters?** Settings that control the model or training process and are chosen before training.

**What is an epoch?** One complete pass through the whole training dataset.

**What is dropout?** Randomly dropping selected units during training to help prevent overfitting.
