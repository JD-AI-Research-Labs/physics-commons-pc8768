# Contact and supporting lines without a moment assumption

Write $T$ for ordinary passage times, $T_M$ for the times with weights capped at $M$ and $\mu,\mu_M$ for the corresponding time constants. All weights are finite, at least one, and their mass $p$ at one is in $[\vec p_c,1)$. Write $B=\{\mu\le1\}$, $D=\{|x|_1\le1\}$. By the [truncation lemma](heavy.md), $\mu_M\uparrow\mu$ uniformly on compact sets. We shall use the following elementary consequence. For every fixed $L$,
$$
 \inf_{|x|_1\le Ln,\ x\in\mathbb Z^2}\{T(0,x)-\mu(x)\}\ge-o(n)
 \quad\text{almost surely}. \tag{1}
$$
Indeed, intersect the rooted shape theorems for all integer $M>1$, use $T\ge T_M$ and take $M\to\infty$ **after** the lower limit in $n$. The same statement, with the same proof, holds in probability. No upper shape estimate for the uncapped law is required.

## Diamond contact

Each capped ball intersects the diamond boundary in precisely the same closed set, by Marchand's theorem as recorded in [Auffinger and Damron, Theorem 1.2](https://arxiv.org/pdf/1105.4172#page=3). In the first quadrant this is the percolation segment and at criticality it is the diagonal point. The same holds for $B$ by intersecting the balls. Interior points of a nondegenerate contact segment have only its supporting line.

## Endpoints

The limiting operation alone would not ensure uniqueness of the support at the endpoints. Here is why the bypass proof in [Auffinger and Damron, §§3.1–3.5](https://arxiv.org/pdf/1105.4172#page=9) applies without the finite mean in their definition of the class. We spell out the inputs so the moment issue is explicit.

By symmetry use the contact point $N_p$ of largest first coordinate in the first quadrant. If there is a second support there, normalize its form $h$ to have $h(N_p)=1$, $h\le\mu$ and put $C_h=h(1,-1)>0$. The sign follows from the segment when nondegenerate, and at criticality we may reflect. Choose an integer $a\ge\max(2,3/C_h)$.

Use Bernoulli open bonds of parameter $p'>\vec p_c$. For $p>\vec p_c$ take $p'=p$, with just the unit edges open. At criticality fix $K$ with $\Pr(\tau\le K)>p$. Add independently thinned edges in $(1,K]$ to the unit edges so the open probability is $p'=p+\epsilon$, with $0<\epsilon<\Pr(1<\tau\le K)$. Conditional on the indicator field, all open weights have common bounded conditional mean $m$, equal to one in the first case and at most $1+(K-1)\epsilon/p'$ in the second.

We use the Bernoulli construction of that paper, **before** its passage-time estimates. With $E_n$ the oriented open connection from zero to level $an$ and $s(p')$ the infinite survival probability, the following are the inputs.

* On $E_n$ the bypass endpoint $X_n$ at that level can be joined from zero by an undirected open path of at most $an+2J_n$ edges, determined by the indicators. The count $J_n\le n$ satisfies $J_n/n\to\rho_a(p')$ in probability. This is the repeated configuration test of their §3.3, with $J_n$ denoted there by $K_n$. The pattern probability $\rho_a$ is continuous and strictly positive on $(0,1)$.
* The displacement estimate from their Proposition 1 and the proof in §3.5 is
$$
 \liminf_n\mathbb E[\mathbf1_{E_n} h(X_n)/(an)]
 \ge s(p')\big(1+C_h\rho_a(p')\big).
$$
For the sprinkled case the starting term in the estimate is at least one because $h(N_{p'})\ge h(N_p)$ along the diamond side. These statements involve only the Bernoulli field, oriented speed and the linear form.

On $E_n$ we have $|X_n|_1\le(a+2)n$. Thus (1) gives $h(X_n)\le T(0,X_n)+o(n)$ in the sense that the positive part of the difference divided by $n$ tends to zero, also in mean by the deterministic bound on $h(X_n)/n$. Use the indicator-selected path for an upper bound and take conditional expectations. Since $\Pr(E_n)\to s(p')$, bounded convergence in probability gives
$$
 s(p')\big(1+C_h\rho_a(p')\big)
 \le s(p')m\big(1+2\rho_a(p')/a\big).
$$
Cancel the strictly positive $s(p')$ before taking $\epsilon\downarrow0$ when necessary. We obtain $C_h\le2/a$, impossible. This replaces the passage time to a supporting line in the original proof and avoids any use of a mean for closed edges.

## A uniform local gap

Consequently any nontrivial supported segment other than the contact segments has its **entire exposed face** disjoint from $\partial D$. Indeed, at any common point there is just one support and its line is a side of the diamond. For the normalized support $h$ of a proposed other segment we therefore have
$$
 \min_{|v|_1=1}\big[(\mu(v)-1)+(\mu(v)-h(v))\big]>0. \tag{2}
$$
Both terms are nonnegative. Simultaneous equality would give a point of the face on $\partial D$. We will use the sum, so there is no need to specify which term gives the gap in any microscopic direction.
