# Deterministic-time component counts at exponent four

Take $\alpha=4$ and the planar model in the [README](README.md). Write $|x|$ for the maximum norm, retaining $\ell^1$ in the edge rates. Set
$$
 A=\frac1{4\log 2},\qquad H(t)=A(\log t)^2.
$$
We show that for every fixed $0<q<1$ and $\epsilon>0$,
$$
 \Pr\!\left\{ N_t(\lceil e^{q H(t)}\rceil)
       \ge \exp\big(((1-q)/2-\epsilon)H(t)\big)\right\}\longrightarrow1.
 \tag{C1}
$$
In particular multiple large components are typical at **every** fixed fraction below one in the log-size exponent. Above one the count is zero with high probability. More precisely, for $0\le q<1$ and growing cutoffs with $\log m/H(t)\to q$, the lower and upper bounds on $\log N_t(m)/H(t)$ in probability are $(1-q)/2$ and $1-q$, respectively. These follow from (C1), monotonicity and the total size estimate below. The exact count exponent and the window $\log m\sim H(t)$ are not resolved here.

## 1. Sharp logarithmic size

Use the chronological arrows in [the earlier construction](fast.md), writing $V(t)=\mathbb E|B_t|$. We prove
$$
 \log V(t)\sim H(t),\qquad
 \Pr\{Q(0,\lfloor e^{(1-\eta)H(t)/2}\rfloor)
          \subset B_t\subset Q(0,\lceil e^{(1+\eta)H(t)/2}\rceil)\}\to1
 \tag{C2}
$$
for each $0<\eta<1$. The inner inclusion holds also using only sites in the inner square.

**Upper bound.** Order the jump lengths of a path ending outside $Q(0,L)$ by size. For some $k\ge1$ it uses at least $k$ jumps of length at least $cL/k^2$, by choosing $c\sum_{k\ge1} k^{-2}<1$. Mark $k$ such arrows in chronological order. Between them use the independent time intervals and count each reachable site once. Inserting the marked arrows as in [the volume bound](fast.md#1-volume-and-a-filled-square) gives
$$
 V(t)\le (2\lfloor L\rfloor+1)^2+
 \sum_{k\ge1}\frac{(Ct k^4/L^2)^k}{k!}
 \max_{s_0+\cdots+s_k=t}\prod_{i=0}^k V(s_i).
 \tag{C3}
$$
Indeed the total rate past the cutoff at each tail is at most $C k^4/L^2$ even when the cutoff is below one. Sum over the displacements and the possible endpoint in each intervening interval, then use the simplex volume. One can restrict to $k\le C_0 t$ by adding $C e^{-t}$ for all longer paths at $t\ge1$, as in [the same bound](fast.md). We use this truncated version.

Fix $B>A$, and set $F(t)=B\log^2(e+t)+D$, concave for $t\ge0$. Compare $\log V(t)$ with $F(t)$ at a possible first contact from below. Take $L=c_0 e^{F(t)/2}$ with $c_0$ small so the square costs less than half of $e^{F(t)}$ at large $t$. By concavity, after division by $e^{F(t)}$ each summand in (C3) is at most
$$
 (C_1 t k^4)^k
 \exp\{-(k+1)[F(t)-F(t/(k+1))]\}.
 \tag{C4}
$$
For fixed $k$ the coefficient of $\log t$ in its log is $k-2B(k+1)\log(k+1)<0$, because $(k+1)\log(k+1)/k$ is increasing and $4B\log 2>1$. Uniformly for $1\le k\le C_0t$,
$$
 F(t)-F(t/(k+1))\ge c_1\log t\,\log(k+1)
$$
at large $t$. Indeed the first factor of the difference of squares is at least $\log t$, and the log of $(e+t)/(e+t/(k+1))$ is at least $\log(k+1)-\log(1+2e C_0)$ for large $t$, with the finitely many small $k$ handled by the limit. Thus (C4) is at most $t^{-k}$ for all sufficiently large $k$ in the range. The sum tends to zero independently of $D\ge0$. This rules out contact at large times. Choose $D$ to dominate strictly on the remaining compact interval by continuity. Sending $B\downarrow A$ proves the upper volume bound.

For the outer inclusion, a chronological path of at most $C_0t$ steps reaching distance $R$ needs an arrow of length at least $R/(C_0 t)$. Counting only through this arrow, without any descendants, gives
$$
 \Pr(B_t\not\subset Q(0,R))\le C e^{-t}+C t^3 R^{-2}V(t).
 \tag{C5}
$$
Take the outer radius in (C2).

**Lower bound.** Put $B'=(1-\eta)A/2$. Choose $b>2$ so close to two that $8B'\log b<1$, and let $R(s)=e^{B'\log^2 s}$. For a target in the inner square use the nested squares and disjoint bridge construction of [the filling proof](fast.md#1-volume-and-a-filled-square). At a node of time parameter $s=t b^{-j}$ with endpoint distance $n\le R(s)$, take child squares of side $r+1$ sites with
$$
 r=\min\{\lfloor n/4\rfloor,\lfloor R(s/b)\rfloor\}.
$$
Work until $s$ drops below a large constant $s_0>b$, then use direct edges. Skip coincident endpoints. The total rate of the bridge is at least $c(r+1)^4 n^{-4}\ge c' s^{-\xi}$ with $\xi=8B'\log b<1$, by the difference of squares in $\log R$. Children have parameter $s/b$ and their fresh interior edges are disjoint. A direct terminal edge has rate bounded below by a fixed positive constant.

For one target the total path time is dominated by a sum of independent exponentials with means at most $C(t b^{-j})^\xi$ at depth $j$, at most $2^j$ summands there. This follows by conditional sampling, padding with zero times. The sum of the means is $O((1+\log t)t^{\max(\xi,\log_b 2)})=o(t)$ and the largest mean is $O(t^\xi)$. Exponential Markov with parameter $c t^{-\xi}$ for small $c$ bounds the failure probability by $\exp(-c' t^{1-\xi})$, since $-\log(1-x)\le2x$ on $[0,1/2]$. Sum over the entire square. All paths used stay inside it. This proves the inner inclusion, hence the remaining mean bound in (C2).

## 2. A shield tested only on its annulus

Fix small $\eta>0$. For a window of length $s\to\infty$ put
$$
 l=\lfloor\exp((1-\eta)H(s)/2)\rfloor,\qquad
 D=\lceil\exp((1+3\eta)H(s)/2)\rceil .
$$
For a center $z$ suppose the annulus $D\le |x-z|\le 5D$ is vacant at the start. Except with probability $o(1)$ its circuit at radius $3D$ stays vacant, **even allowing every site off the annulus to be occupied from the start**. The test only needs arrows whose heads lie in the annulus. In fact start from the whole complement, so any path from there can be taken from its last departure into the annulus. The total rate into the finite annulus is finite.

Cover the circuit by $C D/l$ squares of radius $l$ centered on it. If a square is hit, the backwards arrow growth from the whole square in this window reaches the complement of the annulus. Reverse time and directions. The probability is bounded by the unrestricted forward probability to reach distance at least $D$ from the square center starting from the whole square. Now start from just the center with **an independent extra interval of length $s$ before this growth**. It fills the square with probability tending to one by (C2). The hitting probability from the whole square times this filling probability is therefore at most the single-source exit probability over time $2s$ (use radius $D/2$). This comparison divides by the filling probability, so it incurs no additive filling error per square.

By (C5) the union bound is at most
$$
 C(D/l)\big(e^{-2s}+s^3 V(2s)/D^2\big)=o(1),
$$
since $\log V(2s)\sim H(s)$ and $\log(Dl)=(1+\eta)H(s)+o(1)$. This proves the assertion. The unrestricted process was only used to bound the probability of the local test.

## 3. Many independent opportunities

Take $q<q'<1$ with $q>0$ and let $s=t^{\sqrt{q'}}$, so $H(s)=q'H(t)$ and $s=o(t)$. At time $t-s$ the reached set contains a square of radius $\lfloor\exp((1-\eta)H(t)/2)\rfloor$ with probability tending to one, by (C2) with a slightly smaller loss. Condition on this history. As in [the strip construction](islands.md), take integer heights $y$ in this square spaced by $60D+1$. For each one choose a rightmost occupied $x$ among rows within distance $20D$ of $y$ (breaking ties deterministically), and put $z=(x_1+9D,y)$. Then $Q(z,5D)$ is vacant, and $9D\le|x-z|\le20D$.

In the first third of the remaining window fill $Q(x,l)$ from $x$ using internal arrows. In the middle third require an arrow from that square to $Q(z,l)$. From its first such head fill a square of radius $l$ centered at the head in the last third. The two filling steps have probability tending to one uniformly, by (C2) with a smaller loss applied at $s/3$ (one can work within a square of radius $2l$ by using the nested construction at distance at most $l$). For clarity, use the lower-bound construction with $B'=(1-\eta/2)A/2$ and initial parameter $s/3$. Its available radius exceeds $l$, and it works inside any square containing the endpoints, with the smaller initial square of side $n+1$ sites used there. The probability for the middle arrow is at least
$$
 1-\exp(-c s l^4 D^{-4})\ge c'\exp(-8\eta H(s)).
$$
All these tests avoid heads in the guard annulus. The independent test of §2 therefore yields a component of size at least $l^2$ enclosed by a vacant circuit with probability at least $c''\exp(-8\eta H(s))$. Tests for different heights use disjoint arrow heads in their own strips. The components certified by successes are distinct.

The logarithm of the number of trials is at least
$$
 ((1-\eta)-(1+3\eta)q')H(t)/2-O(1)
$$
for $\eta$ small enough. First take $q'$ close enough to $q$, then choose $\eta$ sufficiently small that $(1-\eta)q'>q$ and this exponent after the success cost $8\eta q'H(t)$ still exceeds $((1-q)/2-\epsilon)H(t)$ by a positive multiple of $H(t)$ and is strictly positive. Conditional independence and the binomial lower-tail estimate now give (C1).
