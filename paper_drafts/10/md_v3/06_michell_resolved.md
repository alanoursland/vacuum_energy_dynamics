# 6. Michell's radius and the Painlevé–Gullstrand condition

In 1784, Michell set the Newtonian escape speed $\tfrac{1}{2}v^2 = GM/r$ equal to $c$ and obtained $r = 2GM/c^2 = r_s$ (Laplace, 1799). Because the argument uses nonrelativistic kinetic energy at $v = c$ and produces neither a spacetime metric nor a horizon, it cannot derive the Schwarzschild solution. Dimensional analysis alone, however, explains only the scaling $GM/c^2$, not the exact factor of 2. Writing our one-parameter family in Painlevé–Gullstrand coordinates resolves the puzzle cleanly: every member admits a flat-slice representation, but only Schwarzschild ($\lambda = -1$) matches the Newtonian infall profile at *every* radius.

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
Expanding the square gives $ds^2 = -(c^2 - v^2)dT^2 + 2v\,dr\,dT + dr^2 + r^2 d\Omega^2$. On any slice of constant $T$, the spatial metric is flat Euclidean space, $d\ell^2 = dr^2 + r^2 d\Omega^2$. The spacetime curvature has not disappeared; it has been moved into the off-diagonal term $2v\,dr\,dT$, which tilts the radial light cones. Following Hamilton and Lisle (2008), $v(r)$ is often visualized as a "river velocity," though it represents a coordinate shift rather than the flow of a material medium.

For our one-parameter family, every member takes this exact flat-slice form with shift profile
$$
v_\lambda(r) = c\sqrt{1 - \left(1 + \lambda\frac{r_s}{r}\right)^{-1/\lambda}}.
$$
Thus the Painlevé–Gullstrand representation itself does not select a member. It simply translates the choice of $\lambda$ into the radial profile of $v_\lambda(r)$.

## 6.2 Exact Newtonian infall selects $\lambda = -1$

In Newtonian gravity, a particle dropped from rest at infinity acquires speed $v_{\rm N}$ satisfying $\tfrac{1}{2}v_{\rm N}^2 = GM/r$, or $v_{\rm N}^2/c^2 = r_s/r = x$. On the metric side, the Painlevé–Gullstrand shift satisfies $v_\lambda^2/c^2 = 1 - A_\lambda(r)$.

Demanding exact agreement between $v_\lambda(r)$ and $v_{\rm N}(r)$ at *every* radius requires $1 - A_\lambda(r) = r_s/r$ identically, i.e., $A_\lambda(r) = 1 - r_s/r$. Expanding $1 - A_\lambda = x - \tfrac{1}{2}(1 + \lambda)x^2 + O(x^3)$ shows the same result perturbatively: every member matches Newtonian infall at leading order ($x \ll 1$), but the quadratic and all higher corrections vanish if and only if
$$
\lambda = -1, \qquad v_{-1}(r) = \sqrt{\frac{2GM}{r}}.
$$
Imposing $v^2 = 2GM/r$ at all radii—not just asymptotically—is therefore a global slicing condition strictly stronger than the Newtonian limit. It is the hidden selecting assumption behind flat-slice heuristics such as Visser (2005) and Czerniawski (2006).

## 6.3 Radial light cones and the logical direction of Michell's number

For radial null rays ($ds^2 = 0$, $d\Omega = 0$), the Painlevé–Gullstrand metric gives $(dr + v\,dT)^2 = c^2 dT^2$, so
$$
\frac{dr}{dT} = -v \pm c.
$$
The outward branch satisfies $(dr/dT)_{\rm out} = c - v$. Where $v = c$, outgoing light hangs stationary at fixed $r$; for $v > c$, even outward-aimed rays move inward ($dr/dT < 0$). That causal trapping comes entirely from the relativistic mixed term $2v\,dr\,dT$, not from Newtonian mechanics.

For the selected Schwarzschild member ($\lambda = -1$), we have $v^2 = 2GM/r$ identically, so $v = c$ occurs at $r = 2GM/c^2 = r_s$. The valid logical chain therefore runs in one direction:
$$
\text{dynamics or observation} \;\longrightarrow\; \lambda = -1 \;\longrightarrow\; v^2 = \frac{2GM}{r} \;\longrightarrow\; \bigl(v = c \text{ at } r = r_s\bigr).
$$
Notice why $A = 1 - r_s/r$ alone is not enough. Pairing $g_{tt} = -(1 - r_s/r)c^2$ with a static Euclidean spatial metric (no mixed term) gives $\gamma = 0$ and only half the observed light deflection. Flat Painlevé–Gullstrand slices avoid that failure because the mixed term $2v\,dr\,dT$ carries the remaining geometry. Michell's equation hits the exact horizon radius not because Newtonian escape velocity derives the metric, but because the already-selected Schwarzschild geometry happens to make the Painlevé–Gullstrand shift take the exact Newtonian form.

![Figure 3](../md_v2/figure_3_river_ledger.png)

*Figure 3. Painlevé–Gullstrand shift profiles $v_\lambda(r)/c = \sqrt{1 - A_\lambda(r)}$ compared with the Newtonian infall curve $\sqrt{r_s/r}$. Only Schwarzschild ($\lambda = -1$) coincides with the Newtonian curve at every radius; all other members agree for $r \gg r_s$ and peel away at nonlinear order. Source: `src_fig/figure_3_river_ledger.py`.*
