# Rigidity, algebraicity and finiteness of complete mutually unbiased bases

For a complete family of d+1 mutually unbiased bases, a trace identity forces every stationary tuple of complex commutator velocities to agree with one common infinitesimal conjugation. Fixing a reference basis and phases then gives algebraic entries and a finite set of normalized labelled solutions in each fixed dimension. The Lean proofs impose no covariance group or restriction to roots of unity. They do not decide existence in a non-prime-power dimension.

## Complete families and their degrees of freedom

Let $B_i$ be $d+1$ unitary matrices of size $d\geq2$. Write $P_{ia}$ for the orthogonal projector onto column $a$ of $B_i$. Assume $\operatorname{tr}(P_{ia}P_{jb})=1/d$ whenever $i\ne j$. A common change of coordinates and arbitrary column phases preserve these conditions. We determine what remains of a continuous deformation after those freedoms are removed.

**Theorem 1 (infinitesimal rigidity, `CompleteBases.rigidity`).** Suppose complex matrices $X_i$ give velocities $[X_i,P_{ia}]$ preserving all pairwise trace overlaps to first order. There is a single matrix $Y$ with
$$
[X_i,P_{ia}]=[Y,P_{ia}]\quad\text{for all }i,a.
$$
The matrices are allowed to be complex without any skew-adjointness requirement. This extension matters for the arithmetic application.

## A trace identity

Write $E_i(T)=\sum_a\operatorname{tr}(P_{ia}T)P_{ia}$. On the traceless matrices the $d+1$ diagonal traceless spaces are mutually orthogonal and have total dimension $(d+1)(d-1)=d^2-1$. Separating the scalar component gives the reconstruction formula
$$
\sum_i E_i(T)=T+\operatorname{tr}(T)I.
$$
This is the second-moment identity for complete families, also familiar from the projective design result of Klappenecker and Rötteler.

Call a tuple $X$ horizontal if $E_i(X_i)=0$ for each $i$. For $p=(i,a)$ and $q=(j,b)$ set
$$
z_X(p,q)=\operatorname{tr}(P_qX_iP_p),\qquad
S_X(p,q)=z_X(p,q)+z_X(q,p).
$$
For horizontal tuples, summing over ordered pairs gives
$$
\sum_{p,q} S_X(p,q)^2=
\frac{2}{d}\left(\operatorname{tr}\left((\sum_i X_i)^2\right)
-\sum_i\operatorname{tr}(X_i^2)\right).
$$
These are ordinary complex squares. Indeed $T=X_iP_p$ has trace zero and $T^2=0$ by rank-one compression. Pairing reconstruction with $T$ gives $\sum_q z_X(p,q)^2=0$. For the cross terms, pairs within a basis contribute zero. Across different bases the rank-one formulas give
$$
z_X(p,q)z_X(q,p)=d^{-1}\operatorname{tr}(X_iP_p X_jP_q).
$$
Summing over the column indices yields the asserted identity.

## Removing common motion

Set $H_i=X_i-E_i(X_i)$, $Y=d^{-1}\sum_i H_i$ and
$$
Z_i=H_i-Y+E_i(Y).
$$
Subtracting a diagonal part leaves each commutator unchanged. Subtracting one common generator leaves the derivatives of trace overlaps unchanged by cyclicity. Thus $Z$ still satisfies the stationarity equations. It is horizontal, and $\sum_i Z_i=0$ by reconstruction and $\operatorname{tr}Y=0$.

For clarity, write the stationarity equation as
$$
\operatorname{tr}([Z_i,P_p]P_q+P_p[Z_j,P_q])=0.
$$
Expanding it gives $S_Z(p,q)=\overline{S_{Z^*}(p,q)}$, where $Z^*$ denotes componentwise adjoint. Polarize the complex quadratic identity between $Z$ and $Z^*$. Both tuples are horizontal and centered, so
$$
\sum_{p,q}|S_Z(p,q)|^2=-\frac{2}{d}\sum_i\operatorname{tr}(Z_i^*Z_i).
$$
The two signs force every $Z_i=0$. The definition of $Z_i$ now proves Theorem 1.

A velocity $V_{ia}$ satisfying the linearized multiplication equations within a basis has the required commutator form. Specifically, set $X_i=\sum_b V_{ib}P_{ib}$ and use
$$
V_{ia}P_{ib}+P_{ia}V_{ib}=\delta_{ab}V_{ia}
$$
to obtain $[X_i,P_{ia}]=V_{ia}$. This lets us apply the theorem to algebraic derivations and to limits of secants.

## Normalization and arithmetic

Choose distinct labels $r,s$ and a coordinate $e$. Normalize $B_r=I$, column $e$ of $B_s$ to the constant vector $1/\sqrt d$, and row $e$ of each $B_i$ with $i\ne r$ to the same constant. This is possible by a common unitary followed by row phases and compensating column phases. The entries to be dephased all have modulus $1/\sqrt d$.

**Theorem 2 (algebraic entries, `CompleteBases.algebraic`).** Every entry of a normalized complete family is algebraic over $\mathbb Q$.

Let $\delta$ be any field derivation of $\mathbb C$ over $\mathbb Q$. Apply it entrywise to the projector multiplication laws and the rational overlap identities. By the preceding argument $\delta P_{ia}=[Y,P_{ia}]$ for one common $Y$. The product rule therefore makes the derivative of any projector word a commutator, whose trace vanishes. There is no need to differentiate a complex conjugate as a conjugate of a derivative.

A transcendental number can be included in a transcendence basis, assigned derivative one, and the resulting derivation extended over the algebraic extension in characteristic zero. Hence every word trace is algebraic. For $i\ne r$ direct multiplication gives
$$
(B_i)_{ab}=d^{3/2}\operatorname{tr}(P_{ra}P_{ib}P_{re}P_{se}).
$$
This proves algebraicity and also shows that an array of projectors determines its normalized bases.

## From local to global finiteness

**Theorem 3 (finite labelled solution set, `CompleteBases.finite_solutions`).** With the dimension and the normalization labels fixed, there are finitely many normalized complete families.

The normalized equations cut out a closed subset of a finite product of compact unitary groups. Its projector image is compact. If infinitely many arrays existed, take distinct pairs $P_n,Q_n$ approaching a common limit $P$. Normalize their differences by $\|Q_n-P_n\|$ and extract a subsequence converging to a unit vector $V$. Subtracting the projector identities, dividing by the same distance and passing to the limit gives the linearized equations. For example the two terms in the multiplication law before taking the limit use $V_nP_n$ and $Q_nV_n$. The overlap equations follow in the same way.

By Theorem 1 the limiting motion is common conjugation. Normalization fixes every coordinate projection and the projection onto the constant vector. A matrix commuting with the former is diagonal, and commuting with the latter forces its diagonal entries to agree. Thus the generator is scalar and $V=0$, a contradiction. Recovery of the normalized entries proves finiteness for the bases themselves.

The Lean project checks these assertions in `N3/Gauge.lean`, `N3/Algebraic.lean` and `N3/Finite.lean`. The result concerns deformations, in distinction to arranging prescribed rays into bases. It gives no bound on the size of the finite set and leaves the [existence question](https://openquantumproblems.com/p/N3) open. In particular it does not exclude a nonempty finite set in dimension six.

Bruzda, Goyeneche and Życzkowski found that the known complete families in dimensions 4, 8, 9 and 16 are isolated, and asked whether this holds in every prime-power dimension. Theorem 3 implies it for every complete family, since normalization is continuous.

## Source material

- [Open Quantum Problems, complete families outside prime-power dimensions](https://openquantumproblems.com/p/N3)
- [A. Klappenecker and M. Rötteler, Mutually Unbiased Bases are Complex Projective 2-Designs](https://arxiv.org/abs/quant-ph/0502031)
- [W. Bruzda, D. Goyeneche and K. Życzkowski, Quantum measurements with prescribed symmetry](https://arxiv.org/abs/1704.04609)
- [M. Matolcsi and M. Weiner, A rigidity property of complete systems of mutually unbiased bases](https://arxiv.org/abs/2112.00090)
- [Lean entry module](lean/CompleteBases.lean)
