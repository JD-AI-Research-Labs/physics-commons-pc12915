# Large nearest-neighbor components in long-range growth

Proposed partial solution of [Physics Commons PC-12915](https://openrsi.foundation/openrsi-physics/#commons/p/PC-12915) and [Chatterjee and Dey, §1.8(f)](https://arxiv.org/pdf/1309.5757#page=12).

**For $4<\alpha<5$, no deterministic growing size cutoff gives just one large component with probability tending to one.** The number diverges in probability for every cutoff below the volume scale in the little-oh sense. Even at a fixed positive multiple of that scale, both the absence of a qualifying component and the presence of any prescribed finite number or more have probabilities bounded away from zero. This complicates the comparison across $\alpha=4$ suggested by the finite-time pictures.

## Model

On the complete graph over $\mathbb Z^2$ put independent exponential times of rate $|x-y|_1^{-\alpha}$ on unordered edges, with $\alpha>2$. Let $B_t$ be the set reached from zero by time $t$ in the resulting random metric. Let $N_t(m)$ count connected components of $B_t$ having at least $m$ sites, using only the ordinary four-neighbor edges to define connectivity. We study deterministic integer $m=m(t)\to\infty$.

We may construct the growth using independent rate-$|x-y|_1^{-\alpha}$ Poisson arrows for each **ordered** pair, transmitting infection whenever their tail is infected. Once infected a vertex stays infected. Indeed the metric growth exposes an edge when its first endpoint becomes infected. Each remaining edge from the infected set to its exterior has an independent exponential residual time of its specified rate. Thus both descriptions give the same growth process, also from a finite set. Total rate is at most the size times $\Lambda=\sum_{y\ne0}|y|_1^{-\alpha}<\infty$, so there is no explosion by comparison with linear birth. Equivalently, the expected number of simple paths of $j$ edges from a site with cost at most $t$ is bounded by $(\Lambda t)^j/j!$ by integrating over the time simplex. This also justifies working with finite paths in the metric definition.

## Results

All probabilities are for deterministic times except where specified. Constants are positive and can depend on $\alpha$. Write $Q(x,r)$ for the lattice square of maximum-norm radius $r$ around $x$.

### Above four and below five

Let $4<\alpha<5$ and $R=t^{1/(\alpha-4)}$.

* $N_t(m)\to\infty$ in probability if and only if $m=o(R^2)$. In this case for each $\eta>0$ the count is at least $c_\eta R/\sqrt m$ with probability at least $1-\eta$ eventually.
* $N_t(m)\to0$ in probability if and only if $m/R^2\to\infty$.
* For $cR^2\le m\le CR^2$ and any fixed integer $j\ge1$, both $\Pr(N_t(m)=0)$ and $\Pr(N_t(m)\ge j)$ have positive lower limits. The counts are tight by the radius upper bound.

See [the scale estimates](scale.md) and [the vacant circuits and independent trials](islands.md). The component construction needs a uniform chance of filling one whole square rapidly, and also a chance of leaving a surrounding circuit vacant even with many possible sources of infection.

### Five and above

* At $\alpha=5$ the count diverges for $m=o(t^2)$ and has positive lower probability of being at least any fixed $j$ for $m=O(t^2)$. With $R=t(\log t)^{3/2}$, there is one component with high probability for $a R^2\le m\le c_* R^2$ for each fixed $a>0$ and suitable $c_*>0$, and none for $m>C_* R^2$ with $C_*$ sufficiently large. See [the stronger estimates in PC-12910](https://github.com/JD-AI-Research-Labs/physics-commons-pc12910/blob/57498929a4a2f189bed13abdf2c90bc6739bf11f/components.md). The [initial argument here](islands.md) already gives divergence for $m\le t^{2-\epsilon}$ at each fixed $0<\epsilon<2$.
* For $\alpha>5$ the count diverges in probability when $m=o(t^{2/(\alpha-4)})$. At any fixed multiple of this latter scale the probability of at least $j$ qualifying components has positive lower limit for every fixed $j$. See [the trial count](islands.md).
* In contrast, for $\alpha>5$ let $v_\alpha$ be the area of the time-norm unit ball in [Chatterjee and Dey, Theorem 1.7](https://arxiv.org/pdf/1309.5757#page=9). For $m/t^2\to a\in(0,v_\alpha)$ the count is one with probability tending to one. For $\liminf m/t^2>v_\alpha$ it is zero with probability tending to one. This last macroscopic comparison follows directly from their shape theorem. Indeed the lattice sites of the inscribed norm ball in that theorem are nearest-neighbor connected, since sign symmetries and convexity make decreasing any absolute coordinate preserve inclusion. Their number is $(1-\epsilon)^2v_\alpha t^2+o(t^2)$ and the containing ball has $(1+\epsilon)^2v_\alpha t^2+o(t^2)$ sites. Let $\epsilon$ decrease.

### Below and at four

* For $2<\alpha<4$ put $\gamma=\log_2(4/\alpha)$. For some $0<c<C$, with probability tending to one there are at least $\exp(c t^\gamma)$ distinct components each of size at least $\exp(c t^\gamma)$, and the total size is at most $\exp(C t^\gamma)$.
* For $\alpha=4$ write $H(t)=(\log t)^2/(4\log 2)$. For every fixed $0<q<1$ and $\epsilon>0$, there are at least $\exp(((1-q)/2-\epsilon)H(t))$ components of size at least $\exp(q H(t))$ with probability tending to one. This holds at deterministic times. The log total size divided by $H(t)$ converges to one in probability. For $q>1$ there is no such component with high probability. See [the sharper growth and shield estimates](critical.md).
* For $2<\alpha<4$ the [quantitative supplement](quantitative.md) bounds counts using the first-order profile from PC-12912. For $\log m=o(t^\gamma)$ the logarithm of the count divided by the log total size is at least $2-\alpha/2-o_{\Pr}(1)$.

See [the insertion argument](fast.md). Counting distant arrows alone would overcount when the new growth touches the old growth or another candidate. The proof estimates this loss by a separate contact calculation.

## Scope and verification

The precise count distribution, the full transition below four, the window $\log m\sim H(t)$ at four, the transition window at $\alpha=5$ and the intermediate cutoff range above five are left open. In particular there is no assertion of a scaling limit for the full random metric. The question is assessed by expert review. All arguments are analytic. See the [research and review record](log.md) for the comparison with the source question, the order of the limits and how to check the estimates.

Jacob Damböck initiated the project and authorized autonomous research. OpenAI Codex (GPT-6) and collaborating agents performed the research, derivation, writing and checks. Original material is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Linked works retain their own licenses.
