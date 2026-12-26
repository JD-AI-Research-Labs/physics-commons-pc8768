# Exponential accuracy of truncation without moments

Let the undirected nearest-neighbour edge weights on $\mathbb Z^2$ be i.i.d. with $1\le\tau<\infty$ almost surely. Write $T,T_M$ for passage times with weights $\tau,\tau\wedge M$ and $\mu,\mu_M$ for their time constants. There are $C,c>0$ depending only on the law such that

$$
0\le \mu(v)-\mu_M(v)\le C e^{-cM}\|v\|_1
\qquad (v\in\mathbb R^2,\ M\ge1).
\tag{H}
$$

In particular the bound is uniform on the Euclidean unit circle. The argument does not require an atom at the minimum. The obstruction to bypassing a high edge is related to [Damron, Hanson, Janjigian, Lam and Shen, Theorem 1.1 and §3](https://arxiv.org/pdf/2010.08072#page=4), which estimates the number of high edges on geodesics for a given law. We give a direct comparison with constants uniform as the capped law varies.

## 1. Endpoints and the limit

For every fixed integer vector $x$, both $T(0,nx)/n$ and $T_M(0,nx)/n$ converge in probability to the respective deterministic constants. Indeed [Cerf and Théret, Theorems 1 and 4](https://arxiv.org/pdf/1404.4539#page=2) give the continuous homogeneous regularized constant and identify the limit using projection onto the infinite cluster of finite edges. Here every edge is finite, so this latter projection fixes every site. This use of convergence in probability allows infinite mean endpoint costs. In particular $\mu_M\le\mu$ by monotonicity and continuity.

Choose a fixed large $K\ge1$. Call a site bad if some incident edge exceeds $K$. Use components of bad sites with adjacency at maximum-norm distance one. For any prescribed distinct roots $z_1,\ldots,z_j$, the probability they lie in pairwise different bad components of respective sizes $m_1,\ldots,m_j$ is at most

$$
\exp\left(-a\sum_i m_i\right)
$$

with $a$ as large as desired by increasing $K$. Indeed, a connected set of size $m$ containing a specified root can be encoded by a tree traversal of $2(m-1)$ steps, with at most eight choices per step. For each fixed disjoint family of such sets at least half the sites in the union have the same checkerboard parity. Their badness indicators are independent because they use disjoint edge sets. A union bound therefore gives the claim, since $\Pr(0\text{ bad})\to0$ as $K\to\infty$. The same single-set bound excludes infinite bad components almost surely by considering arbitrarily large rooted connected subsets.

A component of size $m$ has coordinate spans at most $m-1$. The probability that a fixed site lies in the closed coordinate bounding rectangle of any bad component is at most $\sum_{m\ge1}(2m+1)^2 e^{-am}$ by counting possible roots. Fix $K$ so that this is below $1/4$. For each pair of endpoints the event that **both** lie outside every such rectangle has probability at least $1/2$. This event need not occur eventually along a sequence.

## 2. Bypasses

For endpoints as above, any nearest-neighbour walk visiting a bad component $D$ of size $m$ can replace the part from just before its first visit through just after its last visit by at most $8m$ steps on good sites. Both neighbours at these two ends lie in the unbounded complement of $D$, since the initial and final walk pieces avoid $D$ and lead outside its rectangle.

To see the length bound, draw the four sides of each closed unit square centred at a site of $D$. This is a connected plane graph, allowing squares to touch at corners. Walk around its unbounded face, keeping that face on the same side. The boundary walk visits every exposed side of this face once. Indeed each edge is on a square cycle and the boundary of a face of a connected plane graph is one closed walk, possibly repeating vertices. There are at most $4m$ such sides. Record the outside cell across each side. The two neighbours above both occur, as the paths of cell centres to the exterior pass through shared sides avoiding the drawn graph.

Consecutive recorded cells coincide, share a side, or meet diagonally at an outward corner. In the last case the intervening cell at that corner in the swept exterior sector shares a side with both. In particular, when two bad squares touch only at the corner, each exterior sector there consists of a single cell, so no diagonal crossing is required there. All recorded and intervening cells are outside $D$ and within maximum-norm distance one of $D$, hence good. Connecting successive centres in at most two steps proves the bound.

Suppose $M>K$. Every edge of original weight at least $M$ has both endpoints in one bad component. If a geodesic for $T_M$ uses it, that component has size at least $M/(8K)$, since otherwise the bypass of cost at most $8Km$ would strictly improve the geodesic. Starting with this geodesic, bypass any component still carrying such an edge on the current walk, one component at a time. Each replacement erases all visits to that component and introduces only good sites. The same endpoint argument applies after each change. In particular overlapping portions of the original walk cause no difficulty.

The final walk has identical ordinary and capped costs. For the original geodesic $\gamma$ put $S(\gamma)$ equal to the sum of the sizes of all **distinct** bad components of size at least $M/(8K)$ it visits. We have proved on the endpoint event that

$$
T(0,nx)\le T_M(0,nx)+8K S(\gamma).
$$

## 3. Counting sparse visits

For any walk starting at zero of length at most $N$, list these large components in order of first visit, with first sites $z_i$ and sizes $m_i$. With $z_0=0$ we have $\sum_i\|z_i-z_{i-1}\|_1\le N$. Put $h=\lceil M/(8K)\rceil$. For $s\in(0,1]$ and $u>0$ the probability that **some** such walk has $S\ge u$ is at most

$$
e^{sN-au/2}
\sum_{j\ge1}
\left[
\left(\sum_{z\in\mathbb Z^2} e^{-s\|z\|_1}\right)
\left(\sum_{m\ge h} e^{-am/2}\right)
\right]^j.
$$

Indeed for each admissible list use the distinct-component bound of §1, extracting $e^{-au/2}$ from half of that exponent. Multiply by $\exp(sN-s\sum_i\|z_i-z_{i-1}\|_1)\ge1$ and relax the constraints in the numerical sum. Thus the estimate allows paths chosen from the entire environment.

The first factor in brackets is at most $C s^{-2}$. With $s=e^{-ah/8}$ the product is at most $C e^{-ah/4}$, below $1/2$ for all sufficiently large $M$. Set $u=4sN/a$. The probability above is at most $e^{-sN}$.

Finally fix such an $M$ and $x\ne0$. Take $N=M n\|x\|_1$, which bounds the length of every capped geodesic by the coordinate path and the lower bound one on weights. The endpoint event and the walk estimate hold together with probability at least $1/2-e^{-sN}$. On their intersection,

$$
0\le \frac{T(0,nx)-T_M(0,nx)}{n}
\le \frac{32K}{a}sM\|x\|_1 .
$$

Since the left-hand ratio converges in probability to a constant as $n\to\infty$, the upper bound holds for that constant. Absorb the factor $M$ by decreasing the exponential rate, then extend from integer vectors by homogeneity and continuity. For the bounded range of remaining $M\ge1$ enlarge $C$ using boundedness of $\mu$ on the unit circle. This proves (H).
