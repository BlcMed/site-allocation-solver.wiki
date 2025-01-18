## Introduction to Stochastic Linear Programming  

Uncertainty is a critical factor in decision-making processes, especially in real-world applications such as supply chain management, finance, and energy systems. **Stochastic Linear Programming (SLP)** offers a mathematical framework to address problems where some parameters are uncertain but can be described using probabilistic distributions.  

One widely studied approach in SLP is **Two-Stage Stochastic Programming**. This method separates decisions into two stages:  
1. **First-stage decisions**, made before the uncertainty is revealed.  
2. **Second-stage decisions**, made after the uncertainty is realized, to adapt and respond optimally to the observed outcomes.  

## Two-Stage Problem Definition  

The core idea of **two-stage stochastic programming** is that decisions must rely solely on the information available at the time of decision-making and cannot depend on future observations. This approach is widely used to model optimization problems under uncertainty, where decisions are split into two stages:  
1. **First-stage (here-and-now) decisions**: Made before uncertainty is realized.  
2. **Second-stage (recourse) decisions**: Adapt to the observed uncertainty to minimize costs or optimize outcomes.  

### Classical Two-Stage Linear Formulation  

For linear problems, the two-stage stochastic programming problem is formulated as:  

#### First-Stage Problem:  
$$ 
\begin{aligned} 
    \min_{x \in \mathbb{R}^n} & \quad g(x) = c^T x + \mathbb{E}_{\xi}[Q(x, \xi)], \\  
    \text{subject to} & \quad Ax = b, \\  
                      & \quad x \geq 0.  
\end{aligned} 
$$  

#### Second-Stage Problem:  
$$ 
\begin{aligned} 
    Q(x, \xi) = \min_{y \in \mathbb{R}^m} & \quad q(\xi)^T y, \\  
    \text{subject to} & \quad T(\xi)x + W(\xi)y = h(\xi), \\  
                      & \quad y \geq 0.  
\end{aligned} 
$$  

---

### Interpretation Of The Two-Stage Linear Formulation  

$$
\text{In this formulation: At the first stage, we make a "here-and-now" decision } x \text{ before the realization of the uncertain data } \xi \text{, viewed as a random vector, is known.}
$$

$$
\text{At the second stage, after a realization of } \xi \text{ becomes available, we optimize our behavior by solving an appropriate optimization problem.}
$$

$$
\text{At the first stage, we optimize (minimize in the above formulation) the cost } c^T x \text{ of the first-stage decision plus the expected cost of the (optimal) second-stage decision.}
$$

The second-stage problem can be viewed as:

1. 

$$ \text{An optimization problem describing our supposedly optimal behavior when the uncertain data is revealed.} $$  

2. 

$$ \text{A recourse action, where } W y \text{ compensates for any possible inconsistency in the system } T x \leq h, \text{ and } q^T y \text{ is the cost of this recourse action.} $$

$$
\text{The considered two-stage problem is linear because the objective functions and the constraints are linear.}
$$


---

## Document Outline  

This document will explore the following topics in detail:  

1. **Deterministic Formulation of the Warehouse-Client Supply Problem**  
   - A baseline linear programming model for solving the supply problem under deterministic conditions, where all data is assumed to be known in advance.  

2. **Stochastic Programming Formulation**  
   - Extending the deterministic model to incorporate uncertainty in client demands, using a two-stage stochastic programming approach.  

3. **Metrics for Solution Efficiency**  
   - Explanation and computation of key performance metrics in stochastic programming, including:  
     - **Wait-and-See Solution (WS)**  
     - **Expected Value of the Problem (EEV)**  
     - **Expected Value of Perfect Information (EVPI)**  
     - **Value of the Stochastic Solution (VSS)**  

This structured approach will highlight the strengths of stochastic programming in handling uncertainty and provide insights into evaluating and comparing solution strategies.  
