# 6. Michell's radius and the Painlevé–Gullstrand condition

In 1784, Michell set the Newtonian escape speed $\tfrac{1}{2}v^2 = GM/r$ equal to $c$ and obtained, in modern notation, $r = 2GM/c^2 = r_s$ (Michell, 1784; independently Laplace, 1799). Because the argument uses nonrelativistic kinetic energy at $v = c$ and produces neither a spacetime metric nor a horizon, it cannot derive the Schwarzschild solution. Dimensional analysis alone, however, explains only the scaling $GM/c^2$, not the exact factor of 2. Writing our one-parameter family in Painlevé–Gullstrand coordinates—and connecting it to the vacuum identity of Sec. 2.4—resolves the puzzle cleanly: every member admits a flat-slice representation, but only Schwarzschild ($\lambda = -1$) matches the Newtonian infall profile at *every* radius.

Throughout this section we work on the static branch $A > 0$. For Schwarzschild specifically, the resulting coordinates extend smoothly across $A = 0$.

## 6.1 Painlevé–Gullstrand form of the family

Starting from $ds^2 = -A(r)c^2 dt^2 + A(r)^{-1} dr^2 + r^2 d\Omega^2$, introduce the Painlevé–Gullstrand time coordinate $T$ (Painlevé, 1921; Gullstrand, 1922) via
$$
dt = dT - \frac{\sqrt{1 - A(r)}}{c\,A(r)}\,dr.
$$
Substituting this into the line element eliminates the $dr^2$ distortion and produces
$$
ds^2 = -c^2 dT^2 + \bigl[dr + v(r)\,dT\bigr]^2 + r^2 d\Omega^2, \qquad v(r) \equiv c\sqrt{1 - A(r)}.
$$
Expanding the square gives $ds^2 = -(c^2 - v^2)dT^2 + 2v\,dr\,dT + dr^2 + r^2 d\Omega^2$. On any slice of constant $T$, the intrinsic spatial metric is flat Euclidean space, $d\ell^2 = dr^2 + r^2 d\Omega^2$. The spacetime curvature has not disappeared: the slices have zero intrinsic curvature, while their extrinsic curvature—governed by the radially varying shift $v(r)$—encodes the remaining spacetime geometry and tilts the radial light cones. Following Hamilton and Lisle (2008), $v(r)$ is often visualized as a "river velocity," though it represents a coordinate shift rather than the flow of a material medium.

For our one-parameter family, $0 < A_\lambda(r) < 1$ holds throughout the entire static branch for every $\lambda$ (for $\lambda > 0$, base $> 1$ and exponent $< 0$; for $\lambda = 0$, $e^{-x} < 1$; for $\lambda < 0$ and $r > r_0$, $0 < \text{base} < 1$ and exponent $> 0$). Consequently, $v_\lambda(r)$ is strictly real everywhere on the static exterior:
$$
v_\lambda(r) = c\sqrt{1 - \left(1 + \lambda\frac{r_s}{r}\right)^{-1/\lambda}}.
$$
Thus the Painlevé–Gullstrand representation itself does not select a member. It simply translates the choice of $\lambda$ into the radial profile of $v_\lambda(r)$.

## 6.2 Radial free-fall geodesics and exact Newtonian infall

The shift $v_\lambda(r)$ is not merely a coordinate artifact; it is the exact radial infall speed of a free-falling test particle released from rest at infinity. For a radial timelike geodesic ($d\Omega = 0$) parameterized by proper time $\tau$, staticity supplies the conserved specific energy $A\,(dt/d\tau) = 1$ (fixed at infinity where $A \to 1$ and $dr/d\tau \to 0$). Substituting $dt/d\tau = A^{-1}$ into the four-velocity normalization $-c^2 = -Ac^2(dt/d\tau)^2 + A^{-1}(dr/d\tau)^2$ gives
$$
\left(\frac{dr}{d\tau}\right)^2 = c^2\bigl(1 - A(r)\bigr) = v_\lambda(r)^2,
$$
so on the ingoing branch $dr/d\tau = -v_\lambda(r)$. Substituting this into the Painlevé–Gullstrand differential $dT = dt + c^{-1}A^{-1}\sqrt{1 - A}\,dr$ yields $dT/d\tau = 1$. Thus $T$ coincides, up to an additive constant, with proper time along the infalling congruence for *every* member of the family.

In Newtonian gravity, a particle dropped from rest at infinity satisfies $\tfrac{1}{2}v_{\rm N}^2 = GM/r$, or $v_{\rm N}^2/c^2 = r_s/r = x$. Demanding exact agreement between $v_\lambda(r)$ and $v_{\rm N}(r)$ at *every* radius requires $1 - A_\lambda(r) = r_s/r$ identically, i.e., $A_\lambda(r) = 1 - r_s/r$. Expanding $1 - A_\lambda = x - \tfrac{1}{2}(1 + \lambda)x^2 + O(x^3)$ shows the same result perturbatively: every member matches Newtonian infall at leading order ($x \ll 1$), but the quadratic and all higher corrections vanish if and only if
$$
\lambda = -1, \qquad \left(\frac{dr}{d\tau}\right)^2 = \frac{2GM}{r}.
$$
Differentiating with respect to $\tau$ gives $d^2 r/d\tau^2 = -GM/r^2$—an exact Newtonian-form radial equation in areal radius $r$ and infaller proper time $\tau$ (for a freely falling geodesic, not a proper acceleration). Imposing $v^2 = 2GM/r$ at all radii—not just asymptotically—is therefore a global slicing condition strictly stronger than the Newtonian limit, and it is the hidden selecting assumption behind flat-slice heuristics such as Visser (2005) and Czerniawski (2006).

## 6.3 Radial light cones and the logical direction of Michell's number

For radial null rays ($ds^2 = 0$, $d\Omega = 0$), the Painlevé–Gullstrand metric gives $(dr + v\,dT)^2 = c^2 dT^2$, so
$$
\frac{dr}{dT} = -v \pm c.
$$
The outward branch satisfies $(dr/dT)_{\rm out} = c - v$. Where $v = c$, outgoing light hangs stationary at fixed $r$; for $v > c$, even outward-aimed rays move inward ($dr/dT < 0$). That causal trapping comes entirely from the relativistic mixed term $2v\,dr\,dT$, not from Newtonian mechanics.

For the selected Schwarzschild member ($\lambda = -1$), we have $v^2 = 2GM/r$ identically, so $v = c$ occurs at $r = 2GM/c^2 = r_s$. Why is that agreement exact? Weak-field observations cannot account for an exact factor of 2, since they bound $\lambda$ only to $|\lambda + 1| \lesssim 10^{-4}$. The exactness comes directly from the vacuum field dynamics of Sec. 2.4: when $AB = 1$, the mixed Ricci component satisfies $R^t{}_t = -\tfrac{1}{2}\Delta A$, so the vacuum $tt$-equation is *linear* in $A$ in areal coordinates. Demanding exact Newtonian infall, $\Delta(1 - A) = 0$, is therefore that same vacuum equation. The valid logical chain runs in one direction:
$$
\text{vacuum dynamics } (R^t{}_t = -\tfrac{1}{2}\Delta A = 0) \;\longrightarrow\; \lambda = -1 \;\longrightarrow\; v^2 = \frac{2GM}{r} \;\longrightarrow\; \bigl(v = c \text{ at } r = r_s\bigr).
$$
This directly explains Visser's (2005) "unexplained agreement": Michell's factor of 2 is exact because the vacuum Einstein $tt$-equation happens to coincide with the flat radial Laplace equation for $g_{tt}$ in this representation. Notice also why $A = 1 - r_s/r$ alone is not enough. Pairing $g_{tt} = -(1 - r_s/r)c^2$ with a static Euclidean spatial metric (no mixed term) gives $\gamma = 0$ and only half the observed light deflection. Flat Painlevé–Gullstrand slices avoid that failure because the mixed term $2v\,dr\,dT$ carries the remaining geometry.

![Figure 3](../md_v2/figure_3_river_ledger.png)

*Figure 3. Painlevé–Gullstrand shift profiles $v_\lambda(r)/c = \sqrt{1 - A_\lambda(r)}$ compared with the Newtonian infall curve $\sqrt{r_s/r}$. Only Schwarzschild ($\lambda = -1$) coincides with the Newtonian curve at every radius; all other members agree for $r \gg r_s$ and peel away at nonlinear order. Source: `src_fig/figure_3_river_ledger.py`.*
