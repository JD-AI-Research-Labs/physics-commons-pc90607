# A uniform weak-field gap down to exponentially weak confinement

Consider [Guo's Conjecture 1](https://arxiv.org/pdf/2610.21462v2#page=33) in the normalization of [PC-90607](https://openrsi.foundation/openrsi-physics/#commons/p/PC-90607). Put

$$
 \mathcal A=\int_0^\pi \operatorname{arcosh}(2-\cos t)\,dt .
$$

Define

$$
 \Delta=\sqrt{2h^2+B^2/4}-B/2,\qquad
 \mathcal E(B)=\sqrt B\,e^{-2\mathcal A/B},\qquad \mathcal E(0)=0 .
$$

**Theorem.** As $h+B\to0$, uniformly for $k\in[0,1)^2$, $B\ge0$, $h>0$,

$$
 E_2(k;B,h)-E_1(k;B,h)
 =\Delta+o(\Delta)+O(\mathcal E(B)).
 \tag{1}
$$

In particular there are absolute constants $C,\rho>0$ such that the direct gap is strictly positive whenever $h+B<\rho$ and $h\ge C B^{3/4} e^{-\mathcal A/B}$, taking the right side to be zero at $B=0$. The gap is asymptotic to $\Delta$ if $B^{3/4}e^{-\mathcal A/B}=o(h)$. There is no rationality hypothesis.

The delicate case is $h/B\to0$. We prove for each fixed $j\ge1$ in this case

$$
 E_j(k;B,h)+2=\lambda(B)+(2j+o(1))h^2/B+O_j(\mathcal E(B)) ,
 \tag{2}
$$

where $\lambda(B)$ is the infimum of the spectrum of the unconfined hopping operator shifted up by two. Keeping this scalar intact avoids needing an expansion of the unconfined energy to the scale of the splitting.

## 1. Forms and continuum limits

Conjugate by $(-1)^{m+n}$ and shift up by two. On the lattice the form is

$$
 \begin{aligned}
 K_B[u]&=\tfrac12\sum_{m,n}
 \big(|u_{m+1,n}-e^{iBn}u_{m,n}|^2+|u_{m,n+1}-u_{m,n}|^2\big),\\
 Q[u]&=K_B[u]+h^2\sum_{m,n}|(m,n)-k|^2|u_{m,n}|^2 .
 \end{aligned}
$$

This is the form of the specified operator with its confining diagonal and bounded hopping. Its form domain requires just the finite second moment. We use min-max for $Q$ and write $\lambda(B)=\inf_{\|u\|=1}K_B[u]$.

Here is a compactness observation used at two different scales. Let $\epsilon\to0$, $B/\epsilon^2\to b\ge0$, and identify $u$ isometrically with the function taking value $u_{m,n}/\epsilon$ on $\epsilon((m,n)+[0,1)^2)$. Under the bounds

$$
 \|u\|\le C,\qquad K_B[u]\le C\epsilon^2,\qquad
 \epsilon^2\sum |(m,n)-k|^2|u_{m,n}|^2\le C
 \tag{3}
$$

these functions are precompact in $L^2(\mathbb R^2)$. At a strong limit $f$, the lower limits of the kinetic and moment expressions, scaled as in (3), satisfy

$$
 \liminf K_B[u]/\epsilon^2\ge
 L_b[f]:=\tfrac12\big(\|(D_1-b x_2)f\|^2+\|D_2 f\|^2\big),
 \qquad
 \liminf \epsilon^2\sum |(m,n)-k|^2|u_{m,n}|^2\ge \||x|f\|^2
 \tag{4}
$$

with $D_i=-i\partial_i$. Indeed the moment bound gives tightness. Ordinary first differences divided by $\epsilon$ are bounded in norm, since the phase correction is at most $B|n|/\epsilon$ after division. Integer mesh translations are controlled by telescoping. For an axial translation by $t\in[0,\epsilon]$ the squared difference norm equals $t/\epsilon$ times that for one mesh step. The translation compactness criterion gives the assertion. Testing the scaled differences against smooth compactly supported functions identifies the weak limits by summation by parts, with $(e^{iBn}-1)/\epsilon\to ib x_2$ locally uniformly on the cells. This gives (4), first restricting the moment to bounded sets. Conversely sampling any fixed smooth compactly supported $f$ with values $\epsilon f(\epsilon(m,n))$ gives convergence of norms and both forms by Riemann sums. All statements allow varying $k$ in the given square.

For clarity recall the continuum spectrum with an added term $\alpha^2 |x|^2$. A gauge change to vector potential $(b x_2/2,-b x_1/2)$ gives the planar oscillator of frequency $\omega=\sqrt{2\alpha^2+b^2/4}$ plus $b(x_1D_2-x_2D_1)/2$. For $\omega>0$ the levels are

$$
 \omega+(\omega+b/2)n_++(\omega-b/2)n_-,\qquad n_\pm=0,1,\ldots .
 \tag{5}
$$

Indeed the two linear combinations $a_1^*\pm i a_2^*$ of the usual oscillator creation operators each raise oscillator energy by $\omega$ and change angular momentum by $\pm1$. Their products applied to the Gaussian span the Hermite basis at each total degree by invertibility of the linear change. The eigenfunctions are Schwartz functions and give a complete orthogonal basis after normalization. For $b=1,\alpha=0$, the minimum is $1/2$ and the minimizing subspace has basis proportional in this gauge to

$$
 (x_1-i x_2)^l e^{-|x|^2/4},\qquad l\ge0.
$$

On this subspace the moment form $\||x|f\|^2$ has eigenvalues $2(l+1)$ by angular orthogonality and radial integration. The form identity for infinite expansions follows by angular Parseval and nonnegative integration.

If $h/(h+B)$ tends to a positive $\alpha$, set $\epsilon^2=h+B$ and $b=1-\alpha$. The first two levels of $Q/\epsilon^2$ converge to the first two levels in (5). For the upper bounds, cut off the first two smooth continuum eigenfunctions at large radius and use the sampling assertion on their span, then remove the cutoff. For the lower bounds take the first one or two orthonormal lattice eigenvectors. They satisfy (3) by the upper bounds and $h/\epsilon^2\to\alpha>0$. Along a subsequence realizing the lower limit, apply (4) to every fixed linear combination of their orthonormal limits and use min-max. The continuum gap $\omega-b/2$ is positive, proving (1) along these sequences.

## 2. A nearly minimizing Harper well

It remains to consider $B\to0$ and $h/B\to0$. We first construct trials for $K_B$ alone. Use Fourier series with exponent $+i(mx+n\theta)$, so multiplication by the site indices corresponds to $D_x,D_\theta$. With only $m$ transformed, the kinetic operator at $x$ is

$$
 (H_x v)_n=(1+V(x+Bn))v_n-\tfrac12(v_{n-1}+v_{n+1}),
 \qquad V(t)=1-\cos t .
$$

Partition $\mathbb Z$ into the consecutive wells where $x+Bn$ belongs to $[-\pi,\pi)+2\pi l$. Drop the nonnegative difference energies between wells. Let $a(B)$ be the infimum over $x$ and wells of the first eigenvalue of these finite free-end restrictions. Then $a(B)\le\lambda(B)$ and

$$
 a(B)\le B/2+O(B^{3/2}).
 \tag{6}
$$

For (6) take $x=0$ and sample the normalized ground Gaussian $\psi$ of $(-\partial_y^2+y^2)/2$ on the $\sqrt B$ mesh in the central well, with values $B^{1/4}\psi(n\sqrt B)$. By Cauchy–Schwarz on each mesh interval the difference energy is at most $B\|\psi'\|^2/2$. Use $V(Bn)\le B(n\sqrt B)^2/2$. The mass and the rescaled second moment differ from their Gaussian integrals by $O(\sqrt B)$ by the integrable first derivatives of the integrands and the negligible Gaussian tails.

Choose a well with first eigenvalue $a\le a(B)+\mathcal E(B)$, translating indices and reducing the phase to write the well as $-\pi\le x_0+Bn<\pi$ with $|x_0|\le B/2$. Let $v$ be a real normalized ground vector extended by zero. Write $g(\theta)$ for its Fourier series, using normalized circle measure. In this representation $H_x$ is

$$
 (T_x g)(\theta)=(1+V(\theta))g(\theta)
 -\tfrac12\big(e^{ix}g(\theta+B)+e^{-ix}g(\theta-B)\big).
$$

### Decay at both ends of a well

Set $S(t)=\int_0^t\operatorname{arcosh}(1+V(u))\,du$ on $[0,2\pi]$. Its derivative is the smooth function $2\operatorname{arsinh}(\sin(t/2))$ there. Thus $S(\pi)=\mathcal A$. We will show
$$
 \max_{\text{end sites}}|v_n|=O(B^{1/4} e^{-\mathcal A/B}),\qquad
 \sup_{\pi-3B\le|\theta|\le\pi}|g(\theta)|=O(B^{-1/4} e^{-\mathcal A/B}).
 \tag{7}
$$
In addition both functions are exponentially small outside any fixed neighbourhood of the respective potential minima $x_0+Bn=0$ and $\theta=0$.

First $\|v\|_\infty=O(B^{1/4})$. The smallest squared entry is $O(B)$ by normalization and the well size. The sum of absolute differences of adjacent squared entries inside the well is $O(\sqrt B)$ by Cauchy–Schwarz and (6). Also $\sum n^2 |v_n|^2=O(B^{-1})$ since $t^2\le C V(t)$ on this well. Hence $\|g\|_\infty\le\sum |v_n|=O(B^{-1/4})$ by Cauchy–Schwarz with weights $1+Bn^2$.

For a positive constant $M$ use the functions
$$
 f(t)=e^{-S(t)/B+Mt},\qquad
 \mathcal D w(t)=(1+V(t)-a)w(t)-\tfrac12(w(t+B)+w(t-B)).
$$
Uniform Taylor expansion for $B\le t\le 2\pi-B$ gives
$$
 \frac{\mathcal D f(t)}{f(t)}
 = B\left[\tfrac12 S''(t)\cosh S'(t)+M\sinh S'(t)\right]-a+O(B^2).
 \tag{8}
$$
Indeed the two ratios $f(t\pm B)/f(t)$ are $e^{\mp S'}(1+B(\pm M-S''/2)+O(B^2))$ and $\cosh S'=1+V$. Choose $M$ so the bracket is at least $1/2+t$ on $[0,3\pi/2]$. This is possible since the first summand is $1/2+O(t^2)$ at zero, $\sinh S'\sim t$ there and is positive elsewhere on this interval. By (6), for a sufficiently large fixed $R$, we have $\mathcal D f(t)\ge Bt f(t)/2$ on $[R\sqrt B,3\pi/2]$ for small $B$.

Write $W_L(t)=f(t)+L f(2\pi-t)$ for fixed $L>0$. Then $\mathcal D W_L\ge0$ on $[R\sqrt B,\pi]$. On $[\pi/2,\pi]$ both terms are supersolutions, and below $\pi/2$ the reflected term is exponentially smaller than the first, with bounded ratio of its own difference operator to its value by (8). At a free end $t\in[\pi-B,\pi]$ we want $W_L(t+B)\ge W_L(t)$, so replacing the missing neighbour by the current value preserves the supersolution. This holds for fixed sufficiently large $L$. In fact $f(t)/f(2\pi-t)$ is bounded there, and $f(2\pi-t-B)/f(2\pi-t)$ tends uniformly to $e^{S'(\pi)}>1$.

Apply this on both sides with $t=|x_0+Bn|$. The modulus of the ground vector is a subsolution by the triangle inequality. On $0\le t\le R\sqrt B$ the barrier $W_L$ is bounded below by a positive constant since $S(t)=O(t^2)$. Thus $|v_n|\le C B^{1/4}W_L(t)$ throughout the well. A positive maximum of the difference outside this inner region would contradict $V(t)>a$ there, increasing $R$ if needed. This proves the first assertion of (7).

Restoring the two missing edges after zero extension gives
$$
 \|(H_{x_0}-a)v\|=O(\sqrt{\mathcal E(B)}),\qquad
 \langle v,H_{x_0}v\rangle=a+O(\mathcal E(B)).
 \tag{9}
$$
Indeed the residual is supported at the ends and the nearest outside sites, and the extra energy is half the sum of the two squared endpoint values.

For the Fourier equation the residual $(T_{x_0}-a)g$ is even bounded in supremum norm by $C\sqrt{\mathcal E(B)}$ by the four-site support. Thus $\mathcal D|g|\le C\sqrt{\mathcal E(B)}$ by the triangle inequality, now with circle jumps. Take $t=|\theta|\le\pi$ and $L=1$, so $W_1$ reflects exactly across the seam. To handle the residual use additionally $U(t)=1/V(t)$. On $R\sqrt B\le t\le\pi$,
$$
 \mathcal D U(t)=1-a/V(t)+O(B^2/t^4)\ge 1/2
$$
for large fixed $R$, since $V(t)\ge c_0t^2$ there and $U''(t)=O(t^{-4})$ up to and slightly past $\pi$. The same maximum argument on the circle gives
$$
 |g(\theta)|\le C_1 B^{-1/4} W_1(t)+ C_2\sqrt{\mathcal E(B)}\,U(t)
 \qquad(R\sqrt B\le t\le\pi).
$$
The adjacent inner strip is covered by the first term alone using the global supremum bound, so $U$ is never needed near its singularity. As $S(t)=\mathcal A+O(B)$ within $3B$ of $\pi$, this proves the second assertion of (7). The same barriers give the stated exponential decay on every fixed complementary region.

## 3. Transport across the Fourier parameter

Multiply $g$ by a smooth real even cutoff between zero and one, equal to one for $|\theta|\le \pi-3B$ and zero for $|\theta|\ge\pi-2B$, with derivative $O(1/B)$. Normalize the result, calling it $G$. By (7) the change in norm distance is $O(\sqrt{\mathcal E(B)})$, using the width $O(B)$ of the strip. The Rayleigh quotient changes by $O(\mathcal E(B))$ by expanding the form of $T_{x_0}-a$ around $g$ and using (9) and boundedness. For each $x$ put

$$
 G_x(\theta)=e^{-i(x-x_0)\theta/B}G(\theta).
$$

For small $B$ a jump crossing the seam contributes zero to the hopping product. On all other jumps the multiplier converts the phase $e^{ix}$ to $e^{ix_0}$ exactly. Hence uniformly in $x$,

$$
 \langle G_x,T_xG_x\rangle=\langle G,T_{x_0}G\rangle
 \le\lambda(B)+O(\mathcal E(B)).
 \tag{10}
$$

We also need the moment bound

$$
 \|\theta G\|^2+\|(x_0+B D_\theta)G\|^2\le B+o(B).
 \tag{11}
$$

For $g$ the sum of the two potential expectations $\langle V(\theta)\rangle_g+\langle V(x_0+Bn)\rangle_v$ equals the energy in (9). In both variables $t^2\le (2+o_\rho(1))V(t)$ on $|t|\le\rho$ as $\rho\downarrow0$, and the complementary contribution is exponentially small for each fixed $\rho$ by (7), since both variables lie in $[-\pi,\pi]$. Apply (6) and let $\rho\downarrow0$ after taking the upper limit. The cutoff cannot increase either squared norm before normalization, apart from the derivative of the cutoff multiplied by $B$, which contributes exponentially little by (7). This proves (11).

Take a smooth envelope $F(x)$ supported away from the seam in $x$ and use the trial function $F(x)G_x(\theta)$ on the two-torus. Since $v$ is real, $|G|^2$ is even. Set

$$
 z=x_0+B\langle G,D_\theta G\rangle-Bk_2=O(\sqrt B)
$$

by (11). The confining moment on the trial function equals

$$
 \begin{aligned}
 &\|(D_x-k_1)F\|^2+B^{-2}\|(x-z)F\|^2\\
 &\qquad+\|F\|^2\left(B^{-2}\|\theta G\|^2+
 \|(D_\theta-\langle G,D_\theta G\rangle)G\|^2\right).
 \end{aligned}
 \tag{12}
$$

This follows by differentiation, using $\langle\theta\rangle_G=0$ in the first derivative and centering the second. The parentheses are at most $(1+o(1))/B$ by (11), since centering minimizes the square.

Use the first $j$ Hermite functions of $-\partial_y^2+y^2$ at $y=(x-z)/\sqrt B$, multiplied by $e^{ik_1x}$ and a fixed smooth cutoff equal to one near zero and supported inside $(-\pi,\pi)$. On their span the first line of (12) is bounded by $(2j-1+o(1))\|F\|^2/B$, by scaling and the Gaussian tails. The map $F\mapsto F G_x$ is isometric. Equations (10)–(12) give the upper bound in (2).

## 4. Matching lower bound

If $\mathcal E(B)>h^2/B$, the lower bound in (2) already follows from $Q\ge\lambda(B)$ with an error at most $2j\mathcal E(B)$. For the other case, fix a sequence with $\mathcal E(B)\le h^2/B$. For any unit vector in the span of the first $j$ lattice eigenvectors the upper bound and $K_B\ge\lambda(B)$ imply

$$
 B\sum |(m,n)-k|^2|u_{m,n}|^2\le 2j+o(1)+O_j(B\mathcal E(B)/h^2)=O_j(1).
$$

Moreover $K_B[u]\le B/2+o(B)$ by (6), (9), (10) and $h=o(B)$, since the transported trials also bound $\lambda(B)$ from above by $a+O(\mathcal E(B))$. Thus (3) holds with $\epsilon=\sqrt B$. Extract strong limits of the first $j$ orthonormal eigenvectors along any subsequence realizing the lower limit of

$$
 \frac B{h^2}(E_j+2-\lambda(B)).
$$

The limits remain orthonormal. By (4) and (5) they lie in the lowest Landau level at $b=1$. In their span take a unit vector of moment at least $2j$, possible by the compressed moment spectrum in §1. Apply (4) to the same linear combination of the discrete eigenvectors. The displayed lower limit is at least this moment by $K_B\ge\lambda(B)$. This proves (2).

Subtracting (2) at $j=1,2$ gives $(2+o(1))h^2/B+O(\mathcal E(B))$, which implies (1) when $h/B\to0$. The constant in front of $\mathcal E(B)$ can be fixed from the estimates in this case. If (1) failed after allowing that fixed absolute error, pass to a violating sequence on which $h/(h+B)$ converges. Both possible cases have now been excluded. Finally when $h/B\to0$ we have $\Delta\sim2h^2/B$, so a sufficiently large constant in $h\ge C B^{3/4}e^{-\mathcal A/B}$ makes the absolute error smaller than half the leading term. In the other case it is negligible. This proves the gap assertions.
