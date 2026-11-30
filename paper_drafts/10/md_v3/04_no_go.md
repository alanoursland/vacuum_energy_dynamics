# 4. Static energy accounting and a conditional bound

Because assumptions (I1)–(I4) leave $\lambda$ free, a natural impulse is to fix it by demanding that gravitational field energy gravitate with the same universal coupling as matter. That principle is tested experimentally by the Nordtvedt effect (Nordtvedt, 1968; Williams, Turyshev, and Boggs, 2004). Indeed, when implemented through conservative PPN dynamics (Sec. 5), the Nordtvedt parameter $\eta_N = 4\beta - \gamma - 3 = 4(\lambda + 1)$ vanishes uniquely at $\lambda = -1$. What fails here is not universal coupling itself, but its static gradient-local implementation. Reading an energy density straight off the nonlinear flux equation is circular. Anchoring a gradient-local ledger instead to the operational assembly work of two concentric shells traps all pure energy-density conventions inside $\lambda \in [-\tfrac{1}{4}, \tfrac{1}{4}]$, excluding Schwarzschild.

## 4.1 Circularity of reading energy off the field equation

In the weak field, matter with energy density $\epsilon_{\rm m} = \rho c^2$ sources the logarithmic variable $s = \ln A \simeq 2\Phi/c^2$ according to $\Delta s = (8\pi G/c^4)\epsilon_{\rm m}$. The energy coupling is therefore $8\pi G/c^4$. Comparing this with the vacuum closure $\Delta s = \lambda (s')^2$, one might define a field energy density
$$
u_\lambda \equiv \lambda\frac{c^4 (s')^2}{8\pi G}
$$
so that the vacuum equation takes the universally coupled form $\Delta s = (8\pi G/c^4)u_\lambda$.

That rewrite constrains nothing. Substituting $u_\lambda$ back into $(8\pi G/c^4)u_\lambda$ reproduces $\lambda(s')^2$ as an algebraic identity for *every* $\lambda$, including $\lambda = 0$ where $u_0 \equiv 0$. A field energy density defined by solving the equation under test for its nonlinear term cannot determine the coefficient of that term. Any genuine constraint requires an energy determined independently of the field equation, such as an operational work budget.

## 4.2 Invariant two-shell assembly energy

Even in Newtonian gravity, localizing gravitational energy is a convention. Integrating by parts and applying Poisson's equation exchanges the field-supported density $-|\nabla\Phi|^2/(8\pi G)$ for the matter-supported density $\tfrac{1}{2}\rho\Phi$ up to a boundary term. In general relativity, the same ambiguity reappears in pseudotensors and quasilocal energy. What is *not* a convention is the mechanical work exchanged with an external agent when assembling a system.

Consider two concentric, rigid, thin spherical shells of masses $m_1$ and $m_2$ at radii $a < b$ in the weak-field regime, where all members of the family share the same Newtonian limit. Starting from infinite mutual separation, hold the inner shell fixed at $a$ and lower the outer shell quasi-statically on a winch from infinity to $b$. By the shell theorem, $m_2$ moves in the exterior potential $\Phi_1(R) = -Gm_1/R$ throughout, so the winch extracts positive work $W_0 \equiv Gm_1m_2/b$. Because each shell is transported rigidly, its self-energy cancels between the initial and final states. This leaves the convention-independent interaction energy
$$
E_{\rm int} = -W_0, \qquad W_0 \equiv \frac{Gm_1 m_2}{b} > 0.
$$
Whatever split one adopts between matter and field must preserve this total:
$$
E_{\rm matter,cross} + E_{\rm field,cross} = -W_0.
$$

## 4.3 Cross term of the gradient-local field density

Take the gradient-local density suggested by Sec. 4.1, $u_{\rm field} = \lambda\, c^4|\nabla s|^2/(8\pi G)$, and superpose the weak fields $s = s_1 + s_2$. Expanding $|\nabla s|^2 = |\nabla s_1|^2 + |\nabla s_2|^2 + 2\nabla s_1 \cdot \nabla s_2$ separates the unchanged self-energies from the interaction cross term $2\nabla s_1 \cdot \nabla s_2$.

By the shell theorem, $\nabla s_i$ vanishes inside shell $i$. The product $\nabla s_1 \cdot \nabla s_2$ is therefore nonzero only outside both shells ($r > b$). There $s_i = -2Gm_i/(r c^2)$, giving outward radial gradients $\nabla s_i = (2Gm_i/r^2 c^2)\,\hat{\mathbf r}$ and $\nabla s_1 \cdot \nabla s_2 = 4G^2 m_1 m_2/(r^4 c^4)$. Integrating over $r > b$ with the flat volume element $dV = 4\pi r^2 dr$ gives
$$
\begin{aligned}
E_{\rm field,cross}
&= \frac{\lambda c^4}{8\pi G} \int_b^\infty 2\left(\frac{4G^2 m_1 m_2}{r^4 c^4}\right) 4\pi r^2\,dr \\[4pt]
&= 4\lambda G m_1 m_2 \int_b^\infty \frac{dr}{r^2}
= 4\lambda W_0.
\end{aligned}
$$
Proper-volume corrections $\sqrt{B} = 1 + O(G)$ enter only at higher order in $G$ and drop out at this order. Because the integral is strictly positive, the sign of the assigned field interaction energy matches the sign of $\lambda$.

## 4.4 Matter conventions and the conditional bound

Substituting $E_{\rm field,cross} = 4\lambda W_0$ into the invariant budget gives $E_{\rm matter,cross} + 4\lambda W_0 = -W_0$. Solving for $\lambda$ requires specifying how much interaction energy is booked on the matter side. Two natural endpoints span the standard conventions:

- **Local rest-energy convention ($f = 0$).** Each shell is counted by its locally measured rest mass, with no potential correction ($E_{\rm matter,cross} = 0$). The field carries the entire deficit, $4\lambda W_0 = -W_0$, giving $\lambda = -\tfrac{1}{4}$. This corresponds directly to the naive nonlinear Poisson equation $\Delta\Phi = 4\pi G u_{\rm N}/c^2$ sourced once by the Newtonian gradient density $u_{\rm N} = -|\nabla\Phi|^2/(8\pi G)$.
- **Asymptotic redshift convention ($f = 1$).** Each shell is weighted by its redshifted energy as measured from infinity. Shell 1 sits in the potential of shell 2 and shell 2 sits in that of shell 1, contributing $-W_0$ each. Together they give $E_{\rm matter,cross} = -2W_0$, matching $\int \rho\Phi\,dV = -2W_0$ (a double entry in the matter ledger, not a physical doubling of the interaction). Maintaining the total $-W_0$ then forces $4\lambda W_0 = +W_0$, or $\lambda = +\tfrac{1}{4}$.

Parametrizing convex mixtures of these two assignments as $E_{\rm matter,cross} = -2f W_0$ ($0 \le f \le 1$) gives
$$
\lambda = \frac{2f - 1}{4} \in \left[-\frac{1}{4}, \frac{1}{4}\right].
$$
The midpoint $f = \tfrac{1}{2}$ recovers the standard Newtonian matter-supported density $\tfrac{1}{2}\rho\Phi$. It places all interaction energy in matter ($E_{\rm matter,cross} = -W_0$) and yields $\lambda = 0$.

> **Conditional static-accounting bound.** Under the family of Sec. 2, the gradient-local density $u_{\rm field} = \lambda c^4|\nabla s|^2/(8\pi G)$, a convex matter convention $E_{\rm matter,cross} = -2fW_0$ ($0 \le f \le 1$), and the invariant assembly energy $E_{\rm int} = -W_0$, the parameter satisfies $\lambda = (2f - 1)/4 \in [-\tfrac{1}{4}, \tfrac{1}{4}]$. In particular, Schwarzschild ($\lambda = -1$) is excluded.

Crucially, the restriction $0 \le f \le 1$ is a modeling assumption, not a consequence of energy conservation. Schwarzschild satisfies the exact same invariant budget $E_{\rm int} = -W_0$, but at $f = -\tfrac{3}{2}$. It assigns $E_{\rm field,cross} = -4W_0$ to the field and $E_{\rm matter,cross} = +3W_0$ to matter, so that $+3W_0 - 4W_0 = -W_0$. Notice also a physical omission built into the $0 \le f \le 1$ endpoints: holding two rigid shells static against their mutual attraction requires internal tangential supporting stresses whose integrated trace is $O(W_0)$ by static equilibrium, and in general relativity's Tolman–Komar accounting those stresses gravitate. The bound therefore applies specifically to pure energy-density splits that omit supporting stresses.

## 4.5 The factor-of-four localization corollary

Evaluating $u_{\rm field}$ at the Schwarzschild value $\lambda = -1$ and using $|\nabla s|^2 = 4|\nabla\Phi|^2/c^4$ gives
$$
u_{-1} = -\frac{c^4 |\nabla s|^2}{8\pi G} = -4\frac{|\nabla\Phi|^2}{8\pi G} = 4 u_{\rm N}.
$$
This does *not* mean that Schwarzschild binding energy is four times Newtonian; the observable total remains $-W_0$. Instead, the nonlinear term in $\Delta s = -(s')^2$ cannot be interpreted as the Newtonian field-energy density counted once. Its gradient-local coefficient is four times larger, forcing the compensating $+3W_0$ matter assignment above.

In summary, static energy conservation fixes the total interaction work $-W_0$, but converting that total into $\lambda$ requires localization choices that either miss Schwarzschild or step outside $0 \le f \le 1$. Bootstrapped-Newtonian models (Casadio et al., 2018, 2021) bypass this impasse by adding dynamical couplings matched to post-Newtonian gravity. Full spin-2 self-coupling (Deser, 1970; Duff, 1973) fixes the nonlinear structure through dynamical consistency. Within the static framework itself, selecting $\lambda$ cleanly requires turning from energy conventions to metric observables—the task of Sec. 5.
