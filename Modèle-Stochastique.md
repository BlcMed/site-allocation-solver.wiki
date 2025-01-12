# Modèle Stochastique

## Variable Aléatoire

L'entreprise ne peut pas prédire avec certitude les demandes exactes des clients, car celles-ci dépendent souvent de facteurs externes imprévisibles tels que les fluctuations du marché, les comportements des consommateurs ou des événements imprévus. Dans ce contexte, la prise en compte de l'incertitude dans la modélisation devient essentielle pour optimiser les décisions stratégiques et opérationnelles.

Soit:

$$
d_i(\xi) \in \mathbb{R}
$$

la demande stochastique du client $i$.

## Variables de Décision de Premier et Deuxième Stages

Il n'est pas envisageable de construire un entrepôt après que les demandes ne soient plus stochastiques (ce n'est pas pratique dans des situations réalistes). Cependant, rien n'empêche de modifier la quantité servie à chaque client depuis un site une fois la demande connue.

### Variables de décision de premier stage :
$$
s_j \in \mathbb{B}
$$
  
1 si le site $j$ est utilisé, 0 sinon.

### Variables de décision de deuxième stage :
$$
x_{i,j}(\xi) \in \mathbb{B}
$$
  
1 si le client $i$ est affecté au site $j$, 0 sinon.

## Représentation Implicite du Programme Stochastique

**Fonction Objectif**

$$
\min z = \sum_{j=1}^N c_{j}s_{j} - \mathbb{E}_{\xi}(Q(s_j, \xi))
$$

Où $Q(s_j, \xi)$ représente la solution du **problème de Recours** pour une réalisation donnée de la demande suivant :

$$
\min \sum_{i=1}^M \sum_{j=1}^N r_{i,j} x_{i,j}(\xi)
$$

**Sous contraintes :**

$$
\sum_{i=1}^M x_{i,j}(\xi) \leq P s_j, \quad \forall j \in [1, N]
$$

$$
\sum_{i=1}^M x_{i,j}(\xi) \leq q_j, \quad \forall j \in [1, N]
$$

$$
\sum_{j=1}^N x_{i,j}(\xi) = d_{i}(\xi), \quad \forall i \in [1, M]
$$

$$
x_{i,j} \geq 0, \quad \forall i \in \{1, \dots, N\},\ \forall j \in \{1, \dots, M\}
$$

## PDE pour une Réalisation des Scénarios Discrets

La demande $d_i$ peut prendre trois valeurs : $\overline{d_i}$, $(1 + \delta) \overline{d_i}$ ou $(1 - \delta) \overline{d_i}$. Il y a donc trois scénarios possibles. On définit $x_{i,j,k}$ comme la variable $x_{i,j}$ pour le scénario $\xi_k$. Le programme déterministe équivalent (PDE) s'écrit :

$$
\min \sum_{j=1}^N c_j s_j + \sum_{k=1}^3 p_k \sum_{i=1}^M \sum_{j=1}^N r_{i,j} x_{i,j,k}
$$

**Sous les contraintes :**

$$
\sum_{i=1}^M x_{i,j,1} \leq P s_j, \quad \forall j \in [1, N]
$$

$$
\sum_{i=1}^M x_{i,j,1} \leq q_j, \quad \forall j \in [1, M]
$$

$$
\sum_{j=1}^N x_{i,j,1} = \overline{d_i}, \quad \forall i \in [1, M]
$$

$$
\sum_{i=1}^M x_{i,j,2} \leq P s_j, \quad \forall j \in [1, N]
$$

$$
\sum_{i=1}^M x_{i,j,2} \leq q_j, \quad \forall j \in [1, M]
$$

$$
\sum_{j=1}^N x_{i,j,2} = (1 - \delta) \overline{d_i}, \quad \forall i \in [1, M]
$$

$$
\sum_{i=1}^M x_{i,j,3} \leq P s_j, \quad \forall j \in [1, N]
$$

$$
\sum_{i=1}^M x_{i,j,3} \leq q_j, \quad \forall j \in [1, M]
$$

$$
\sum_{j=1}^N x_{i,j,3} = (1 + \delta) \overline{d_i}, \quad \forall i \in [1, M]
$$

$$
x_{i,j,k} \geq 0, \quad \forall i \in [1, M],\ \forall j \in [1, N],\ \forall k \in \{1,2,3\}
$$

$$
s_j \in \{0,1\}, \quad \forall j \in [1, N]
$$


## PDE pour une Réalisation des Scénarios Discrets

La demande $d_i$ peut prendre trois valeurs : $\overline{d_i}$, $(1 + \delta) \overline{d_i}$ ou $(1 - \delta) \overline{d_i}$. Il y a donc trois scénarios possibles. On définit $x_{i,j,k}$ comme la variable $x_{i,j}$ pour le scénario $\xi_k$. Le programme déterministe équivalent (PDE) s'écrit :

$$
\min \sum_{j=1}^N c_j s_j + \sum_{k=1}^3 p_k \sum_{i=1}^M \sum_{j=1}^N r_{i,j} x_{i,j,k}
$$

**Sous les contraintes :**

$$
\sum_{i=1}^M x_{i,j,1} \leq P s_j, \quad \forall j \in [1, N]
$$

$$
\sum_{i=1}^M x_{i,j,1} \leq q_j, \quad \forall j \in [1, M]
$$

$$
\sum_{j=1}^N x_{i,j,1} = \overline{d_i}, \quad \forall i \in [1, M]
$$

$$
\sum_{i=1}^M x_{i,j,2} \leq P s_j, \quad \forall j \in [1, N]
$$

$$
\sum_{i=1}^M x_{i,j,2} \leq q_j, \quad \forall j \in [1, M]
$$

$$
\sum_{j=1}^N x_{i,j,2} = (1 - \delta) \overline{d_i}, \quad \forall i \in [1, M]
$$

$$
\sum_{i=1}^M x_{i,j,3} \leq P s_j, \quad \forall j \in [1, N]
$$

$$
\sum_{i=1}^M x_{i,j,3} \leq q_j, \quad \forall j \in [1, M]
$$

$$
\sum_{j=1}^N x_{i,j,3} = (1 + \delta) \overline{d_i}, \quad \forall i \in [1, M]
$$

$$
x_{i,j,k} \geq 0, \quad \forall i \in [1, M],\ \forall j \in [1, N],\ \forall k \in \{1,2,3\}
$$

$$
s_j \in \{0,1\}, \quad \forall j \in [1, N]
$$
