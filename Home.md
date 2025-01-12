# Plan d'Optimisation des Installations et Affectation des Clients

## Introduction

Une entreprise souhaite desservir $M$ clients, indexés par $i = 1, 2, \dots, M$, dans une zone interurbaine à partir d'un ensemble d'installations (usines ou entrepôts) qu'elle envisage de construire. Ces installations peuvent être implantées sur $N$ sites potentiels, indexés par $j = 1, 2, \dots, N$. Chaque site $j$ est caractérisé par :

- une capacité maximale $q_j$,
- un coût de construction $c_j$.

Chaque client $i$ a une demande mensuelle aléatoire $d_i$ et peut être desservi par une installation ouverte. L'approvisionnement d'un client $i$ depuis une installation sur le site $j$ génère un revenu unitaire $r_{ij}$.  
Une condition de réalisabilité du problème est que:  
$$\sum_i d_i \le \sum_j q_j$$

---

## Modèle Mathématique

### Variables de Décision

- $x_{ij}$ : Quantité de produit fournie au client $i$ par le site $j$.
- $s_j$ : Variable binaire indiquant si une installation est construite sur le site $j$ ($s_j = 1$) ou non ($s_j = 0$).

### Fonction Objectif

Minimiser le coût total :  
$$\min Z = \sum_{j=1}^M c_{j} s_{j} - \sum_{i=1}^N \sum_{j=1}^M r_{i,j} x_{i,j}$$

### Contraintes

$$
\sum_{i=1}^N x_{i,j} \leq P s_j, \quad \forall j \in \{1, \dots, N\}
$$
$$
\sum_{i=1}^N x_{i,j} \leq q_j, \quad \forall j \in \{1, \dots, M\}
$$
$$
\sum_{j=1}^M x_{i,j} = d_{i}, \quad \forall i \in \{1, \dots, M\}
$$
$$
x_{i,j} \geq 0, \quad \forall i \in {1, \dots, N},\ \forall j \in {1, \dots, M}
$$
$$
s_j \in \{0,1\}, \quad \forall j \in {1, \dots, M}
$$

Où $P$ est un nombre arbitrairement grand qui peut être fixé à une borne supérieure de la somme des demandes.
