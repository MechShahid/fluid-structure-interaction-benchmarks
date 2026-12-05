# Fluid-Structure Interaction Benchmark Studies

Portfolio case study based on an MSc Computational Mechanics project completed by **Mohammad Shahid** at École Centrale de Nantes in August 2020.

The project investigates partitioned fluid-structure interaction using:

- a moving and spring-mounted NACA 0012 profile;
- a two-dimensional dam-break wave impacting rigid and flexible walls.

The emphasis is on physical verification, added-mass behaviour, coupled dynamics, free-surface impact and numerical sensitivity.

## Portfolio report

The complete illustrated report is available here:

**[Open the FSI portfolio report](docs/Mohammad_Shahid_FSI_Portfolio_Report_GitHub_Edition.pdf)**

## Headline results

| Study | Result |
|---|---|
| Added-mass verification | Simulation-based coefficient `9.43` versus analytical value `9.81` |
| Difference from analytical estimate | Approximately `3.9%` |
| Dry spring-mass frequency | `0.76 Hz` |
| Coupled frequency in fluid | Approximately `0.24 Hz` |
| Dam-break loading | The flexible wall reduced the peak impact force relative to the rigid wall |
| Modal sensitivity | Four and six retained modes produced similar global responses |

## Added-mass modelling

![Accurate and approximate added-mass treatments](figures/added_mass_methods.png)

Accurate and approximate added-mass evaluations produced comparable force histories. A separate imposed-acceleration case gave a simulation-based coefficient within approximately 3.9% of the analytical flat-plate estimate.

## Spring-mounted profile

![Spring-mounted NACA 0012 response](figures/spring_oscillation.png)

The surrounding fluid increased the effective dynamic mass, reducing the oscillation frequency from the dry estimate of 0.76 Hz to approximately 0.24 Hz. The decaying displacement amplitude also shows hydrodynamic damping.

## Flexible-wall response

![Wall-tip displacement and deformed mesh](figures/flexible_wall_tip_response.png)

The wall-tip displacement reached approximately 0.06 m before decaying. The accompanying mesh view documents the deformation state near maximum displacement and also exposes the near-interface refinement limitation identified in the original study.

## Dam-break impact

![Flexible-wall dam-break sequence](figures/flexible_wall_dambreak.png)

The complete flexible-wall sequence is retained with all eight reported frames, axes, timestamps and colour scales. Structural compliance reduced the peak load and introduced a damped post-impact response.

## Numerical sensitivity

The project compared:

- grids of `20 × 30` and `40 × 50`;
- Courant numbers `1.0` and `0.3`;
- structural bases containing `3`, `4` and `6` modes.

The lower Courant number reduced the mean residual and produced smoother histories. The four- and six-mode cases gave similar global force and displacement trends. The grid comparison is a sensitivity assessment, not a formal grid-convergence claim, because only two grid levels were available.

## Methods demonstrated

- Partitioned fluid-structure interaction
- Added-mass modelling and analytical verification
- Moving-body CFD
- Free-surface volume-of-fluid modelling
- Adaptive time stepping and mesh refinement
- Modal structural representation
- Grid, time-step and modal sensitivity
- Force and displacement interpretation
- Engineering reporting and limitation assessment

## Repository structure

```text
.
|-- README.md
|-- NOTICE.md
|-- docs/
|   `-- Mohammad_Shahid_FSI_Portfolio_Report_GitHub_Edition.pdf
`-- figures/
    |-- imposed_motion_forces.png
    |-- added_mass_methods.png
    |-- added_mass_stability.png
    |-- spring_oscillation.png
    |-- flexible_wall_tip_response.png
    |-- rigid_flexible_force.png
    |-- rigid_wall_dambreak.png
    |-- flexible_wall_dambreak.png
    |-- grid_sensitivity.png
    |-- cfl_sensitivity.png
    `-- modal_sensitivity.png
```

## Scope and reproducibility

This repository documents archived course-project evidence. The commercial solver case, licensed assets and original raw numerical arrays are not distributed. The figures and reported values are preserved from the submitted project report; no unavailable data have been reconstructed.

## Author

**Mohammad Shahid**  
Computational mechanics, CFD and multiphysics modelling
