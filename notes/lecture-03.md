# Lecture 3. Expert systems and games

### Knowledge-based agent (KBA)

A kind of agent that needs knowledge about the world to make decisions and reason about how to act efficiently.

### Components

- **Inference engine** → applies inference rules to derive new knowledge and make decisions
- **Knowledge base** → stores knowledge in a formal knowledge representation language

**Inference rule (Production rule)** — **IF** condition **THEN** decision

**Inference chain (chain reaction)**

**Forward chaining** is data-driven and applies inference rules to known facts to derive conclusions.

**Backward chaining** is goal-driven and works backward from a desired goal to find supporting facts.

### Properties of forward chaining

- **Data-driven**
- Bottom-up approach
- Breadth-First search strategy
- **Possibility of irrelevant rules**

### Properties of backward chaining

- **Goal-driven**
- Top-down approach
- Depth-First search strategy
- **Possibility of infinite loops**

### Forward chaining answer format

| Execution cycle | Premises | Selected rule | Derived fact |
| --- | --- | --- | --- |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |

### Backward chaining answer format

| Execution cycle | Goal resolving | Rule fired | Goals created | Premises satisfied |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |

### Minimax algorithm

**Bottom-up** — at a MAX level, select the maximum value. At a MIN level, select the minimum value.

- **Time complexity** → $O(b^d)$. Best case with alpha-beta pruning → $O(b^{d/2})$.
- **Space complexity** → $O(bd)$ with depth-first exploration.

### Alpha-beta pruning

Improves the performance of the minimax algorithm.

- **Alpha (α)** → a lower bound, updated at **MAX** nodes
- **Beta (β)** → an upper bound, updated at **MIN** nodes

Whenever **α ≥ β**, further search at this node is irrelevant.

Alpha-beta pruning improves minimax by eliminating branches that cannot affect the final decision. For example, if MAX has already obtained alpha=2 and a MIN node obtains beta=1, its remaining branches can be pruned because **α ≥ β**. This reduces node evaluations without changing the final minimax value.

### Alpha-beta pruning answer format

| Node | Type | Inherited(alpha, beta) | Updated(alpha, beta) | Return value | Pruned |
| --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
