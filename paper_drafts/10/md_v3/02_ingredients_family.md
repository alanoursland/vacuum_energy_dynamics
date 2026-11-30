# 2. Assumptions and the complete metric family

We consider a static, spherically symmetric exterior written in areal coordinates,
$$
ds^2 = -A(r)\,c^2 dt^2 + B(r)\,dr^2 + r^2 d\Omega^2, \qquad d\Omega^2 = d\theta^2 + \sin^2\theta\,d\phi^2,
$$
where spheres of constant $r$ have area $4\pi r^2$. We restrict initially to the connected static branch $A(r) > 0$ and impose asymptotic flatness: $A(r) \to 1$ and $B(r) \to 1$ as $r \to \infty$.

## 2.1 The four assumptions

We abstract three recurring ingredients from static energy-accounting derivations, together with one closure condition:

- **(I1) Newtonian weak-field limit.** Far from the source, clocks and slow orbits must reproduce the Newtonian potential $\Phi(r) = -GM/r$. Defining $r_s \equiv 2GM/c^2$ and $x \equiv r_s/r$, the time component satisfies
  $$
  A(r) = 1 + \frac{2\Phi}{c^2} + O\!\left(\frac{\Phi^2}{c^4}\right) = 1 - x + O(x^2).
  $$
  This fixes the mass scale $r_s$ and the leading $1/r$ term, leaving all $O(x^2)$ terms open.

- **(I2) Areal-coordinate flux law.** There exists a monotonic function $V(A)$ satisfying an exact source-free Gauss law in the areal radial operator,
  $$
  \Delta V \equiv \frac{1}{r^2}\frac{d}{dr}\!\left(r^2 \frac{dV}{dr}\right) = 0,
  $$
  so $4\pi r^2 V'(r)$ is constant and $V(r) = V_\infty - K/r$. Here $\Delta$ is the flat radial flux operator in areal $r$, not the spacetime d'Alembertian and not the curved-space Laplace–Beltrami operator. Because it is coordinate-dependent, (I2) is a postulate of the heuristic construction rather than a covariant field equation. Crucially, (I2) fixes $V(r)$ as a function of $r$ without specifying *which* function of $A$ plays the role of $V$. Choosing $V = A$, $V = \ln A$, or $V = 1/A$ produces three different nonlinear metrics that all agree at Newtonian order.

- **(I3) Reciprocal metric condition.** We impose $A(r)B(r) = 1$ (equivalently $g_{tt}g_{rr} = -1$), so $B = A^{-1}$. Physically, clock slowing $d\tau = \sqrt{A}\,dt$ is paired with inverse radial stretching $d\ell = dr/\sqrt{A}$. This relation does not follow from static spherical symmetry alone; Kassner (2015) discusses its role in heuristic derivations, and Jacobson (2007) characterizes the stress-energy condition ($T^t{}_t = T^r{}_r$) under which it holds in general relativity. Here (I3) reduces the two unknown functions to one, without fixing the nonlinear profile of $A(r)$.

- **(I4) Constant nonlinear coefficient.** Conditions (I1)–(I3) still allow an arbitrary monotonic function $V(A)$. To obtain a definite class, we rewrite the flux law in the logarithmic variable $s \equiv \ln A$ and require the coefficient of the resulting $(s')^2$ term to be a constant $\lambda$, rather than a function of field strength. Zero nonlinearity ($\lambda = 0$) is explicitly permitted.

## 2.2 Equivalence of (I4) and clock-rescaling invariance

Setting $s(r) \equiv \ln A(r)$ gives $A = e^s$ and $B = e^{-s}$, with weak-field behavior $s = 2\Phi/c^2 + O(x^2) = -x + O(x^2)$.

Imposing (I4) in $s = \ln A$ is not an arbitrary closure choice; it is equivalent to a symmetry of the flux law. Under a passive constant rescaling of the time coordinate, $t_{\rm new} = \alpha t_{\rm old}$ ($\alpha > 0$), the metric coefficient rescales as $A_{\rm new} = \alpha^{-2} A_{\rm old}$. Require the flux law (I2) to be covariant under this rescaling: whenever $V(A(r))$ is harmonic ($\Delta V = 0$), $V(\alpha^{-2} A(r))$ must be harmonic too. Writing $V(\alpha^{-2} A) = \psi_\alpha(V(A))$, the chain rule gives $\Delta \psi_\alpha(V) = \psi_\alpha''(V)(V')^2$, which vanishes for all nonconstant harmonic $V$ if and only if $\psi_\alpha$ is affine:
$$
V(\alpha^{-2} A) = \mu(\alpha)\,V(A) + \nu(\alpha) \qquad (\alpha > 0).
$$
In terms of $F(s) \equiv V(e^s)$ and $\sigma \equiv -2\ln\alpha$, this reads $F(s + \sigma) = \tilde\mu(\sigma)\,F(s) + \tilde\nu(\sigma)$ for all real $s$ and $\sigma$, where $\tilde\mu(\sigma) \equiv \mu(e^{-\sigma/2})$ and $\tilde\nu(\sigma) \equiv \nu(e^{-\sigma/2})$. Differentiating twice in $s$ eliminates $\tilde\mu$ and $\tilde\nu$, yielding $F''(s+\sigma)/F'(s+\sigma) = F''(s)/F'(s)$ identically. Thus $-F''(s)/F'(s) = \lambda$ must be constant—which is precisely (I4). Conversely, for every constant $\lambda$, the resulting variable $V$ (affine in $A^{-\lambda}$ or $\ln A$) transforms affinely under $A \to \alpha^{-2} A$, preserving $\Delta V = 0$. Assumption (I4) is therefore equivalent to invariance of the flux law under constant rescalings of time.

## 2.3 Closure and classification theorem

Write the monotonic potential variable as $V = F(s)$ with $F'(s) \neq 0$. Expanding $\Delta V = V'' + (2/r)V'$ by the chain rule gives
$$
\Delta V = F'(s)\,\Delta s + F''(s)\,(s')^2.
$$
Setting $\Delta V = 0$ and dividing by $F'(s)$ yields $\Delta s = -[F''(s)/F'(s)]\,(s')^2$. Assumption (I4) sets the ratio equal to a constant $\lambda$:
$$
-\frac{F''(s)}{F'(s)} = \lambda \quad\Longrightarrow\quad \Delta s = \lambda\,(s')^2.
$$
At this stage, $\lambda$ is purely a closure constant recording which variable $V = F(s)$ obeys the exact flux law. Interpreting $(s')^2$ as a field energy density requires the separate accounting assumptions tested in Sec. 4.

Solving $F'' = -\lambda F'$ for $\lambda \neq 0$ gives $F(s) = C_0 + C_1 e^{-\lambda s} = C_0 + C_1 A^{-\lambda}$. Since $C_0$ and $C_1 \neq 0$ are trivial shift and normalization constants, the essential harmonic variable is $A^{-\lambda}$. Imposing $\Delta(A^{-\lambda}) = 0$ gives $A^{-\lambda} = c_0 + c_1/r$. Asymptotic flatness ($A \to 1$) fixes $c_0 = 1$, and matching the Newtonian expansion $A^{-\lambda} = (1 - x + O(x^2))^{-\lambda} = 1 + \lambda x + O(x^2)$ fixes $c_1 = \lambda r_s$. Solving for $A$ yields
$$
A_\lambda(r) = \left(1 + \lambda\frac{r_s}{r}\right)^{-1/\lambda}, \qquad B_\lambda(r) = A_\lambda(r)^{-1}.
$$
For $\lambda = 0$, the ODE $F'' = 0$ gives $V \propto \ln A$, so $\Delta s = 0$ and the boundary conditions yield $s = -r_s/r$, or $A_0(r) = e^{-r_s/r}$. Taking the limit $\lambda \to 0$ in $\ln A_\lambda = -\lambda^{-1}\ln(1 + \lambda x)$ reproduces $A_0(r)$ smoothly.

> **Classification theorem.** On a connected, static, spherically symmetric, asymptotically flat exterior ($A > 0$) in areal coordinates, assumptions (I1)–(I4) hold if and only if $\Delta s = \lambda(s')^2$ for some constant $\lambda$ and the metric is $A_\lambda(r) = (1 + \lambda r_s/r)^{-1/\lambda}$ with $B_\lambda = A_\lambda^{-1}$ (taking $A_0 = e^{-r_s/r}$ by continuity). The family is complete relative to (I1)–(I4), and those assumptions leave $\lambda$ undetermined.

## 2.4 Relation to Birkhoff's theorem and the vacuum Einstein equations

Birkhoff's theorem states that static, spherically symmetric vacuum solutions of Einstein's equations are uniquely Schwarzschild. The family $A_\lambda$ does not conflict with Birkhoff because (I2) replaces $G_{\mu\nu} = 0$ with a weaker flux postulate. For $\lambda \neq -1$, computing the Einstein tensor of $(A_\lambda, A_\lambda^{-1})$ yields a nonzero effective exterior stress-energy $T^{\rm eff}_{\mu\nu} = (c^4/8\pi G)G_{\mu\nu}[A_\lambda]$.

It is illuminating to see why $\lambda = -1$ alone hits vacuum general relativity. When $AB = 1$, the four-dimensional metric determinant in $(t, r, \theta, \phi)$ coordinates is $\sqrt{-g} = c\,r^2\sin\theta$ and $g^{rr} = A$. The factor of $c$ cancels in the covariant d'Alembertian, so acting on $s = \ln A$ collapses $\Box$ directly to the flat radial flux operator acting on $A$:
$$
\Box s = \frac{1}{\sqrt{-g}}\partial_r\!\left(\sqrt{-g}\,g^{rr}\partial_r \ln A\right) = \frac{1}{r^2}\frac{d}{dr}\!\left(r^2 A\,\frac{A'}{A}\right) = \Delta A.
$$
Because $A = e^s$, we have $\Delta A = A[\Delta s + (s')^2]$. Combining this with our closure $\Delta s = \lambda(s')^2$ and the squared covariant gradient $\nabla_\mu s\,\nabla^\mu s = g^{rr}(s')^2 = A(s')^2$ yields an exact covariant identity across the entire family:
$$
\Box s = (\lambda + 1)\,\nabla_\mu s\,\nabla^\mu s.
$$
For any metric with $AB = 1$, the mixed Ricci component satisfies $R^t{}_t = -\tfrac{1}{2}\Delta A$ identically. Vanishing $R^t{}_t$ alone admits $A(r) = C_0 + C_1/r$ for arbitrary $C_0$, with $G^t{}_t = (C_0 - 1)/r^2$; imposing asymptotic flatness fixes $C_0 = 1$, after which all components of $R_{\mu\nu}$ vanish. Thus $\lambda = -1$ is the unique asymptotically flat member for which $\Box s = 0$ and the coordinate-bound flux postulate coincides with the full vacuum Einstein equations. Notice the contrast in representation: in flat areal coordinates Schwarzschild carries nonzero quadratic nonlinearity ($\Delta s = -(s')^2$), whereas in the spacetime wave operator that apparent self-source disappears into $\Box$.

## 2.5 Distinguished members and Shuler's parameterization

Three integer values serve as natural landmarks:

| $\lambda$ | Exact-flux variable | $A_\lambda(r)$ | Name |
|---:|---|---|---|
| $-1$ | $A$ | $1 - r_s/r$ | Schwarzschild |
| $0$ | $\ln A$ | $e^{-r_s/r}$ | areal exponential |
| $+1$ | $1/A$ | $(1 + r_s/r)^{-1}$ | reciprocal |

One distinction is essential for the $\lambda = 0$ member. The well-known Yilmaz–Papapetrou exponential metric (Robertson, 1999; Misner, 1999; Alley and Yilmaz, 1999) is exponential in *isotropic* coordinates, $ds^2 = -e^{-2U}c^2 dt^2 + e^{2U}(d\rho^2 + \rho^2 d\Omega^2)$, which satisfies $\gamma = \beta = 1$ at first post-Newtonian order. By contrast, our $\lambda = 0$ member $A_0(r) = e^{-r_s/r}$ is exponential in *areal* coordinates with $AB = 1$. As Sec. 5 shows, this areal exponential has $\beta = 2$ and is easily ruled out by Mercury's perihelion.

The closed metric form itself is not new. Shuler (2018) presented Schwarzschild alongside two alternatives in the common form $g_{tt} = -(1 + n\,GM/rc^2)^{-2/n}$. Substituting $GM/(rc^2) = x/2$ shows immediately that $n = 2\lambda$, so Shuler's three choices $n = -2, -1, +1$ are the points $\lambda = -1, -\tfrac{1}{2}, +\tfrac{1}{2}$ on our continuum. Kassner (2019) later selected Schwarzschild among them by imposing a standard relativistic generalization of Newton's law—an added selecting condition outside (I1)–(I4).

## 2.6 Weak-field degeneracy

Expanding $A_\lambda(r)$ in $x = r_s/r$ gives
$$
A_\lambda(r) = 1 - x + \frac{1+\lambda}{2}x^2 + O(x^3).
$$
Every member matches at $O(x)$, so leading gravitational-redshift tests are blind to $\lambda$. As Sec. 5 demonstrates, (I3) also forces $\gamma = 1$ across the entire family, making leading light deflection and Shapiro delay blind to $\lambda$ as well. The members first separate at $O(x^2)$—which lies *inside* the first post-Newtonian (1PN) regime, controlled by $\beta$. For Schwarzschild ($\lambda = -1$), the $x^2$ term vanishes in areal coordinates, though this termination is coordinate-dependent; the invariant signature is the value of $\beta$.

![Figure 1](../md_v2/figure_1_family.png)

*Figure 1. The metric function $A_\lambda(r)$ for $\lambda \in \{-1, -1/4, 0, +1\}$. All curves share the Newtonian limit $1 - r_s/r$ and first separate at $O(r_s^2/r^2)$. For $\lambda < 0$, the static branch reaches zero at $r_0 = -\lambda r_s$ ($r_s$ for Schwarzschild, $r_s/4$ for $\lambda = -1/4$). For $\lambda \ge 0$, $A_\lambda(r)$ stays strictly positive for all finite $r > 0$. Source: `src_fig/figure_1_family.py`.*
