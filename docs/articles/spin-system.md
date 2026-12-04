(article-spin-system)=
(article-local-net)=
# Quantum spin system

A quantum spin system on a {prf:ref}`coarse space <def-bornological-coarse-space>` is a {prf:ref}`local controlled object <def-local-controlled-object>` valued in matrix algebras.
They are relevant for {ref}`quantum cellular automata <article-quantum-cellular-automaton>` and {ref}`gapped phases <article-gapped-phase>`.

## Definition

Let $(X, \cB, \cC)$ be a bornological coarse space.
A quantum spin system is a {prf:ref}`local controlled object <def-local-controlled-object>` valued in the symmetric monoidal category of matrix algebras.
They are also called *local matrix nets* in [*Quantum cellular automata are a coarse homology theory*, Remark 2.17](https://arxiv.org/abs/2603.10501).
Spelling out the details leads to the following definition.

```{prf:definition} Quantum spin system
:nonumber:
:label: def-quantum-spin-system

A *quantum spin system* $\cA$ on $X$ consists of a $C^*$-algebra $\cA_X$ over $X$ together with an assignment of $C^*$-subalgebras $\cA_Y$ for each subset $Y \subseteq X$ such that the following holds:

1. If $Y_1 \subseteq Y_2$, then $\cA_{Y_1} \subseteq \cA_{Y_2}$;
2. For disjoint subsets $Y,Y'$, the subalgebras $\cA_Y$ and $\cA_{Y'}$ commute;
3. Whenever $(Y_i)_{i \in I}$ is a collection of disjoint subsets with union $Y$, then linear combinations of finite products of elements in the subalgebras $\cA_{Y_i}$ form a dense subset of $\cA_Y$.
4. If $B \subseteq X$ is bounded, then $\cA_B$ is isomorphic to a full matrix algebra.

The union $\cA_X^{\mathrm{alg}}$ of all subalgebras $\cA_B$ for bounded subsets $B \subseteq X$ is called the *local algebra* of the spin system.
Its $C^*$-closure $\cA_X$ is the *quasi-local algebra*.
```

In particular, whenever $Y, Y' \subseteq X$ are disjoint subsets, we have an isomorphism
$$
\cA_Y \otimes \cA_{Y'} \cong \cA_{Y \sqcup Y'},
$$
given by multiplication in $\cA_X$.

```{prf:definition} Support of quantum spin system
:nonumber:
:label: def-support-quantum-spin-system

The *support* $\Lambda\subseteq X$ of a quantum spin system $\cA$ is the collection of all $x \in X$ such that $\cA_x$ is not isomorphic to $\C$.
```

A function $q : X \to \N$ with locally finite support (meaning that each $B \subseteq X$ bounded contains only finitely many points $x$ with $q(x) \neq 1$) determines a spin system by setting
$$
\cA_Y=\bigotimes_{x \in Y} \Mat_{q_x}(\C).
$$
If $Y$ is bounded, only finitely many factors are not equal to $\C$, so the tensor product is finite.
Otherwise, the right-hand side is to be understood as the $C^*$-algebraic infinite tensor product.
Every spin system is isomorphic to one of this form, as proved in {ref}`the point-object proposition <theorem-local-objects-points>`.
In other words, the {prf:ref}`support <def-support-quantum-spin-system>` is always <prf:ref>`locally finite <def-locally-finite>`.

## Controlled homomorphisms

Let $(X, \cB, \cC)$ be a bornological coarse space and let $\cA$ and $\cD$ be spin systems over $X$.

```{prf:definition} Controlled homomorphisms
:nonumber:
:label: def-controlled-homomorphism-of-spin-system

For an entourage $E$, a unital $*$-homomorphism $\varphi : \cA_X \to \cD_X$ between the quasi-local algebras is $E$-*controlled* if
$$
\varphi(\cA_B) \subseteq \cD_{B_E}
$$
for all bounded subsets $B \subseteq X$.
It is *controlled* if it is $E$-controlled for some entourage $E$.
It has *propagation zero* if it is $\Delta$-controlled, where $\Delta$ is the diagonal.
```

Controlled *auto*morphisms of spin systems are also called {ref}`quantum cellular automata <article-quantum-cellular-automaton>`.

## Conditional expectations for subsets

Let $\cA$ be a spin system over a bornological coarse space $(X, \cB, \cC)$.
Each matrix algebra has a unique normalized trace.
Their tensor product determines a tracial state $\tau_Y$ on $\cA_Y$ for every subset $Y$.
Locality gives a canonical identification
$$
\cA_X\cong\cA_Y \otimes \cA_{X\setminus Y}.
$$

```{prf:definition} Conditional expectation onto a subset
:nonumber:
:label: def-subset-conditional-expectation

The *conditional expectation onto $\cA_Y$* is
$$
\mathbb E_Y = \id_{\cA_Y}\otimes\tau_{X\setminus Y}:
\cA_X\longrightarrow\cA_Y.
$$
```

It is a unital completely positive contraction, fixes $\cA_Y$, and satisfies $\mathbb E_Y(bac)=b\mathbb E_Y(a)c$ for $b,c\in\cA_Y$.
Furthermore, $\mathbb E_Y\mathbb E_Z=\mathbb E_{Y\cap Z}$ and $\mathbb E_Y(\cA_B)\subseteq\cA_{B\cap Y}$.
All these statements follow first on finite tensor products by partial trace and then on the completion by continuity.

Write $\Lambda=\{x\in X \mid \cA_x\not\cong\C\}$ for the support of the spin system.
Write $\cA_x^\circ=\ker\tau_x$ for $x\in X$, and set $\cA_F^\circ=\bigotimes_{x\in F}\cA_x^\circ$, with $\cA_\varnothing^\circ=\C\mathbf1$.
Then
$$
\cA_X^{\mathrm{alg}}
 =\bigoplus_{F\subseteq\Lambda,\ F\text{ finite}}\cA_F^\circ.
$$
This is a direct sum of vector spaces, not a decomposition into subalgebras.
On its $F$-summand, $\mathbb E_Y$ is the identity if $F\subseteq Y$ and zero otherwise.
This exact-support decomposition is used in the proof that {ref}`controlled derivations are locally generated <theorem-controlled-derivations>`.

## Stable spin system

A *stable* spin system allows infinite-dimensional on-site algebras.
Full matrix algebras are replaced by type $\mathrm{I}$ factors with separable predual.

Let $(X, \cB, \cC)$ be a bornological coarse space.

```{prf:definition} Stable spin system
:nonumber:
:label: def-stable-spin-system

A *stable spin system* on $X$ is a {prf:ref}`local controlled object <def-local-controlled-object>` $\cA$ in the category of von Neumann algebras, normal unital $*$-homomorphisms and the spatial von Neumann algebra tensor product, $\cA_B$ is a type $\mathrm{I}$ factor with separable predual for each $B \subseteq X$ bounded.
```

The condition on $\cA_B$ means that it is isomorphic to $B(H)$ for a separable Hilbert space $H$.
For bounded subsets $B\subseteq B'$, the structure map $\cA_B\hookrightarrow\cA_{B'}$ is an injective, unital and normal $*$-homomorphism.
For disjoint bounded subsets $B_1,B_2\subseteq X$, locality gives an isomorphism
$$
\cA_{B_1}\,\overline{\otimes}\,\cA_{B_2}\cong\cA_{B_1\sqcup B_2},
$$
where $\overline{\otimes}$ denotes the spatial von Neumann tensor product.


The {ref}`point-object proposition <theorem-local-objects-points>` shows that the *support*
$$
\Lambda=\{x\in X\mid\cA_{\{x\}}\not\cong\C\}
$$
is locally finite: every bounded subset of $X$ meets $\Lambda$ in finitely many points.
Writing $\cA_x=\cA_{\{x\}}$, we have canonical identifications
$$
\cA_B\cong\overline{\bigotimes}_{x\in B\cap\Lambda}\cA_x
$$
for bounded $B$, with empty tensor product $\C$.
Conversely, any family of nontrivial type $\mathrm{I}$ factors with separable predual attached to the points of a locally finite subset $\Lambda\subseteq X$ determines a stable spin system by this formula.
Any {prf:ref}`spin system <def-quantum-spin-system>` is a stable spin system but not vice versa.

When $(B_i)_{i \in I}$ is a collection of bounded subsets with union a bounded subset $B$, then the von Neumann algebra $\cA_B$ is generated by the union of the subalgebras $\cA_{B_i}$, in the sense that the linear span of products of elements of the $\cA_{B_i}$ are ultraweakly dense.
However, the continuity property required by a {prf:ref}`controlled object <def-controlled-object>` is generally stronger than this requirement: Under a directedness assumption, requires $\cA_B$ to be the colimit of the $\cA_{B_i}$ in the category of von Neumann algebras.
When only requiring the ultraweakly closure condition, a stable spin system may not generally possess a locally finite {prf:ref}`support <def-support-quantum-spin-system>`; see [Agent prompt:--Give counter example in separate theorem file--].

For an arbitrary subset $Y\subseteq X$, define
$$
\cA_Y:=\mathop{\colim}_{B\in\cB,\ B\subseteq Y}^{C^*}\cA_B,
$$
where this colimit is taken in the category of $C^*$-algebras.
The *quasi-local algebra* $\cA_X$ is the norm completion of the *local algebra* $\cA_X^{\mathrm{alg}}=\bigcup_{B\in\cB}\cA_B$.
The bounded-region algebras are von Neumann algebras, while $\cA_X$ is generally only a $C^*$-algebra.
A global von Neumann algebra can be obtained as $\pi(\cA_X)''$ in a chosen locally normal representation $\pi$, but this representation is additional data.

Controlled homomorphisms $\varphi$ of stable spin systems are defined in the same way as {prf:ref}`for ordinary ones <def-controlled-homomorphism-of-spin-system>`, but assuming that the restricted $*$-homomorphisms $\varphi|_{\cA_B} : \cA_B \to \cD_{B_E}$ are normal.

## Pointed spin system

Let $(X, \cB, \cC$ be a bornological coarse space.

```{prf:definition} Factor state
:nonumber:
:label: def-stable-spin-system

A *factor state* on a stable spin system $\cA$ on $X$ is a {prf:ref}`state <def-state>` $\omega$ on $\cA_X$ with the property that whenever $Y_1, Y_2 \subseteq X$ are disjoint subsets, then $\omega$ factors as $\omega = \omega_1 \otimes \omega_2$ with respect to the isomorphism
$$
\cA_X \cong \cA_{Y_1} \otimes \cA_{Y_2}.
$$
```

Equivalently, a factor state on $\cA$ consists of a state $\omega_B$ on $\cA_B$ for every bounded subseteq $B \subseteq X$, in such a way that when $B \subseteq B'$, we have
$$
\omega_{B'}|_{\cA_B} = \omega_B.
$$
By [--wasn't there a theorem page proving this?--], if $\omega$ is {prf:ref}`pure <def-pure-state>`, then it suffices to check that all restrictions $\omega|_{\cA_B}$ are pure as well.

```{prf:definition} Pointed spin system
:nonumber:
:label: def-pointed-spin-system

A *pointed (stable) spin system* is a spin system $\cA$ on $X$ together with a pure factor state $\omega$ on $\cA_X$.
```

For pointed spin systems $(\cA, \omega)$, $(\cB, \nu)$, a controlled morphism $\varphi \cA \to \cB$ *preserves the states* if $\omega = \nu \circ \varphi$.