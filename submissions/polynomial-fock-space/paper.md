# Canonical commutators on polynomial Fock space

We construct the bosonic creation and annihilation operators on the complex multivariate polynomial algebra, for any set of modes. The Lean proofs verify the mixed canonical commutator and both same-kind commutators as identities of linear endomorphisms. Every finite string of creations applied to the constant vacuum is nonzero, including strings with repeated labels. The construction is algebraic and requires no choice of a Hilbert space completion.

## Why use polynomials?

For two matrices of the same finite size the trace of a commutator is zero. Over the complex numbers, the identity matrix in positive dimension has nonzero trace. Thus even one pair of operators satisfying $[a,c]=I$ needs an infinite-dimensional space. A finite set of modes can already produce such a space. The key is that the occupation of a single mode can be arbitrarily large.

Let $M$ be a set of labels, with no finiteness requirement. Write
$$
\mathcal P=\mathbb C[X_i\mid i\in M],\qquad \Omega=1.
$$
Each polynomial uses finitely many variables. For $i\in M$ define two complex linear endomorphisms of $\mathcal P$ by
$$
c_i f=X_i f,\qquad a_i f=\partial_i f.
$$
This is the algebraic polynomial part of the familiar analytic-function representation associated with Bargmann. We work on a common invariant domain from the outset. Products of operators are compositions, with the rightmost operator acting first.

## The commutators

**Theorem 1 (mixed commutator, `PolynomialFock.fock_commutator`).** For $i,j\in M$,
$$
a_i c_j-c_j a_i=\delta_{ij} I.
$$
The Lean statement writes the right side as an if-expression using a decidable equality test on labels. In ordinary mathematical notation the test just selects the two cases $i=j$ and $i\ne j$.

To prove equality of endomorphisms, apply both sides to an arbitrary polynomial $f$. The product rule gives
$$
\partial_i(X_j f)-X_j\partial_i f=(\partial_i X_j)f.
$$
The derivative of a generator is one for the same label and zero for every other label. This proves the formula, including its sign.

**Theorem 2 (creation operators, `PolynomialFock.fockRaise_comm`).** For any $i,j$ one has $c_i c_j=c_j c_i$. Indeed $X_i(X_j f)=X_j(X_i f)$ in the commutative polynomial ring.

**Theorem 3 (annihilation operators, `PolynomialFock.fockLower_comm`).** For any $i,j$ one has $a_i a_j=a_j a_i$.

It suffices by linearity to check a monomial $X^\alpha$, where $\alpha$ is a finitely supported family of nonnegative integers. When $i=j$ the two compositions coincide by definition. For $i\ne j$, either composition vanishes if one exponent is zero. Otherwise both give
$$
\alpha_i\alpha_j X^{\alpha-e_i-e_j},
$$
where $e_i$ adds one copy of label $i$. This proof uses only algebraic differentiation, so no theorem about interchanging limits or about domains of closed operators is needed.

## Arbitrary occupation

The constant polynomial is killed by every $a_i$. Given a finite list $k=(k_1,\ldots,k_m)$, let $v(k)=c_{k_1}\cdots c_{k_m}\Omega$. An empty product acts as the identity.

**Theorem 4 (nonvanishing, `PolynomialFock.fock_quanta_ne_zero`).** For every finite list of labels, $v(k)\ne 0$.

Induction on the list gives
$$
v(k)=\prod_{\ell=1}^m X_{k_\ell}.
$$
Every factor is a nonzero polynomial, and a polynomial ring over $\mathbb C$ has no zero divisors. The empty list gives $1$. This proves the assertion without requiring the labels to be distinct. In particular placing $m$ copies of a single label $i$ in the list produces $X_i^m$ for every $m$.

For a concrete order check take $f=X_i^m$. Creating and then annihilating gives $(m+1)X_i^m$. Reversing the order gives $mX_i^m$. Their difference is exactly $f$, even for the vacuum $m=0$. In two different modes, differentiating one factor does not see the newly added variable, which explains the zero in the off-diagonal case.

## Scope and reproduction

These formulas use the monomials themselves as occupation vectors. The coefficient in the lowering operation is therefore the multiplicity. Passing to a normalized basis would require a specified inner product and changes those coefficients. The four results do not assume an adjoint relation, prove essential self-adjointness or classify Hilbert space representations. For an empty label set the commutator statements are vacuous and Theorem 4 still applies to the empty list.

The implementation uses `MvPolynomial` over the complex numbers and its partial derivations. The model and proofs are in `math/QuantumField.lean`. They construct the operators used here explicitly, so no commutation rule occurs as a premise of the four results. In the accompanying project `lake build` checks the proof imports and prints the axioms of each named declaration.

## Source material

- [V. Bargmann, On a Hilbert space of analytic functions and an associated integral transform, Part I (1961)](https://doi.org/10.1002/cpa.3160140303)
- [Lean source at the audited revision](https://github.com/Kuprel/physics-lean/blob/131299ad52141c42290b987b065a34540e61762a/lean/math/QuantumField.lean#L1010)
- [Lean entry module](lean/PolynomialFock.lean)
