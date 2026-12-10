# Lecture 2. Agents and heuristic search

### Agents and rationality

- **Agent** — an entity that perceives its environment through sensors and acts upon it through actuators.
- **Rational agent** — the agent that acts to achieve the best outcome, given the available information.
- **Three characteristics** — **distinct from omniscience**, autonomy, information gathering.

### PEAS · Self-driving car example

| Element | Examples |
| --- | --- |
| **P**erformance measure | Safety, fuel efficiency |
| **E**nvironment | Traffic, weather |
| **A**ctuators | Brake, accelerator |
| **S**ensors | Camera, radar, GPS |

### Uninformed and informed search

**Uninformed search** uses no additional information beyond the problem definition, whereas **informed search** uses heuristic information to identify more promising nodes and improve search efficiency.

- **Breadth-First Search (BFS)** — expand the shallowest unexpanded node. **Queue → FIFO**.
- **Depth-First Search (DFS)** — expand the deepest unexpanded node. **Stack → LIFO** or recursion.

### Informed search · A*

- **g(n)** → cost so far to reach node n
- **h(n)** → estimated cost to goal from node n
- **f(n)** → estimated total cost of path through node n to goal
- **Rule** → expand the node with the **lowest f(n)** in the entire frontier
- An **admissible heuristic** never overestimates the cost to reach the goal.

**A* formula** — **f(n) = g(n) + h(n)**.

### Search strategy evaluation

- **Completeness** → does it always find a solution if one exists?
- **Optimality** → does it always find a least-cost solution?
- **Time complexity** → number of nodes generated
- **Space complexity** → maximum number of nodes in memory

### Issues of heuristic search

- **Local minimum**
- **Suboptimal solution**
- **Dead end**

### Agents

- **Symbolic agent** → logical rules and symbolic representations
- **Learning-based agent** → statistical learning from data or interactions
- **LLM-based agent** → LLM as the primary controller
- **Neuro-symbolic agent** → combines neural perception with symbolic reasoning

### Search answer format

| iteration | expanded node | generated node | frontier |
| --- | --- | --- | --- |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |

### Supplement · DFS worked example · Lecture 2, p. 17

The **frontier** holds generated search nodes that are waiting to be processed. **Generating** a child creates a search node for a successor. **Expanding** a node examines its successors.

The stack is shown **from bottom to top**, with the next pop on the right. This trace follows the slide's branch order and checks whether a state was already expanded when its entry is popped. “via B” and “via C” distinguish two search nodes that reach the same state D.

| iteration | expanded node | generated node | frontier |
| --- | --- | --- | --- |
| 0 | — | A | A |
| 1 | A | B, E | B, E |
| 2 | E | — | B |
| 3 | B | F, D (via B), C | F, D (via B), C |
| 4 | C | D (via C) | F, D (via B), D (via C) |
| 5 | D (via C) | G, B (via D) | F, D (via B), G, B (via D) |
| 6 | — | — | F, D (via B), G |
| 7 | — | — | F, D (via B) |

Iteration 6 skips **B (via D)** because it was already expanded. Iteration 7 pops G and stops at the goal.

> 🎯
>
> **Solution path** — A → B → C → D → G. **Path cost** — 10 + 7 + 8 + 20 = 45. E was explored before B and does not appear on the solution path.
