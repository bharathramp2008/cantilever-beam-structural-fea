# Cantilever Beam — Structural FEA and Analytical Validation

**Independent Mechanical Engineering Project | Autodesk Fusion**

## Project Overview

This project investigates the structural behaviour of a rectangular cantilever beam through computer-aided design, finite element analysis (FEA), and analytical beam theory.

Seven Autodesk Fusion static-stress studies were completed to investigate mesh refinement, load variation, and material selection.

## Software Used

- Autodesk Fusion — CAD modelling and static structural FEA
- Microsoft Excel — Engineering graphs and numerical comparisons

## Model Specifications

| Parameter | Value |
|---|---|
| Beam dimensions | 300 × 25 × 10 mm |
| Boundary condition | One end fully fixed |
| Loading | Transverse force applied near the free end |
| Baseline force | 100 N |
| Materials | Aluminium 6061-T6 and mild steel |
| Analysis type | Linear static FEA |

## Investigations

### 1. Mesh Refinement

Three studies were conducted using meshes containing:

- 3,600 tetrahedral elements
- 14,400 tetrahedral elements
- 54,000 tetrahedral elements

The maximum displacement changed by approximately 0.035% between the final two meshes, indicating good numerical stability for this response quantity. Peak stress remained more sensitive to mesh refinement.

### 2. Load Variation

| Load (N) | Maximum Displacement (mm) | Maximum Von Mises Stress (MPa) |
|---|---|---|
| 50 | 2.895 | 35.686 |
| 100 | 5.789 | 71.373 |
| 150 | 8.684 | 107.059 |
| 200 | 11.578 | 142.739 |

The linear-static results demonstrated an approximately proportional relationship between applied force, stress, and displacement.

### 3. Material Comparison

At 100 N:

| Parameter | Aluminium 6061-T6 | Mild Steel |
|---|---|---|
| Young's modulus | 72.7 GPa | 220 GPa |
| Maximum displacement | 5.789 mm | 1.917 mm |
| Maximum Von Mises stress | 71.373 MPa | 70.108 MPa |
| Minimum safety factor | 4.385 | 2.953 |

Mild steel reduced the predicted displacement by approximately 66.9%, while the selected aluminium material had a higher yield-based safety factor.

## Analytical Validation

Euler–Bernoulli beam theory was used to estimate cantilever deflection and nominal bending stress.

The approximate analytical free-tip deflection for the near-tip load was 5.868 mm, compared with a maximum total FEA displacement of 5.789 mm.

The numerical difference was approximately 1.35%. This is an approximate comparison rather than a strict pointwise validation, since the displacement definitions and load idealizations differ.

## Engineering Limitations

- The simulations use a linear-static model.
- Peak stresses near the fixed support remain mesh-sensitive.
- The fully fixed support is an idealized boundary condition.
- Geometric nonlinear effects were not independently assessed.
- No physical experimental validation was performed.

## Project Files

- `Cantilever_Beam_Final_Technical_Portfolio_REVISED.pdf` — Complete technical report
- `Cantilever_Beam_Engineering_Graphs_REVISED.xlsx` — Engineering graphs and numerical results
- `Cantilever_Beam_Analytical_Validation.pdf` — Analytical calculations
- `Cantilever_Beam_Simulation_Results_Summary_REVISED.pdf` — Seven-study summary
- `Cantilever_Beam_Aluminium_v1.f3d` — Editable CAD model
- `screenshots_proof.zip` — Original simulation screenshots

## Conclusion

This project demonstrates foundational experience in parametric CAD modelling, finite element analysis, mesh refinement, analytical mechanics, material comparison, and engineering documentation.

**Project type:** Independent student computational engineering investigation.
