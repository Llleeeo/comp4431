# COMP4431 Final · Section B mock paper

| Question | Topics | Marks | 建议用时 |
|--------|--------|--------|--------|
| QB1 | Neural Networks, Deep Learning & Hyperparameters | 20 | 35 min |
| QB2 | Hill Climbing, SA, GA & CSP | 18 | 30 min |
| QB3 | Games — Minimax & Alpha-beta Pruning | 12 | 20 min |
| QB4 | Machine Learning & Decision Tree | 14 | 25 min |
| QB5 | Bayesian Network | 16 | 30 min |
| **Total** |  | **80** | **140 min** |

**Instructions to Candidates**

- Answer ALL FIVE questions.
- Closed book. Calculator allowed.
- Show all essential calculation steps and algorithm iterations.
- Round numerical answers to four decimal places where necessary. Avoid premature rounding.
- Point-form answers are acceptable for conceptual questions.

为了在五道大题中覆盖老师公布的六大主题，我将 Optimization 和 CSP 合并为一道综合题。题目分值和建议用时是本次模拟的安排，并非老师公布的实际分配。

**以下只提供试题，不提供公式提示、解题步骤或参考答案**（必要的算法约定及计算参数除外）。

---

## QB1. Neural Networks, Deep Learning and Hyperparameters

Lecture 7–8

**[20 marks]**

### Part A — Neural Network

Consider a fully connected neural network with two input nodes, two hidden neurons and one output neuron.

The initial parameters are given below.

| Connection | Weight | Initial value |
|--------|--------|--------|
| $x_1\rightarrow H_1$ | $w_1$ | 0.3 |
| $x_2\rightarrow H_1$ | $w_2$ | −0.2 |
| $x_1\rightarrow H_2$ | $w_3$ | −0.4 |
| $x_2\rightarrow H_2$ | $w_4$ | 0.6 |
| $H_1\rightarrow O$ | $w_5$ | 0.5 |
| $H_2\rightarrow O$ | $w_6$ | −0.3 |

Additional information:

- Input: $x_1=1,\ x_2=0.5$
- Biases: $b_1=0.1,\ b_2=0.2,\ b_3=-0.1$
- Target output: $Y=1$
- Learning rate: $\alpha=0.2$
- Activation function: Sigmoid for all neurons.
- Loss function: $E=\frac12(Y-O)^2$

**(a)** Perform forward propagation and calculate the following values:

$$
h_1,\ H_1,\ h_2,\ H_2,\ o,\ O,\ E
$$

where lowercase letters represent pre-activation values and uppercase letters represent activation outputs. **[4 marks]**

**(b)** Perform backward propagation and calculate the gradients of $w_5,w_6,b_3$. Calculate their updated values after one gradient descent iteration. **[4 marks]**

**(c)** Calculate the gradients of $w_1,w_2,b_1$ and their updated values after the same gradient descent iteration. Use the original weights when computing all gradients. **[3 marks]**

### Part B — Convolutional Neural Network

Given the following input image $X$ and convolution kernel $K$:

$$
X=\begin{bmatrix}2&1&0&3\\1&3&2&1\\0&2&1&4\\3&1&2&0\end{bmatrix}
$$

$$
K=\begin{bmatrix}1&-1\\-1&1\end{bmatrix}
$$

The convolutional layer uses stride 1, no padding and zero bias. Follow the element-wise multiply-and-sum convention used in the lecture, without flipping the kernel.

**(d)** Calculate the complete convolution output feature map. Show the calculation of at least two elements. **[4 marks]**

**(e)** Apply the ReLU activation function to the convolution output, followed by a $2\times2$ max pooling operation with stride 1 and no padding. Write down both resulting matrices. **[2 marks]**

### Part C — Hyperparameters

A deep neural network is trained using 1,250 training samples, a batch size of 100 and 20 epochs. The final incomplete batch is included in every epoch.

**(f)** Answer the following questions. **[3 marks]**

(i) Calculate the total number of training iterations.

(ii) Explain one possible consequence of setting the learning rate too high.

(iii) During training, the training loss continues to decrease while the validation loss starts to increase. Identify this problem and suggest one hyperparameter-related method to address it.

---

## QB2. Hill Climbing, Optimization, SA, GA and CSP

Lecture 4–5

**[18 marks]**

Consider the following map-colouring problem involving five regions A, B, C, D and E. Adjacent regions must have different colours.

Edges: AB, AC, BC, BD, CD, CE, DE.

The initial domains are:

| Variable | Domain |
|--------|--------|
| A | Red, Green |
| B | Red, Green |
| C | Red, Green, Blue |
| D | Green, Blue |
| E | Red, Green, Blue |

Use the abbreviations $r,g,b$ for Red, Green and Blue, respectively.

### Part A — Constraint Satisfaction Problem

**(a)** Formulate the map-colouring problem as a CSP by specifying its three essential components. **[2 marks]**

**(b)** Solve the problem using backtracking search with the following heuristics:

- Minimum Remaining Values (MRV).
- Degree Heuristic to break MRV ties, counting constraints involving other unassigned variables.
- Least Constraining Value (LCV).
- Forward Checking after every assignment.

If variables remain tied, select them alphabetically. If values remain tied, use the order Red, Green, Blue.

Show each iteration, including the selected variable, assigned colour and updated domains of all unassigned variables. Give the final complete assignment. **[5 marks]**

You may use the following table format.

| Iteration | Selected variable | Assigned value | D(A) | D(B) | D(C) | D(D) | D(E) |
|--------|--------|--------|--------|--------|--------|--------|--------|
| 0 | — | — | r,g | r,g | r,g,b | g,b | r,g,b |
| 1 |  |  |  |  |  |  |  |
| 2 |  |  |  |  |  |  |  |
| 3 |  |  |  |  |  |  |  |
| 4 |  |  |  |  |  |  |  |
| 5 |  |  |  |  |  |  |  |

**(c)** Suppose the algorithm initially assigns B=Green instead, followed by A=Red and C=Blue. Apply Forward Checking after each assignment.

Identify whether an inconsistency occurs, explain how it is detected, and state what must happen to the affected domains during backtracking. **[2 marks]**

### Part B — Local Search and Simulated Annealing

The same map-colouring problem is now solved using local search rather than backtracking.

**(d)** Describe the following components of a local search solution for this problem. **[2 marks]**

(i) State representation and objective function.

(ii) A method of generating a neighbouring state.

**(e)** Assume the objective function is the number of edges connecting regions of the same colour, and the objective is to minimize this number.

The current state and a randomly selected neighbouring state are:

| State | A | B | C | D | E |
|--------|--------|--------|--------|--------|--------|
| Current | r | r | g | g | b |
| Neighbour | r | r | r | g | b |

The current temperature is $T=0.5$, and a random number $u=0.2$ is generated uniformly between 0 and 1.

(i) Calculate the objective value of both states.

(ii) Determine whether ordinary hill climbing accepts the neighbouring state.

(iii) Calculate the Simulated Annealing acceptance probability and determine whether the move is accepted.

For SA, a worse move is accepted when $u$ is smaller than its acceptance probability. **[3 marks]**

### Part C — Genetic Algorithm

**(f)** Two individuals encode their colour assignments in the order A, B, C, D, E.

$$
Parent_1=(r,g,b,g,r)
$$

$$
Parent_2=(g,r,g,b,g)
$$

Perform one-point crossover immediately after the third gene. Then mutate the fourth gene of the first offspring from Blue to Green.

(i) Write down both offspring immediately after crossover.

(ii) Write down the first offspring after mutation.

(iii) Calculate the number of conflicting edges in the mutated offspring.

(iv) Explain the purpose of mutation in a Genetic Algorithm.

**[4 marks]**

---

## QB3. Games — Minimax and Alpha-beta Pruning

Lecture 3

**[12 marks]**

Consider the following two-player, zero-sum game tree. The root is a MAX node, its children are MIN nodes, and the next level contains MAX nodes.

All terminal utilities are expressed from MAX's perspective.

The terminal utilities under each node are listed below:

| MAX node | Left leaf | Right leaf |
|--------|--------|--------|
| $A_1$ | $L_1=3$ | $L_2=5$ |
| $A_2$ | $L_3=6$ | $L_4=9$ |
| $B_1$ | $L_5=2$ | $L_6=4$ |
| $B_2$ | $L_7=9$ | $L_8=8$ |
| $C_1$ | $L_9=7$ | $L_{10}=6$ |
| $C_2$ | $L_{11}=8$ | $L_{12}=2$ |

**(a)** Apply the Minimax algorithm without pruning. Calculate the Minimax values of all non-terminal nodes, including the root R. Identify the optimal first move for MAX. **[4 marks]**

**(b)** Apply Alpha-beta Pruning to the same game tree, evaluating children strictly from left to right.

Show the relevant updates of $\alpha$ and $\beta$ during the search. Identify all pruned terminal nodes and explain why each pruning operation is valid. **[5 marks]**

**(c)** Write down the sequence of terminal nodes actually evaluated by Alpha-beta Pruning. Calculate how many terminal evaluations are saved compared with ordinary Minimax. **[1 mark]**

**(d)** Explain why Alpha-beta Pruning does not change the final Minimax value. Briefly explain how the order of evaluating children affects pruning efficiency. **[2 marks]**

---

## QB4. Machine Learning and Decision Tree

Lecture 6

**[14 marks]**

A company wants to develop a machine learning system to predict whether a customer will purchase a product.

The following training dataset contains eight customers with three categorical attributes.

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

The target class is Purchase (Yes/No).

Construct a decision tree using the ID3 algorithm, with entropy and information gain as the attribute selection criteria.

Use base-2 logarithms. If attributes have equal information gain, select them in the order:

$$
Income\rightarrow Member\rightarrow Promotion
$$

**(a)** Identify the type of machine learning used in this problem. Explain the difference between classification and clustering using an appropriate example. **[2 marks]**

**(b)** Calculate the entropy of the original training dataset before any splitting. **[2 marks]**

**(c)** Calculate the information gain of each of the following attributes:

$$
IG(Income)
$$

$$
IG(Member)
$$

$$
IG(Promotion)
$$

Show the entropy and weighted entropy calculations. Identify the root node of the decision tree. **[4 marks]**

You may use the following table to organize your calculations.

| Attribute | Weighted entropy after splitting | Information Gain |
|--------|--------|--------|
| Income |  |  |
| Member |  |  |
| Promotion |  |  |

**(d)** Continue applying the ID3 algorithm to construct the entire decision tree until all leaf nodes are pure.

Show the information gain calculations required at each non-pure node where an attribute must be selected, and draw the final decision tree. **[4 marks]**

**(e)** Use the constructed decision tree to classify the following customers. Show the corresponding decision path for each customer. **[2 marks]**

| Customer | Income | Member | Promotion |
|--------|--------|--------|--------|
| C9 | High | Yes | No |
| C10 | Low | Yes | Yes |

---

## QB5. Bayesian Network

Lecture 9

**[16 marks]**

A factory uses a Bayesian Network to diagnose potential machine faults.

The system contains five binary random variables:

| Variable | Meaning |
|--------|--------|
| F | Machine Fault |
| H | Overheating |
| A | Alarm Activated |
| T | Technician Called |
| D | Diagnostic Flag Raised |

The Bayesian Network is shown below.

The corresponding Conditional Probability Tables (CPTs) are provided below.

**Machine Fault (F)**

| F | Probability |
|--------|--------|
| True | 0.20 |
| False | 0.80 |

**Overheating (H)**

| H | Probability |
|--------|--------|
| True | 0.30 |
| False | 0.70 |

**Alarm Activated (A)**

| F | H | $P(A=T\mid F,H)$ | $P(A=F\mid F,H)$ |
|--------|--------|--------|--------|
| True | True | 0.90 | 0.10 |
| True | False | 0.70 | 0.30 |
| False | True | 0.60 | 0.40 |
| False | False | 0.10 | 0.90 |

**Technician Called (T)**

| A | $P(T=True\mid A)$ | $P(T=False\mid A)$ |
|--------|--------|--------|
| True | 0.80 | 0.20 |
| False | 0.10 | 0.90 |

**Diagnostic Flag Raised (D)**

| A | $P(D=True\mid A)$ | $P(D=False\mid A)$ |
|--------|--------|--------|
| True | 0.75 | 0.25 |
| False | 0.20 | 0.80 |

Throughout this question, lowercase or uppercase T/F in probability-table entries refer to True/False values; the variable $T$ itself denotes Technician Called.

**(a)** Write down the factorization of the complete joint probability distribution:

$$
P(F,H,A,T,D)
$$

according to the structure of the Bayesian Network. **[2 marks]**

**(b)** Calculate the following joint probability:

$$
\begin{aligned}
P(&F=True,H=False,\\
&A=True,T=True,D=True)
\end{aligned}
$$

Show all calculation steps. **[2 marks]**

**(c)** Suppose that a technician has been called and a diagnostic flag has been raised. We want to calculate:

$$
P(F=True\mid T=True,D=True)
$$

Identify the Query Variable, Evidence Variables and Hidden Variables. **[1 mark]**

**(d)** Calculate the following two conditional probabilities by marginalizing over all hidden variables:

$$
P(T=True,D=True\mid F=True)
$$

and

$$
P(T=True,D=True\mid F=False)
$$

Show all four possible combinations of hidden variables for each calculation. **[6 marks]**

You may use the following tables.

Given $F=True$:

| H | A | Conditional joint probability |
|--------|--------|--------|
| True | True |  |
| True | False |  |
| False | True |  |
| False | False |  |
| **Total** |  |  |

Given $F=False$:

| H | A | Conditional joint probability |
|--------|--------|--------|
| True | True |  |
| True | False |  |
| False | True |  |
| False | False |  |
| **Total** |  |  |

**(e)** Using your results from part (d), calculate:

(i) The probability of the observed evidence:

$$
P(T=True,D=True)
$$

(ii) The posterior probability:

$$
P(F=True\mid T=True,D=True)
$$

(iii) Determine whether the machine is more likely to be faulty or not faulty, given the observed evidence.

**[3 marks]**

**(f)** The factory wants to extend its Bayesian Network by introducing two additional binary variables:

- Poor Maintenance (M): directly influences the probability of Machine Fault.
- High Ambient Temperature (C): directly influences the probability of Overheating.

Draw the revised Bayesian Network, retaining all existing dependencies and incorporating the two additional variables. **[2 marks]**

---
