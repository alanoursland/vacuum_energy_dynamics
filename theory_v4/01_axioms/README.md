# `01_axioms` — Minimal Primitive Spine

> **Layer Role:** Foundational commitments of `theory_v4`. Nothing upstream is assumed except standard mathematics (simplicial topology, linear algebra, variational calculus, differential geometry). Everything in `02`–`05` must trace its lineage strictly to `A1`–`A4` plus the single empirical scale anchor `S0`.

---

## 1. Why `v4` Replaces `v3`'s Postulate Stack

In `theory_v3` ([01_postulates/00_overview.md](../../theory_v3/01_postulates/00_overview.md)), the theory grew top-down from continuum substance heuristics (`P1`–`P6`, `P7′`, `P9`, plus `SR1`–`SR9`) before discovering its simplicial microphysics (`P10`, derivation `039`). Carrying both stacks simultaneously created three structural defects:

1. **Redundancy:** Once `P10` is adopted, `P1` (vacuum = energy), `P3a` (differential = curvature), `P4` (curvature carries energy), `P9` (self-coupling), and SR's quadratic metric assumption (`K1`) are theorems of simplicial edge geometry and Regge expansion—not independent axioms.
2. **Self-collision (`P7′` vs. `P10`):** `P7′` originally demanded an *identically* empty four-derivative sector, whereas `P10`'s hinge expansion generically produces an $O(a^2 R^2)$ scalaron when $f''(\Delta_0) \neq 0$ (`047`), forcing a retroactive scoping ruling (`048`).
3. **Unscoped global minimization (`P5` vs. `037`):** Unconstrained minimization of tetrahedral frustration collapses flat space onto positively curved 600-cell spheres (`037`), requiring stationarity to be explicitly scoped by boundary/asymptotic data and fixed unimodular measure.

`theory_v4` inverts the pyramid: **four non-redundant primitives (`A1`–`A4`) + one empirical scale (`S0`)**, with every surviving `v3` postulate demoted to a theorem or continuum limit statement.

---

## 2. The Four Axioms and Scale Anchor

### `A1` — Frustrated Simplicial Strain Complex
- **Statement:** Spacetime's microscopic configuration $X = (\mathcal{K}, \{\ell_e^2\})$ is a 4-dimensional piecewise-flat simplicial complex $\mathcal{K}$ assigned squared edge lengths $\{\ell_e^2\}$ of Lorentzian signature $(-,+,+,+)$ per 4-simplex. Intrinsic curvature resides exclusively on codimension-2 hinges $h$ (triangles in 4D; edges on 3D spatial slices) as closure deficits $\delta_h$. Each hinge carries a real, smooth, finite-range local strain action/energy contribution
  $$S_{\text{vac}}[X] = \sum_{h \in \mathcal{K}_2} V_h\, f(\delta_h),$$
  calibrated relative to regular-simplex local geometry, where regular simplices cannot tile flat space ($\theta_3 = \arccos\tfrac{1}{3}$, $\theta_4 = \arccos\tfrac{1}{4}$; $2\pi/\theta_d \notin \mathbb{Z}$), so any macroscopically flat configuration is geometrically frustrated ($\delta_h \neq 0$ on average, with $f'(\Delta_{\text{flat}}) \neq 0$ and $f''(\Delta_{\text{flat}}) > 0$).
- **Crucial `v4` Fence (No Crystalline Mean-Field Smuggling):** `A1` specifies the *state space and local hinge functional*, **not** an idealized crystalline coordination mixture. Whether bulk relaxation lands near the mean-field `{5,6}` / `{4,5}` coordination floor (`050`, `052`) or arrests in an isotropic amorphous glass (`062`, `063`) is a dynamical output of `A1 + A4`, never an axiom.

### `A2` — Fixed Simplex Measure (Unimodular Lock)
- **Statement:** Because dihedral angles depend only on dimensionless edge ratios, $f(\delta_h)$ is identically invariant under uniform simplex dilation (`038`). That flat volume direction is fixed by a non-dynamical measure constraint: at the discrete level, elementary simplices hold a fixed fiducial characteristic scale $a$ (so macroscopic 4-volume scales with simplex count $N_4$, never by stretching existing cells); in the coarse-grained continuum limit, the 4-volume density is fixed identically against a fiducial volume form $\omega_0$:
  $$\sqrt{-g} = \omega_0 \qquad (\kappa_{\text{unimod}} \equiv \ln(\sqrt{-g}/\omega_0) \equiv 0).$$
- **What this locks:** Restricts continuum diffeomorphisms (`Diff`) to volume-preserving diffeomorphisms (`TDiff`), sequesters any strictly constant bulk floor energy $u_{\text{floor}}$, and forces cosmic expansion to occur via simplex creation (`N ∝ V/a³`, keeping $\dot{G} = 0$) rather than edge stretching.

### `A3` — Universal Geometric Coupling
- **Statement:** Matter fields do not propagate on an independent background stage; their kinetic and mass operators couple directly and universally to the induced piecewise-flat metric $g_{ab}(X)$ of the simplicial complex, with vertex relabelings acting as pure gauge redundancies.
- **What this locks:** Supplies the Weak and Einstein Equivalence Principles kinematically, guarantees universal matter stress-energy sourcing $\delta S_{\text{matter}} = \tfrac{1}{2}\int \sqrt{-g}\,T^{ab}\delta g_{ab}$, and forbids arbitrary tunable fifth-force charges.

### `A4` — Scoped Lorentzian Stationarity & Spectral Health
- **Statement:** Admissible physical histories render the total action $S_{\text{vac}}[X] + S_{\text{matter}}[\psi, X]$ stationary under variations preserving `A2`'s measure constraint, fixed boundary/asymptotic data, non-degenerate simplex orientations ($\det G_\sigma \neq 0$, forbidding orientation-reversing mesh folding `051`/`062`), and spectral stability of the flat-asymptotic sector (no propagating ghosts or tachyons).
- **What this locks:** Prevents unconstrained topological collapse into a Planck-scale 600-cell (`037`), enforces the Hartle–Sorkin / Gibbons–Hawking–York boundary gluing rule (`042`), cages the negative-energy static gravitational well as an elliptic constraint (`006`, `020`), and guards against zero-volume sliver/pancake collapse (`055` fence).

### `S0` — Single Empirical Scale Anchor
- **Statement:** Together with universal kinematic conversion constants $c$ (causal cone slope) and $\hbar$ (when normalizing matter actions), the vacuum sector imports **one** dimensionful empirical constant: either Newton's constant $G$ or the fundamental packing scale $a$, linked by the floor–Newton stiffness lock (`039`, `052`, modified by the amorphous ensemble factor $\zeta_{\text{glass}}$ from `062`):
  $$\frac{c^4}{16\pi G} = \zeta_{\text{glass}}\,\frac{c_{\text{hinge}}}{a^2}\,f'(\Delta_{\text{flat}}).$$
- **Fence:** Setting $a \sim \ell_P = \sqrt{\hbar G/c^3}$ requires fixing the dimensionless stiffness $f'(\Delta_{\text{flat}})/\hbar c \sim O(1)$; until derived from quantum microphysics, $a = \ell_P$ is carried explicitly as a benchmark normalization, never a hidden derivation.

---

## 3. Dependency Flow Out of `01_axioms`

```mermaid
flowchart TD
    A1["A1: Frustrated Simplicial Complex"] --> D2C["02_discrete_to_continuum"]
    A2["A2: Fixed Simplex Measure (Unimodular)"] --> D2C
    A2 --> UGR["03_unimodular_gr_limit"]
    A3["A3: Universal Geometric Coupling"] --> UGR
    A4["A4: Scoped Stationarity & Spectral Health"] --> D2C
    A4 --> UGR
    S0["S0: Scale Anchor (G or a)"] --> D2C
    S0 --> UGR
```

---

## 4. Complete `theory_v3` → `theory_v4` Migration Ledger

| `theory_v3` Commitment | `theory_v4` Disposition | Target Node |
|---|---|---|
| `P1` (Vacuum = Energy) | **Subsumed** into `A1` ($E_{\text{floor}} = \sum_h V_h f(\delta_h) > 0$) | `01_axioms/a1_...` |
| `P2` (Vacuum = Spacetime) | **Split cleanly** between `A1` (edge-length metric) and `A3` (universal matter coupling) | `01_axioms/a1_...`, `a3_...` |
| `P3` (Constant Local Density) | **Upgraded & de-bugged** into `A2` (exact unimodular measure $\kappa_{\text{unimod}} \equiv 0$) | `01_axioms/a2_...` |
| `P3a` (Differential = Curvature) | **Demoted to Theorem**: Regge hinge deficit = integral curvature (`039`, `040`) | `02_discrete_to_continuum/t02_...` |
| `P4` (Curvature Carries Energy) | **Subsumed** into `A1` ($f(\delta_h)$ around frustrated ground state) | `01_axioms/a1_...` |
| `P5` (Minimum Energy) | **Refined & scoped** into `A4` (fixed-boundary Lorentzian stationarity + non-inversion) | `01_axioms/a4_...` |
| `P6` (Exchange in Gradients) | **Demoted to Continuum Ledger Theorem** (`045`: infall $\text{KE} = -\Delta U_{\text{cross}}$) | `03_unimodular_gr_limit/t10_...` |
| `P7′` (Static Frame Indifference) | **Demoted to Limit Theorem** (`047`, `048`: exact only as $a \to 0, H \to 0$) | `03_unimodular_gr_limit/t09_...` |
| `P7` (Shadow $AB=1$) & `P8` | **Retired as Axioms**: corollaries of unimodular GR in static vacuum (`019`, `022`) | `03_unimodular_gr_limit/l01_...` |
| `P9` (Config Energy Gravitates) | **Demoted to Theorem**: automatic in nonlinear Regge/EH expansion (`039`, `018`) | `02_discrete_to_continuum/t02_...`, `03/t08_...` |
| `P10` (Packing Axiom) | **Promoted to Primary Axiom `A1`** (cleaned of crystalline mean-field assumptions) | `01_axioms/a1_...` |
| `SR1`–`SR9` (SR Imports) | **Partially derived, partially kinematic**: quadratic norm derived (`049`); Lorentzian $(-,+,+,+)$ signature retained in `A1` pending `F1` | `01_axioms/a1_...`, `02/t01_...` |

---

## 5. Planned Level-2 Files in `01_axioms/`

| File | Node Type | Purpose & Falsifier Surface |
|---|---|---|
| `a1_simplicial_strain_complex.md` | Axiom (`A1`) | Formal definition of $(\mathcal{K}, \{\ell_e^2\}, f(\delta_h))$, simplex frustration $\theta_d = \arccos(1/d)$, and regularity conditions on $f$. Killed by `F-A1`: volume-restoring hinge term or confirmed linear LIV (`R-A5`). |
| `a2_fixed_simplex_measure.md` | Axiom (`A2`) | Discrete cell-scale lock and continuum unimodular volume form $\sqrt{-g} = \omega_0$; proof of `TDiff` gauge group; separation from areal $AB$. Killed by `F-A2`: confirmed $\dot{G}/G \neq 0$ (`R-A6`) or evolving $w(z) \neq -1$ without independent dark excess (`R-A1`). |
| `a3_universal_geometric_coupling.md` | Axiom (`A3`) | Matter coupling to simplicial metric $g_{ab}(X)$, vertex-relabeling gauge invariance, stress-energy variational identity $\nabla^a T_{ab} = 0$. Killed by Equivalence Principle violation. |
| `a4_scoped_lorentzian_stationarity.md` | Axiom (`A4`) | Boundary-scoped action principle, orientation positivity ($\det G_\sigma > 0$), and ghost/tachyon exclusion. Guards against `037` 600-cell collapse and `051` mesh-folding artifacts. |
| `s0_scale_anchor_and_units.md` | Scale (`S0`) | Dimensional analysis, the $(G, a, f'(\Delta_{\text{flat}}))$ lock, and explicit tracking of where $a = \ell_P$ is assumed vs. left symbolic. |
| `v3_axiom_migration_ledger.md` | Audit Map | Line-by-line traceability from `theory_v3/01_postulates/` so zero proven content or historical kill gates are lost. |
