# No other facets for planar Durrett–Liggett laws

Proposed proof for [Physics Commons PC-8768](https://openrsi.foundation/openrsi-physics/#commons/p/PC-8768) and [Auffinger, Damron and Hanson, Question 6](https://arxiv.org/pdf/1511.03262#page=24). It uses the two-direction construction from a recent preprint as a mathematical input. This extension is for expert review.

## Statement

Give the undirected nearest-neighbour edges of the square lattice independent weights with a common distribution supported on $[1,\infty)$. Put $p=\Pr(\tau=1)\ge\vec p_c$, the oriented bond threshold. Let $\mu$ be the time constant and $B$ its closed unit ball. The only nontrivial faces of $B$ are the oriented-percolation contact segments on the sides of the $\ell^1$ diamond. In particular at the critical value the ball is strictly convex. For $p=1$ the entire ball is the diamond, so below we take $p<1$.

No moment is imposed. Without sufficient moments use the deterministic time constant from convergence in probability, as in [Cerf and Théret](https://arxiv.org/pdf/1404.4539#page=2). Any directional almost sure limit in the question agrees with this constant. The conclusion concerns the deterministic ball and does not assert an almost sure rooted shape theorem without moments.

## Why the high density of unit edges matters

The construction in [*Geodesics and the limit shape in planar first-passage percolation*](https://github.com/nitromannitol/FPP-Geodesics/blob/9e730be7ed4d18f8fbc5b5d78447c65f77e258cd/papers/simplified/Combined/paper.pdf) (AB below) compares two long routes through nearby rows of a strip. Its strict convexity theorem assumes that the minimum has mass below $1/2$. This supplies many edges along **every** long path that can be made cheaper individually. Here even an infinite path of unit edges is possible.

Our replacement uses shortcuts. If a route across a strip nearly attains a hypothetical other supporting line, many short parts cost more than the shortest lattice distance between their own endpoints. A block of unit weights permits shortening one of these parts even if it originally used only unit edges. The tradeoff is that a shortcut might leave the prescribed row band. We allow this move on the output trip and keep the original bands in the estimate of the two input prices.

## Proof

Assume another exposed segment exists. Write $a,b$ for the endpoints of its maximal face and $h$ for its supporting form with $h(a)=h(b)=1$. They are linearly independent. Any straight segment on the boundary lies in such a face by taking a support at its midpoint.

1. [Truncation](heavy.md) compares $\mu$ with the norm for weights capped at $M$ with exponentially small error. [Contact and support](contact.md) verifies that the face misses the diamond boundary and deduces the uniform gap (2).
2. [Finite-scale inputs](inputs.md) gives the deviation, stationary potential, initial paths and long paths required in AB. Physical weights will be capped at **one fixed value** throughout a finite iteration. The directions and supporting line belong to the uncapped ball.
3. [Local savings](savings.md) proves the new block estimate and the full comparison needed from the two rows.
4. We give the remaining reduction and parameter order below. The [research record](log.md) distinguishes the inputs from the new argument.

### The two-direction reduction

We cite specific parts of the [AB proof source](https://github.com/nitromannitol/FPP-Geodesics/blob/9e730be7ed4d18f8fbc5b5d78447c65f77e258cd/papers/simplified/Combined/paper.tex#L1965-L3499). We use intermediate estimates and their proofs, **not** the strict convexity conclusion for other laws. Here are the details of the substitution.

Use rational $v,w$ in the cone over our face near $a,b$, respectively, and $A=v+sw,\ B'=w+sv$ at a small fixed rational $s>0$. We call the second direction $B'$ here to avoid confusion with the ball. A road in direction $d$ is the local two-sided path of [AB lines 2163–2233](https://github.com/nitromannitol/FPP-Geodesics/blob/9e730be7ed4d18f8fbc5b5d78447c65f77e258cd/papers/simplified/Combined/paper.tex#L2163-L2233), with covariant marked periods and tracking error $s/1000$ in $(v,w)$ coordinates. Scale space by $1/n$ and keep cost units unchanged. A walk from $x$ to $y$ in these scaled coordinates is charged
$$
 Q_n=\text{cost}-n\lambda_n h(y-x),\qquad \lambda_n=1-1/(2n^2).
$$
For a pair of roads let $\beta$ equal one plus the larger mean charge of a period. The stationary potential of [inputs.md](inputs.md) makes these means nonnegative. It gives the same bound for any integrable walk between cuts whose endpoint potentials have identical laws. It also bounds the expected nonnegative defect over any selected forward portion by the expected total defect over deterministic covering periods. This is the period identity used in AB.

Work with $n,Dn$ in (3) and input $\beta=o(n)$ along the scales under consideration. The same small-$o$ bound can be taken uniformly over the input pairs as specified below. In the following citations AB's physical product has law $\tau\wedge M$. All private completions use independent copies of the same capped law.

* **Gauges and phases.** [AB lines 2249–2465](https://github.com/nitromannitol/FPP-Geodesics/blob/9e730be7ed4d18f8fbc5b5d78447c65f77e258cd/papers/simplified/Combined/paper.tex#L2249-L2465) construct local corrections by projecting charges in the input strips and interpolating between marked levels. The comparisons use the translated potential, covered-period defects and independence outside local overlaps. The bound at the larger scale for the absolute gauges uses the expected maximal deficit in (6). Gauges in a common neighborhood are always taken after subtracting their common deterministic reference. The preparation by private copies and the finite wall phases use only the iid product and the tracking geometry.
* **Square estimates.** The sparse-cell and row inequalities there and in [AB lines 2466–2557](https://github.com/nitromannitol/FPP-Geodesics/blob/9e730be7ed4d18f8fbc5b5d78447c65f77e258cd/papers/simplified/Combined/paper.tex#L2466-L2557) work for the same finite input ranges and moment bounds. In [AB lines 2558–2697](https://github.com/nitromannitol/FPP-Geodesics/blob/9e730be7ed4d18f8fbc5b5d78447c65f77e258cd/papers/simplified/Combined/paper.tex#L2558-L2697) the chain of square minima joined by the grid has nonnegative mean charge by the potential identity. Each square has an integrable competing walk on its perimeter roads. The accounting inequality and the selection of endpoint walls require no further weight hypothesis.
* **Extracted links.** Use the unmodified links of [AB lines 2698–3190](https://github.com/nitromannitol/FPP-Geodesics/blob/9e730be7ed4d18f8fbc5b5d78447c65f77e258cd/papers/simplified/Combined/paper.tex#L2698-L3190). The geometric endpoint argument uses extremality of $a,b$ in the fixed original ball. At lines 2940–2948 substitute the last paragraph of [inputs.md](inputs.md) and (6). The control of marked cells uses walks confined to each enlarged cell, so their independence at separation is unchanged. The small parameter in the large-charge estimate at line 3028 still tends to zero in the required direction, since $(\beta+n^{9/10})/n\to0$. Nothing here requires extremality in the capped ball. Thus the original one-link bound holds for the phase mixture $X$ of a row price. In AB's notation the bounded nondecreasing 1-Lipschitz test $w$ satisfies $\mathbb E w(X/\beta)\le\zeta$, with the corresponding bounded truncated positive mean. This $w$ is a function, separate from the direction vector.
* **Two-row comparison.** Retain [AB lines 3192–3224](https://github.com/nitromannitol/FPP-Geodesics/blob/9e730be7ed4d18f8fbc5b5d78447c65f77e258cd/papers/simplified/Combined/paper.tex#L3192-L3224) to define the original prices. Use [the modified primary trip and (12)](savings.md) in place of lines 3226–3281. This is where unit paths must be allowed. The estimates hold in both orientations because (2) is independent of the order of the endpoints.
* **Assembly.** [AB lines 3283–3446](https://github.com/nitromannitol/FPP-Geodesics/blob/9e730be7ed4d18f8fbc5b5d78447c65f77e258cd/papers/simplified/Combined/paper.tex#L3283-L3446) use two separated possible boundary cuts and a competing path through the original links. They use the uniform first moment of the normalized primary price $Z$, its stationarity, the separated product inputs and (12). The alternatives for fixed cuts use physical strips disjoint from the interior primary inputs. The modified trip keeps the primary strip and its locality, as checked at the end of [savings.md](savings.md). Its $O(R/n)$ additional tracking error fits the same $O(s)$ bound. Thus for block size $b_0$ and normalized block charge $V_0$ the phase estimate of line 3417 reads
$$
 b_0^{-1}\overline{\mathbb E}V_0
 \le C_1s+\zeta+C_{b_0,1}/T+C_{b_0,2}(1+Q)/J-4/\beta.
$$
Here $Q$ is the preliminary extraction bound, $T$ the clipping threshold and $J$ the number of cutoffs. The chosen whole trip is independent of which cutoff is used for the estimate. The mean charge of a deterministic old block interval is $\beta\mathbb E_\phi V_0$ at the selected phase $\phi$.

### Finite iteration

As in [AB lines 3448–3466](https://github.com/nitromannitol/FPP-Geodesics/blob/9e730be7ed4d18f8fbc5b5d78447c65f77e258cd/papers/simplified/Combined/paper.tex#L3448-L3466), choose a common dilation $D\ge2$ divisible by $b_0$ large enough to restore tracking and locality. These bounds are fixed before $s$. Take $s$ on the prescribed cycle sufficiently small for (11) and $DC_1s<1/4$. Next take $D\zeta<1/4$, perform the preliminary extractions, and take $T$ then $J$ large enough that each of the two remaining positive terms times $D$ is below $1/4$. This includes the cutoff requirement in §5 of [savings.md](savings.md). Choose $v,w$ within the resulting tolerances. Take a common progression of multiples for the geometry, phases and initialization.

At each step select a phase no worse than the average in each orientation. A new period spans $D/b_0$ old block intervals. The change in charge from increasing the tilt subtracts $Dn(\lambda_{Dn}-\lambda_n)h(d)\ge0$, since the mean displacement is the nominal one. Thus the new mean period charge in either direction is at most $\beta-4D$. This gives $\beta'\le\beta-1$.

Finally take $M$ large on the progression. The initial value $\beta_M=o(M)$ is from (7). For clarity about uniformity, one can bound all inputs needed by the nondecreasing envelope
$$
 f(n)=1+\max\{\beta_m:m\le n\text{ on the initialization progression}\},
$$
including zero in the maximum. Here $\beta_m$ denotes the initial value with cap $m$. Then $f(n)=o(n)$. This is all the use of the initialization sequence after the initial roads have been made. All estimates invoked above are uniform for (3) and $\beta\le f(n)$ after the fixed geometric and cutoff choices. The long comparison length can be chosen separately at each step. No bounded-law constant that could depend on $M$ is used for a uniform error estimate.

Keep the same cap $M$ for the first $\lceil\beta_M\rceil$ dilations. Even the last scale is at most
$$
 M D^{\lceil\beta_M\rceil}=\exp(o(M))\le\exp(cM/5).
$$
Hence (3) holds throughout. The decrease would leave $\beta<1$, contradicting the period identity. This rules out the proposed face.

## Credit and license

Jacob Damböck initiated the project and authorized autonomous research. OpenAI Codex (GPT-6) and collaborating agents performed the research, derivation, writing and checks. AB denotes the paper carrying the names Scott Armstrong and Ahmed Bou-Rabee. Its [repository](https://github.com/nitromannitol/FPP-Geodesics/tree/9e730be7ed4d18f8fbc5b5d78447c65f77e258cd) describes the writing and formalization by AI agents with prompts from those researchers. The extension here is a written argument and has no Lean certification. Original material is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Cited works retain their respective licenses.
