# 7. Discussion and conclusion

Separating family construction from member selection clarifies a century of competing claims about "simple derivations" of the Schwarzschild metric. The four static assumptions (I1)–(I4)—Newtonian weak-field limit, an exact areal flux law for some monotonic potential variable, $g_{tt}g_{rr} = -1$, and a constant nonlinear coefficient in $s = \ln A$—recover the mass scale $r_s = 2GM/c^2$ and yield the complete one-parameter family
$$
A_\lambda(r) = \left(1 + \lambda\frac{r_s}{r}\right)^{-1/\lambda}, \qquad B_\lambda(r) = A_\lambda(r)^{-1},
$$
with Schwarzschild sitting at $\lambda = -1$. They do not select $\lambda = -1$. Every derivation that lands uniquely on Schwarzschild must therefore supply extra input beyond (I1)–(I4).

## 7.1 Mapping the literature: build versus select

Viewing earlier work through this split sorts apparent rivals by what each actually adds:

| Route | Added input or construction | Role relative to the $\lambda$-family |
|---|---|---|
| Michell (1784); Laplace (1799) | Newtonian escape condition $v = c$ | Identifies the scale $2GM/c^2$; produces no metric |
| Lenz–Sommerfeld (Sommerfeld, 1952); Schiff (1960); Schild (1960); Tangherlini (1962); Sacks & Ball (1968); Cuzinatto et al. (2011) | Relativistic reinterpretations of Newtonian motion | Supply extra kinematic or metric assumptions beyond (I1)–(I4) |
| Rindler (1968, 1969); Gruber et al. (1988) | Counterexamples and systematic no-go analysis | Prove elementary ingredients fail to fix the metric uniquely |
| Visser (2005); Czerniawski (2006) | Exact Newtonian infall $v^2 = 2GM/r$ on flat slices | Global kinematic selector fixing $\lambda = -1$ |
| Kassner (2015, 2017) | Enlarged weak-field assumptions + perihelion or dust-ball data | Supplies physical or observational input fixing the free coefficient |
| Shuler (2018) | Three metrics in the form $g_{tt} = -(1 + n\,GM/rc^2)^{-2/n}$ | Exhibits three members ($\lambda = -1, -\tfrac{1}{2}, +\tfrac{1}{2}$) without a selector |
| Kassner (2019) | Relativistic generalization of Newton's law | Selects $\lambda = -1$ among Shuler's members |
| Casadio et al. (2018, 2021) | Nonlinear Poisson bootstrap matched to PN gravity | Distinct effective-metric model, not static accounting within $A_\lambda$ |
| Deser (1970); Duff (1973) | Dynamical spin-2 self-coupling / tree-graph sum | Derives full Einstein equations one level up, replacing (I2) entirely |

Rindler (1968, 1969) and Gruber et al. (1988) established negatively that standard heuristic ingredients cannot force Schwarzschild. Deriving $A_\lambda$ from (I1)–(I4) supplies the constructive counterpart: it characterizes the exact one-parameter freedom left open and shows what any valid selector must fix.

## 7.2 Summary of the three selectors

Testing three candidate routes to fix $\lambda$ gives sharply different verdicts:

1. **Gradient-local static accounting fails as a selector (Sec. 4).** Reading field energy off $\Delta s = \lambda(s')^2$ is tautological for all $\lambda$. Anchoring a gradient-local ledger to the operational two-shell assembly energy $E_{\rm int} = -W_0$ avoids circularity, but any convex pure-energy matter convention $E_{\rm matter,cross} = -2fW_0$ ($0 \le f \le 1$, omitting shell supporting stresses) confines $\lambda = (2f-1)/4 \in [-\tfrac{1}{4}, \tfrac{1}{4}]$. Schwarzschild still conserves the exact total $-W_0$, yet sits outside this interval at $f = -\tfrac{3}{2}$, corresponding to a field density four times the Newtonian value ($u_{-1} = 4u_{\rm N}$). Universal coupling of binding energy implemented via the conservative Nordtvedt parameter $\eta_N = 4(\lambda + 1)$ does select $\lambda = -1$; what fails is specifically the static gradient-local ledger.
2. **Post-Newtonian observation selects Schwarzschild cleanly (Sec. 5).** Transforming to isotropic coordinates yields $\gamma = 1$ for every member and $\beta = \lambda + 2$. Leading redshift, light deflection, and Shapiro delay are all blind to $\lambda$, whereas Mercury's perihelion advance scales as $(2 - \lambda)/3$ and rules out both the entire $[-\tfrac{1}{4}, \tfrac{1}{4}]$ accounting strip and Shuler's $\lambda = \pm\tfrac{1}{2}$ metrics. Modern solar-system bounds give $|\lambda + 1| = |\beta - 1| \lesssim 10^{-4}$, selecting $\lambda \simeq -1$ without any energy-splitting convention. Via $\lambda < 0 \Leftrightarrow \beta < 2$, the same weak-field measurement implies a finite-radius zero near $r_s$ under constant-$\lambda$ extrapolation.
3. **Exact Painlevé–Gullstrand infall selects Schwarzschild kinematically (Sec. 6).** Every member admits flat spatial slices with real shift $v_\lambda = c\sqrt{1 - A_\lambda}$, but only $\lambda = -1$ satisfies $v^2 = 2GM/r$ at every radius. Because $R^t{}_t = -\tfrac{1}{2}\Delta A$ on $AB = 1$ (Sec. 2.4), demanding $\Delta(1 - A) = 0$ is literally the vacuum Einstein $tt$-equation in areal coordinates—explaining both Visser's flat-slice heuristic and why Michell's $v = c$ equation reproduces $r_s$ with the exact factor of 2.

In short, static assumptions build a one-parameter family rather than a unique exterior, unified covariantly by $\Box s = (\beta - 1)\nabla_\mu s\,\nabla^\mu s$. Selecting Schwarzschild always requires something extra: full relativistic field dynamics ($G_{\mu\nu} = 0$, where $\lambda = -1$ uniquely sets $\Box s = 0$ and reduces the vacuum $tt$-equation to $\Delta A = 0$), a post-Newtonian measurement of $\beta$, or the global Painlevé–Gullstrand infall condition.
