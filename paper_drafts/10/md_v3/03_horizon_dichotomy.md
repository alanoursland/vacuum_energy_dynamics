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

At $\lambda = -1$, the zero sits at $r_0 = r_s$ and marks the standard Schwarzschild event horizon, where curvature invariants remain finite and regular coordinates extend smoothly across the surface. For other negative values of $\lambda$, a zero of $g_{tt}$ is *not* automatically a horizon. In fact, on $AB = 1$ the exact Ricci scalar is
$$
R = -A'' - \frac{4}{r}A' - \frac{2(A - 1)}{r^2}.
$$
Writing $p \equiv -1/\lambda > 0$ so that $A_\lambda(r) = (1 - r_0/r)^p$, the second derivative scales near $r \to r_0^+$ as $A'' \propto p(p - 1)(1 - r_0/r)^{p-2}$. For $p = 1$ ($\lambda = -1$), the singular factor vanishes and $R = 0$. For $0 < p < 2$ with $p \neq 1$ (that is, $\lambda < -\tfrac{1}{2}, \lambda \neq -1$), $R$ diverges at $r_0$, showing that the zero is a curvature singularity rather than a regular horizon. (At $p = 2$, or $\lambda = -\tfrac{1}{2}$, $A = (1 - r_0/r)^2$ has the double-root structure of an extremal Reissner–Nordström horizon, though sourced by $T^{\rm eff}_{\mu\nu} \neq 0$.)

Because we do not undertake a full causal classification of the non-vacuum $\lambda \neq -1$ exteriors, we refer to $r_0 = -\lambda r_s$ simply as a finite-radius zero of $A_\lambda$ and reserve the word *horizon* for Schwarzschild. What matters for the selectors below is that the same parameter $\lambda$ governs both the leading nonlinear weak-field correction and the existence of this zero.
