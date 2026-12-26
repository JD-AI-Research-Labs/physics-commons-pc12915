# An explicit range of cutoffs below four

In this supplement let $2<\alpha<4$, $p=2/\alpha$, $\gamma=\log_2(4/\alpha)$. Use the following three inputs from our proposed [solution for PC-12912, Parts I–II](https://github.com/JD-AI-Research-Labs/physics-commons-pc12912/tree/9118e7c936aef7d6913cf4919335152fccd3c58f). They do not use the subsequent fluctuation analysis.

* There is a concave, increasing $g(t)\asymp t^\gamma$ with $g(2t)=2p g(t)$.
* The expected size $V(t)$ has $\log V(t)=g(t)+o(g(t))$.
* For every fixed $\epsilon>0$ the square centered at the origin of radius $\lfloor\exp((1-\epsilon)g(t)/2)\rfloor$ is filled by time $t$ with probability tending to one.

Together they give $\log |B_t|/g(t)\to1$ in probability. For fixed $0<r<1$, put
$$
 D(t,r)=g((1-r)t)-(\alpha/2-1)g((1+r)t).
$$
For each $\epsilon>0$, whenever
$$
 \log m(t)\le g(rt)-\epsilon g(t),\qquad D(t,r)\ge2\epsilon g(t),
$$
we obtain, with probability tending to one,
$$
 \log N_t(m)\ge D(t,r)-\epsilon g(t).
 \tag{Q}
$$
In particular for **any** growing cutoff with $\log m=o(t^\gamma)$, the lower limit in probability of $\log N_t(m)/g(t)$ is at least $2-\alpha/2$. This follows by first taking small fixed $r$ and then small $\epsilon$, since concavity and $g(0)=0$ give $(1-r)g(t)\le g((1-r)t)$ and $g((1+r)t)\le(1+r)g(t)$. A logarithmic cutoff with a sufficiently small positive coefficient is also covered. For every fixed $\epsilon>0$, $\log m\ge (1+\epsilon)g(t)$ forces a zero count with probability tending to one by the volume estimate.

## Proof of (Q)

Use [the restart and insertion construction](fast.md#2-a-trial-and-its-competitors) with $s=rt$, counting only candidates in the **first unit** of the window. Take
$$
 L=\left\lceil \exp((g(t+s)+\eta g(t))/2)\right\rceil
$$
for small fixed $\eta>0$. The Poisson mean conditional on the restart set $A$ is now comparable to $|A| L^{2-\alpha}$. Thus its logarithm is
$$
 D(t,r)-(\alpha/2-1)\eta g(t)+o_{\Pr}(g(t)).
$$
The descendants have at least $s-1$ time to fill a square. The third input above gives the required size with failure probability $o(1)$ in the insertion formula, since $g(s-1)\ge(1-1/s)g(s)$.

For the contact test use (10) of [the insertion proof](fast.md). In the expectation for a removed arrow the remaining environment has the ordinary law. With $u=C g(t)$ and $C$ large, all neighbors of $B_t$ have been added by $t+u$ except with probability at most $4V(t)e^{-u}=o(1)$. Grow the enlarged set using the fresh arrows after $t+u$, as in the averaged argument. Thus the mean of the conditional expected rejected fraction is bounded by
$$
 o(1)+ C' V(t+u+s)/L^2=o(1).
$$
Here $u=o(t)$ and $g(t+u+s)-g(t+s)\le u g(t+s)/(t+s)=o(g(t))$ by concavity. Markov's inequality and the conditional Poisson lower-tail bound show that at least half the conditional mean of trials succeed with probability tending to one. Each success gives a distinct component, and choosing $\eta$ sufficiently small proves (Q).
