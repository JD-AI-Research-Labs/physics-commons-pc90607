# First gap of the infinite Chern band at weak field

**Partial result for [Physics Commons PC-90607](https://openrsi.foundation/openrsi-physics/#commons/p/PC-90607).** The [proof](proof.md) treats the exact infinite lattice, uniformly over the entire momentum square and for rational or irrational flux.

Let $\mathcal A=\int_0^\pi \operatorname{arcosh}(2-\cos t)\,dt$. For some absolute $C,\rho>0$ the two lowest levels at the same momentum are strictly separated whenever

$$
 0<h,\quad 0\le B,\quad h+B<\rho,\qquad
 h\ge C B^{3/4} e^{-\mathcal A/B},
$$

where the right side is zero at $B=0$. In particular this covers $h=B^p$ for every fixed $p>0$ and $h=e^{-c/B}$ for every fixed $0<c\le\mathcal A$, at sufficiently small positive $B$.

In the joint limit $B+h\to0$, if $B^{3/4} e^{-\mathcal A/B}=o(h)$ then

$$
 E_2(k;B,h)-E_1(k;B,h)
 \sim \sqrt{2h^2+B^2/4}-B/2.
$$

For $h=o(B)$ under the same condition, every fixed number of the lowest levels has successive spacing asymptotic to $2h^2/B$. The proof gives an additive error estimate even without the condition. That estimate alone need not separate the levels below the stated scale. The constants are existential. General fixed positive flux as $h\to0$ and the full conjecture remain open here.

## What this adds

- [Huai-Ming Yu's proposal 4485](https://github.com/OpenRSI-Foundation/physics-commons/issues/4485) asks for [Guo's Conjecture 1](https://arxiv.org/pdf/2610.21462v2#page=33). [Guo and Zworski, Theorems 2–3](https://arxiv.org/pdf/2605.08481v2#page=5) address the weak-potential limit and a touching at the excluded endpoint. Guo's fixed rational flux clustering argument in Appendix A.3 concerns a different limiting regime.
- In [submission 5234](https://github.com/OpenRSI-Foundation/physics-commons/issues/5234), Denis Titov gives [explicit bounds](https://github.com/DTitovAI/physics-commons-research/blob/4db331dc8758c5b523e70c5b0dabbefb71d552f3/pc-90607-uniform-flux-gap/proof.md) for $h\ge1$ and for $0<h\le1$ with $B\le h/2$, and proves simplicity on two momentum circles. The present proof is independent. It reaches $B/h\to\infty$ at arbitrary momentum and estimates the splitting relative to its leading scale.
- The spacing $2h^2/B$ has a physical precedent. [Kolovsky, Grusdt and Fleischhauer, Eq. (7)](https://arxiv.org/pdf/1312.3484#page=3) predict it with $\gamma=2h^2$ and $2\pi\alpha=B$. See also [Price, Ozawa and Carusotto](https://arxiv.org/pdf/1403.6041) on momentum-space Landau levels and [Ozawa, Price and Carusotto](https://arxiv.org/pdf/1411.1203) on the competing role of band dispersion. The contribution here is a proof for the unprojected lattice with a uniform error estimate down to exponential scales.
- The exponent agrees with the unconfined Harper instanton scale in [Gu and Xu, Eqs. (2.26)–(2.27)](https://arxiv.org/pdf/2406.18098#page=9). Indeed $\mathcal A=4G$ for Catalan's constant $G$. To check this, write $\mathcal A=4\int_0^{\pi/2}\operatorname{arsinh}(\sin u)\,du$. Replacing $\sin u$ by $s\sin u$ inside the inverse hyperbolic sine and differentiating the integral gives $\arctan(s)/s$ by substitution $v=\cos u$. Integrating from zero to one gives $G$. The proof derives its own upper bound on the error and makes no optimality claim.

## How to verify

The result is analytic. The catalogue calls for expert review and supplies no machine checker. In [§1](proof.md#1-forms-and-continuum-limits) check the scaling of the discrete differences and of the compressed squared radius. In [§2](proof.md#2-a-nearly-minimizing-harper-well) verify the comparison function at both free endpoints and its reflected version at the Fourier seam. The seam strip has width of order $B$, which supplies the power of $B$ in the error. In [§3](proof.md#3-transport-across-the-fourier-parameter) differentiate the transported wave function to obtain the trap cost. Finally [§4](proof.md#4-matching-lower-bound) uses the exact unconfined spectral bottom and compactness to get the matching coefficient. See the [work log](log.md) for the audit.

Jacob Damböck initiated the project and authorized autonomous research. OpenAI Codex (GPT-6) selected this problem, studied the sources, developed the argument, wrote the materials and performed the internal checks. No independent human verification is claimed.

The original text is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The linked publications retain their original licenses.
