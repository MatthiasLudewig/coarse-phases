(article-gapped-phase)=
# Gapped phases

A controlled gapped phase is a pair of a derivation on the global algebra of a spin system and a gapped ground state for the derivation.
The control condition in this article is imposed on the derivation, not on the state.

## Controlled gapped phases

Let $(X, \cB, \cC)$ be a {prf:ref}`bornological coarse space <def-bornological-coarse-space>` and let $\cA$ be a spin system over $X$.

```{prf:definition} Controlled gapped phase
:nonumber:
:label: def-controlled-gapped-phase

A *controlled gapped phase* on $\cA$ is a pair $(D,\omega)$ consisting of a {prf:ref}`controlled derivation <def-controlled-derivation>` $D$ and a {prf:ref}`gapped ground state <def-gapped-ground-state>` $\omega$ for $D$.
```


### A trivial gapped representative

Let $\cA$ be a spin system over a bornological coarse space $(X, \cB, \cC)$ and let $\omega_0$ be a {prf:ref}`pure factor state <def-pure-factor-state>`.
Then there is a derivation $D_0$ turning the pair $(D_0, \omega_0)$ into a gapped phase.

For the construction, write $\cA_X = \bigotimes_{x \in X} \cA_x$ and, correspondingly, $\omega_0 = \bigotimes_{x \in X} \omega_x$ and let $p_x\in\cA_x$ be the rank-one projection representing $\omega_x$, and put $h_x=1-p_x$.
Define
$$
D_0(a)=i\sum_{x\in X}[h_x,a],\qquad a\in\cA_X^{\mathrm{alg}}.
$$
Only finitely many terms act nontrivially on any local observable.
Thus $D_0$ is a well-defined derivation of propagation zero.
The pair $(D_0, \omega_0)$ is called the *trivial gapped representative* of the pointed system.

To check its gap, let $a\in\cA_B$ for $B$ bounded and write $\Omega_B$ for the product ground vector.
On the finite tensor product for $B$, the operator $H_B=\sum_{x\in B}h_x$ annihilates $\Omega_B$ and is at least one on its orthogonal complement.
Consequently,
$$
-i\omega_0(a^*D_0(a))
=\langle a\Omega_B,H_Ba\Omega_B\rangle
\geq\omega_0(a^*a)-|\omega_0(a)|^2.
$$
The gap is therefore at least one, uniformly in $B$.
The sum of on-site terms is essential for compatibility under inclusion of bounded subsets: the alternative expressions $i[1-p_B,a]$ with $p_B=\bigotimes_{x\in B}p_x$ do not generally agree when $B$ is enlarged.
