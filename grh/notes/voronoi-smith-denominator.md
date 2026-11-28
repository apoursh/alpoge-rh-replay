# A smaller common denominator for the Stickelberger congruences

The finite Voronoi argument builds a single positive integer $X$ that works for every prime and every character of the required parity. Its Lean witness is the product of two auxiliary factors and the determinant of an integral convolution matrix. The same two clauses hold with the least common multiple of those factors and the exponent of the matrix cokernel. This also preserves the stated upper bound on $X$. [Definition of `IsStickelbergerBound`, Voronoi congruence, and construction of the witness](../src/Lib/Cyclotomic/Voronoi.lean)

Fix $N,e\ge1$ and put $G=(\mathbb Z/N)^\times$. Use the integer-valued function $b(t)=(e+2)!N^{e+1}B_{e+1}(t/N)$ at the least nonnegative representative of each residue. With the same convention as the proof, set
$$
g(t)=2b(t)+(-1)^e\mathbf1_{t=1}+\mathbf1_{t=-1},
\qquad T_{s,t}=g(t/s)\quad(s,t\in G).
$$
The proof shows $\det T\ne0$. Write $d$ for the largest positive Smith invariant of $T$. It is the least positive integer with $C=dT^{-1}$ integral, since changing bases in the source and target by integral unimodular matrices preserves integrality. Define
$$
A(c)=(c^e-1)(c^{e+1}-1),\qquad
X=\operatorname{lcm}\big(A(1+N),A(1+2N),d\big).
$$
All three entries are positive. Since $d\mid |\det T|$, this $X$ divides the original witness. The two integers $1+N$ and $1+2N$ are coprime, so at least one is prime to any prescribed prime $\ell$. Its factor $A(c)$ divides $X$, as required by the first clause.

For the second clause, work in the stipulated characteristic-zero domain $O$. Given a character $\chi$ with $\chi(-1)=-(-1)^e$, form the column $v(s)=\chi(s)$. Changing variables $t=su$ gives $Tv=\lambda v$, where
$$
\lambda=\sum_{u\in G}g(u)\chi(u)=2\sum_{t\bmod N}b(t)\chi(t).
$$
The last equality uses the parity cancellation and the extension of $\chi$ by zero off the units. Evaluating $CTv=dv$ at $1$ gives $d=\lambda(Cv)(1)$ **in $O$**. Thus $X=\lambda h$ with $h=(X/d)(Cv)(1)\in O$.

For any $c\equiv1\pmod N$ set $w=h(e+2)!(e+1)Nc^e$. Write $S_m$ for the floor sum in the second clause. For all positive $m$ coprime to $c$, `voronoi_congruence_bernoulli` gives
$$
(e+2)!(e+1)Nc^e S_m\equiv(c^{e+1}-1)\sum_{t\bmod N}b(t)\chi(t)\pmod{mO}.
$$
Multiply by $2h$ to obtain $2wS_m\equiv(c^{e+1}-1)X\pmod{mO}$. The construction gives one $w$ for every such $m$, including when $m$ and $N$ share a factor. Minimality of $d$ concerns clearing every entry of $T^{-1}$. The two clauses can admit still smaller witnesses.

## The quadratic character modulo five

For $N=5,e=1$, order the units as $1,2,3,4$. The first row of $T$ is $(1,-22,-22,3)$ and division in $G$ gives the remaining rows:
$$
T=\begin{pmatrix}1&-22&-22&3\\-22&1&3&-22\\-22&3&1&-22\\3&-22&-22&1\end{pmatrix}.
$$
Its Smith invariants are $1,1,8,960$ and its determinant is $-7680$. One can check the denominator without Smith reduction: the first row of $960T^{-1}$ is $(-241,-11,-11,239)$, the other rows are its group translates, and $241$ is coprime to $960$. The auxiliary factors are $175$ and $1200$. The new witness is $33\,600$, a factor of $48\,000$ below $175\cdot1200\cdot7680$.

For the quadratic character $v=(1,-1,-1,1)$, one has $Tv=48v$ and $(Cv)(1)=20$. Taking $c=6$ gives $w=252\,000$. For example, at $m=13$ the defining sum $\sum_{a=0}^{64}\lfloor6a/65\rfloor a\chi(a)$ equals $24$, and both $35X$ and $2w\cdot24$ are $7$ modulo $13$.
