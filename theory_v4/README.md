# Vacuum Energy Dynamics — `theory_v4` (Bottom-Up Sketch)

> **Status:** Architectural sketch only (no proofs migrated yet).
> **Goal:** Rebuild the surviving core of `theory_v3` bottom-up from the smallest non-redundant axiom set, stripping out historical scaffolding and fixing three structural bugs found in `v3`.

---

## 1. Design Principle

`theory_v3` evolved top-down through ablative trials (derivations `001`–`055`), accumulating two overlapping axiom stacks:
1. A continuum spin-2 bootstrap stack (`SR` + `P1`–`P6`, `P7′`, `P9`), and
2. A discrete frustrated-packing + unimodular stack (`P10`, `P3`).

`theory_v4` reverses the order: **start from the discrete packing microphysics that survived (`P10` + unimodular `P3`), derive the continuum unimodular GR limit downward, and demote the older `v3` postulates to theorems or limit statements.**

---

## 2. Minimal Axiom Spine (4 Primitives + 1 Scale)

| Axiom | Name | Core Statement | Replaces in `v3` |
|---|---|---|---|
| **A1** | **Frustrated Simplicial Packing** | Spacetime is a piecewise-flat 4-simplicial edge-length complex whose curvature lives on 2-hinges (triangles) as closure deficits, with smooth local per-hinge strain energy $E = \sum_h V_h f(\delta_h)$ and a frustrated flat ground state ($\Delta_0 \neq 0$, 4D $\{4,5\}$ coordination mixture). | `P1`, `P3a`, `P4`, `P10`, SR quadratic import (`K1`) |
| **A2** | **Exact Unimodular Constraint** | The covariant 4-volume density is fixed identically: $\sqrt{-g} = \sqrt{-\bar g}$ everywhere (required because angle energies are exactly dilation-flat, leaving the volume mode unconstrained). | `P3` (cleaned up; zero leak) |
| **A3** | **Universal Geometric Coupling** | Matter fields, clocks, and rods couple directly and universally to the packing's induced edge-length geometry, with no independent background metric. | `P2` (supplies EP + relabeling gauge invariance) |
| **A4** | **Scoped Stationarity & Stability** | Dynamics is governed by Lorentzian action stationarity under fixed boundary/asymptotic data and fixed global datum $\Lambda$, forbidding propagating ghosts and tachyons. | `P5` (scoped against global 600-cell collapse) |

**Empirical scale (1 number):** the packing scale $a$ (or equivalently $G$ via the floor–Newton lock $G^{-1} \propto f'(\Delta_0)$).

---

## 3. Bottom-Up Derivation Architecture

```text
A1 (Simplicial Packing)
  ├── Combinatorial metric selector: C(n+1,2) = n(n+1)/2 edges/simplex
  │     ==> symmetric rank-2 metric per cell; no Finsler slots [v3: 049]
  ├── Expansion-point theorem around frustrated ground state (f'(Delta_0) != 0):
  │     E = [constant floor rho_v] + [linear Regge -> EH] + [O(a^2) R^2-class]
  │     ==> linear curvature response & self-coupling derived [v3: 039, 040, 043]
  │         (subsumes P9 and the Deser bootstrap)
  ├── Vertex relabelings + Schlafli + Hartle-Sorkin
  │     ==> discrete diffeomorphism invariance, Bianchi, GHY boundary [v3: 042]
  ├── Real harmonic strain spectrum: D(-k) = D(k)*
  │     ==> no linear Lorentz violation for any graph [v3: 046]
  └── Coordination floor (>= 3 cells/hinge)
        ==> combinatorial curvature cap R_max ~ 51.67/a^2,
            Planck-star core r_cap = 0.406 (r_s a^2)^(1/3) [v3: 055]

A1 + A2 (Exact Unimodular Constraint)
  ├── Fixes the dilation-flat volume mode [v3: 038, 041]
  ├── Trace-free Einstein equations + Bianchi
  │     ==> Lambda enters as a single global integration constant [v3: 033, 034]
  └── Constant packing floor rho_v sequestered identically [v3: 035, 038]

A1 + A2 + A3 + A4 (Continuum Limit: a -> 0)
  ├── Unimodular GR: G_ab + Lambda g_ab = (8 pi G / c^4) T_ab
  ├── Static spherical vacuum: Schwarzschild (AB = 1 recovered as a -> 0, H -> 0
  │     limit theorem — replaces P7' as an axiom; Planck-range scalaron
  │     l* = sqrt(6) a when f''(Delta_0) > 0) [v3: 047, 048]
  ├── Expansion = cell creation at fixed scale a (stretch killed by Gdot/G = -H)
  │     ==> self-funded by w = -1 floor; Gdot = 0 exactly [v3: 054]
  └── Static P6/lambda-family bookkeeping kept as continuum diagnostics,
        not foundational axioms.
```

---

## 4. Three `v3` Corrections Baked In From Day One

1. **Untangle $\kappa$ (fixing `v3` derivation `034` and `C5`):**
   - Keep the **covariant unimodular scalar** $\kappa_{\rm unimod} \equiv \ln(\sqrt{-g}/\sqrt{-\bar g}) \equiv 0$ strictly separate from the **areal-coordinate product** $\kappa_{\rm areal} \equiv \tfrac12\ln(AB)$.
   - Areal $AB - 1 = \tfrac32\Omega_m(H_0 r/c)^2$ in dust cosmology (and $AB - 1 \neq 0$ inside ordinary stars) is standard GR whenever $T^t{}_t \neq T^r{}_r$ — **not** a violation of the unimodular constraint. Treating it as a unimodular leak would multiply Planckian $\rho_v$ by $\kappa$ and break sequestering by $\sim 10^{91}$–$10^{121}$.
   - Consequence: drop `C5` as a non-GR prediction.

2. **Accurate sequestering scope (fixing `v3` prediction `B1`):**
   - Unimodular gravity (A2) sequesters a **strictly constant** vacuum energy density (such as the flat packing floor $\rho_v$), absorbing it into the single global integration constant $\Lambda_0$.
   - It does **not** sequester **time-dependent vacuum-energy shifts** $\Delta\rho_{\rm vac}(t)$ across Standard Model phase transitions (EW, QCD, inflation): because there is only one global integration constant across all time, a jump $\rho_1 \to \rho_2$ shifts $\Lambda_{\rm eff}$ by $\frac{8\pi G}{c^4}(\rho_2 - \rho_1)$ and gravitates normally.

3. **Scope A4 against global 600-cell collapse (fixing `v3` `P5` tension):**
   - Because $f'(\Delta_0) > 0$ and spherical curvature relieves tetrahedral frustration all the way to zero on the 600-cell (`037`), flat space is **not** an unconstrained global energy minimum over curved topologies — it is a stationary point under fixed boundary/asymptotic conditions and fixed global datum $\Lambda = 0$. A4 states this explicitly.

---

## 5. Proposed Folder Layout for `theory_v4/`

```text
theory_v4/
├── README.md                     # This overview & dependency map
├── 01_axioms/                    # A1–A4 + empirical scale anchor + fences
├── 02_discrete_to_continuum/     # 049 metric selector, 039/040/043 Regge->EH,
│                                 # 042 Schlafli/GHY, 046 dispersion, 050/052 4D ground state
├── 03_unimodular_gr_limit/       # Exact unimodular constraint, sequestering (corrected),
│                                 # continuum GR recovery, P7' as (a->0, H->0) limit,
│                                 # 054 creation expansion, 055 interior cap
├── 04_predictions_and_falsifiers/# Clean Tier A/B/C register (with B1 & C5 corrected)
└── 05_open_frontier/             # The 3 live physics bottlenecks only
```

---

## 6. The Actual Open Frontier (What Decides If `v4` Goes Beyond Unimodular GR)

Everything in the continuum gravitational sector is already locked to unimodular GR + $\Lambda$CDM. Only **three** genuinely open physics problems remain:

1. **4D Lorentzian dynamics & isotropy** (`v3`: `O-P10-4`, `O-P10-5` phase 3): full Lorentzian initial-value formulation of the frustrated 4D $\{4,5\}$ packing and proof that bulk relaxation produces an isotropic ground state without hidden preferred-frame Lorentz violation.
2. **Coordination-defect dark matter** (`v3`: `B2`/`C2`): mass spectrum, topological stability, and cosmological production mechanism for $n \neq \{4,5\}$ packing defects — the sole surviving candidate for a new astrophysical observable.
3. **Standard Model vacuum interface**: how QFT zero-point energy and dynamical phase-transition shifts $\Delta\rho_{\rm vac}(t)$ couple to (or emerge from) the discrete packing without breaking the sequestering story.
