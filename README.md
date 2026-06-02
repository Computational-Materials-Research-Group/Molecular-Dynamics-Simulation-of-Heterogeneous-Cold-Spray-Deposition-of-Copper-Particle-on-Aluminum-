# Molecular Dynamics Simulation of Heterogeneous Cold Spray Deposition of Copper Particle on Aluminum Substrate Using EAM Potential

<p align="center">
  <img src="https://img.shields.io/badge/LAMMPS-MD%20Simulation-blue?style=for-the-badge&logo=gnu&logoColor=white"/>
  <img src="https://img.shields.io/badge/Cold%20Spray-Cu--Al%20Deposition-orange?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/EAM-CuAlW%20Potential-purple?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Impact-500%20m%2Fs-red?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/OVITO-Visualization-green?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Ubuntu-WSL-red?style=for-the-badge&logo=ubuntu&logoColor=white"/>
  <img src="https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey?style=for-the-badge"/>
</p>

<p align="center">
  A fully atomistic <b>molecular dynamics simulation of heterogeneous Cold Spray deposition
  of a Copper (Cu) nanoparticle onto an Aluminum (Al) substrate</b> using LAMMPS.
  A spherical Cu particle (r = 10 Å) is launched at 500 m/s toward a pre-thermalized Al
  substrate, capturing the full impact sequence — approach, high-strain-rate deformation,
  atomic bonding across the Cu–Al interface, and post-impact relaxation — all resolved at
  the angstrom scale.
  The simulation uses the <i>CuAlW EAM/alloy potential</i> with full Al–Cu cross-element
  interactions, NVT substrate thermostat, shrink-wrap boundary conditions, per-atom von
  Mises stress and pressure fields, and multi-phase trajectory output for OVITO visualization.
</p>

<img width="1600" height="1200" alt="heterogenous" src="https://github.com/user-attachments/assets/a8117361-8868-4527-9c47-c9080c83d1d6" />

---

## Why This is a Heterogeneous Simulation

This simulation is **heterogeneous** (dissimilar-material) in two distinct ways:

- **Material heterogeneity** — the impacting particle (Cu, FCC a₀ = 3.615 Å) and the
  substrate (Al, FCC a₀ = 4.05 Å) are different elements with different lattice parameters,
  masses, and mechanical properties. The Cu–Al interface forms across atom type boundaries
  (type 2 → type 1), driven by the CuAlW EAM/alloy cross-pair interaction.

- **Thermal heterogeneity** — the substrate is pre-thermalized to 300 K via NVT
  (`fix 2 mobile_sub nvt`) while the particle is held frozen during equilibration and
  released with a purely kinetic impulse. There is no thermostat on the particle during
  impact; it evolves under NVE, capturing true adiabatic heating at the contact zone.

This contrasts with homogeneous cold spray simulations (e.g. Cu–Cu or Al–Al) where
no interface chemistry, lattice mismatch, or differential thermal response is present.

---

## Simulation Overview

| Property | Value |
|----------|-------|
| Substrate | Aluminum — FCC, a₀ = 4.05 Å |
| Particle | Copper — FCC, a₀ = 3.615 Å |
| Potential | CuAlW EAM/alloy (Al–Cu cross-terms active) |
| Box size | 120 × 120 × 100 Å (−60 to 60 in X/Y; −20 to 80 in Z) |
| Substrate atoms | ~18,000 |
| Particle atoms | ~354 |
| Total atoms | ~18,354 |
| Timestep | 1 fs (0.001 ps) |
| Substrate ensemble | NVT, 300 K |
| Particle ensemble | Frozen (equil) → NVE (impact) |
| Impact velocity | −5.0 Å/ps = 500 m/s (downward) |
| Total simulation time | ~24 ps (1000 + 10000 + 5000 + 5000 + 3000 steps) |

---

## System Geometry

```
z =  80 Å  ┌─────────────────────────────┐  ← box top (shrink-wrap)
            │                             │
z =  40 Å  │          ●●●●●              │
            │        ●●●●●●●●●           │  ← Cu particle (sphere r = 10 Å)
            │          ●●●●●              │  centre at z = 40, surface at z = 30
            │                             │
            │   (gap = 35 Å, 7 ps travel) │
            │                             │
z =   5 Å  ├─────────────────────────────┤  ← Al substrate top surface
            │                             │
            │   Al substrate (type 1)     │  ← mobile atoms: NVT 300 K
            │                             │
z =  −5 Å  │  ═══════════════════════════│  ← frozen anchor layer
            │                             │
z = −20 Å  └─────────────────────────────┘  ← box bottom (shrink-wrap)
```

| Component | Atom type | Region | Z range |
|-----------|-----------|--------|---------|
| Cu particle | 2 | sphere (0, 0, 40), r = 10 Å | 30–50 Å |
| Al mobile substrate | 1 | block, z = −5 to 5 Å (mobile) | −5 to 5 Å |
| Al frozen anchor | 1 | block, z = −20 to −5 Å | −20 to −5 Å |

---

## Simulation Phases

```
Energy Minimization (CG)
      ↓
Phase 0 — Equilibration  (1,000 steps = 1 ps)
          Substrate thermalizes to 300 K; particle frozen at z = 40 Å
      ↓
      [Particle released: velocity set to −5.0 Å/ps]
      ↓
Phase 1 — Approach  (10,000 steps = 10 ps)
          Particle travels 35 Å gap toward substrate top at z = 5 Å
      ↓
Phase 2 — Impact  (5,000 steps = 5 ps, dense output every 50 steps)
          High-strain-rate deformation; Cu–Al atomic bonding at interface
      ↓
Phase 3 — Post-Impact Relaxation  (5,000 steps = 5 ps)
          Kinetic energy redistribution; interface zone cools
      ↓
Phase 4 — Final Relaxation  (3,000 steps = 3 ps)
          System approaches new equilibrium; weld-spot structure stabilizes
```

---

## Atom Types and Color Coding

| Type | Element | OVITO Color | Role |
|------|---------|-------------|------|
| 1 | Al | 🔴 Red | Substrate (mobile + frozen anchor) |
| 2 | Cu | 🔵 Blue | Impacting nanoparticle |

In OVITO: **Color Coding → Color by Type** reproduces the standard red / blue scheme.
To isolate the deposition zone, use **Slice at z = 5 Å** (original substrate surface) and
apply **Common Neighbor Analysis (CNA)** to identify disordered Cu–Al intermixed regions.

---

## Repository Structure

```
ColdSpray_CuAl/
│
├── in.coldspray_CuAl.lammps         # Main LAMMPS input script
├── CuAlW.txt                         # EAM/alloy potential file (required)
├── README.md                         # This file
│
└── output/                           # Generated on run
    ├── cu_al_equil.lammpstrj              # Phase 0: equilibration (100-step frames)
    ├── cu_al_approach.lammpstrj           # Phase 1: particle approach (200-step frames)
    ├── cu_al_impact.lammpstrj             # Phase 2: impact, dense output (50-step frames)
    ├── cu_al_postimpact.lammpstrj         # Phase 3: post-impact relaxation (200-step frames)
    ├── final_cu_al_cs.data                # Final LAMMPS data file
    └── cu_al_cs.restart                   # Binary restart file
```

---

## Requirements

- LAMMPS (7 Feb 2024 or newer, with MANYBODY package): https://www.lammps.org
- EAM potential file `CuAlW.txt` — place in the same directory as the input script
- OVITO for visualization: https://www.ovito.org

---

## Installation

```bash
# Ubuntu / WSL
sudo apt update && sudo apt install -y lammps
```

---

## Running the Simulation

```bash
# Single-core run
lmp -in in.coldspray_CuAl.lammps

# Parallel run (recommended)
mpirun -np 4 lmp -in in.coldspray_CuAl.lammps
```

---

## Simulation Parameters

### Thermostat and Integrator Assignment

| Group | Fix | Temperature | Notes |
|-------|-----|-------------|-------|
| `bottom` (frozen anchor) | `setforce 0.0 0.0 0.0` | — | Permanently frozen; acts as rigid anvil |
| `mobile_sub` (Al mobile) | `nvt` 300 K → 300 K | 300 K | Tdamp = 0.1 ps; thermostat throughout |
| `particle` (Cu) | `setforce 0.0 0.0 0.0` (equil) → `nve` (impact) | None after release | Adiabatic impact — no thermostat on particle |

The particle is released from its frozen state after Phase 0 (`unfix freeze_p`) and integrated
under `fix 1 particle nve` for all subsequent phases, preserving true adiabatic heating at
the impact zone.

### Impact Parameters

| Parameter | Value |
|-----------|-------|
| Particle velocity | −5.0 Å/ps (downward) = 500 m/s |
| Particle radius | 10 Å |
| Particle centre (start) | (0, 0, 40 Å) |
| Substrate top surface | z = 5 Å |
| Gap at release | 35 Å |
| Estimated travel time | 7 ps (7,000 steps) |
| Approach phase buffer | 10 ps (10,000 steps) — safe margin |

### Stress Output

Per-atom stress tensor components and derived fields are computed for all atoms:

| Variable | Compute | Description |
|----------|---------|-------------|
| `sxx … syz` | `c_stress_atom[1..6]` | Virial stress components (bar·Å³) |
| `von_mises` | Derived from stress components | Equivalent stress (bar) |
| `pressure` | −(sxx + syy + szz) / 3 | Hydrostatic pressure (bar) |

Final summary statistics (max/avg von Mises, max/min pressure) are printed to the log at
the end of Phase 4.

### Neighbor List

| Parameter | Value |
|-----------|-------|
| Skin distance | 2.0 Å |
| Update | every step, check yes |

---

## Key Script Features

| Feature | Implementation |
|---------|---------------|
| Heterogeneous system | Cu particle (type 2) on Al substrate (type 1); EAM Al–Cu cross-pair active |
| Shrink-wrap boundaries | `boundary s s s` — prevents periodic wrapping during large impact deformation |
| Extended box (X/Y) | −60 to 60 Å (was −50 to 50 Å) — eliminates edge bowing under impact |
| Two-stage particle control | Frozen under `setforce` during equilibration; released to NVE for impact |
| Adiabatic particle dynamics | No thermostat on Cu particle post-release — captures true frictional/plastic heating |
| Type-based groups | `group substrate_all type 1` / `group particle type 2` — safe when atoms move out of regions |
| Momentum zeroing | `fix mom_zero mobile momentum 100 linear 1 1 1` — prevents net drift |
| Particle tracking | `compute pcm particle com` + `v_particle_z` printed in thermo — confirms approach |
| Phase-resolved output | Four separate dump files with variable frame rates (50–200 steps) matched to physics timescales |
| Final analysis block | `run 0` after Phase 4 evaluates and prints stress/energy summary statistics |

---

## Visualization in OVITO

### Access trajectory from Windows (WSL users)

```
\\wsl$\Ubuntu\home\<username>\output\cu_al_impact.lammpstrj
```

### Recommended modifiers

1. **Color Coding → Color by Type** — Al red, Cu blue
2. **Common Neighbor Analysis (CNA)** — FCC (green), disordered/surface (red/white) atoms reveal bonded interface zone
3. **Polyhedral Template Matching (PTM)** — identify intermixed amorphous Cu–Al regions at contact zone
4. **Slice at z = 5 Å** — cross-section view of the original Al surface to isolate deposition interface
5. **Color by `von_mises`** — map per-atom von Mises stress; peak values mark the plastic deformation front
6. **Color by `pressure`** — hydrostatic pressure field; tensile (negative) regions indicate Cu–Al adhesion bonding

---

## What to Expect

### After Equilibration (Phase 0)
The Al substrate has thermalized to 300 K with random thermal motion visible.
The Cu particle remains stationary at z ≈ 40 Å. Thermo output shows
`c_mobile_temp ≈ 300 K` and `c_particle_temp ≈ 0 K`.

### During Approach (Phase 1)
`v_particle_z` in thermo decreases steadily from ~40 Å toward ~5 Å over 10 ps.
No significant stress or deformation yet — this phase confirms correct velocity initialization
and gap geometry.

### During Impact (Phase 2)
This is the most physically rich phase. The Cu particle contacts the Al surface, undergoes
severe plastic deformation (flattening), and drives a compressive stress wave into the Al
substrate. Von Mises stress peaks at the Cu–Al contact zone. Al atoms below z = 5 Å show
significant displacement. Atomic mixing across the original interface begins. Dense output
(every 50 steps) captures the deformation front.

### After Post-Impact Relaxation (Phases 3–4)
The Cu particle has spread laterally and bonded to the Al surface. A disordered Cu–Al
intermixed zone is visible at the original interface (z ≈ 5 Å). Residual compressive stress
beneath the deposition site and tensile stress at the Cu–Al adhesion periphery are visible
in the per-atom pressure field. The system approaches a new mechanical equilibrium.

---

## Common Errors and Fixes

| Error | Cause | Fix |
|-------|-------|-----|
| Atoms wrap through boundary | `boundary p p s` in X/Y | Change to `boundary s s s` |
| Substrate bows at edges | Box too narrow (±50 Å) | Extend to ±60 Å in X/Y |
| Particle never reaches substrate | Wrong gap or velocity sign | Set velocity to negative (−5.0), confirm z_particle > z_surface |
| Temperature explosion on impact | No thermostat on substrate | Ensure `fix 2 mobile_sub nvt` is active before particle release |
| `Lost atoms` | Atoms ejected beyond shrink-wrap box | Increase box Z upper bound (currently 80 Å) |
| Group error after impact | Region-based groups become stale as atoms move | Use `group ... type N` not `group ... region R` |
| von Mises undefined | Stress compute not initialized before variable | Place `compute stress_atom` before all variable definitions |
| `unfix freeze_p` crash | Fix name not defined (e.g. if already removed) | Ensure `fix freeze_p` is active at the moment of `unfix` |

---

## Extending the Simulation

| Extension | What to Change |
|-----------|---------------|
| Different dissimilar pair | Change particle lattice + mass + element; update `pair_coeff` mapping |
| Higher impact velocity | Increase `particle_velocity` magnitude (e.g. −8.0 Å/ps = 800 m/s) |
| Larger particle | Increase `particle_radius` (e.g. 20 Å); adjust particle centre z to maintain gap |
| Pre-heated substrate | Raise `substrate_temp` to 400–600 K (simulates warm spray) |
| Multiple particle impacts | Re-run from `cu_al_cs.restart`; reposition new particle above deposit |
| Oblique impact angle | Initialize particle with x and z velocity components |
| Add oxide layer | Create a thin Al₂O₃ region at z = 5–8 Å (type 3); add O–Al, O–Cu pair coeffs |
| Compute bonding fraction | Use `compute rdf` on Cu and Al in the interface region (z = 0–10 Å) |
| Quantify mixing | `compute msd` on original interface atoms to track diffusion during impact |
| Stress–strain curve | Add `compute stress/atom` reduce over substrate to get virial stress vs. time |

---

## Citation

If you use this simulation in your research, please cite:

```bibtex
@software{mishra_2026_coldspray,
  author    = {Mishra, Akshansh},
  title     = {Molecular Dynamics Simulation of Heterogeneous Cold Spray Deposition
               of Copper Particle on Aluminum Substrate Using EAM Potential},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.20517302},
  url       = {https://doi.org/10.5281/zenodo.20517302}
}
```

Plain text citation:

> Mishra, A. (2026). *Molecular Dynamics Simulation of Heterogeneous Cold Spray Deposition of Copper Particle on Aluminum Substrate Using EAM Potential*. Zenodo. https://doi.org/10.5281/zenodo.20517302

---

## Author

**Akshansh Mishra**
GitHub: https://github.com/akshansh11

---

## License

<p>
<a rel="license" href="http://creativecommons.org/licenses/by/4.0/">
<img alt="Creative Commons Licence" style="border-width:0" src="https://i.creativecommons.org/l/by/4.0/88x31.png"/>
</a>
<br/>
This work is licensed under a
<a rel="license" href="http://creativecommons.org/licenses/by/4.0/">Creative Commons Attribution 4.0 International License</a>.
</p>

You are free to:

- **Share** — copy and redistribute the material in any medium or format
- **Adapt** — remix, transform, and build upon the material for any purpose, including commercially

Under the following terms:

- **Attribution** — You must give appropriate credit to Akshansh Mishra and provide a link to this repository

Copyright 2026 Akshansh Mishra.
