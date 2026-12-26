# Large components when $2<\alpha\le4$

Use the [model and notation](README.md). Put
$$
 \gamma=\log_2(4/\alpha),\qquad
 g(t)=
 \begin{cases}
 t^\gamma & (2<\alpha<4),\\
 (\log t)^2 & (\alpha=4).
 \end{cases}
$$
This part has two steps. The first is a version of the volume recursion and hierarchical construction of [Chatterjee and Dey, §§4–6](https://arxiv.org/pdf/1309.5757) with constants in the growth scale. The second uses selected arrows and an independent backwards exploration to count distinct components, which does not follow from the volume bounds.

## 1. Volume and a filled square

For $V(t)=\mathbb E|B_t|$ we have constants $C,c>0$ such that
$$
 V(t)\le \exp(C g(t)),\qquad
 \Pr\bigl(Q(0,\exp(c g(t)))\subset B_t\bigr)\to1
 \tag{7}
$$
where the first inequality is for all sufficiently large $t$ and $Q$ uses maximum norm.

**Volume.** Let $\Lambda=\sum_{y\ne0}|y|_1^{-\alpha}<\infty$. In the arrow representation, the expected number of chronological paths with exactly $j$ arrows from zero in $[0,t]$ is $(\Lambda t)^j/j!$ by integrating over ordered times, allowing repeated sites. In particular $V(t)\le e^{\Lambda t}$ and it is continuous by the birth rate bound $\Lambda V(t)$. For a large fixed $A$ the sum over $j>At$ is at most $C e^{-t}$ for $t\ge1$. Any remaining path to a site outside $Q(0,L)$ must have an arrow of length at least $L/(At)$. Counting such arrows, their possible infected tails and the sites reachable after the arrow gives
$$
 V(t)\le C L^2+C e^{-t}
 +C(t/L)^{\alpha-2}\int_0^t V(u)V(t-u)\,du\qquad(L\ge1).
$$
Indeed, insert an arrow at time $u$ in the independent Poisson processes. The possible prefixes and suffixes use disjoint time windows. Sum over the length tail of the rates, which is bounded by $C(t/L)^{\alpha-2}$ also when the cutoff is below one. This insertion identity follows by conditioning on the counts on finite edge lists and using uniform independent arrow times, then increasing the lists. We use the same identity below.

Write $f=\log V$. Take $L^\alpha=t^{\alpha-1}\exp(\max_{0\le u\le t}[f(u)+f(t-u)])$. Thus for some $C_1$,
$$
 f(t)\le C_1\log(e+t)+\frac{2}{\alpha}\max_{0\le u\le t}
 \{f(u)+f(t-u)\},\qquad t\ge1. \tag{8}
$$

For $2<\alpha<4$ compare with $F(t)=B t^\gamma-A_1\log(1+t)+1$. For the balanced splits $t/4\le u\le3t/4$, concavity and $(2/\alpha)2^{1-\gamma}=1$ control the powers by $B t^\gamma$. Both logarithms are at least $\log(1+t)-\log4$. Since $4/\alpha>1$, choose $A_1$ large enough that substituting $F$ on the right of (8) gives strictly less than $F(t)$ for these splits at all large $t$, independently of $B$. For other splits strict concavity saves $c_\alpha B t^\gamma$, again sufficient at all large $t$ uniformly for $B\ge1$. Increase $B$ to dominate $f$ strictly on the remaining compact interval. A first equality contradicts the strict comparison, including for splits at zero. For $\alpha=4$ use the concave majorant candidate $F(t)=B\log^2(e+t)$. The gain $F(t)-F(t/2)$ is asymptotic to $2B(\log2)\log t$, so the same comparison works for sufficiently large $B$. This gives the first half of (7).

**Filling.** First suppose $2<\alpha<4$ and put $\beta=\alpha/4<1$. We construct a path by recursive subdivision.

At each node use the **actual** integer distance $n$ and the smallest axis-aligned lattice rectangle containing the two endpoints, expanded if necessary to a square of side $n+1$ sites containing them within the parent square. This is possible by sliding the coordinate intervals within the parent. Inside this square take two subsquares of side $r+1$ sites, where $r=\lfloor n^\beta/10\rfloor$, containing the respective endpoints. They are disjoint because the endpoints differ by $n$ in a dominant coordinate. Choose the fastest bridge using the edges between the two subsquares. Its rate is at least $(r+1)^4(2n)^{-\alpha}\ge c'>0$. For the children use only internal edges of those subsquares, whose weights are still fresh conditional on the endpoints of the bridge. The actual distances in both children are at most $r$. Stop below a fixed large distance and use a direct edge, taking zero time for coincident endpoints.

The depth from distance $n$ is at most $\log_{1/\beta}\log n+O(1)$ by iterating the logarithm bound $\log n_{\rm child}\le\beta\log n$. The number of nodes is therefore at most $C(1+\log n)^{1/\gamma}$ for $n\ge1$. Every bridge or final direct edge costs at most an exponential of rate $c'>0$ in stochastic order, decreasing the constant for the base cases. Successive sampling, padding with zero costs and using an exponential moment at $c'/2$, gives failure probability at most $2^{C(1+\log n)^{1/\gamma}}e^{-c't/2}$ for a path of time at most $t$. Take $n\le\exp(c t^\gamma)$ for small enough $c$. Even summing over the square gives an error tending to zero since $\gamma<1$.

For $\alpha=4$ set the desired radius to $\exp(c\log^2 t)$ and choose $b=\lfloor t^{1/16}\rfloor$. Use the same nested squares, now with $r=\lfloor n/(4b)\rfloor$ at distance $n\ge 8b$, and a direct edge below that. All rates are at least $c_2 b^{-4}$. The number of nodes is at most $C2^{\log n/\log b}$, which is at most $t^{1/3}$ for large $t$ if $c$ is small enough. Exponential Markov at parameter $c_2 b^{-4}/2$ gives error at most $2^{t^{1/3}}\exp(-c_2 t/(2b^4))$ per target. Again we can sum this over the desired square. This finishes (7).

## 2. A trial and its competitors

Restart at $t-s$ for $0<s<t$, with infected set $A=B_{t-s}$, $n=|A|$. Let $L\ge1$ be a length chosen from this history. Count the arrows in the first half of the remaining window from sites of $A$ to sites at maximum-norm distance between $L$ and $2L$ from the tail. Their conditional count is Poisson of mean
$$
 \mu\asymp n s L^{2-\alpha}.
$$
For an arrow with fixed tail and time, the head sampled in proportion to these rates has maximal point probability at most $C/L^2$.

Delete a candidate arrow, and call the growth from $A$ without it the old growth. The descendants of its head from its time on form another growth in the same graphical environment. Inserting the arrow produces exactly the union of the two final sets, since paths either use the arrow or avoid it. Accept a trial if its descendant set contains a square of at least $\exp(c' g(s))$ sites surrounding the head and the two final sets have nearest-neighbor distance strictly greater than one. The first requirement has failure probability $o(1)$ as $s\to\infty$ in the insertion formula by (7), decreasing $c'$ if necessary. The qualifying component is distinct for each accepted trial. Indeed the full nearest-neighbor component of its head contains no vertex reachable without this arrow. Every other trial head is reachable directly from $A$ using its own arrow.

Here are two useful bounds on the **conditional expected rejected fraction**, meaning the expected number of rejections divided by $\mu$. In both, the $o(1)$ is uniform as $s\to\infty$.

1. The bound is at most
$$
 o(1)+ C n V(s)^2/L^2 . \tag{9}
$$
In the insertion formula the old growth and the descendants can use independent environments up to first contact or adjacency. Before then their infected sources are disjoint, hence their outgoing arrows have independent fresh clocks. If they start in contact the test already fails. By persistence, contact by time $t$ for the independent copies is equivalent to final distance at most one. Sum over possible adjacent sites, allowing equality. For independent copies the expected number of old sites is at most $n V(s)$. For any such site the sum over head locations of the chance to cover that site or one of its four neighbors is at most $5 V(s)$ by translation invariance. Apply the maximal point probability of the sampled head.

2. A second bound, also using insertion, is
$$
 o(1)+\mathbb E\left[\min\left(1,C |D|/L^2\right)\,\middle|\, A\right], \tag{10}
$$
where $D$ is the set reached by taking the old growth at $t$, adjoining all its nearest neighbors, then growing for another time $s$ with fresh arrows. In fact the independent candidate growth hits the enlarged old set by its available time exactly when the head is in the backwards reachable set from those sites at that time. Reverse time and arrow directions. Symmetry of rates gives the law of forward growth from the enlarged set, and we may extend it to time $s$. Integrate the head probability over that random set, which is independent of the sampled head. In (10) the old growth has its ordinary law by the insertion formula.

## 3. Stretched-exponential counts below four

Let $2<\alpha<4$, put $s=\epsilon t$ for a small fixed $\epsilon>0$ and choose $L=\lceil\sqrt n\exp(\eta t^\gamma)\rceil$. With probability tending to one, $n\ge\exp(c_0 t^\gamma)$ with $c_0>0$ uniform over $\epsilon<1/2$, by (7). Fix $\eta>0$ so small that
$$
 (4-\alpha)c_0/2-(\alpha-2)\eta>0.
$$
Then $\mu\ge\exp(c_1t^\gamma)$ on this event for large $t$ and some $c_1>0$. Choose $\epsilon$ small enough that $C\epsilon^\gamma<\eta$ in the volume bound (7). The right side of (9) tends to zero. A Poisson lower-tail bound and Markov's inequality for the rejected count give at least $\mu/2$ successes with probability tending to one. Thus for some $c_2>0$,
$$
 \Pr\{N_t(\lceil\exp(c_2t^\gamma)\rceil)\ge\exp(c_2t^\gamma)\}\to1. \tag{11}
$$
On the other hand $|B_t|\le\exp(C' t^\gamma)$ with probability tending to one for sufficiently large $C'$, by the first half of (7).

## 4. A time-averaged result at four

Take $\alpha=4$. For each large $T$ choose a time $t$ uniformly on $[T,2T]$ independently of the arrows, and let $s=\sqrt T$, $L=\lceil\sqrt n\,s^{1/4}\rceil$. Then $\mu\asymp s^{1/2}$. We claim that in (10), $|D|\le2n$ with probability tending to one, averaging over $t$ as well.

Indeed allow an extra time $u=C_3\log^2 T$ after $t$. In ordinary growth by time $t+u$ all nearest neighbors of $B_t$ have been added except with probability at most $4V(2T)e^{-u}=o(1)$ for large enough $C_3$ by (7). Couple the fresh growth in (10) to the arrows after $t+u$. Thus except on this rare event $|D|\le |B_{t+u+s}|$. With $h(v)=\log |B_v|$, monotonicity gives
$$
 \frac1T \int_T^{2T}\mathbb E[h(t+u+s)-h(t-s)]\,dt
 \le \frac{u+2s}{T}\log V(3T)=o(1).
$$
Here Jensen bounds the last expected log. Markov's inequality proves the claim. Consequently (10) has mean tending to zero and the Poisson and rejection bounds apply again. For some $c>0$ with probability tending to one in this time-averaged experiment,
$$
 N_t(\lceil\exp(c\log^2 T)\rceil)\ge c T^{1/4}.
$$
This statement permits exceptional deterministic times. The volume upper bound in (7) holds without any time averaging.
