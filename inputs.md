# Running the construction with a fixed cap for finitely many scales

Use the notation of [contact.md](contact.md) and [Armstrong and Bou-Rabee, Part on strict convexity, source lines 1965–2247](https://github.com/nitromannitol/FPP-Geodesics/blob/9e730be7ed4d18f8fbc5b5d78447c65f77e258cd/papers/simplified/Combined/paper.tex#L1965-L2247), abbreviated AB. Suppose $\mu$ has the proposed other face, with endpoints $a,b$ and normalized support $h$. Keep the geometry of the **original** norm throughout.

Fix a large integer $M$. Use only the physical weights $\tau^M=\tau\wedge M$ and their independent copies, at all scales
$$
 M\le n\le \exp(c M/5),
 \tag{3}
$$
where $c$ is the constant in [the truncation estimate (H)](heavy.md). All conclusions below are for sufficiently large $M$. In this window,
$$
 0\le\mu(v)-\mu_M(v)\le n^{-4}|v|_1 .
 \tag{4}
$$
In particular $\lambda_n h\le\mu_M$ with strict slack off zero, where $\lambda_n=1-1/(2n^2)$. This comparison does not assert that $\mu_M$ has a face. Neither the cap nor the support is changed at a dilation.

## Lower deviations and the potential

For $R=|z|_1\ge1$, uniformly in $M$,
$$
 \Pr\{T_M(0,z)<\mu_M(z)-C R^{7/8}\}
 \le C\exp(-c_1 R^{1/4}).
 \tag{5}
$$
To see this minimize costs under cap $H=\min(M,R^{1/4})$ among simple paths of at most $C_0R$ edges. Choose $C_0>\max_{|v|_1=1}\mu(v)+1$. Any witness to the event on the left can be simplified to such a path since every edge costs at least one. The finite minimum has mean at least $\mu_H(z)$ by subadditivity. If $H<M$, (H) bounds $\mu_M(z)-\mu_H(z)$ by $C R\exp(-c R^{1/4})$. Apply [AB's finite minimum entropy lemma](https://github.com/nitromannitol/FPP-Geodesics/blob/9e730be7ed4d18f8fbc5b5d78447c65f77e258cd/papers/simplified/Combined/paper.tex#L2044-L2085) at deviation $R^{7/8}$ and enlarge constants for small $R$. The variance scale in that lemma is at most $C_0 R^{3/2}$.

For every fixed box width $C_2 n$ the probability of a vertex pair violating
$$
 T_M(x,y)\ge\mu(y-x)-n^{9/10}
 \tag{6}
$$
decays faster than any inverse power, uniformly over translates and (3). Indeed, (4) absorbs the cap error. Use nonnegativity for distances at most $n^{9/20}$ and (5) with a union bound for larger distances. The expected maximum positive deficit is $O(n^{9/10})$ since even on failure it is $O(n)$. Trimming partial edges adds only $O(1)$ for metric-graph pairs by the triangle inequality for $\mu$ and nonnegative cost, also if both points are on the same edge.

Now construct the AB stationary potential on the $1/n$ lattice by
$$
 P(x)=\sup_{z\in\mathbb Z^2}\{\lambda_n h(z-nx)-T_M(nx,z)\}.
$$
By (4), $\mu_M(v)-\lambda_n h(v)\ge |v|_1/(4n^2)$. For each fixed $n$, at sufficiently large $R$ this dominates $CR^{7/8}$, so (5) makes the supremum integrable by shell summation. The increment bound, interpolation and random-cut period identity in [AB lines 2136–2229](https://github.com/nitromannitol/FPP-Geodesics/blob/9e730be7ed4d18f8fbc5b5d78447c65f77e258cd/papers/simplified/Combined/paper.tex#L2136-L2229) apply verbatim with these physical weights. They use no uniform bound on the absolute height.

## Initialization at $n=M$

For any **fixed** nonzero rational $d$, along multiples with $Md\in\mathbb Z^2$, put $R=M|d|_1$. There is a translation-covariant path between $0$ and $Md$ using only inputs in the $\ell^1$ ball of radius $C_3R$, with expected capped cost at most
$$
 M\mu(d)+o(M).
 \tag{7}
$$
Here $C_3$ can be chosen independently of $d$. Take a minimum within that ball with relative deterministic tie breaking. For the upper bound in probability after division by $M$, use convergence in probability for the **uncapped** time, as in [the truncation proof](heavy.md). With high probability a raw geodesic stays in the ball since its length is at most its cost. Choose $C_3>10+\max_{|v|_1=1}\mu(v)$.

For uniform integrability, use the same bad components at fixed $K$ as in that proof. Start with a shortest coordinate path. Except on an event of probability $O((R+1)e^{-c_2 R})$, all components it visits have size at most $R$. Bypass the visited components whose bounding rectangles contain neither endpoint by the exterior walks of §2 there, in any order, skipping erased visits. No new bad sites appear. All new steps stay within the ball since each such component touches the original path and has coordinate spans at most $R$. Write $m(z)$ for the size of the bad component at $z$, zero for good sites, and let $U(x)$ sum the sizes of all components whose rectangles contain $x$. Both have bounded second moment uniformly in location. For $U$ use
$$
 U(x)\le\sum_z m(z)\mathbf1_{\{m(z)>|z-x|_\infty\}}
$$
and sum the $L^2$ norms using the exponential tail. The new walk costs at most
$$
 K\left(R+8\sum_{z\text{ on original path}}m(z)\right)
 +2M\big(U(0)+U(Md)\big).
$$
Indeed any remaining expensive traversal is an original edge incident to a bad site of an unbypassed component. Each original vertex has at most two such incidences on the original path. On the exceptional event just use the coordinate path at cost at most $MR$. These bounds after division by $M$ give bounded second moments for fixed $d$ and prove (7).

Use (7) for each of the two patch displacements $\delta A,\delta B$ of [AB initialization](https://github.com/nitromannitol/FPP-Geodesics/blob/9e730be7ed4d18f8fbc5b5d78447c65f77e258cd/papers/simplified/Combined/paper.tex#L2235-L2247), choosing the rational patch fraction $\delta$ small enough for $C_3$. The scaled input balls fit the required tracking and locality windows. Fixed endpoint cuts are covariant. The number of patches is fixed and $\mu=h$ on the two road directions. With the $O(1/M)$ tilt cost, the initial value $\beta_M$, one plus the larger mean excess, satisfies $\beta_M=o(M)$. We require this only **after** the rational directions have been fixed.

## Long comparison path at any scale in (3)

In the extraction argument [AB lines 2940–2948](https://github.com/nitromannitol/FPP-Geodesics/blob/9e730be7ed4d18f8fbc5b5d78447c65f77e258cd/papers/simplified/Combined/paper.tex#L2940-L2948), keep $n,M$ fixed while the macroscopic length $N$ tends to infinity. Take a capped geodesic to the nearest vertex $z$ to $nNa$ in microscopic coordinates. Its tilted excess divided by $N$ converges in probability to
$$
 n(\mu_M(a)-\lambda_n h(a))\in[0,1/(2n)]
$$
by the bounded shape theorem and (4). It has length bounded by its cost. Hence choose deterministic $N\ge n^2$ large enough to have absolute excess at most $N/n$ and length at most $C nN$ simultaneously with probability at least $1-1/n$. This is precisely the event needed. The same applies to $b$. There is no upper restriction on $N$, as (6) is used for individual cells at scale $n$, and the sparse-cell estimates allow a path selected in the entire environment. No later bound on this event requires a length bound on its complement.
