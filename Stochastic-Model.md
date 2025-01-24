# Variable Aléatoire

The company cannot predict clients' exact demands with certainty, as these demands often depend on unpredictable external factors such as market fluctuations, consumer behavior, or unforeseen events. In this context, incorporating uncertainty into the modeling process becomes essential for optimizing strategic and operational decisions.

Let:

$$
d_i(\xi) \in \mathbb{R}
$$

be the stochastic demand of client $i$.

# be the stochastic demand of client

It is not feasible to build a warehouse after the demands are no longer stochastic (this is impractical in realistic scenarios). However, the quantity served to each client from a given site can still be adjusted once the demand is known.

## First-Stage Decision Variables:

$$
s_j \in \mathbb{B}
$$
  
1 if site $j$ is used, 0 otherwise.

## Second-Stage Decision Variables:

$$
x_{i,j}(\xi) \in \mathbb{B}
$$

1 if client $i$ is assigned to site $j$, 0 otherwise.  

# Implicit Representation of the Stochastic Program

**Objective Function:**

$$
\min z = \sum_{j=1}^N c_{j}s_{j} - \mathbb{E}_{\xi}(Q(s_j, \xi))
$$

Where $Q(s_j, \xi)$ represents the solution of the Recourse Problem for a given realization of the demand:

$$
\min \sum_{i=1}^M \sum_{j=1}^N r_{i,j} x_{i,j}(\xi)
$$

**Such That :**

$$
\sum_{i=1}^M x_{i,j}(\xi) \leq q_j s_j, \quad \forall j \in [1, N]
$$

$$
\sum_{j=1}^N x_{i,j}(\xi) = d_{i}(\xi), \quad \forall i \in [1, M]
$$

$$
x_{i,j} \geq 0, \quad \forall i \in \{1, \dots, N\},\ \forall j \in \{1, \dots, M\}
$$

# Equivalent Deterministic Program (EDP) for Discrete Scenario Realizations

The demand $d_i$ can take three values: $\overline{d_i}$, $(1 + \delta) \overline{d_i}$ or $(1 - \delta) \overline{d_i}$. We denote:
$d_{i,1} = \overline{d_i},\ d_{i,2} = (1 + \delta) \overline{d_i}, \ d_{i,3} = (1 - \delta) \overline{d_i}$ , Thus, there are three possible scenarios. Define $x_{i,j,k}$ as the variable $x_{i,j}$ for scenario $\xi_k$. The equivalent deterministic program (EDP) is written as: 

$$
\min \sum_{j=1}^N c_j s_j + \sum_{k=1}^3 p_k \sum_{i=1}^M \sum_{j=1}^N r_{i,j} x_{i,j,k}
$$

**Such That :**

$$
\sum_{i=1}^M x_{i,j,k} \leq q_j s_j \quad \forall j \in [1, N],\ \forall k \in \set{1,2,3}
$$

$$
\sum_{j=1}^N x_{i,j,k} = d_{i,k} \quad \forall i \in [1, M] \forall k \in \set{1,2,3}
$$



$$
x_{i,j,k} \geq 0, \quad \forall i \in [1, M], \ \forall j \in [1, N],\ \forall k \in \set{1,2,3\}
$$

$$
s_j \in \{0,1\}, \quad \forall j \in [1, N]
$$