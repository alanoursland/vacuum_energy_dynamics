# `05_open_frontier` — The Five Live Physics Bottlenecks

> **Layer Role:** Maps everything in `theory_v4` that is **genuinely unsolved**—where new mathematics, GPU-scale simulations, or front-door microphysical derivations can still kill an axiom, fix a structural constant, or produce a genuinely new prediction beyond unimodular GR + $\Lambda$CDM. Every frontier carries explicit gates and kill conditions so exploratory work never contaminates `01`–`04`.

---

## 1. Frontier Topology & Couplings

The continuum gravitational sector (`03_unimodular_gr_limit`) is closed. All remaining open physics concentrates into **five coupled bottlenecks**, two of which (`F2`'s glassy renormalization and `F3`'s Peierls-pinning equation-of-state gate) emerged directly from synthesizing `050`–`055` with the recent `09_maxwell_probe` ensembles (`056`–`063`):

```mermaid
flowchart LR
    F1["F1: Causal (3+1) Lorentzian Dynamics & Creation Law"] --> F3["F3: Disclination-Network Dark Matter"]
    F1 --> F5["F5: Capped Interior Metric & Sliver Gate"]
    F2["F2: Amorphous Vacuum Glass & Maxwell Birefringence"] --> F3
    F2 --> F4["F4: Standard Model Interface (Phase Transitions & Chiral LIV)"]
    F2 --> F5
```

---

## 2. The Five Frontier Programs

### `F1` — Causal `(3+1)` Lorentzian Simplicial Dynamics & the Creation Operator
- **Inherited From:** `v3: O-P10-4`, `043_lorentzian_4d_lift`, `054_cosmological_creation_face`.
- **The Exact Bottleneck:**
  - `T03` (`043`) established *kinematic* algebraic continuation to timelike squared edge lengths ($\ell_e^2 < 0$) and linearized spin-2 modes, while `T05` (`050`) solved the `{4,5}` frustration mixture in **Euclidean** $\mathbb{R}^4$.
  - In real Lorentzian `(3+1)` Regge geometry, codimension-2 triangle hinges split into two classes: **timelike hinges** (whose orthogonal 2-planes are Euclidean, with compact $2\pi$ angular closure and geometric frustration $\Delta_0 \neq 0$) and **spacelike hinges** (whose orthogonal 2-planes are Minkowskian $(1+1)$, where dihedral "angles" are unbounded boost rapidities $\eta \in (-\infty, +\infty)$ with no compact $2\pi$ frustration!).
- **Two Candidate Architectures & Their Kill Gates:**
  1. **Route `F1a` — Fully Covariant Causal Simplicial Evolution (Sorkin Tent-Moves / Pachner Moves):** Formulate Lorentzian hinge deficits via complexified/Lorentzian Gauss–Bonnet angles $\Theta_h$ where boost rapidities sum to zero in flat Minkowski space while spatial dihedral deficits carry the frustration preload $f'(\Delta_0) \neq 0$.
     - *Kill Gate:* Must yield a real, hyperbolic initial-value evolution without imaginary-action instabilities or Ostrogradsky ghosts.
  2. **Route `F1b` — Causal Foliated Growth (CDT-Style 3D Frustrated Slices + Discrete Time Steps):** Treat 3D spatial slices as amorphous Delaunay packings (`F2`) connected by timelike struts, evolving via local Pachner (`1→4`, `2→3`) cell-nucleation moves.
     - *Kill Gate:* Any preferred foliation generically induces a Hořava–Lifshitz / Khronon scalar mode or $c_{\text{GW}} \neq c_{\text{EM}}$ (bounded to $10^{-15}$ by `R-A2`!). Route `F1b` dies unless discrete refoliation invariance is proven in the $a \to 0$ limit.
- **Concrete Deliverable:** Derive the local strain-dependent cell-nucleation rate $C[X]$ in cosmic expansion (`T10`), fixing the dimensionless void-preference coefficient $\alpha$ in $C = 3H(1 - \alpha\delta)$ from first principles.

---

### `F2` — The Amorphous Vacuum Glass & Strain-Coupled Optical Probe
- **Inherited From:** `v3: O-P10-5` Phase 3 (`051`), `09_maxwell_probe` (`056`–`063`).
- **The Newly Uncovered Gap (`220×` Glassy Arrest):**
  - Mean-field derivations (`050`, `052`, `055`) computed exact geometric constants ($c_e^{\text{MF}} = 9.9743/a^3$, $x_6 = 10.43\%$, $R_{\max}^{\text{MF}} = 51.67/a^2$) assuming bulk packings relax near the idealized two-coordination floor (`89.6%` five-fold edges in 3D).
  - Actual orientation-preserving periodic Delaunay relaxations (`062`, `063`) proved instead that 3D packings arrest in **isotropic amorphous glassy fixed points** at $E_w/V \approx 5.2$ (**~220× above the `n = 5` wedge floor**, with only ~37% five-fold hinges), zero mechanical virial stress ($W = 0$), and $N^{-1/2}$-decaying deviatoric strain fabric $Q$.
- **Concrete Computational Attack Plan (GPU-Ready):**
  1. **Large-$N$ 3D Ensemble (`p10_large_ensemble`):** Scale `062`/`063` to $N \ge 1000\text{–}5000$ vertices across non-cubic periodic cells (triclinic/rhombic dodecahedral boxes) using sparse GPU Hessians + simulated annealing vs. gradient quench, measuring whether $(c_e, E_w/V, \delta_{\max})$ converge to universal **amorphous renormalization factors** $(\zeta_e, \zeta_{\text{floor}}, \zeta_{\text{cap}})$ with $|\operatorname{dev} F|/\operatorname{tr} F \propto N^{-1/2}$.
  2. **First Non-Inverting 4D Periodic Relaxation:** Apply `058`/`062`'s orientation-preserving barrier + periodic Delaunay flips in 4D (`N = 200–1000`) to test whether 4D `{4,5}` packings approach `050`'s mean-field `4.7668` coordination or likewise form a 4D topological glass.
  3. **Maxwell Probe Stage 4, Fork (b) (`maxwell_packing_sweep`):** Deform `058`'s discrete Whitney Hodge star by local wedge strain, $\star_\varepsilon = \star_0\big(1 + \xi\,(\varepsilon_h - \bar{\varepsilon})\big)$, and measure whether correlated glassy strain disorder induces **macroscopic vacuum birefringence** (polarization phase-speed splitting $\Delta v/c$) scaling slower than $(ka)^2$—confronting astrophysical X-ray/gamma-ray polarimetry (IXPE, INTEGRAL).

---

### `F3` — Topological Disclination-Network Dark Matter & the Peierls-Pinning Gate
- **Inherited From:** `v3: 017–019`, `041 E4`, `051` (`B2` / `C2`).
- **The Critical New Physics Gate ($w = -1/3$ String Crisis vs. $w = 0$ Glassy Pinning):**
  - Derivation `051` discovered that wrong-coordination hinges ($n \neq 5$) in 3D bulk packings do **not** form isolated point defects; by discrete Bianchi/Gauss closure of deficit flux at vertices, they form **spanning disclination line networks** (and closed disclination loops).
  - **The Threat:** In standard cosmology, a free, tensioned topological line network (like frustrated cosmic strings) has equation of state **$w = -1/3$** (or enters a radiation-like scaling regime via loop reconnection)—**which fails to cluster as $w = 0$ Cold Dark Matter!**
  - **The Glassy Rescue Mechanism to Test:** Unlike continuum cosmic strings moving in empty space, disclination lines in `F2`'s amorphous Delaunay glass face discrete **Peierls–Nabarro flip barriers** (`062`, `063`). If localized disclination loops ("disclination rings") or tangled clusters are **topologically pinned** at fixed physical core size $O(a)$ while cosmic expansion nucleates fresh background simplices around them (`T10`), their comoving number density freezes and their macroscopic equation of state is **$w = 0$ identically**, with zero Standard Model couplings (`R-B2`).
- **Four-Gate Qualification Program (All Must Pass Before Licensing):**
  1. *Gate `F3.1` (Equation of State & Stability)*: Measure excess virial stress vs. excess energy ($w_{\text{defect}} = p_{\text{excess}}/\rho_{\text{excess}}$) of planted disclination rings and tangles in periodic `062` boxes under volume-adding cell insertions. **Kill condition:** $w_{\text{defect}} \not\to 0$ or rapid decay into phonon/TT radiation.
  2. *Gate `F3.2` (Mass Spectrum)*: Compute the minimum stable closed disclination-ring mass $M_{\text{ring}} = \Delta E_{\text{ring}}/c^2 \propto (c^2/G)\,a\,\Delta\mathcal{E}$ (Planck-mass scale $\sim 10^{-8}\text{ kg}$ at $a = \ell_P$: ultra-heavy gravitational-only "Planckian defect" dark matter!).
  3. *Gate `F3.3` (Kibble–Zurek Production Fraction)*: Compute the irreducible topological defect density frozen in above the amorphous baseline during early high-$H$ cell creation (`F1`), **with observed $\Omega_{\text{DM}}$ backsolving strictly forbidden** (`019`).
  4. *Gate `F3.4` (Clustering & Self-Interaction)*: Verify negligible defect-defect short-range scattering ($\sigma/M \ll 1\text{ cm}^2/\text{g}$, Bullet Cluster bound) at halo velocities.

---

### `F4` — Standard Model Vacuum Interface: Phase Transitions & Chiral Fermions
- **Inherited From:** `v3` Bug #2 (`B1` correction) + `046` Chiral Dispersion Watch.
- **Two Acute QFT-to-Packing Threats:**
  1. **Threat `F4a` — Dynamical Phase Transitions Under a Single $\Lambda_0$:**
     - `A2 + T07` sequesters the *eternal* packing floor $u_{\text{floor}} \sim 10^{112}\text{ J/m}^3$, reducing the cosmological constant problem by ~67 orders of magnitude down to the electroweak scale, **but** a single integration constant $\Lambda_0$ cannot simultaneously cancel pre-transition and post-transition vacuum potentials across electroweak ($\Delta V_{\text{EW}} \sim (100\text{ GeV})^4 \sim 10^{45}\text{ J/m}^3$) and QCD ($\Delta V_{\text{QCD}} \sim (200\text{ MeV})^4 \sim 10^{35}\text{ J/m}^3$) symmetry breaking.
     - *Routes to test:* (i) Promote `A2` to a global 4-volume Kaloper–Padilla sequestering action that cancels arbitrary matter-sector constant shifts dynamically; (ii) derive Higgs/condensates as *volume-preserving internal strain/defect order parameters* whose symmetry breaking exchanges energy conservatively without shifting trace-coupled vacuum potential; or (iii) record honestly that `v4` solves the *gravitational floor* problem while leaving the *Standard Model phase-transition* problem to particle physics.
  2. **Threat `F4b` — Chiral Fermions on an Amorphous Complex (Linear LIV Threat!):**
     - `T04` (`046`) proved zero linear Lorentz violation ($c_1 \equiv 0$) **only for real, time-reversal-even quadratic actions** ($D(-\mathbf{k}) = D(\mathbf{k})^*$).
     - Standard Model fermions are **chiral** ($SU(2)_L \times U(1)_Y$). Discretizing Weyl/Dirac spinors (via discrete spin frames / Regge-Christoffel–Lee–TDiff tetrads) on an irregular amorphous complex (`062`) introduces complex Hermitian transport matrices where $D(-\mathbf{k}) \neq D(\mathbf{k})^*$, risking **helicity-dependent linear dispersion $\Delta v/c \sim E/E_P$**, which is tightly constrained past $E_P$ by Crab Nebula / GRB synchrotron and arrival-time bounds!
     - *Immediate Computable Test:* Build the discrete Dirac/Weyl operator on the hash-verified `057`/`062` periodic amorphous packing (parallel to `058`'s Whitney Maxwell benchmark) and measure whether ensemble isotropy + CPT forces $c_1 \to 0$ or kills naive fermion discretizations!

---

### `F5` — Capped Black-Hole Interiors & the Sliver-Degeneration Gate
- **Inherited From:** `v3: 055` (`cap_junction_dynamics_055`) + `062` Sliver Barrier Observation.
- **Two Concrete Problems:**
  1. **Gate `F5a` — Closing the Cayley–Menger Sliver/Pancake Loophole:**
     - `T06` (`055`) derived $R_{\max} = 2 c_e \delta_{\max}/a^2$ from $n \ge 3$ assuming simplices remain near-regular. Yet inside a Schwarzschild horizon, tidal Weyl curvature drives **Kasner-like uniaxial stretching and transverse pancaking**, and `062` already observed unconstrained relaxations driving tetrahedra toward zero-volume slivers!
     - *Exact Mathematical Test:* Evaluate $E = \sum_h V_h f(\delta_h)$ on a single 4-simplex (and periodic cell) undergoing volume-preserving (`A2`: $V_4 = \text{const}$) Kasner shear $(\lambda_1, \lambda_2, \lambda_3)$ as $\lambda_i \to 0$. Prove whether $f''(\Delta_{\text{flat}}) > 0$ plus growing hinge area $V_h$ causes strain energy $E \to +\infty$ before $\det G_\sigma \to 0$ (confirming the curvature cap!), or whether slivers evade the cap at finite energy (killing `T06` without an explicit simplex-fatness regularizer).
  2. **Gate `F5b` — Effective Nonsingular Core Metric & Collapse Fate:**
     - Replace `T11`'s curvature-matching estimate $r_{\text{cap}} = 0.406(r_s a^2)^{1/3}$ with a self-consistent spherically symmetric effective stress-energy tensor $T^{\text{cap}}_{ab}(R)$ saturating at $R \to R_{\max}$ (generating a Hayward/de Sitter-core interior), check Israel junction conditions and inner-horizon mass-inflation stability, and characterize the $M \to 0.1\,M_P$ ($r_{\text{cap}} \to r_s$) evaporation endpoint.

---

## 3. Recommended Priority Order (Highest Information-Per-Compute First)

| Rank | Task | Why First | Tools Required |
|---|---|---|---|
| **1** | **`F5a` Kasner/Sliver Energy Test** | Pure symbolic + small-cell SymPy/SciPy check; immediately decides whether `T06`/`T11`'s singularity cap is airtight or needs a fatness term in `A1`. | Symbolic (`vacuum_forge`) |
| **2** | **`F4b` Amorphous Weyl/Dirac Dispersion** | Uses the *existing* `057`/`062` periodic mesh (`V=160, 320`); sharpest surviving self-threat capable of falsifying `A1` against existing astrophysical LIV data. | CPU/GPU sparse eigensolve |
| **3** | **`F3.1` Disclination Ring Equation of State** | Small-box numerical experiment on `062` packings deciding whether topological defects behave as $w = 0$ cold dark matter (pinned rings/tangles) or $w = -1/3$ strings. | SciPy / GPU relaxation |
| **4** | **`F2` Large-$N$ 3D/4D Glass + Maxwell Fork (b)** | Fixes universal amorphous constants $\zeta_{\text{glass}}$ and tests optical birefringence on $N \ge 1000$ packings (can leverage local RTX 3080 Ti GPU!). | PyTorch / CuPy / JAX GPU |
| **5** | **`F1` & `F4a` Analytical Program** | Deepest foundational math (`(3+1)` causal Pachner moves + phase-transition sequestering). | Analytical + `vacuum_forge` |

---

## 4. Planned Level-2 Files in `05_open_frontier/`

| File | Scope |
|---|---|
| `f1_causal_lorentzian_dynamics.md` | Charter, Sorkin vs. foliated routes, refoliation gate, and $\alpha$ creation-suppression derivation target. |
| `f2_amorphous_glass_and_maxwell_probe.md` | 3D/4D large-$N$ glass renormalization protocol and Stage-4 fork-(b) constitutive Maxwell sweep. |
| `f3_disclination_dark_matter_gates.md` | The $w = -1/3$ vs. $w = 0$ Peierls-pinning gate, ring mass spectrum, and Kibble–Zurek abundance charter. |
| `f4_standard_model_vacuum_interface.md` | Phase-transition $\Delta V_{\text{SM}}(t)$ sequestering options and chiral-fermion amorphous dispersion test. |
| `f5_capped_interior_and_sliver_gate.md` | Kasner sliver-barrier proof target, Hayward-type core metric, and inner-horizon stability check. |
