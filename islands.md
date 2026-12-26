# Separated components for $\alpha>4$

We use the [growth by arrows](README.md) with $Q(z,r)$ as in the [scale estimates](scale.md). All times in a construction below are measured from a deterministic restart time $t-s$. Conditional on $A=B_{t-s}$, the future arrows are independent of $A$.

## 1. Keeping a circuit vacant

Take a positive integer $D$ and a center $z$ with $A\cap Q(z,5D)=\varnothing$. We will keep the square circuit of sites at maximum-norm distance $3D$ from $z$ vacant through time $s$. Only arrows with **heads** in the annulus $D\le |x-z|_\infty\le5D$ are needed. We use the following choices as $l\to\infty$.

| Range | Time $s$ | Guard scale $D$ |
|---|---|---|
| $4<\alpha<5$ | $l^{\alpha-4}$ | $\lceil K l\rceil$ |
| $\alpha=5$ | $C_3 l$ | $\lceil l^{1+\delta}\rceil$, for any fixed $\delta>0$ |
| $\alpha>5$ | $C_3 l$ | $\lceil K l\rceil$ |

Here $C_3$ is a fixed large constant for the nearest-neighbor filling event in §2. The positive constant $K$ can be chosen as large as needed depending on the law. In the first row a fixed positive multiple of the indicated time is also allowed, with $K$ depending on that multiple.

First exclude arrows in the time window with heads in the annulus and maximum-norm length greater than $D/4$. The failure probability is at most $C s D^{4-\alpha}$ by summation of the rates. This can be made less than $1/4$. If a site of the circuit is reached, follow an infection path back to its last entrance into the annulus. Its first vertex in the annulus after this entrance is within $D/4+1$ of one of the two rims. There must consequently be a chronological path internal to the annulus with displacement at least $D$.

To exclude this second event, cover the annulus by a bounded number of squares of radius $r=\lfloor D/10\rfloor$. Such a path would go from one of them to outside its concentric square of radius $2r$. We exclude **only the internal paths**, and bound their probability using unrestricted growth from a filled square. In the first row of the table use (3) of [the scale estimates](scale.md) with $\theta=\alpha-4$. In the second row use any $1/(1+\delta)<\theta<1$ in the same bound. In either case the total probability is below $1/4$ for large $K$ or large $l$.

In the last row use [Chatterjee and Dey, Theorem 1.7](https://arxiv.org/pdf/1309.5757#page=9). We spell out the passage from one source to the whole square. Start at its center a time $C_0 r$ before the window, using independent earlier arrows. The square is then filled except with probability tending to zero, for fixed large $C_0$, by the nearest-neighbor coordinate paths and the exponential tail for sums of rate-one exponentials. With probability tending to one the total growth through the end of the window stays within radius $C_2r$, with fixed $C_2$ independent of $K$ once $s\le r$. This alone need not exclude exit at $2r$. Instead, in this row cover by smaller squares of radius $r'=\lfloor D/J\rfloor$ with $J$ fixed larger than $4C_2+20$, and choose $K\ge 2C_3J$ so $s\le r'$. For each of these smaller squares the same argument gives total growth within radius $C_2r'$. It therefore excludes the required displacement $D$ starting anywhere in it. The bounded number of squares, depending on $J$, still gives failure probability tending to zero.

With all choices made, the annular restrictions have probability at least $1/2$. They work even if every site outside the annulus were infected from the start. In particular no restriction at all on arrows whose heads lie in the interior core is needed.

## 2. A seed across the empty annulus

Suppose there is a source $x\in A$ with $7D\le |x-z|_\infty\le 20D$. In the first third of the window fill a square of side at least $l$ near $x$ from $x$, using only its internal arrows. In the second third require an arrow from this square to a square of side at least $l$ near $z$. In the last third fill the latter square by its internal arrows from the head of the first such arrow. The head is chosen before the last third begins. Both squares can be chosen with side at most $M l$ and containing $x$ and $z$, respectively. Take $K$ large enough that their maximum-norm radii around those sites are less than $D/2$. For the middle row of the table this holds eventually.

In the first row the filling events have probability uniformly bounded below by (2) of [the scale estimates](scale.md), conditional on the starting site in each square. For $\alpha\ge5$ use the indicated $s=C_3 l$ with a large fixed $C_3$. Then nearest-neighbor paths within squares of side $l$ suffice with probability tending to one. Adjust $K$ accordingly. The arrow into the second square has probability at least
$$
 1-\exp(-c s l^4 D^{-\alpha}).
$$
All three requirements are in separate time windows and use heads outside the guard annulus. Together with §1 they give, with conditional probability at least
$$
 c\min(1,s l^4 D^{-\alpha}), \tag{6}
$$
a component at time $t$ of size at least $l^2$ inside the vacant circuit. Indeed every nearest-neighbor path leaving the core must hit the circuit. Long edges between occupied sites are irrelevant to this connectivity.

## 3. Many independent trials at the frontier

Consider disjoint horizontal strips of rows of width $40D+1$, centered at ordinates $y_j$ and containing at least one site of $A$. Within each take a rightmost site $x$ of $A$. If it is close to the edge of the strip, using $x$ itself as the vertical center of an experiment might involve arrows in another strip. Instead take
$$
 z=(x_1+9D,y_j).
$$
For the source square choose its vertical extension to point inward from $x$, staying inside the strip. Its other extent is also at most $Ml$. The square $Q(z,5D)$ is empty initially by rightmost choice. Here $|x-z|_\infty$ lies between $9D$ and $20D$, as required. The guard annulus and destination square are internal to the strip. Since all arrow requirements have heads in the prescribed strip, the trials are independent conditional on $A$. The resulting components are distinct.

Write $L=\lceil\sqrt m\rceil$. Use $l=L$ in the experiments. If $A$ contains a square about zero of radius $b$, we have at least $c b/D$ trials when $b/D$ is large. Their number of successes dominates a binomial variable with the lower success probability (6). In particular, when the product of those two bounds diverges, with conditional probability tending to one the count is at least half the product. We apply this at deterministic times with $s=o(t)$.

* For $4<\alpha<5$ let $R=t^{1/(\alpha-4)}$. If $L=o(R)$, we may take $b=\epsilon R$ with failure probability arbitrarily small by choosing $\epsilon>0$ small, using (1) of [the scale estimates](scale.md). Each trial has probability bounded below by a positive constant. Thus $N_t(m)\to\infty$ in probability. More precisely, for each $\eta>0$ some $c_\eta>0$ satisfies $\Pr(N_t(m)\ge c_\eta R/L)\ge 1-\eta$ eventually.
* For $\alpha=5$, if $L\le t^{1-\epsilon}$ for fixed $0<\epsilon<1$, choose $\delta>0$ so $(1-\epsilon)(1+6\delta)<1$. Take $b=c_0t$ by nearest-neighbor growth, with probability tending to one. The product is at least $c(t/L^{1+\delta}) L^{-5\delta}$, which diverges.
* For $\alpha>5$ use $b=c_0 t$ as well. If $L=o(t^{1/(\alpha-4)})$, the product is at least $c(t/L)L^{5-\alpha}=ct L^{4-\alpha}$, which diverges. At $L$ between two fixed positive multiples of $t^{1/(\alpha-4)}$, the number of trials diverges and the product stays bounded below. For every fixed $j$, the probability of at least $j$ successes then has positive lower limit, by dividing the trials into $j$ batches. This statement is a lower bound only.

All these conclusions are for $m\to\infty$.

## 4. The full transition for $4<\alpha<5$

Keep $R=t^{1/(\alpha-4)}$. The upper radius bound (4) gives $N_t(m)=0$ with probability tending to one if $m/R^2\to\infty$. If $m\ge c R^2$ for a fixed $c>0$, then (5) with sufficiently small $\delta$ gives probability bounded below of **no** qualifying component.

Conversely, fix $C>0$ and $j\ge1$. Suppose $m\le C R^2$. We show that at least $j$ components of size $\ge m$ have probability bounded below. Set $s=t/2$ and $l=\lceil (1+\sqrt C)R\rceil$. Use §1 with a time comparable to $l^{\alpha-4}$. Take $D=\lceil K l\rceil$ so large that with probability at least $1/2$ the restart set $A$ lies in $Q(0,D)$, by (4). Put the source square about the origin. Use $j$ destination centers $(12iD,0)$, $1\le i\le j$. All their radius-$5D$ squares are disjoint and initially vacant. The single source filling has probability bounded below, and each required long arrow has probability bounded below, now with constants allowed to depend on $j$ in the distance estimate of §2. The remaining requirements use distinct target regions and independent time intervals. Thus their joint probability conditional on the initial restriction is bounded below by a positive constant. The vacant circuits give the claim.

Combining with §3, **no deterministic growing cutoff gives exactly one component with probability tending to one in this range of $\alpha$**. Also the count diverges in probability exactly when $m=o(R^2)$, and tends to zero in probability exactly when $m/R^2\to\infty$. Necessity follows by taking subsequences in the two fixed-constant bounds just proved.
