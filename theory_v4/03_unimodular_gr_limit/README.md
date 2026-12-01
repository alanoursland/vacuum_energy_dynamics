# `03_unimodular_gr_limit` — Continuum Unimodular GR, Sector Closure & Bookkeeping

> **Layer Role:** Takes the coarse-grained simplicial action from `02_discrete_to_continuum`, imposes `A2` (exact unimodular measure), `A3` (universal matter coupling), and `A4` (scoped stationarity & spectral stability) in the $a \to 0$ continuum regime, derives unimodular Einstein gravity with $\Lambda_0$ as a global integration constant, resolves `theory_v3`'s two unimodular/sequestering bugs, and recovers all `v3` continuum theorems (`04_field_equations/`, `054` creation cosmology, `055` Planck-star placement, and Paper 10's static $\lambda$-family) as derived consequences.

---

## 1. The Two `v3` Unimodular Bugs Fixed in `03`

1. **Untangling $\kappa_{\text{unimod}}$ from $\kappa_{\text{areal}}$ (Fixing `v3: 033, 034, C5`):**
   - `theory_v3` equated the covariant unimodular determinant ratio $\kappa_{\text{unimod}} \equiv \ln(\sqrt{-g}/\omega_0)$ with the areal-coordinate metric product $\kappa_{\text{areal}} \equiv \tfrac{1}{2}\ln(AB)$, misclassifying $AB - 1 = \tfrac{3}{2}\Omega_m(H_0 r/c)^2$ (and $AB \neq 1$ inside matter) as a "controlled leak of the unimodular constraint."
   - **Correction:** In `v4`, $\kappa_{\text{unimod}} \equiv 0$ holds **identically everywhere** in unimodular charts (including inside stars and in dust cosmology). By the geometric identity $G^t{}_t - G^r{}_r = -(\ln AB)'/(rB)$, $AB \neq 1$ in areal coordinates is standard GR whenever radial and temporal stresses differ ($T^t{}_t \neq T^r{}_r$). If $\kappa_{\text{unimod}}$ genuinely leaked by $10^{-30}$ at 1 AU, multiplying that leak by the Planckian floor $u_{\text{floor}} \sim 10^{112}\text{ J/m}^3$ (`038`) would unleash $\sim 10^{82}\text{ J/m}^3$ of unsequestered gravity. Keeping $\kappa_{\text{unimod}} \equiv 0$ exact protects sequestering completely.

2. **Scoping Vacuum Sequestering Honestly (Fixing `v3: B1` vs. `035`):**
   - Unimodular variation eliminates any **spacetime-constant** bulk energy density $u_{\text{floor}}$ identically, and Bianchi + $\nabla^a T_{ab} = 0$ introduces **one** global integration constant $\Lambda_0$ across all spacetime:
     $$R + \frac{8\pi G}{c^4}T = 4\Lambda_0 = \text{const}.$$
   - Because there is only *one* $\Lambda_0$ for all cosmic history, a **time-dependent** potential step $\Delta V_{\text{SM}}(t)$ across a Standard Model phase transition (electroweak, QCD) shifts $\Lambda_{\text{eff}}$ before vs. after $t_c$ by $\frac{8\pi G}{c^4}\Delta V_{\text{SM}}$. `03` claims sequestering *only* for the time-independent simplicial floor $u_{\text{floor}}$ (and constant UV counterterms), routing dynamical QFT phase transitions honestly to Frontier `F4`.

---

## 2. Theorem Dependency Graph

```mermaid
flowchart TD
    D2C["02_discrete_to_continuum: T01-T06"] --> T07["T07: Unimodular Einstein Eqs & Floor Sequestering (033-036)"]
    AX["01_axioms: A2 + A3 + A4 + S0"] --> T07
    T07 --> T08["T08: Spin-2 Cross-Check, Stability & Radiative/Vector Sectors (006-020)"]
    D2C --> T09["T09: Emergent P7' Limit & Planck-Range Scalaron (009, 010, 013, 047, 048)"]
    T07 --> T09
    T07 --> T10["T10: Infall Ledger & Expansion as Cell Creation (045, 054)"]
    D2C --> T10
    T07 --> T11["T11: Exterior Matching & Planck-Star Core Placement (026, 055)"]
    D2C --> T11
    T08 --> L01["L01: Static Lambda-Family & Energy-Accounting No-Go (002, 021, 022 / Paper 10)"]
```

---

## 3. Core Theorems & Continuum Closures

### `T07` — Unimodular Einstein Field Equations, Sequestering & the Global $\Lambda_0$ Datum
- **Derivation (`v3: 033–036`, corrected):** Coarse-graining `T02 + T03` with `A3` matter coupling and `S0` stiffness normalization yields the effective continuum action
  $$S_{\text{eff}}[g,\psi] = \int d^4x\,\sqrt{-g}\left[-u_{\text{floor}} + \frac{c^4}{16\pi G}\Big(R + \alpha_2 R^2 + O(a^4 R^3)\Big)\right] + \frac{c^4}{8\pi G}\int_{\partial M}\!\sqrt{|h|}\,K + S_{\text{matter}}[\psi, g],$$
  where $\alpha_2 \sim O(a^2) f''(\Delta_{\text{flat}})/f'(\Delta_{\text{flat}})$. Varying $g_{ab}$ at leading ($a \to 0$) order subject to `A2` ($\delta\sqrt{-g} = 0$, i.e. $g^{ab}\delta g_{ab} = 0$) annihilates $u_{\text{floor}}$ identically and gives the trace-free Einstein equations:
  $$R_{ab} - \tfrac{1}{4}R\,g_{ab} = \frac{8\pi G}{c^4}\Big(T_{ab} - \tfrac{1}{4}T\,g_{ab}\Big).$$
  Taking $\nabla^a$, applying the contracted Bianchi identity $\nabla^a G_{ab} \equiv 0$ (`T03`), and using $\nabla^a T_{ab} = 0$ (`A3` under `TDiff` + conserved matter) yields $\nabla_b\!\left(R + \frac{8\pi G}{c^4}T\right) = 0$. Defining the single spacetime-wide integration constant $4\Lambda_0 \equiv R + \frac{8\pi G}{c^4}T$ reconstructs the full Einstein equations:
  $$G_{ab} + \Lambda_0 g_{ab} = \frac{8\pi G}{c^4}\,T_{ab}.$$
- **Status of $\Lambda_0$ (`036, 037`):** Conjugate to total 4-volume in Henneaux–Teitelboim form; measures ground-state macroscopic curvature ($\Lambda_0 = \tfrac{1}{4}R_{\text{ground}}$ in vacuum), fixed by cosmological boundary/initial data rather than local vacuum weight.

### `T08` — Continuum Spin-2 Cross-Check, Nonlinear Stability & Radiative/Vector Sectors
- **Role in `v4`:** All machine-checked continuum theorems from `theory_v3/04_field_equations/proof.md` carry over intact, now serving as **exact continuum properties and consistency cross-checks** of `T07`:
  1. **Palatini / Spin-2 Uniqueness (`018`):** Confirms independently from continuum gauge invariance (`K3` / `T03`) + self-sourcing that no alternative local two-derivative spin-2 coupling exists.
  2. **Sector Signature & No-Mining Stability (`006, 019, 020` + CK93/LR10):** Static scalar shear carries negative binding density $u_{\text{field}} = -c^4(s')^2/8\pi G$ (`002`) caged as an elliptic constraint (`A4` ghost exclusion); Birkhoff-type spherical rigidity (`019`: $G_{tr} = \dot{B}/(rB) = 0$) leaves flat Minkowski space as the unique regular source-free state (`Theorem 3n`); exact Misner–Sharp mass integration $m'(r) = (4\pi r^2/c^2)\rho \ge 0$ (`Theorem 3m`) forbids unbounded energy extraction from gravity wells; global small-data dispersion rests on **Christodoulou–Klainerman (1993) / Lindblad–Rodnianski (2010)**.
  3. **Radiative TT Sector (`008, 014, 015, 016`):** Positive-definite Isaacson stress, short-wave gauge invariance, exact tensor-virial identity $\int T^{ij}d^3x = \tfrac{1}{2c^2}\partial_t^2 \int T^{00}x^i x^j d^3x$, kinetic normalization $K_T = c^4/16\pi G$, and quadrupole power $P = \frac{G}{5c^5}\langle \dddot{Q}_{ij}\dddot{Q}_{ij}\rangle$.
  4. **Time-Dependent Vector Sector (`012, 017`):** Transverse shift $w_i$ satisfies the elliptic constraint $G^{(1)}_{ti} = -\tfrac{1}{2}\Delta w_i$ (zero vector radiation) and yields exact Lense–Thirring frame dragging $\Delta w_i = (16\pi G/c^2)\rho v_i^T$.

### `T09` — Emergent `P7′` Limit & the Planck-Range Scalaron
- **Derivation (`v3: 009, 010, 013, 047, 048`):**
  - At four-derivative order ($O(a^2)$), Weyl-squared terms introduce a ghost spin-2 pole and are excluded by `A4` (`010`), while Gauss–Bonnet is topological in 4D.
  - The hinge-curvature variance term $\alpha_2 R^2$ ($\alpha_2 > 0$ from $f''(\Delta_{\text{flat}}) > 0$) introduces a healthy massive scalar mode (scalaron) of mass $m_s^2 = 1/(6\alpha_2)$ and Yukawa range $\ell_* = \sqrt{6\alpha_2} \sim O(a)$.
  - **Honest negative (`047`):** Because the $f(R)$ Euler–Lagrange tensor is identically divergence-free, `A2`'s unimodular Bianchi mechanism reconstructs the trace equation—**unimodularity does not cancel the scalaron**.
  - **Double-limit theorem (`048`, replacing `P7′`):** Static frame indifference ($T^t{}_t = T^r{}_r \iff AB = 1$ in areal exterior coordinates, `019`) is **derived** as the exact $(a/r \to 0,\; H_0 r/c \to 0)$ continuum limit, with exactly two controlled departures:
    1. *UV discreteness correction*: Yukawa tail $\propto e^{-r/\ell_*}$ with $\ell_* \sim \sqrt{6}\,\ell_P \approx 4 \times 10^{-35}\text{ m}$ (`~30` orders below current `~50 μm` torsion-balance bounds; screening cannot hide any macroscopic $a$, `013`).
    2. *IR cosmological stress anisotropy*: in matter-era FLRW backgrounds, comoving dust stress gives $AB - 1 = \tfrac{3}{2}\Omega_m(H_0 r/c)^2$ (`~6 × 10⁻³¹` at 1 AU; identically `0` in pure-$\Lambda$ Schwarzschild–de Sitter, `011, 034`).

### `T10` — Infall Energy Bookkeeping & Expansion as Cell Creation
- **Derivation (`v3: 045, 054`):**
  - **Local infall (`045`, replacing `P6`):** Two-body Newtonian infall kinetic energy equals minus the cross-strain integral ($\text{KE} = -\Delta U_{\text{cross}} = +Gm_1 m_2/d$) with zero residual; static gravity wells correspond to hinge strain depressed below $u_{\text{floor}}$ (total exterior deficit $-2GM^2/R$), removing **zero** simplices.
  - **Cosmological expansion (`054`):** Under `A1 + A2 + S0`, cosmic volume growth $V(t) \propto a_{\text{FLRW}}(t)^3$ must proceed by **simplex creation at fixed scale $a$** ($N_4 \propto V/a^3$), because stretching edge lengths $\ell(t) \propto a_{\text{FLRW}}(t)$ is killed twice on existing data:
    1. *Floor–Newton lock kill*: $\dot{G}/G = -\dot{\ell}/\ell = -H_0 \approx -7.2 \times 10^{-11}\text{ yr}^{-1}$, excluded ~480× by Lunar Laser Ranging ($|\dot{G}/G| < 1.5 \times 10^{-13}\text{ yr}^{-1}$).
    2. *Dilation-flat dust kill*: constant total angle energy in growing volume has $p = -dE/dV = 0$ ($w = 0$), turning the unsequestered diluting floor into Planck-density dust ($\sim 10^{122}\times$ closure).
  - **Thermodynamic self-funding:** Because the relaxed packing floor is intensive ($E_{\text{floor}} = u_{\text{floor}} V$, `T05`), its substance equation of state is $p_{\text{floor}} = -dE_{\text{floor}}/dV = -u_{\text{floor}}$ ($w = -1$ identically). The energy cost $u_{\text{floor}}\,dV$ of creating new frustrated cells is paid term-by-term by the floor's own negative-pressure work $-p_{\text{floor}}\,dV$, while locking $\dot{G} \equiv 0$. Local density-contrast modulation $C = 3H(1 - \alpha\delta)$ averages out on the homogeneous background ($\langle C\rangle = 3H$) and hands $\alpha$ to Frontier `F1`.

### `T11` — Exterior Matching & Planck-Star Core Placement
- **Derivation (`v3: 026, 055`):** Combining Birkhoff/spherical exterior matching (`026`: interior core modifications inside a trapped surface cannot alter exterior multipoles, shadows, or ringdown modes unless placed near $r_s$) with `T06`'s combinatorial curvature ceiling $R_{\max} \sim 51.67/a^2$ saturates Schwarzschild's Kretschmann scale $\sqrt{K} = 4\sqrt{3}\,GM/(c^2 r^3)$ at
  $$r_{\text{cap}} = 0.406\,\zeta_{\text{cap}}\,(r_s a^2)^{1/3}.$$
  For $a \sim \ell_P$ and $M = 1\,M_\odot$, $r_{\text{cap}} \approx 3.7 \times 10^{-23}\text{ m}$ ($r_{\text{cap}}/r_s \sim 10^{-26}$), guaranteeing **zero astrophysical black-hole echoes** while replacing the $r = 0$ curvature singularity with a finite-strain core whose metric and bounce dynamics belong to Frontier `F5`.

### `L01` — Diagnostic Lemma: What Static Bookkeeping Alone Determines (Paper 10 Bridge)
- **Derivation (`v3: 002, 021, 022` / [Paper 10](../../paper_drafts/10/md_v3/01_introduction.md)):** Isolates exactly why `T07`/`T08`'s tensor dynamics cannot be bypassed by elementary static arguments:
  - Newtonian limit + $AB = 1$ + exact areal flux $\Delta V(A) = 0$ invariant under clock rescaling determine the complete 1-parameter family $A_\lambda(r) = (1 + \lambda r_s/r)^{-1/\lambda}$ ($\gamma = 1$, $\beta = \lambda + 2$, zeros at $r_0 = -\lambda r_s$ iff $\lambda < 0$).
  - Quasi-static two-shell assembly accounting traps convex gradient-local energy splits in $\lambda \in [-\tfrac{1}{4}, +\tfrac{1}{4}]$, missing Schwarzschild ($\lambda = -1$) by a factor of 4.
  - `T07`'s vacuum equation $G^t{}_t = 0$ (equivalently Painlevé–Gullstrand exact infall $v^2 = 2GM/r$, `021`) uniquely selects $\lambda = -1$.

---

## 4. Planned Level-2 Files in `03_unimodular_gr_limit/`

| File | Source `v3` Scripts | Status |
|---|---|---|
| `t07_unimodular_einstein_and_sequestering.md` | `033`–`036` (with $\kappa$ & phase-transition fixes) | Ready to write (incorporates both `v4` bug fixes) |
| `t08_spin2_closure_stability_and_radiation.md` | `006`, `008`, `012`, `014`–`020` | Ready to migrate (machine-checked in `v3`) |
| `t09_emergent_p7prime_and_scalaron.md` | `009`, `010`, `013`, `047`, `048` | Ready to migrate (`P7′` demoted cleanly) |
| `t10_infall_ledger_and_creation_expansion.md` | `045`, `054` | Ready to migrate (theorem-grade) |
| `t11_exterior_matching_and_cap_placement.md` | `026`, `055` | Ready to migrate (scale + null-echo theorem) |
| `l01_static_lambda_family_diagnostics.md` | `002`, `021`, `022` (Paper 10 spine) | Ready to migrate (links directly to Paper 10) |
