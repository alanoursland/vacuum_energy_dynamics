# 3. Finite-radius zeros and the sign of $\lambda$

Although $\lambda$ first appears perturbatively at $O(x^2)$, its sign controls a sharp qualitative feature of the static exterior: whether $A_\lambda(r)$ vanishes at any finite positive radius.

For $\lambda \neq 0$, the metric function $A_\lambda(r) = (1 + \lambda r_s/r)^{-1/\lambda}$ can vanish only where its base vanishes, $1 + \lambda r_s/r = 0$, giving
$$
r_0 = -\lambda r_s.
$$
Since $r_s > 0$, this radius is positive if and only if $\lambda < 0$:
$$
\lambda < 0 \quad\Longleftrightarrow\quad A_\lambda(r)\text{ has a finite positive-radius zero.}
$$
For $\lambda > 0$, the base $1 + \lambda r_s/r$ exceeds unity for all $r > 0$, so $A_\lambda(r)$ never vanishes at finite radius. The continuous boundary member $A_0(r) = e^{-r_s/r}$ is likewise strictly positive for every finite $r > 0$.

At $\lambda = -1$, the zero sits at $r_0 = r_s$ and marks the standard Schwarzschild event horizon, where curvature invariants remain finite and regular coordinates extend smoothly across the surface. For other negative values of $\lambda$, a zero of $g_{tt}$ is *not* automatically a regular horizon. On $AB = 1$, the exact Ricci and Kretschmann scalars are
$$
R = -A'' - \frac{4}{r}A' - \frac{2(A - 1)}{r^2}, \qquad K = (A'')^2 + \frac{4(A')^2}{r^2} + \frac{4(1 - A)^2}{r^4}.
$$
Writing $p \equiv -1/\lambda > 0$ so that $A_\lambda(r) = (1 - r_0/r)^p$, the negative-$\lambda$ half-line splits into three regimes near $r \to r_0^+$:

- **$\lambda = -1$ ($p = 1$, Schwarzschild):** $R = 0$ and $K(r_s) = 12/r_s^4$; standard vacuum event horizon.
- **$\lambda < -\tfrac{1}{2},\; \lambda \neq -1$ ($0 < p < 2,\; p \neq 1$):** $A'' \propto p(p - 1)(1 - r_0/r)^{p-2}$ blows up at $r_0$, so $R$ and $K$ both diverge. The zero is a curvature singularity, not a horizon.
- **$-\tfrac{1}{2} \le \lambda < 0$ ($p \ge 2$):** Both $A'$ and $A''$ remain finite at $r_0$ (and vanish there for $p > 2$), so $R$ and $K$ stay finite at $r_0$—specifically $R(r_0) = 2/r_0^2$ and $K(r_0) = 4/r_0^4$ for $p > 2$. Because $r$ is an affine parameter for radial null geodesics on $AB = 1$, $r_0$ is reached at finite affine distance. At $\lambda = -\tfrac{1}{2}$ ($p = 2$), $A_{-1/2}(r) = (1 - GM/c^2 r)^2$ with $B = A^{-1}$ is **exact extremal Reissner–Nordström** ($Q = M$ in geometric units); Shuler's $n = -1$ exterior is therefore a standard Einstein–Maxwell solution whose $T^{\rm eff}_{\mu\nu}$ is the electrostatic Maxwell stress tensor. More generally, integer $p = n \ge 2$ (including $\lambda = -\tfrac{1}{4}$, where $A_{-1/4} = (1 - r_s/4r)^4$) gives an analytic degenerate horizon of order $n$, whereas non-integer $p > 2$ is only finitely differentiable at $r_0$, causing sufficiently high derivatives of the curvature to diverge.

Because we do not develop a full global causal classification of the non-vacuum $\lambda \neq -1$ spacetimes, we refer to $r_0 = -\lambda r_s$ simply as a finite-radius zero of $A_\lambda$ and reserve the word *horizon* for Schwarzschild. What matters for the selectors below is that the same parameter $\lambda$ governs both the leading nonlinear weak-field correction and the existence of this zero.
