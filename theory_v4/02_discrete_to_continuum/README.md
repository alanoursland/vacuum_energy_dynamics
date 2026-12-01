# `02_discrete_to_continuum` — From Simplicial Microphysics to Emergent Geometry

> **Layer Role:** Derives the emergent continuum metric, curvature action, boundary term, dispersion structure, ground-state energetics, and maximum curvature bound directly from `A1` (with `A2` and `A4` supplying measure and orientation/stability scoping), **prior to solving macroscopic field equations**.

---

## 1. Architectural Synthesis (Including the `062`/`063` Glassy Correction)

In `theory_v3`, the packing microphysics (`038`–`055`) and the Maxwell/relaxation probes (`056`–`063`) lived in separate development folders. Bringing them together in `theory_v4` reveals the complete bridge from discrete edge lengths to continuum geometry—and surfaces a critical physical distinction that `v4` bakes in explicitly:

- **Exact Combinatorial & Algebraic Theorems (`T01`–`T04`):** Independent of whether the packing is regular or disordered, simplex edge counting forces a symmetric rank-2 metric (`049`), frustration forces a linear Regge/Einstein–Hilbert curvature response (`039`), vertex relabelings + Schläfli + Hartle–Sorkin generate diffeomorphism/Bianchi/GHY structure (`042`, `043`), and reality of the strain energy forbids linear Lorentz-violating dispersion on *any* graph (`046`).
- **Mean-Field Bounds vs. Amorphous Glassy Reality (`T05`–`T06`):** Derivations `050`, `052`, and `055` computed exact constants ($c_e = 9.9743/a^3$, $x_6 = 10.43\%$, $R_{\max} = 51.67/a^2$) assuming an *idealized near-regular mean-field mixture*. However, periodic Delaunay relaxation with orientation preservation (`062`, `063`) proved that real 3D packings arrest in **isotropic amorphous glassy minima** ~220× above the `n = 5` wedge floor (with only ~37% five-fold hinges). `02_discrete_to_continuum` therefore separates **topological mean-field bounds** (exact functions of $\arccos(1/d)$) from **amorphous ensemble constants** ($\zeta_{\text{glass}}$), routing the exact glassy renormalization to Frontier `F2`.

---

## 2. Theorem Dependency Graph

```mermaid
flowchart TD
    A1["01_axioms: A1 + A4"] --> T01["T01: Combinatorial Metric Selector (049)"]
    A1 --> T02["T02: Frustrated Expansion-Point & Dilation Flatness (038, 039)"]
    T01 --> T03["T03: Continuum Regge -> EH + GHY + Wick Lift (040, 042, 043)"]
    T02 --> T03
    A1 --> T04["T04: Harmonic Even-Dispersion & Isotropic c (046, 058)"]
    T02 --> T05["T05: Ground-State Energetics: Mean-Field vs. Amorphous Glass (037, 050-052, 062-063)"]
    T05 --> T06["T06: Combinatorial Curvature Ceiling R_max (055)"]
    T03 --> UGR["03_unimodular_gr_limit"]
    T04 --> PRED["04_predictions_and_falsifiers (R-A5)"]
    T05 --> F2["05_open_frontier: F2 (Amorphous Glass)"]
    T06 --> UGR
```

---

## 3. Core Mathematical Spine

### `T01` — Combinatorial Metric Selector (Closing the Finsler Gap)
- **Result (`v3: 049`):** A flat $d$-simplex has $\binom{d+1}{2} = \tfrac{1}{2}d(d+1)$ edges (`6` in 3D, `10` in 4D), in exact bijection (via Cayley–Menger / law-of-cosines inversion) with the components of a constant symmetric bilinear metric tensor $g_{ab}$ inside each cell. Parallelogram and polarization identities hold identically per cell; a 4D quartic Finsler norm requires $\binom{4+3}{4} = 35$ coefficients, leaving **25 unstorable degrees of freedom** per simplex.
- **Macroscopic Isotropy Guard:** Bulk Finsler behavior could only re-emerge macroscopically if coarse-graining over many simplices retained a non-vanishing deviatoric strain fabric $Q_{ij}$. By `T05` (`062`), $|Q| \propto N^{-1/2} \to 0$ as coarse-graining volume grows.

### `T02` — Frustrated Expansion-Point Theorem & Dilation Invariance
- **Result (`v3: 038, 039`):**
  1. **Dilation invariance:** Under $\ell_e \to \lambda \ell_e$, all dihedral angles $\theta$ and deficits $\delta_h = 2\pi - \sum_{\sigma \supset h}\theta_{\sigma,h}$ are unchanged ($\partial \delta_h / \partial \lambda \equiv 0$). Pure angle-strain energy has **zero restoring force in the conformal/volume mode** and positive-definite stiffness in shear—explaining bottom-up why `A2` is required and why gravity's scalar trace sector is non-propagating.
  2. **Loaded-spring expansion:** Expanding $S_{\text{vac}}[X] = \sum_h V_h f(\delta_h)$ around a macroscopically flat frustrated reference configuration ($\bar{\delta} = \Delta_{\text{flat}} \neq 0$, so $f'(\Delta_{\text{flat}}) \neq 0$ generically):
     $$S_{\text{vac}}[X] = \underbrace{\sum_h V_h f(\Delta_{\text{flat}})}_{\text{intensive floor } \int u_{\text{floor}}\sqrt{-g}} + \underbrace{f'(\Delta_{\text{flat}})\sum_h V_h (\delta_h - \Delta_{\text{flat}})}_{\text{Regge curvature action}} + \underbrace{\tfrac{1}{2}f''(\Delta_{\text{flat}})\sum_h V_h (\delta_h - \Delta_{\text{flat}})^2}_{O(a^2 R^2)\text{ higher-curvature tower}} + \dots$$
     An unfrustrated crystal ($\Delta_{\text{flat}} = 0 \implies f'(0) = 0$) would yield $R^2$ gravity at leading order. **Geometric frustration is why gravity is Einstein–Hilbert (`R`).**

### `T03` — Continuum Limit, Gauge Zero Modes, Bianchi & GHY Boundary
- **Result (`v3: 040, 042, 043` + External Mathematical Imports):**
  - **Refinement convergence (`040`, `043`):** Exact combinatorial Gauss–Bonnet in 2D ($O(s^2)$ local error with coefficient $1/8$); monotone $O(s^2)$ convergence to $\tfrac{1}{2}\int R\sqrt{g}$ across the complete regular polytope families of $S^3$ (`5-cell → 16-cell → 600-cell`) and $S^4$ (`5-simplex → 5-orthoplex`), backed on general triangulations by **Cheeger–Müller–Schrader (1984)**.
  - **Discrete diffeomorphisms & Bianchi (`042`, `043`):** Interior vertex displacements on flat complexes are exact zero modes of $\sum_h V_h \delta_h$; the **Schläfli identity** $\sum_h V_h\,\delta(\delta_h) \equiv 0$ closes the Regge variation and yields $\nabla^a G_{ab} = 0$ in the continuum. Linearized propagating mode count (2 massless spin-2 TT modes) connects via **Roček–Williams (1981)**.
  - **GHY Boundary (`042`):** On manifolds with boundary, splitting interior ($2\pi$) from boundary ($\pi$) hinge targets produces the **Hartle–Sorkin boundary sum**, which is strictly additive under codimension-1 gluing—the defining variational property of the Gibbons–Hawking–York term $\int_{\partial M} K\sqrt{|h|}$.
  - **Algebraic Lorentzian continuation (`043`):** Every dihedral cosine and simplex volume is rational/algebraic in *squared* edge lengths $\ell_e^2$, allowing term-by-term Sorkin continuation to timelike edges ($\ell_e^2 < 0$) with exact rapidity additivity at boost hinges.

### `T04` — Harmonic Even-Dispersion Theorem & Optical Calibration
- **Result (`v3: 046, 058`):**
  - **Analytical theorem (`046`):** For *any* real, finite-range quadratic expansion of $S_{\text{vac}}$ on *any* graph (zero point-group or lattice symmetry assumed), the Bloch/Fourier dynamical matrix satisfies $D(-\mathbf{k}) = D(\mathbf{k})^*$ and $D^\dagger(\mathbf{k}) = D(\mathbf{k})$. Its characteristic polynomial $\det(D(\mathbf{k}) - \omega^2 I)$ therefore has real, strictly even-in-$\mathbf{k}$ coefficients:
    $$\omega(\mathbf{k}) = c|\mathbf{k}|\Big[1 + c_2 (ka)^2 + O((ka)^4)\Big], \qquad c_1 \equiv 0.$$
  - **Numerical calibration (`058`):** Direct discrete Maxwell (Whitney 1-form) eigensolves on non-inverting relaxed periodic Delaunay packings (`V = 160`, `T = 1078`) confirm both transverse polarizations converge isotropically to $c$ along `[100]`, `[110]`, and `[111]` as $ka \to 0$, with purely quadratic roll-off $1 - v/c \approx 0.009(ka)^2$.

### `T05` — Ground-State Structure: Mean-Field Floor vs. Amorphous Glass
- **Result (`v3: 037, 041, 050, 051, 052, 059–063`):**
  - **No partial spherical relief (`037`):** Exact spherical dihedral law $\cos\delta(s) = \cos s / (1 + 2\cos s)$ relieves frustration quadratically ($\Delta(s) = \Delta_0 - \tfrac{5\sqrt{2}}{24}s^2$). Observed-$\Lambda$ curvature ($s \sim 10^{-61}$) relieves $\sim 10^{-122}$ of $\Delta_0$; partial relief cannot set $\Lambda$, leaving the macroscopically flat frustrated state as the unique viable ground branch.
  - **Topological mean-field mixtures (`050`, `052`):** Zero mean deficit ($\langle \delta_h \rangle = 0$) on idealized two-coordination packings fixes parameter-free constants from $\theta_d = \arccos(1/d)$ alone:
    - *3D spatial slices*: $\{5,6\}$ mixture with $x_6 = \frac{2\pi}{\theta_3} - 5 = 0.1043$, mean coordination $\bar{n}_3 = 5.1043$, ideal edge density $c_e^{\text{MF}} = \frac{36\theta_3}{\sqrt{2}\pi} = 9.9743\,a^{-3}$.
    - *4D Euclidean benchmark*: $\{4,5\}$ mixture with $x_4 = 5 - \frac{2\pi}{\theta_4} = 0.2332$, $x_5 = 0.7668$, mean hinge coordination $\bar{n}_4 = 4.7668$, positive quadratic floor $0.3107\text{ rad}^2/\text{hinge}$.
  - **Amorphous glassy arrest (`062`, `063`, fixing `051 E1`):** Free relaxation without retriangulation (`051 E1`) inverted 44–49% of tetrahedra (`free_relaxation_diagnostics.md`). Enforcing `A4` via periodic Delaunay retriangulation (`062`, `063`) yields reproducible, intensive, macroscopically isotropic **amorphous glassy fixed points** whose stored strain density sits **~220× above the pure `n = 5` wedge floor** (only ~37% five-fold hinges), with zero mechanical virial stress ($W = 0$) and decaying deviatoric fabric anisotropy ($|\operatorname{dev} F|/\operatorname{tr} F$: `0.027 → 0.011` from $N=80 \to 320$).
  - **Consequence for `v4`:** Intensive bulk density ($u_{\text{floor}} = \text{const} \implies w_{\text{floor}} = -1$) is **confirmed**, while numerical prefactors carry an amorphous renormalization factor $\zeta_{\text{glass}} = O(1\text{–}10^2)$ relative to mean-field until 3D/4D large-$N$ ensembles (`F2`) converge.

### `T06` — Combinatorial Curvature Ceiling
- **Result (`v3: 055`):** Every interior codimension-2 hinge of a non-degenerate manifold triangulation must be shared by $n \ge 3$ simplices. For near-regular simplices in 3D, $\delta_h \le \delta_{\max} = 2\pi - 3\arccos\tfrac{1}{3} = 2.590\text{ rad}$, bounding scalar curvature above by
  $$R_{\max} = \frac{2\,c_e\,\delta_{\max}}{a^2} \;\xrightarrow{\text{mean-field}}\; \frac{51.67}{a^2}.$$
- **Recorded Fence:** Assumes simplex aspect ratios cannot flatten into zero-volume Cayley–Menger slivers/pancakes ($\det G_\sigma \to 0$) to trade hinge deficit for extreme shear; proving energetic exclusion of slivers under $f'' > 0$ belongs to Frontier `F5`.

---

## 4. External Mathematical Imports Used in `02`

| Import | Citation | Role & Independence from GR Phenomenology |
|---|---|---|
| Regge-to-Riemannian convergence | Cheeger, Müller & Schrader (1984), *Commun. Math. Phys.* 92, 405 | Pure piecewise-linear differential geometry: Regge curvature measures converge to $\tfrac{1}{2}R\sqrt{g}\,d^dx$ on general sequences of fat triangulations. |
| Linearized Regge mode count | Roček & Williams (1981), *Phys. Lett. B* 104, 31 | Exact lattice perturbation calculation around flat hypercubic triangulations recovering the 2 massless TT spin-2 modes and lattice gauge modes. |

---

## 5. Planned Level-2 Files in `02_discrete_to_continuum/`

| File | Source `v3` Scripts | Status |
|---|---|---|
| `t01_combinatorial_metric_selector.md` | `049_quadratic_selector_closure` | Ready to migrate (theorem-grade) |
| `t02_frustrated_expansion_point.md` | `038`, `039_regge_delaunay_bridge` | Ready to migrate (theorem-grade) |
| `t03_regge_eh_ghy_and_wick_lift.md` | `040`, `042`, `043_lorentzian_4d_lift` | Ready to migrate (scoped kinematic Lorentzian) |
| `t04_even_dispersion_and_isotropy.md` | `046_packing_dispersion`, `058_periodic_maxwell_calibration` | Ready to migrate (analytic + Whitney baseline) |
| `t05_ground_state_meanfield_vs_glass.md` | `037`, `041`, `050`–`052`, `059`–`063` | **New `v4` synthesis** unifying mean-field & glass |
| `t06_combinatorial_curvature_ceiling.md` | `055_interior_cap_scale` | Ready to migrate (with sliver fence linked to `F5`) |
