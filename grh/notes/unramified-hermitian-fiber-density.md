# An exact finite-place density for the one-vector formula

At an unramified quadratic local field $E/F$, take the identity Hermitian matrix in $n\ge2$ variables and the indicator of $\mathcal O_E^n$. The mass of its fiber over an integral scalar can be calculated by counting solutions modulo powers of a uniformizer. This gives a direct check of the Haar factor in `IntegralPlace.setIntegral_eq_slab` and of the contribution of the singular residue class at scalar zero. The calculation also works above $2$. [Integral normalization and the finite-place slab formula](../src/Lib/SiegelWeil/OneVector/FinitePlaceDensity.lean)

Let $q=|k_F|$, choose a uniformizer $\pi$ of $F$, and put $Q(x)=\sum_i x_i\bar x_i$. Normalize the integral lattices in the source and the scalar line to have mass one. In the Lean notation the skew parameter is $\delta t$ with $\delta=$ `P.skewUnit`. Since $\delta$ is an integral unit, the slab at $u=\pi^k$ is precisely $Q(x)\equiv t\pmod{\pi^k}$. Its Fourier cutoff has volume $q^k$, the reciprocal of the scalar ball's volume. Thus for $t\in\mathcal O_F$ the normalized slab mass is
$$
D_k(t)=q^{-(2n-1)k}R_k(t),\qquad
R_k(t)=\#\{x\in(\mathcal O_E/\pi^k)^n:Q(x)\equiv t\pmod{\pi^k}\}.
$$
Under the continuous disintegration hypothesis in `Place.IsDisintegration.setLIntegral_slab`, these are the shrinking-ball averages of the mass of the lattice in the fiber. Their limit evaluates that mass at $\delta t$.

## Primitive solutions

For each nontrivial additive character $\psi$ of $k_F$, summing $\psi(x\bar x)$ over $k_E$ gives $1+(q+1)\sum_{a\ne0}\psi(a)=-q$. Indeed, every nonzero norm has $q+1$ preimages. Fourier inversion in the scalar then gives
$$
R_1(t)=
\begin{cases}
q^{2n-1}+(-1)^n(q-1)q^{n-1}, & \pi\mid t,\\
q^{2n-1}-(-1)^nq^{n-1}, & \pi\nmid t.
\end{cases}
$$
A primitive vector has at least one unit coordinate. At its reduction, the linear term of $Q(x+\pi^j h)$ is $\pi^j\operatorname{Tr}_{k_E/k_F}(\sum_i\bar x_i h_i)$ modulo $\pi^{j+1}$, for $j\ge1$. This functional is surjective by nondegeneracy of the trace pairing, including in residue characteristic two. Hence there are exactly $q^{2n-1}$ lifts for each prescribed next scalar digit. The primitive contribution to every $D_k(t)$, for $k\ge1$, equals
$$
A(t)=\frac{R_1(t)-\mathbf1_{\pi\mid t}}{q^{2n-1}}.
$$

## The imprimitive branch

If every coordinate is divisible by $\pi$, write $x=\pi y$. For $k\ge2$ this requires $\pi^2\mid t$. Then $y$ is specified modulo $\pi^{k-1}$ but constrained only modulo $\pi^{k-2}$, giving $q^{2n}R_{k-2}(t/\pi^2)$ possibilities. Set $D_0=1$. Normalizing gives the exact recursion
$$
D_k(t)=A(t)+\begin{cases}
q^{2-2n}D_{k-2}(t/\pi^2),&\pi^2\mid t,\\
0,&\pi^2\nmid t.
\end{cases}
$$
For $t\ne0$, iterating until the valuation reaches zero or one gives an eventually constant $D_k(t)$. At $t=0$ both the even and odd subsequences tend to $A(0)/(1-q^{2-2n})$. The rank condition makes the omitted tail tend to zero.

For example, in the unramified quadratic extension of $\mathbb Q_2$, write a coordinate as $a+b\omega$ with $\omega^2+\omega+1=0$. Its norm is $a^2-ab+b^2$. In rank two, the residue counts at zero and one are $10$ and $6$, so $A(0)=9/8$ and $A(1)=3/4$. The limiting masses at $t=0,1,2,4$ are $3/2,3/4,9/8,21/16$, respectively. These can be checked independently at level $8$ by counting the 64 coordinate pairs $(a,b)$ by their norm modulo $8$ and convolving this histogram with itself. This gives $R_3(0),R_3(1),R_3(2),R_3(4)=736,384,576,672$. Dividing by $8^3$ already gives the three nonzero-target masses. The zero-target average is still $23/16$, with the remaining tail accounted for by the recursion.
