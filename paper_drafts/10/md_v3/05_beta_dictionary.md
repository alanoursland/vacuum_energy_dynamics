# 5. Post-Newtonian identification of $\lambda$

Sections 2–4 leave $\lambda$ undetermined by static assumptions alone. Transforming the family from areal to isotropic coordinates connects $\lambda$ directly to the standard post-Newtonian parameters $\gamma$ and $\beta$, allowing solar-system observations to select $\lambda$ without invoking any energy-localization convention.

## 5.1 Transformation to isotropic coordinates

In the parametrized post-Newtonian (PPN) formalism (Will, 2014), the weak-field exterior of a static spherical body takes the isotropic form
$$
ds^2 = -\left(1 - 2U + 2\beta U^2 + O(U^3)\right)c^2 dt^2 + \left(1 + 2\gamma U + O(U^2)\right)\left(d\rho^2 + \rho^2 d\Omega^2\right),
$$
where $U \equiv GM/(c^2\rho)$ is the dimensionless Newtonian potential. Here $\gamma$ measures spatial curvature per unit mass, $\beta$ measures the leading nonlinearity in $g_{tt}$, and general relativity predicts $\gamma = \beta = 1$.

Our family is written in areal coordinates with $A(r) = 1 - x + a_2 x^2 + O(x^3)$, $B(r) = A(r)^{-1}$, $x = r_s/r$, and $a_2 = (1 + \lambda)/2$. To pass to an isotropic radius $\rho$, write $w \equiv r_s/\rho = 2U$ and expand
$$
r = \rho\left(1 + k_1 w + k_2 w^2 + O(w^3)\right).
$$
Because the angular term is $r^2 d\Omega^2$, the isotropic spatial metric must have conformal factor $\Psi^2(\rho) = r^2/\rho^2$. Matching the radial coefficient then requires
$$
B(r)\left(\frac{dr}{d\rho}\right)^2 = \frac{r^2}{\rho^2}.
$$
Using $B(r) = 1 + x + (1 - a_2)x^2 + O(x^3)$, $x = w - k_1 w^2 + O(w^3)$, and $dr/d\rho = 1 - k_2 w^2 + O(w^3)$, matching powers of $w$ through second order gives
$$
k_1 = \frac{1}{2}, \qquad k_2 = \frac{1 - 4a_2}{16}.
$$
The spatial conformal factor is therefore $r^2/\rho^2 = 1 + w + O(w^2) = 1 + 2U + O(U^2)$, independent of $a_2$. Comparing with $1 + 2\gamma U$ yields
$$
\gamma = 1
$$
for every member of the family.

For the temporal coefficient, substituting $x = w - \tfrac{1}{2}w^2 + O(w^3)$ into $A(r) = 1 - x + a_2 x^2 + O(x^3)$ gives
$$
A(\rho) = 1 - w + \left(a_2 + \frac{1}{2}\right)w^2 + O(w^3) = 1 - 2U + 4\left(a_2 + \frac{1}{2}\right)U^2 + O(U^3).
$$
Matching the $U^2$ term to $2\beta U^2$ yields $\beta = 2a_2 + 1$. Substituting $a_2 = (1 + \lambda)/2$ gives the exact 1PN dictionary:
$$
\beta = \lambda + 2 \qquad\Longleftrightarrow\qquad \lambda = \beta - 2.
$$
In particular, $\beta - 1 = \lambda + 1$. Combining this with the exact covariant identity of Sec. 2.4 gives
$$
\Box s = (\beta - 1)\,\nabla_\mu s\,\nabla^\mu s,
$$
linking the measurable 1PN departure $\beta - 1$ directly to the coefficient of the covariant quadratic gradient term in $s = \ln A$. Schwarzschild ($\lambda = -1$) gives $a_2 = 0$, $\beta = \gamma = 1$, and $\Box s = 0$; the areal exponential ($\lambda = 0$) gives $\beta = 2$; and the reciprocal member ($\lambda = +1$) gives $\beta = 3$. Extremal Reissner–Nordström ($\lambda = -\tfrac{1}{2}$, $Q = M$) provides an independent cross-check: its standard Eddington–Robertson expansion satisfies $\beta - \gamma = Q^2/(2M^2)$, giving $\beta = \tfrac{3}{2} = \lambda + 2$. This dictionary is exact at 1PN order, though two metrics matching at 1PN can still differ at 2PN and beyond (Damour and Esposito-Farèse, 1996).

## 5.2 Classical tests and Mercury's perihelion

Because every member has $A_\lambda = 1 - x + O(x^2)$ and $\gamma = 1$, leading gravitational redshift, light deflection, and Shapiro radar time delay cannot distinguish between different values of $\lambda$. (Higher-order 2PN propagation effects do carry $\lambda$-dependence; see Damour and Esposito-Farèse, 1996, for the 2PN framework.)

Perihelion precession is the classic 1PN test that sees $\beta$. In a conservative metric theory without preferred-frame or preferred-location effects, the anomalous perihelion advance relative to general relativity scales by $(2 + 2\gamma - \beta)/3$. Substituting $\gamma = 1$ and $\beta = \lambda + 2$ gives the precession factor
$$
\frac{2 + 2\gamma - \beta}{3} = \frac{2 - \lambda}{3}.
$$
Taking $43.0''/\text{century}$ for Mercury's relativistic advance yields the comparison below:

| $\lambda$ | $\beta = \lambda + 2$ | Precession factor $(2 - \lambda)/3$ | Mercury advance ($''/\text{century}$) |
|---:|---:|---:|---:|
| $-1$ | $1$ | $1$ | $43.0$ |
| $-1/2$ | $3/2$ | $5/6$ | $35.8$ |
| $-1/4$ | $7/4$ | $3/4$ | $32.3$ |
| $0$ | $2$ | $2/3$ | $28.7$ |
| $+1/4$ | $9/4$ | $7/12$ | $25.1$ |
| $+1/2$ | $5/2$ | $1/2$ | $21.5$ |
| $+1$ | $3$ | $1/3$ | $14.3$ |

Every listed non-Schwarzschild member fails Mercury's precession. In particular, the entire static-accounting interval $\lambda \in [-\tfrac{1}{4}, \tfrac{1}{4}]$ of Sec. 4 maps to $\beta \in [\tfrac{7}{4}, \tfrac{9}{4}]$, predicting only $25''$–$32''/\text{century}$. Shuler's (2018) non-Schwarzschild metrics ($\lambda = \pm\tfrac{1}{2}$, giving $\beta = \tfrac{3}{2}, \tfrac{5}{2}$) are likewise ruled out by 1PN orbital data, not merely by strong-field tests.

## 5.3 Modern solar-system bounds and the zero threshold $\beta < 2$

Because $\lambda + 1 = \beta - 1$, solar-system measurements of $\beta$ constrain $\lambda$ directly. Lunar laser ranging combined with the Cassini $\gamma$ bound (Bertotti, Iess, and Tortora, 2003) gives $\beta - 1 = (1.2 \pm 1.1) \times 10^{-4}$ (Williams, Turyshev, and Boggs, 2004). Independently, the INPOP20a planetary ephemeris reports a conservative acceptance bound $|\beta - 1| \lesssim 7.2 \times 10^{-5}$ (Fienga et al., 2022). Two caveats apply: the LLR constraint relies on the restricted Nordtvedt relation $\eta_N = 4\beta - \gamma - 3$ (which our one-body exterior does not by itself derive), whereas INPOP20a avoids that assumption via orbital dynamics but quotes an acceptance bound rather than a formal Gaussian error bar. Used strictly at order-of-magnitude precision, these bounds give
$$
|\lambda + 1| \lesssim 10^{-4},
$$
selecting Schwarzschild ($\lambda \simeq -1$) cleanly and without choosing a matter–field energy split.

Combining $\lambda = \beta - 2$ with Sec. 3's zero condition $\lambda < 0$ translates the existence of a finite-radius zero into
$$
\beta < 2, \qquad r_0 = (2 - \beta)r_s.
$$
The observed value $\beta \simeq 1$ sits far below the threshold $\beta = 2$. Provided the constant-$\lambda$ closure (I4) is trusted down to strong fields, the same weak-field measurement that selects Schwarzschild also implies a finite-radius zero near $r_s$. This echoes Kassner (2015), where enlarged static assumptions left one nonlinear coefficient to be fixed by Mercury's perihelion—here identified explicitly with $\lambda = \beta - 2$ inside a complete continuous family.

![Figure 2](../md_v2/figure_2_beta_dictionary.png)

*Figure 2. The exact 1PN dictionary $\beta = \lambda + 2$. The shaded strip shows the Sec. 4 static-accounting interval $\lambda \in [-1/4, 1/4]$, and the marked points show Shuler's non-Schwarzschild members ($\lambda = \pm 1/2$). All sit far from the observationally selected Schwarzschild point $\lambda = -1$ ($\beta = 1$). The inset illustrates the order-of-magnitude bound $|\beta - 1| \lesssim 10^{-4}$ from Williams, Turyshev, and Boggs (2004). Source: `src_fig/figure_2_beta_dictionary.py`.*
