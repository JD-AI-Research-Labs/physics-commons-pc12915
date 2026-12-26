# Growth and crossing times when $4<\alpha<5$

Use the [model and conventions](README.md). Write $Q(x,r)=\{z:|z-x|_\infty\le r\}$ and $\theta=\alpha-4\in(0,1)$. We work both with the independent exponential edge lengths and with the equivalent growth by arrows specified in the overview. We need constant-scale estimates in both directions. The logarithmic exponent of growth alone would not give these estimates.

## 1. Filling squares

If $D_n$ is the maximum passage time between two sites in a square of side $n$ sites using only internal edges, then on scales $n=M^j$ for a fixed sufficiently large integer $M$,
$$
 \|D_n\|_p\le C n^\theta \tag{1}
$$
for a sufficiently large fixed $p$. Moreover for every $\epsilon>0$,
$$
 \inf_{j\ge0}\Pr(D_{M^j}\le\epsilon M^{j\theta})>0. \tag{2}
$$

Partition into $M^2$ subsquares. For each pair of distinct subsquares use the fastest edge between them. Its rate is at least $(n/M)^4(2n)^{-\alpha}$. Thus the maximum $E_n$ of the bridge times has $L^p$ norm at most $C_{M,p}n^\theta$ and $\Pr(E_n\le a n^\theta)\ge c_{M,a}>0$ for every $a>0$, using independence across pairs. Traveling within the two subsquares and crossing that edge gives
$$
 D_n\le 2\max_{i\le M^2}D_{n/M}^{(i)}+E_n .
$$
Choose $M,p$ so $\lambda=2M^{2/p-\theta}<1$. Taking norms and dividing by $n^\theta$ gives a contraction, proving (1) from $D_1=0$.

For (2), stop the recursion after $h$ levels. The normalized contribution bounded by $2^h$ times the maximum subdiameter divided by $n^\theta$ has $L^p$ norm at most $C\lambda^h$. Fix $h$ so it is at most $\epsilon/2$ with probability at least $1/2$. Require every bridge maximum in the first $h$ levels to be at most $a$ times its own side to the power $\theta$, where $a\sum_{i<h}(2M^{-\theta})^i\le\epsilon/2$. These are finitely many independent requirements of uniformly positive probability, independent also of the stopped subdiameters. If there are fewer levels, stop at singletons instead. This proves (2). For any desired side $l$ we can use a square with side between $l$ and $Ml$, placed to contain the desired one. Bounds on its diameter give bounds on the time to fill it from any **fixed** initial site. The latter transfer to the arrow construction.

## 2. A lower bound against all fast crossings

For $0<\theta<1$ and in fact **any** $\alpha\ge4+\theta$, write $p_r(a)$ for the probability of a path from $Q(0,r)$ to outside $Q(0,2r)$ costing at most $a r^\theta$. This is also the probability of such an infection by that time from the whole initial square in the arrow model. We claim for $a>0$ small
$$
 \sup_{r\ge1}p_r(a)\le C_\theta a . \tag{3}
$$
Constants may depend on $\alpha$. Work with integer radii, with changes by bounded rounding factors allowed as explained below.

Here is a renormalization proof with explicit choices of subcrossings. Fix an integer $M$ so large that $M/20\ge4 M^\theta$. At integer $r\ge 2M$ let $l=\lfloor r/M\rfloor$. The probability that an edge of maximum-norm length greater than $l$ incident to $Q(0,2r)$ costs at most $a r^\theta$ is bounded by
$$
 C r^2 a r^\theta l^{2-\alpha}\le C_M a
$$
by summing the exponential rates. Otherwise a proposed path through its first exit uses steps of length at most $l$.

Take the first vertices reaching the levels $r+16il$ in maximum norm for $i=0,\ldots,\lfloor M/16\rfloor-1$. Their radii are at most the specified levels plus $l$. Round each vertex to a center in $l\mathbb Z^2$ at maximum-norm distance at most $l/2$. From each such vertex follow the path to its first exit from the square of radius $2l$ around its rounded center. These segments exist before or at the original exit and stay in the squares of radius $3l$. The latter are pairwise disjoint by separation in radius. Their initial vertices lie in the respective squares of radius $l$.

At least two segments cost at most $a l^\theta$ each. Indeed at most $(r/l)^\theta\le (2M)^\theta$ cost more, whereas there are $\lfloor M/16\rfloor$ segments. The rounded centers have only $O(M^2)$ possible values. For each specified pair with disjoint radius-$3l$ squares the two restricted crossing events are independent in the edge model and each has probability at most $p_l(a)$. Consequently
$$
 p_r(a)\le C_M a+C'_M p_l(a)^2 .
$$
For $1\le r<2M$ sum the rates of even a first edge out of a site in the initial square to give $p_r(a)\le C_M a$. With $a$ small enough induction gives (3), enlarging the displayed constant. For noninteger $r\ge1$ the two lattice squares have inner radius $\lfloor r\rfloor$ and outer radius at least $2\lfloor r\rfloor$, so only the factor $2^\theta$ is needed.

In particular for $4<\alpha<5$ and $R=t^{1/\theta}$,
$$
 \Pr(B_t\not\subset Q(0,KR))\le C K^{-\theta}
 \quad\text{for all sufficiently large }K,\ t\ge1. \tag{4}
$$
Take $r=\lfloor KR/2\rfloor$ in (3). Conversely by (1), the probability that $B_t$ contains $Q(0,\delta R)$ is arbitrarily close to one for sufficiently small fixed $\delta>0$ and all large $t$.

## 3. Confinement with positive probability on every fixed scale

For $4<\alpha<5$ and every $\delta>0$,
$$
 \liminf_{t\to\infty}\Pr(B_t\subset Q(0,\delta R))>0. \tag{5}
$$
Choose $a>0$ so that (3) is below $1/2$. Choose a large integer $J$, fixed as $t$ grows, and let $l=\lfloor\delta R/J\rfloor$. Require that there be no edge of length greater than $l$ incident to $Q(0,\delta R)$ with time at most $t$. This has probability at least
$\exp(-C (\delta R)^2 t l^{2-\alpha})$, bounded away from zero at each fixed $J,\delta$. Also forbid crossings costing at most $a l^\theta$ from radius $l$ to outside radius $2l$ about every center in $l\mathbb Z^2$ within maximum-norm distance $\delta R+2l$ of zero. These $O(J^2)$ events each have probability at least $1/2$ and are increasing in the edge times. Their simultaneous probability together with the long-edge restriction is at least the product by positive association of independent variables. Equivalently first impose the restrictions in finite boxes and pass to decreasing events.

On these events a path exiting $Q(0,\delta R)$ by time $t$ can use only steps of length at most $l$. Starting at zero, repeatedly round the current vertex to a nearest grid center and follow the path to the first exit from the corresponding radius-$2l$ square, until the remaining portion has no such exit. Each completed portion moves at most $4l$ in maximum norm and costs more than $a l^\theta$. The final incomplete portion moves at most $3l$. Thus at least $J/5$ full crossings are required for large $J$. Their cost exceeds $t$ by choosing $J$ sufficiently large, since $(J/5)a l^\theta/t$ tends to $a\delta^\theta J^{1-\theta}/5$. This proves (5).
