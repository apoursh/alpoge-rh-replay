# Why the global vacuum series needs target rank greater than twice the source rank

Let $n\ge1$ be the source rank and $M$ the target rank. The Rallis argument proves that the absolute vacuum coefficients are summable over the finite adelic cosets if $M>2n$. For the quotient with integrality imposed at every finite place, this strict inequality is necessary. A single split place already requires $M>2(n-1)$; the additional two dimensions enter when summing the first local shell over rational primes. [Formal adelic summability theorem](../src/Lib/SiegelWeil/RallisInner/VacuumSummability.lean)

## Local calculation at a split pair

Let $w,\bar w$ be paired split places of the CM field. Write $q$ for their common residue cardinality and $K=\mathrm{GL}_n(\mathcal O_w)$. The two components of a local unitary element have inverse-transpose elementary divisors. If the component at $w$ has Cartan exponents $\lambda_1\ge\cdots\ge\lambda_n$ (arbitrary integers), the integral-lattice index in `norm_finMultiplier_sq` is
$$
q^{\sum_i\max(-\lambda_i,0)}q^{\sum_i\max(\lambda_i,0)}
=q^{\sum_i|\lambda_i|}.
$$
The formula for `norm_vacuumCoeff` therefore assigns each coset in the shell weight $q^{-M\sum_i|\lambda_i|/2}$. The unitary twist has absolute value one. [Lattice index](../src/Lib/Weil/Construction/FiniteMultiplier.lean) · [Vacuum coefficient and its dependence on coset representatives](../src/Lib/SiegelWeil/UnramifiedSeries/VacuumCoefficients.lean)

For $a=\operatorname{diag}(\pi^{\lambda_i})$ the number of right $K$-cosets in $KaK$ is $[K:K\cap aKa^{-1}]$. Put $D(\lambda)=\sum_{i<j}(\lambda_i-\lambda_j)$ and let $b_1,\ldots,b_r$ be the multiplicities of the distinct exponents. With $P_b(t)=\prod_{i=1}^b(1+t+\cdots+t^{i-1})$, the index is
$$
S_\lambda=q^{D(\lambda)}\frac{P_n(q^{-1})}{\prod_jP_{b_j}(q^{-1})}.
$$
Indeed, membership in the intersection imposes divisibility by $\pi^{\lambda_i-\lambda_j}$ on the $(i,j)$ entry whenever $\lambda_i>\lambda_j$. Reduction modulo $\pi$ imposes a block parabolic condition. Its index is the number of flags of block sizes $b_j$, namely $P_n(q)/\prod_jP_{b_j}(q)$. Each positive difference $d$ then contributes a further $q^{d-1}$ through higher digits, giving the displayed index.

Uniformly in $q\ge2$ and $\lambda$, $S_\lambda\asymp_n q^{D(\lambda)}$. The triangle inequality gives $D(\lambda)\le(n-1)\sum_i|\lambda_i|$. There are at most $2^n\binom{k+n-1}{n-1}$ tuples with $\sum_i|\lambda_i|=k$. Thus the local series converges for $M/2>n-1$. For the converse, the shells $(k,0,\ldots,0)$, $k\ge1$, alone contain $q^{(n-1)(k-1)}(q^n-1)/(q-1)$ cosets each. Their total weight at level $k$ fails to tend to zero if $M/2\le n-1$.

As a finite check, in rank three over $q=2$ the integral shells of total colength three have sizes $112,42,1$ for exponents $(3,0,0),(2,1,0),(1,1,1)$. Their sum $155$ also counts all index-eight sublattices via triangular matrices: $\sum_{a+b+c=3}2^{2a+b}=155$.

## A divergent global subseries

Take one split pair above each rational prime $p$ that splits completely in a fixed normal closure $L$ of the CM field. Put $\lambda=(1,0,\ldots,0)$ there and choose the identity at all other pairs. These choices give disjoint families of adelic cosets for different $p$. Their combined contribution is at least
$$
\sum_{p\text{ split completely in }L}
  \frac{p^n-1}{p-1}p^{-M/2}
\;\ge\;
\sum_{p\text{ split completely in }L}p^{n-1-M/2}.
$$
The reciprocal sum over these primes diverges. Indeed, in $\log\zeta_L(s)$ for real $s\downarrow1$, all prime powers of rational norm $p^j$ with $j\ge2$ contribute $O_L(1)$ in total. Away from the finitely many ramified primes, a degree-one place in a Galois extension occurs exactly at completely split primes, each with $[L:\mathbb Q]$ places. The pole at one thus forces $\sum_{p\text{ split}}p^{-s}$ to be unbounded, and hence $\sum_{p\text{ split}}1/p=\infty$. This argument uses only the ordinary Dedekind zeta pole and Euler product. [Degree-one terms of the prime-ideal Euler product and the zeta pole](../src/Lib/ClassField/HeckeL/EulerProduct.lean)

For $M\le2n$, the last displayed summand is at least $1/p$. This proves divergence for the all-places quotient, including at equality. Together with `summable_norm_vacuumCoeff_univ`, it gives the exact global threshold for positive source rank. Restricting to a single split pair gives the smaller local threshold above.
