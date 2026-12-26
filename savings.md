# Making many local savings without a supply of high edges

The physical law throughout is $\tau\wedge M$ as in [inputs.md](inputs.md). Work with the support $h$ in [contact.md](contact.md), and take $0<g<1/8$ such that
$$
 (\mu(v)-|v|_1)+(\mu(v)-h(v))\ge8g|v|_1
 \qquad(v\in\mathbb R^2). \tag{8}
$$
This follows by homogeneity from (2). All distances and costs in the next lemma are microscopic, in original lattice units.

## 1. Shortcuts on near-minimizers

Fix $\ell>0$ and a deterministic box of side $C n$. There are an integer $R$ and $\epsilon,c_0,c_1>0$, independent of $M,n$ for all sufficiently large $M,n$, with the following property except on an event of probability at most $C'n^2 e^{-c_1n}$. Every simple path starting in the box of length $L\ge\ell n$ and cost at most $h(\text{displacement})+\epsilon n$ contains at least $c_0 n$ disjoint-in-edges pieces of $R$ steps, each costing at least
$$
 |\text{piece displacement}|_1+64.
$$
Thus setting the edges of a radius-$R$ box about a piece start to one would allow a saving of at least 64 by a shortest coordinate path. An original path using **only** unit edges can have many such pieces.

**Proof.** Split from the start into $m=\lfloor L/R\rfloor$ full pieces and a remainder. We first show that for every subset $I$ of the full pieces, writing $v_i$ for their displacements and $c_i$ for their costs,
$$
 \sum_{i\in I}c_i\ge\sum_{i\in I}\mu(v_i)-\gamma mR
 \tag{9}
$$
simultaneously with the stated exceptional probability. Here $\gamma>0$ is an arbitrarily small fixed constant chosen before $R$.

Fix the first vertex, the $m$ displacements and $I$. If feasible, minimize the total cost at cap $H=R^{1/4}$ over disjoint **edge sets** of paths of $R$ steps with the specified endpoint pairs in $I$, each path simple. This is a minimum over a finite family of subsets with at most $mR$ distinct edges each. The [finite minimum lemma used in (5)](inputs.md) applies. Its proof for a family of simple paths uses only the size bound on the minimizing set and that each edge occurs at most once, so the coordinate-increase square sum is at most $mR H^2$ here as well. The mean is at least $\sum_{i\in I}\mu_H(v_i)$ by dropping all constraints and using subadditivity. By (H) this is at least $\sum_{i\in I}\mu(v_i)-\gamma mR/2$ for large $R$. Take $M\ge H$. A failure of (9) implies a lower deviation for this minimum, of probability at most $2\exp(-c_\gamma m R^{1/2})$. Empty or infeasible choices cannot fail.

There are at most $C'n^2[2(2R+1)^2]^m$ choices. First fix $R$ so large that the exponential beats this growth in $m$, then sum over $m\ge \ell n/(2R)$. This proves (9). In particular we may choose $I$ after observing the path.

Take $\gamma=g/16$ and $\epsilon=\gamma\ell/2$. For large $n$ we have $\epsilon n\le\gamma mR$. The remainder has cost minus $h$-increment at least $-C_hR$, which is at least $-\gamma mR$ for large $n$. Applying (9) to the full list and using the upper bound in the hypothesis gives
$$
 \sum_i(\mu(v_i)-h(v_i))\le3\gamma mR.
$$
Let $I$ be the set of pieces with $c_i<|v_i|_1+64$. Each such displacement has $|v_i|_1> R-64$ since weights are at least one. Equation (9) for this subset gives $\sum_{i\in I}(\mu(v_i)-|v_i|_1)\le64m+\gamma mR$. Therefore (8) gives
$$
 8g(R-64)|I|\le 64m+4\gamma mR.
$$
Taking $R$ sufficiently large ensures $|I|\le m/2$. This proves the lemma with $c_0=\ell/(4R)$.

## 2. A comparison available only to the output path

We give a replacement for the single-edge estimate in [AB, lines 3234–3281](https://github.com/nitromannitol/FPP-Geodesics/blob/9e730be7ed4d18f8fbc5b5d78447c65f77e258cd/papers/simplified/Combined/paper.tex#L3234-L3281). Retain the **original** link prices and all their extraction estimates, including the two complete row prices $L_-,L_+$ in that argument. The input pair has $1\le\beta=o(n)$, where $\beta$ is one plus the larger mean tilted period excess. In the $(u,y)$ coordinates of AB the longitudinal coordinate is $\xi_1=u/(1-s^2)$ and $\xi_2=y-s\xi_1$. Translate to column zero. The primary road is $G$; the two crossings lie within $s/50+O(1/n)$ of $y=7s/16,9s/16$. Set
$$
 S=\{1/8\le\xi_1\le1/4,\quad |y-7s/16|\le s/40\}.
$$
Inputs at edges with both endpoints there are untouched iid physical weights, disjoint from the wall strips, prepared $G$ strip and upper row. Condition on all other inputs. As in AB, the wall trips, endpoint labels, gauges and $L_+$ are then fixed for each given attachment choice. A candidate lower price includes both actual forward wall trips and the same terminal correction for **all** choices. It is the crossing's raw cost plus terms fixed by its attachments and the conditioned data.

Let $L_*$ be the least complete lower price allowing, in addition, one replacement of a consecutive $R$-step part of an original crossing within $S$ by a shortest coordinate path in $S$ with the same ends. We may restrict the original words to simple crossings, since erasing loops preserves the original band and all ordered drawdown inequalities, keeps the two endpoint labels and only reduces cost. Include all original simple candidates. At fixed attachments and word, all extra choices are geometric, independent of weights in $S$. Use the same measurable tie convention as AB, with a fixed relative order on replacements. Then $L_*\le L_-$, and $L_*$ is nondecreasing in these weights. The new path may protrude beyond its original crossing band by $O(R/n)$ and its ordered drawdown increases by at most $O(R/n)$, by the coordinate conversion bounds. We do **not** substitute such paths in the extraction or in any ordinary link.

## 3. Application of the shortcut lemma

For a fixed $T_0\ge 100$, work on the event $|L_-|\le T_0\beta$, using $T_0$ as a fixed cutoff for this argument. At each fixed phase, except on an event of probability $o(1)$ as $n\to\infty$ at fixed $s$, the minimizing original lower crossing has a central piece satisfying §1.

Indeed its complete raw cost minus $h$ of the complete microscopic displacement is bounded above by
$$
 T_0\beta+|\psi(c_0)|+|\psi(c_1)|+O(1/n).
$$
Here $c_0,c_1$ in the gauge notation are the two fixed intersection occurrences of $G$ with the walls, unrelated to the constants of §1. Subtract the same deterministic reference from both gauges. The tilt contributes $O(1/n)$ on this bounded scaled region. The [local gauge bound of AB, lines 2380–2399](https://github.com/nitromannitol/FPP-Geodesics/blob/9e730be7ed4d18f8fbc5b5d78447c65f77e258cd/papers/simplified/Combined/paper.tex#L2380-L2399) bounds the expected absolute gauges here by $C_s(\beta+n^{9/10})=o(n)$, including selection in the prescribed windows. Thus by Markov's inequality their sum exceeds $\epsilon n/2$ with probability $o(1)$.

Take the first hit of $\xi_1=7/32$ and last preceding hit of $5/32$ in the crossing. Trim the two partial edge traversals, retaining a simple path of length at least $\ell n$ for a fixed $\ell>0$ by the uniform coordinate bounds. Its prefix and suffix in the complete path each have cost at least $h$ of their own displacement minus $n^{9/10}$ by (6) on a box containing the whole path, outside a negligible event. All traveled weights are physical. Hence the central piece meets the required cost bound for large $n$. All radius-$R$ microscopic boxes about this piece are in $S$ at large $n$ for fixed $s$, by the strict margins in both coordinates. The constants $\ell,R,\epsilon,c_0$ of §1 can be fixed uniformly over both orientations and the initial direction neighborhoods **before** choosing $s$. Exceptional probabilities here are unconditional at fixed phase. No estimate conditional on the exterior is needed.

## 4. A bounded price test

Index by $i$ all microscopic vertices with their radius-$R$ maximum-norm box contained in $S$. For each index force all bonds in the box to one, writing a superscript $i$ for this modification. The event $A_i$ that the box already has unit weights has probability $p_R>0$ independent of $M>1$. Use
$$
 f=\min(150,(L_++50-L_*)_+).
$$
Every $f^i-f$ is nonnegative. On the event
$$
 |L_-|\le T_0\beta,\qquad |L_+-L_-|\le16,\qquad L_- - L_*<32, \tag{10}
$$
outside the exceptional events of §3, at least $c_0 n$ distinct indices give $f^i-f\ge32$. Indeed the original minimizing path with a single changed piece saves at least 64, and even keeping all original attachments it competes for the new $L_*$. The unclipped input $L_++50-L_*$ lies between 34 and 98 there, so the test has room to increase by 32. Distinct indices follow from simplicity.

By product integration, since each forcing is conditioning the box to be all ones,
$$
 \sum_i\mathbb E(f^i-f)=
 \mathbb E\left[f\sum_i(\mathbf1_{A_i}/p_R-1)\right].
$$
There are $O(sn^2+n)$ indices, and each summand in the centered sum is independent of all but $O_R(1)$ others. Cauchy–Schwarz bounds the last display by $C_R\sqrt{sn^2+n}$. Hence for sufficiently small $s$, and then sufficiently large scales, at every phase,
$$
 \Pr\big\{|L_-|\le T_0\beta,\ |L_+-L_-|\le16,\ L_- - L_*<32\big\}
 \le C_R\sqrt{s+1/n}+o(1)\le1/4. \tag{11}
$$
No constant in the leading term depends on $T_0$, the input roads or $s$.

## 5. The price and geometry needed downstream

Replace the normalized primary price by $Z=\min(B,L_+,L_*)/\beta$, where $B$ is the corrected original longitudinal trip. The positive part is bounded by $B^+/\beta$. For the negative part, [AB's accounting inequality, lines 2612–2629](https://github.com/nitromannitol/FPP-Geodesics/blob/9e730be7ed4d18f8fbc5b5d78447c65f77e258cd/papers/simplified/Combined/paper.tex#L2612-L2629) holds simultaneously for **all** vertex paths in the central square with the given endpoint data. The replacement remains in that square and has the same wall attachments. Thus the proof of the negative first moment at [lines 2748–2755](https://github.com/nitromannitol/FPP-Geodesics/blob/9e730be7ed4d18f8fbc5b5d78447c65f77e258cd/papers/simplified/Combined/paper.tex#L2748-L2755) applies with the same two walls. Passing from row centers to the actual intersection labels costs the same two corrected wall intervals as before. In particular $\sup_\phi\mathbb E_\phi |Z|\le C$ uniformly in small $s$. This argument uses the full accounting bound, not a bound on the size of the savings.

For the phase mixture take the clipping parameter $T$ in AB sufficiently large and $T_0=T/2\ge100$. With probability at least $3/4$ both original prices are within $T_0\beta$ in absolute value, by [AB lines 3266–3272](https://github.com/nitromannitol/FPP-Geodesics/blob/9e730be7ed4d18f8fbc5b5d78447c65f77e258cd/papers/simplified/Combined/paper.tex#L3266-L3272), increasing the constant threshold. Outside the event of (11) in this range, the clipped $w(Z)$ saves at least $8/\beta$ compared with
$$
 \tfrac12\big(w(L_+/\beta)+w(L_-/\beta)\big).
$$
If the original prices differ by more than 16, just take their minimum. Otherwise the new lower price saves at least 32 from the old lower price, thus at least 24 from the average. The point 32 below the old lower price remains inside the identity range after division by $\beta\ge1$, so monotonicity suffices even for larger savings. Elsewhere there is no loss. The gain event has mixture probability at least $1/2$. We recover exactly the estimate needed in [AB line 3278](https://github.com/nitromannitol/FPP-Geodesics/blob/9e730be7ed4d18f8fbc5b5d78447c65f77e258cd/papers/simplified/Combined/paper.tex#L3278):
$$
 \overline{\mathbb E}w(Z)\le C_1s+\zeta-4/\beta . \tag{12}
$$

The additional physical inputs are in $S$ and every additional trip remains in $|\xi_2|<3s/5$. The $O(R/n)$ change is absorbed by the strict geometric margins for fixed $s$. The crossing still has $O(s)$ drawdown, needs no additional wall inputs, has the same end occurrences and is stationary under translation by $A$. In particular the disjointness of the alternative strip from the interior primary inputs is unchanged. The alternative route itself uses only original links.
