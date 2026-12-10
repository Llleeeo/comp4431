# Lecture 4. Simulated annealing and genetic algorithms

### Path search and local search

**Path search** aims to find a path from the initial state to the goal state. **Local search** iteratively improves the current state, and the goal state itself constitutes the solution.

**Random sampling** generates a state randomly. **Random walk** randomly picks a neighbor of the current state.

### Hill climbing and convexity

**Hill climbing (Greedy local search)**: problems → local optimum, plateau, shoulder, ridge.

**补充 · Diagonal ridge** 只允许上下左右移动时，四个相邻点都可能比当前点低，即使斜方向有更高的点，严格爬山法也会停。如果每一步仍然能升高，算法也可能交替沿两个方向走，走出锯齿路线。

**Convexity** is a sufficient condition that guarantees any local minimum is a global minimum.

**补充 · Conditioning** 在凸的搜索区域里，凸性给出的是局部最小值与全局最小值的关系。条件差的凸函数仍可能形成狭长谷地，沿谷底前进可能很慢。

### Hill-climbing variants

- **Sideways moves**: allow equal-value moves to escape shoulders
- **Stochastic hill-climbing**: randomly select among uphill moves to be less greedy
- **Random-walk hill climbing**: move to a random neighbor with a certain probability to escape local optima
- **Random-restart hill climbing**: reinitialize with a new starting state to explore different regions

### Simulated annealing

**Simulated annealing** = physics-inspired twist on random walk. It escapes from local optima by accepting moves that are worse than the current solution with a probability that decreases as the temperature falls.

**Temperature** $T$: higher $T$ → more exploration. As $T$ approaches $0$, the acceptance probability for strictly worse moves approaches $0$.

![Annealing acceptance](figures/annealing-acceptance.png)

$$
\Delta E = E_{\mathrm{next}} - E_{\mathrm{current}}
$$

**补充 · Acceptance probability** 课件采用最大化的写法。先随机抽一个邻居，升分或同分就接受。降分时，以 $P=e^{\Delta E/T}=e^{-|\Delta E|/T}$ 的概率接受，其中 $T>0$，$|\Delta E|$ 是掉分幅度，小写 $e$ 是自然指数的底数。温度越低或掉分越多，接受概率越小。

**补充例子** 从 10 分走到 9 分时，$\Delta E=-1$。$T=10$ 时接受概率约为 90%，$T=1$ 时约为 37%。

### Genetic algorithm

**Genetic algorithm**: initialization → fitness evaluation → selection → crossover → mutation → new generation.

### Quick review

Simulated annealing accepts worse moves with a probability controlled by temperature, which gradually decreases during the search.

Hill-climbing selects the best neighbors and accepts only improving moves, whereas simulated annealing selects a random neighbor and may accept worse moves probabilistically.

Selection chooses parents based on fitness, crossover combines their chromosomes, and mutation randomly alters genes to introduce diversity.

Crossover and mutation generate new configurations that may be substantially different from existing individuals, allowing exploration beyond local optima.
