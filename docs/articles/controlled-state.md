(article-controlled-state)=
# Controlled states

```{warning}
Agent-generated, not reviewed yet
```

A controlled state has no correlations between observables supported sufficiently far apart.


## Definition

Let $\cA$ be a {prf:ref}`quantum spin system <def-quantum-spin-system>` on a {prf:ref}`bornological coarse space <def-bornological-coarse-space>` $(X,\cB,\cC)$.
Write $\cA_Y$ for its algebra of observables supported in $Y\subseteq X$.

```{prf:definition} Controlled state
:nonumber:
:label: def-controlled-state

Let $E$ be an entourage.
A {prf:ref}`state <def-state>` $\omega$ on $\cA_X$ is *$E$-controlled* if
$$
\omega(ab)=\omega(a)\omega(b)
$$
for every pair of subsets $Y,Z\subseteq X$ with $(Y\times Z)\cap E=\varnothing$ and all $a\in\cA_Y$, $b\in\cA_Z$.
It is *controlled* if it is $E$-controlled for some entourage $E\in\cC$.
```

Supposing that $E$ is a symmetric entourage, the condition $(Y\times Z)\cap E=\varnothing$ is equivalent to
$$
Y_E \cap Z = \emptyset, \qquad Y \cap Z_E = \emptyset,
$$
where we used the {ref}`fattening notation <def-fattening>`.
It is enough to test bounded supports, because local observables are norm dense in the corresponding subset algebras.
In other words, the sets $Y$ and $Z$ are required to be $E$-separated.

For a coarse structure obtained from a metric, choosing $E=\{(x,y) \mid d(x,y)\leq R\}$ says that the factorization holds whenever every point of $Y$ is at distance greater than $R$ from every point of $Z$.

## Factor states

```{prf:definition} Factor state
:nonumber:
:label: def-factor-state

A *factor state* on a spin system $\cA$ on $X$ is a {prf:ref}`state <def-state>` $\omega$ on $\cA_X$ that is {prf:ref}`controlled <def-controlled-state>` by the diagonal.
```

Equivalently, in the pointwise tensor-product description of a spin system, a factor state is a product $\omega=\bigotimes_{x\in X}\omega_x$ of on-site states.
The term 'factor state' used here should not be confused with the more general operator-algebraic use of *factor state* for a state whose GNS von Neumann algebra has trivial center.

For factor states that are additionally pure, we have the following alternative characterization:

```{prf:definition} Pure factor state
:nonumber:
:label: def-pure-factor-state

A *pure factor state* on $\cA$ is a state $\omega$ whose restriction to $\cA_B$ is pure for every bounded $B\subseteq X$.
```

Indeed, the restriction to each point is pure, and {ref}`factorization over a pure restriction <pure-state-products>` forces product factorization on each finite tensor product.
Locality and norm density then determine the state on the whole algebra.
Conversely, a bounded subset contains only finitely many nontrivial matrix factors, so a product of pure on-site states restricts to a pure state there.

## Controlled states on stable spin systems

Controlled states and factor states can be defined on {prf:ref}`stable spin systems <def-stable-spin-system>` in an analogous way, but with an additional condition:

```{prf:definition} Controlled state on a stable spin system
:nonumber:
:label: def-controlled-state-stable

A *controlled state* on a {prf:ref}`stable spin system <def-stable-spin-system>` $\cA$ is a state $\omega$ on $\cA_X$ satisfying the same factorization condition {prf:ref}`as above <def-controlled-state>` and which is additionally *locally normal*, meaning that for each bounded set $B \subseteq X$, $\omega$ restricts to a normal state on $\cA_B$.
```

Recall here that a state $\omega$ on a von Neumann algebra $A$ is *normal* if it is continuous with respect to the ultraweak topology.
Equivalently, $\omega$ is given by pairing with an element of the predual $A_*$.
