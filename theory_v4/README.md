# Vacuum Energy Dynamics — `theory_v4` (Bottom-Up Hierarchical Map)

> **Status:** Level-0 Root + Level-1 Sector Architecture Complete (synthesizing `theory_v3` derivations `001`–`063`).
> **Goal:** Rebuild the surviving core of `theory_v3` bottom-up from the smallest non-redundant axiom spine, strip historical scaffolding, bake in five structural corrections uncovered across `001`–`063`, and isolate the five live physics frontiers where genuine discovery or falsification can happen.

---

## 1. Design Principle

`theory_v3` evolved top-down through ablative trials (`001`–`063`), accumulating two overlapping axiom stacks:
1. A continuum spin-2 bootstrap stack (`SR` + `P1`–`P6`, `P7′`, `P9`), and
2. A discrete frustrated-packing + unimodular stack (`P10`, `P3`).

`theory_v4` inverts the architecture: **start from the discrete simplicial microphysics (`A1`) plus fixed simplex measure (`A2`), derive the emergent metric, Regge–Einstein–Hilbert action, and unimodular GR limit downward, and demote all older `v3` postulates to theorems, continuum limits, or diagnostics.**

---

## 2. Level-1 Directory Map

| Sector | Role in Hierarchy | Nodes Mapped Inside |
|---|---|---|
| [**`01_axioms/`**](01_axioms/README.md) | **Primitive Spine** — 4 non-redundant axioms (`A1`–`A4`), 1 empirical scale anchor (`S0`), and complete `v3 → v4` retirement ledger | `A1`–`A4`, `S0`, migration map |
| [**`02_discrete_to_continuum/`**](02_discrete_to_continuum/README.md) | **Simplicial-to-Geometric Bridge** — Emergent rank-2 metric, frustrated Regge $\to$ EH + GHY expansion, even dispersion, amorphous glass vs. mean-field ground state, and curvature ceiling | `T01`–`T06` |
| [**`03_unimodular_gr_limit/`**](03_unimodular_gr_limit/README.md) | **Macroscopic Gravity & Cosmology** — Unimodular Einstein equations, constant-floor sequestering, spin-2/stability/radiative cross-checks, emergent `P7′` limit, cell-creation expansion, Planck-star core placement, and Paper 10 static $\lambda$-family diagnostics | `T07`–`T11`, `L01` |
| [**`04_predictions_and_falsifiers/`**](04_predictions_and_falsifiers/README.md) | **Audited Empirical Ledger** — 6 Tier A live-fire commitments/nulls, 2 Tier B batteries, retracted `v3` overclaims, and the 6-mechanism Kill Graveyard | `R-A1`–`R-A6`, `R-B1`–`R-B2`, `K1`–`K6` |
| [**`05_open_frontier/`**](05_open_frontier/README.md) | **Live Research Frontiers** — The 5 coupled mathematical and GPU-computational problems beyond closed unimodular GR, ranked by information-per-compute | `F1`–`F5` |

---

## 3. Minimal Axiom Spine (`01_axioms/`)

| ID | Name | Core Commitment | Replaces in `v3` |
|---|---|---|---|
| **`A1`** | **Frustrated Simplicial Strain Complex** | Spacetime is a piecewise-flat 4-simplicial edge-length complex $(\mathcal{K}, \{\ell_e^2\})$ of Lorentzian signature whose curvature lives on codimension-2 hinges as deficits $\delta_h$, governed by a real, smooth, finite-range local strain functional $S_{\text{vac}} = \sum_h V_h f(\delta_h)$ around non-tiling regular simplices ($\theta_d = \arccos(1/d)$, $f'(\Delta_{\text{flat}}) \neq 0$, $f''(\Delta_{\text{flat}}) > 0$). | `P1`, `P3a`, `P4`, `P10`, SR quadratic import (`K1`) |
| **`A2`** | **Fixed Simplex Measure (Unimodular Lock)** | Elementary simplices hold a fixed characteristic scale $a$ (fixing the dilation-flat angle-energy mode); in the continuum limit, the 4-volume density is fixed identically against a fiducial measure: $\sqrt{-g} = \omega_0$ ($\kappa_{\text{unimod}} \equiv 0$). | `P3` (cleaned up; zero leak) |
| **`A3`** | **Universal Geometric Coupling** | Matter fields couple directly and universally to the induced piecewise-flat metric $g_{ab}(X)$, with vertex relabelings acting as pure gauge redundancies. | `P2` (Equivalence Principle + `TDiff` conservation) |
| **`A4`** | **Scoped Stationarity & Spectral Health** | Physical histories render $S_{\text{vac}} + S_{\text{matter}}$ stationary under `A2`, fixed boundary/asymptotic data, non-reversing simplex orientations ($\det G_\sigma > 0$), and ghost/tachyon-free flat perturbations. | `P5` (scoped against 600-cell collapse & mesh folding) |
| **`S0`** | **Single Empirical Scale Anchor** | Imports one gravitational scale ($G$ or $a$) linked by the floor–Newton stiffness lock $\frac{c^4}{16\pi G} = \zeta_{\text{glass}} \frac{c_{\text{hinge}}}{a^2} f'(\Delta_{\text{flat}})$. | Newton anchor + `O-P10-1` |

---

## 4. End-to-End Dependency Architecture

```mermaid
flowchart TD
    subgraph L01["01_axioms"]
        A1["A1: Frustrated Simplicial Complex"]
        A2["A2: Fixed Measure (Unimodular)"]
        A3["A3: Universal Coupling"]
        A4["A4: Scoped Stationarity"]
        S0["S0: Scale Anchor (G <-> a)"]
    end

    subgraph L02["02_discrete_to_continuum"]
        T01["T01: Metric Selector (no Finsler)"]
        T02["T02: Frustrated Expansion -> Regge + Dilation Flatness"]
        T03["T03: EH + GHY + Discrete Bianchi + Wick Lift"]
        T04["T04: Even Dispersion (c1 = 0) & Isotropic c"]
        T05["T05: Ground State: Mean-Field vs. Amorphous Glass"]
        T06["T06: Curvature Ceiling R_max ~ 51.67/a^2"]
    end

    subgraph L03["03_unimodular_gr_limit"]
        T07["T07: Unimodular Einstein Eqs + Constant-Floor Sequestering"]
        T08["T08: Spin-2 Uniqueness, No-Mining Stability & Quadrupole GW"]
        T09["T09: Emergent P7' Limit & Planck Scalaron"]
        T10["T10: Infall Ledger & Self-Funded Cell-Creation Expansion"]
        T11["T11: Planck-Star Core Placement (Zero Echoes)"]
        L1["L01: Static Lambda-Family & Accounting No-Go (Paper 10)"]
    end

    subgraph L04["04_predictions_and_falsifiers"]
        RA["R-A1..A6: w = -1, Gdot = 0, Pure TT, No Yukawa, No Echoes, No Linear LIV"]
        RB["R-B1..B2: Two-Face a-Lock & Defect-DM Direct-Detection Null"]
        KG["K1..K6: Kill Graveyard"]
    end

    subgraph L05["05_open_frontier"]
        F1["F1: Causal (3+1) Lorentzian Evolution"]
        F2["F2: 3D/4D Amorphous Glass & Maxwell Birefringence"]
        F3["F3: Disclination Dark Matter & Peierls-Pinning Gate"]
        F4["F4: SM Phase Transitions & Chiral Fermion LIV"]
        F5["F5: Capped Interior Metric & Kasner Sliver Gate"]
    end

    A1 & A4 --> T01 & T02 & T04
    T01 & T02 --> T03
    T02 --> T05 --> T06
    T03 & A2 & A3 & A4 & S0 --> T07
    T07 --> T08 --> L1
    T07 & T02 --> T09
    T07 & T05 --> T10
    T07 & T06 --> T11
    T07 & T08 & T09 & T10 & T11 & T04 --> RA & RB
    T03 --> F1
    T05 & T04 --> F2
    F1 & F2 --> F3 & F5
    T07 & T04 & F2 --> F4
    T06 & T11 --> F5
```

---

## 5. Five Structural `v3` Corrections Baked Into `v4`

1. **Untangle $\kappa_{\text{unimod}}$ from $\kappa_{\text{areal}}$ (fixing `v3: 033, 034, C5`):**
   - Keeps the covariant unimodular measure $\kappa_{\text{unimod}} \equiv \ln(\sqrt{-g}/\omega_0) \equiv 0$ strictly separate from the areal-chart product $\kappa_{\text{areal}} \equiv \tfrac{1}{2}\ln(AB)$. Areal $AB - 1 = \tfrac{3}{2}\Omega_m(H_0 r/c)^2$ in dust cosmology (and $AB \neq 1$ inside stars) is standard GR stress anisotropy ($T^t{}_t \neq T^r{}_r$), not a unimodular leak (which would unsequester $10^{82}\text{–}10^{106}\text{ J/m}^3$ of the Planck floor). `C5` is removed from non-GR predictions.
2. **Accurate Sequestering Scope (fixing `v3: B1` vs. `035`):**
   - `A2` sequesters any **time-independent** floor density $u_{\text{floor}}$, absorbing it into the single spacetime-wide integration constant $\Lambda_0$. It does **not** automatically sequester dynamical Standard Model phase-transition steps $\Delta V_{\text{SM}}(t)$ (EW, QCD), which are routed honestly to Frontier `F4a`.
3. **Boundary-Scoped Stationarity Against 600-Cell Collapse (fixing `v3: P5` vs. `037`):**
   - Because spherical curvature relieves tetrahedral frustration completely on the 600-cell (`037`), flat space is a constrained stationary state under fixed asymptotic/boundary data and fixed global datum $\Lambda_0 = 0$ (`A4`), not an unconstrained global minimum over all topologies.
4. **Amorphous Glass vs. Idealized Mean-Field Floor (integrating `v3: 050–052` with `062–063`):**
   - `A1` no longer assumes idealized two-coordination ground states. Non-inverting periodic Delaunay relaxations (`062`, `063`) show 3D packings arrest in **isotropic amorphous glassy minima** ~220× above the `n = 5` wedge floor (~37% five-fold hinges). Bulk intensivity ($w = -1$) holds, while geometric prefactors carry an explicit amorphous renormalization factor $\zeta_{\text{glass}}$ (`T05`, `F2`).
5. **Simplex Non-Inversion & the Sliver Gate (integrating `free_relaxation_diagnostics.md` & `055`):**
   - Free spring relaxations (`051 E1`) inverted 44–49% of tetrahedra; `A4` enforces $\det G_\sigma > 0$ explicitly, and `F5a` tests whether `A1 + A2` energetically blocks zero-volume Kasner slivers from evading `T06`'s combinatorial curvature cap.

---

## 6. Node Naming Taxonomy Across `theory_v4/`

| Prefix | Meaning | Epistemic Rule |
|---|---|---|
| `a#_` / `s0_` | **Axioms & Scale Anchor** (`01_axioms/`) | Primitive commitments; never justified circularly from GR; carry explicit kill conditions. |
| `t##_` | **Theorems** (`02_...`, `03_...`) | Quantitative results derived strictly from upstream `A#`/`T##` + declared non-GR math imports; backed by `vacuum_forge` scripts. |
| `l##_` | **Diagnostic Lemmas** (`03_...`) | Continuum truncation theorems (e.g., Paper 10's $\lambda$-family) clarifying why partial assumptions underdetermine GR. |
| `r##_` / `k##_` | **Register & Kill Graveyard** (`04_...`) | Pre-registered empirical falsifiers (`R-A#`, `R-B#`; backsolving forbidden) and permanently closed routes (`K#`). |
| `f#_` | **Frontier Charters** (`05_open_frontier/`) | Open research problems with explicit qualification gates; quarantined from `01`–`04` until all gates pass. |
