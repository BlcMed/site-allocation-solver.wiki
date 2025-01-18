# Introduction

A company plans to serve $M$ clients, indexed by $i = 1, 2, \dots, M$, in an interurban area from a set of facilities (factories or warehouses) that it intends to build. These facilities can be established at $N$ potential sites, indexed by $j = 1, 2, \dots, N$. Each site $j$ is characterized by:

- A maximum capacity $q_j$,
- A construction cost $c_j$.

Each client $i$ has a random monthly demand $d_i$ and can be served by an open facility. Supplying client $i$ from a facility at site $j$ generates a unit revenue $r_{ij}$.
A feasibility condition for the problem is:
 
$$\sum_i d_i \le \sum_j q_j$$

# Deterministic Mathematical Model

## Decision Variables
- $x_{ij}$: Quantity of product supplied to client $i$ by site $j$.
- $s_j$: Binary variable indicating whether a facility is constructed at site $j$ ($s_j = 1$) or not ($s_j = 0$).

## Objective Function

Minimize the total cost:
$$\min Z = \sum_{j=1}^M c_{j} s_{j} - \sum_{i=1}^N \sum_{j=1}^M r_{i,j} x_{i,j}$$


## Constraints

- The total supply from site $j$ cannot exceed its capacity if a facility is built:

$$
\sum_{i=1}^N x_{i,j} \leq q_j s_j, \quad \forall j \in \{1, \dots, N\}
$$

- The demand of each client $i$ must be satisfied:

$$
\sum_{j=1}^M x_{i,j} = d_{i}, \quad \forall i \in \{1, \dots, M\}
$$

- Non-negativity constraint for the supply quantities:

$$
x_{i,j} \geq 0, \quad \forall i \in {1, \dots, N},\ \forall j \in {1, \dots, M}
$$

- Binary constraint for facility construction:

$$
s_j \in \{0,1\}, \quad \forall j \in {1, \dots, M}
$$
