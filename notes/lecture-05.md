# Lecture 5. Constraint satisfaction

### Constraint satisfaction problem

**Constraint satisfaction problem** → $\mathrm{CSP}=(X,D,C)$

Variables ($X$), domains ($D$), constraints ($C$)

A solution to a CSP is a **complete and consistent assignment**.

### Backtracking search

**Backtracking search** is a variation of depth-first search that is often used for CSPs.

Initialization → selection → assignment → consistency check → recursion → backtrack

### Variable and value ordering

- **MRV (minimum remaining values)** → select the variable with the smallest remaining domain, based on the fail-first principle.
- **Degree heuristic** → maximum remaining degree. If MRV gives a tie, use the degree heuristic.
- **LCV (least constraining value)** → for a given variable, choose the value that rules out the fewest values in the remaining variables.

### Forward checking

**Forward checking (inference)** → keep track of remaining legal values for unassigned variables.

**补充例子 · MRV → Degree → LCV → Forward checking**

- **给定** $D(A)=D(B)=\{\text{红},\text{蓝}\}$，$D(C)=\{\text{红},\text{绿}\}$。约束是 $A\ne B$ 和 $A\ne C$。
- **选变量** 三个变量都剩两个值，MRV 打平。$A$ 约束两个未赋值变量，$B$ 和 $C$ 各约束一个，所以 Degree heuristic 选 $A$。
- **选值** $A=\text{红}$ 会从 $B$ 和 $C$ 各删掉一个值。$A=\text{蓝}$ 只会从 $B$ 删掉一个值，所以 LCV 先试蓝色。
- **更新域** 给 $A$ 赋蓝色后，forward checking 把 $B$ 的蓝色删掉，$B$ 只剩红色，$C$ 仍可选红色或绿色。

### Quick review

**What is a solution to a CSP?** A complete and consistent assignment of values to all variables.

**What is MRV?** wSelect the unassigned variable with the fewest remaining legal values.

**What is the degree heuristic?** Select the variable with the most constraints on remaining unassigned variables.

**What is LCV?** Select the value that rules out the fewest legal values in the remaining variables.

**What is forward checking?** Keep track of remaining legal values for unassigned variables and detect failure when any domain becomes empty.

**What is backtracking search?** A variation of depth-first search that assigns values one variable at a time and revises previous assignments when no legal values remain.

**Why are MRV and LCV used together?** MRV selects the most constrained variable to detect failures early, while LCV preserves flexibility for future assignments.

Variable—Domain—MRV—Degree
