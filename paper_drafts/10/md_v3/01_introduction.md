# 1. Introduction

In 1784, John Michell set the Newtonian escape velocity of a spherical body equal to the speed of light and obtained the critical radius $r = 2GM/c^2$ (rediscovered independently by Laplace, 1799). Numerically, this matches the Schwarzschild radius of general relativity. Yet Michell's argument uses nonrelativistic kinetic energy at $v = c$ and supplies neither a spacetime metric nor a causal horizon. Calling the match a cancellation of errors explains why the argument is not a derivation, but leaves open why the exact factor of 2 survives intact.

A related puzzle runs through a long literature on "simple derivations" of the Schwarzschild metric. Early constructions combining Newtonian gravity, special relativity, the equivalence principle, and energy conservation go back to Lenz (reported by Sommerfeld, 1952), Schiff (1960), Schild (1960), Tangherlini (1962), and Sacks and Ball (1968), and were revisited by Cuzinatto, Pimentel, and Pompeia (2011). Rindler (1968, 1969) punctured several of these arguments with explicit counterexamples. Gruber et al. (1988) later showed systematically that the standard elementary ingredients fail to fix the exterior metric uniquely.

Later work approached the gap from several angles. Visser (2005) and Czerniawski (2006) recovered Schwarzschild from Newtonian heuristics cast in Painlevé–Gullstrand coordinates, with Visser noting that the exact agreement lacked a clear explanation. Kassner (2015, 2017) enlarged the physical assumptions so that only one nonlinear coefficient remained free, fixing it from Mercury's perihelion advance or from orbital and dust-ball conditions. Shuler (2018) exhibited Schwarzschild alongside two rival exteriors in a single parameterized form. Kassner (2019) then singled out Schwarzschild among them by imposing a relativistic generalization of Newton's law.

These analyses reach different verdicts because they add different ingredients. A cleaner question is therefore: *what do the recurring static assumptions determine on their own, before any selecting condition is introduced?*

We isolate four conditions on a static, spherically symmetric, asymptotically flat exterior $ds^2 = -A(r)c^2 dt^2 + B(r)dr^2 + r^2 d\Omega^2$ (with $A > 0$ and areal radius $r$):

1. **(I1)** the Newtonian weak-field limit, $A(r) = 1 - r_s/r + O(r^{-2})$ with $r_s \equiv 2GM/c^2$;
2. **(I2)** an exact vacuum radial flux law $\Delta V = 0$ for *some* monotonic potential variable $V(A)$;
3. **(I3)** the reciprocal relation $g_{tt}g_{rr} = -1$, i.e., $A(r)B(r) = 1$;
4. **(I4)** a constant nonlinear coefficient when the flux law is rewritten in the logarithmic variable $s = \ln A$.

Without (I4), conditions (I1)–(I3) leave arbitrary functional freedom in the choice of potential variable $V(A)$. As Sec. 2.2 shows, (I4) is equivalent to requiring that the flux law (I2) remain invariant under constant clock rescalings $t \to \alpha t$. Together, the four assumptions are equivalent to a complete one-parameter metric family,
$$
A_\lambda(r) = \left(1 + \lambda\frac{r_s}{r}\right)^{-1/\lambda}, \qquad B_\lambda(r) = A_\lambda(r)^{-1},
$$
with Schwarzschild at $\lambda = -1$ ($A_{-1} = 1 - r_s/r$) and the continuous limit $A_0 = e^{-r_s/r}$ at $\lambda = 0$. The closed form itself is not new; it matches Shuler's (2018) parameterization under $n = 2\lambda$. Deriving it from (I1)–(I4), however, establishes its completeness relative to those assumptions and shows that $\lambda$ enters first as a representation parameter (which variable obeys the flux law), not as a physical input. Only $\lambda = -1$ solves the vacuum Einstein equations. The remaining members evade Birkhoff's theorem because (I2) is a weaker, coordinate-dependent flux postulate rather than $G_{\mu\nu} = 0$.

The rest of the paper separates *building* this family from *selecting* a member within it. Section 2 derives the family and its weak-field expansion. Section 3 shows that the sign of $\lambda$ governs whether $A_\lambda$ has a finite positive-radius zero at $r_0 = -\lambda r_s$, which we treat as a horizon only for Schwarzschild. We then test three candidate selectors for $\lambda$:
- **Static energy accounting (Sec. 4):** Reading field energy off the nonlinear equation is circular. Anchoring the ledger to the operational assembly work of two concentric shells confines gradient-local conventions to $\lambda \in [-\tfrac{1}{4}, \tfrac{1}{4}]$, missing Schwarzschild because its assigned field density is four times the Newtonian value.
- **Post-Newtonian observation (Sec. 5):** Transforming to isotropic coordinates gives $\gamma = 1$ identically across the family and $\beta = \lambda + 2$. Mercury's perihelion and solar-system ranging therefore select $\lambda \simeq -1$ directly, without any energy-localization convention.
- **Painlevé–Gullstrand kinematics (Sec. 6):** Every member admits flat spatial slices with shift $v_\lambda = c\sqrt{1 - A_\lambda}$, but only $\lambda = -1$ matches the Newtonian infall profile $v^2 = 2GM/r$ at every radius. This places Michell's $2GM/c^2$ in its proper logical order as a consequence of the already-selected Schwarzschild geometry.

Section 7 maps the historical shortcut literature onto this build-versus-select distinction and summarizes the main conclusions.
