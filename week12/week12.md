<!--
author: Matthew Blacklock
version: 0.0.1
language: en
mode: Presentation
classroom: false
import: https://raw.githubusercontent.com/MINT-the-GAP/lia-board-mode/main/README.md
        ../common/templates.md
comment: KB5034 optional Week 12 online session on modelling decisions and engineering practice.
-->

# Week 12 – From Theory to Engineering Practice

@moduleTitle

- What can we model?
- How can we model efficiently?
- What can engineers achieve using FEA?

The practical activities are lecturer-led. You can join the discussion without opening ABAQUS.

## From mechanics to finite elements

| Mechanics | FE idealisation | What carries the load? |
| --- | --- | --- |
| Axial deformation | Truss | Axial tension or compression |
| Beam bending | Beam | Axial force, shear and bending according to the formulation |
| Torsion | Suitable spatial beam | Torque and twist through the section properties |
| Two-dimensional stress | Plane stress | In-plane forces, including those that bend a plate in its plane |
| Thin-walled structures | Conventional shell | Membrane forces and bending moments |

Stress transformation and failure criteria help interpret stresses from several formulations. Select the stress components and location that matter to the design.

## What each element represents

![Line, surface and volume idealisations and the relationship between axial, in-plane and bending behaviour](../week11/images/Shell_Week11_img10_ElementIdealisations.svg)<!-- style="display:block; margin:auto; max-height:32vh; width:auto;" -->

| Idealisation | Nodal motion in this module | Stress recovery and limitations |
| --- | --- | --- |
| Truss · line | Translations | Axial stress from axial strain. No bending or torsion. |
| Beam · line with a section | Translations and rotations | Section stresses from section assumptions and internal forces. Check the formulation for shear and torsion. |
| Plane stress · flat area with thickness | Two in-plane translations | In-plane stresses and in-plane bending. No out-of-plane displacement or bending. |
| Conventional shell · reference surface | Translations and rotations | Membrane and bending stresses at section points. Through-thickness normal stress is neglected. |

## Interpolation and integration

| Element | Displacement interpolation |
| --- | --- |
| Two-node truss | Linear along the line |
| Cubic beam, e.g. B33 | Cubic transverse displacement between nodes |
| Four-node quadrilateral | Bilinear in parametric coordinates |

![Four integration points in CPS4 and one integration point in CPS4R](../week10/images/PlaneStress_Week10_img03_IntegrationPoints.svg)<!-- style="display:block; margin:auto; max-height:28vh; width:auto;" -->

Integration points are where the element samples the quantities used in numerical integration. Mesh size and shape affect the strain field and its integration. Changing the integration rule does not change the number of displacement nodes.

## Live poll · Choose an element formulation

A thin-walled cylindrical component is subjected to combined axial loading and bending. The engineer wishes to determine the stress distribution around the circumference and the bending stresses through the wall.

Which formulation is most appropriate?

A. Truss  
B. Beam  
C. Plane stress  
D. Shell

{{1}}
********
**D. Shell.** The curved surface mesh can resolve changes around the circumference, and section points capture membrane and bending stresses through the wall. For overall deformation alone, a beam with suitable section properties may suffice.
********

## Engineering modelling workflow

![Engineering problem to required results, idealisation, elements and boundary conditions, discretisation, solution, verification and interpretation, and engineering decision. Feedback arrows return to the mesh and idealisation.](images/Week12_ModellingWorkflow.svg)

When an output changes with refinement, check the discretisation. When the model misses a load path or deformation mode, revisit the idealisation.

## Formula Student car

![Formula Student car displayed at the Essen Motor Show](images/Week12_FormulaStudent.jpg)<!-- style="display:block; margin:auto; max-height:38vh; width:auto;" -->

Formula Student car at Essen, Thomas Vogt, resized. [Original photograph](https://commons.wikimedia.org/wiki/File:Formula_Student_%2853435315623%29.jpg) · [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/)

**What would you need to predict?** Think about the roll cage, monocoque, suspension members and brake discs.

{{1}}
********
A cage stiffness study can start with beams. A thin monocoque may need shells to resolve load sharing. A pin-jointed suspension member may carry mainly axial load, while an offset connection can introduce bending. Disc contact, heat transfer or through-thickness stress may call for more detail than a global stiffness model.
********

## One member, several levels of detail

![Week 11 I-beam cross-section and its web and flange shell midsurfaces](../week11/images/Shell_Week11_img12_IBeamIdealisations.svg)<!-- style="display:block; margin:auto; max-height:38vh; width:auto;" -->

- **Beam:** overall deflection and section forces from a line model.
- **Shell:** stresses around web openings and across the flanges.
- **Solid:** local through-thickness response when the geometry and mesh resolve it.

What additional result would justify the extra modelling effort? See @[course(Week 11 I-beam comparison)](../week11/week11.md).

## Airbus A380 · Where does material earn its place?

The rib redesign sought to reduce mass while meeting strength and stiffness requirements. The wing model provided the global stiffness and loads. Refined rib models examined local behaviour as the design changed. [Airbus and Altair case study, figures 3–6](https://altair.co.kr/docs/default-source/resource-library/airbus-application-of-topology-sizing-and-shape-optimization-methods.pdf#page=4)

**Global loads → local detail → revise the design → recheck the requirements**

We use the same reasoning when changing vessel thickness and deciding where the bracket needs a finer mesh.

## When a linear elastic model falls short

![Three mechanisms that can change a response during loading: large displacement, changing stiffness, and surfaces coming into contact](images/Week12_NonlinearExamples.svg)

| Engineering example | What changes during loading? |
| --- | --- |
| A slender member deflects enough to change how it carries load | **Geometry.** Forces act on a changed shape. |
| A composite wall crushes and loses stiffness | **Material response.** Damage changes the stress–strain relationship. |
| A platen contacts the wall as it folds | **Contact.** The surfaces that transfer force change. |

For the visual discussion, compare the test and deformation views in the [composite crushing study](https://journals.sagepub.com/doi/full/10.1177/07316844231209103). These examples extend the context for the methods already taught.

## Research models and physical tests

| Study | Modelling decision | Comparison with evidence |
| --- | --- | --- |
| Z-pinned laminate delamination | Embedded truss elements represented the pins bridging the opening crack. | Compare the predicted crack-growth resistance with fracture tests. [Blacklock et al., 2016](https://doi.org/10.1016/j.compositesa.2016.10.008) |
| Virtual testing of 3D woven composites | Use measured textile geometry to build virtual specimens and predict strain or damage. | Compare specimen geometry or strain patterns with measured data. [Cox et al., 2013](https://researchportal.northumbria.ac.uk/en/publications/a-pipeline-approach-to-developing-virtual-tests-for-composite-mat/) · [Blacklock et al., 2016](https://researchportal.northumbria.ac.uk/en/publications/virtual-specimens-for-analyzing-strain-distributions-in-textile-c/) |
| Composite column crushing | Layered shells represent thin walls, folding and local bending. Damage and contact govern the crushing response. | Compare the collapse shape and force–displacement response with a compression test. [Composite tube modelling study](https://journals.sagepub.com/doi/full/10.1177/07316844231209103) |

## What has the evidence established?

- **Idealisation:** Does the model represent the required geometry, loads, restraints and material response?
- **Verification:** Have we solved that idealisation accurately enough for the outputs of interest?
- **Validation:** Does the model reproduce relevant physical observations within acceptable uncertainty?
- **Decision:** Is the evidence good enough to judge the engineering requirement?

**Self-check.** A corner stress changes very little after refinement. What does that tell you?

[(X)] It supports numerical convergence of that output for the chosen idealisation.
[( )] It confirms the applied load and restraint match the real structure.
[( )] It establishes that the material will remain elastic in service.
***
Convergence addresses numerical error in the chosen model. The loads, restraints, material behaviour and physical evidence need their own checks.
***

## Break

After the break, predict how a closed vessel will deform before we build the shell model.

## Pressure vessel · Predict the behaviour

![Closed cylindrical pressure vessel, 500 mm internal diameter, 1000 mm long, 4 mm wall and 2 MPa internal pressure](images/Week12_VesselProblem.svg)<!-- style="display:block; margin:auto; max-height:47vh; width:auto;" -->

Steel with $E=200$ GPa, $\nu=0.30$ and yield strength $250$ MPa. The required factor of safety is 2.

Which direction has the greater membrane stress? What is different about the load path when the vessel is closed-ended?

## Pressure vessel · Choose the idealisation

![Unannotated quarter-cylinder sector for marking symmetry planes and applied loads](images/Week12_VesselSector.svg)<!-- style="display:block; margin:auto; max-height:52vh; width:auto;" -->

Locate the three symmetry planes. What surface should we use for the shell geometry?

{{1}}
********
Use a **90° sector over half the length**, a one-eighth model. Build the shell on the **252 mm midsurface radius** and assign the wall thickness to its section. The open rim stands in for the end-cap connection.
********

## Pressure vessel · Loads and symmetry

Identify the wall pressure, the load that replaces the cap, and which motions should remain free.

{{1}}
********
- Apply pressure to the inner side of the shell. It acts radially outward.
- Apply axial edge traction at the loaded rim. The end force on the model is $p\pi r_i^2/4$ because it includes one quarter of one cap.
- On each symmetry edge restrain the translation normal to the plane and the two rotations about axes in the plane. The wall can expand radially and the loaded rim can extend axially.
********

## Pressure vessel · Mesh and results

Build and run an S4R model. Check the material axes before reading hoop and longitudinal stress. Compare SPOS and SNEG at the same point.

{{1}}
********
<!-- data-type="none" data-sortable="false" -->
| Result | Week 11 thin-wall estimate | Refined Abaqus model |
| --- | ---: | ---: |
| Hoop stress (MPa) | 125.00 | 124.93 |
| Longitudinal stress (MPa) | 62.50 | 62.02 |
| Peak von Mises stress (MPa) | 108.25 | 108.20 |
| Radial expansion (mm) | — | 0.134 |
| Full-length extension (mm) | — | 0.123 |

SPOS and SNEG stresses agree to the precision shown. The **12 × 16** verification mesh gives hoop stress within **0.16%** of the **24 × 24** mesh with matched loads. The live job uses the nominal pressure and smooth-edge approximation, so its raw results differ slightly. Even a uniform stress field needs a mesh that represents the curvature.
********

## Pressure vessel · How thin can the wall be?

The allowable von Mises stress is $250/2=125$ MPa. Predict which candidate walls meet this requirement and what you would check before choosing one.

{{1}}
********
<!-- data-type="none" data-sortable="false" -->
| Wall thickness | Peak von Mises (MPa) | Factor of safety | Wall mass change |
| --- | ---: | ---: | ---: |
| 4.0 mm | 108.20 | 2.311 | Baseline |
| 3.5 mm | 123.78 | 2.020 | −12.5% |
| 3.0 mm | 144.55 | 1.729 | −25.0% |

**3.5 mm** is the lightest tested wall that passes this membrane check. Its margin to the allowable stress is about **1.2 MPa**. These values hold the midsurface fixed. Holding the bore fixed gave the same pass/fail outcomes in the verified comparison.
********

## Accelerator pedal · Read the specimen brief

Open the **approved specimen examination paper on the module eLP** and view the accelerator pedal assembly. Use its wording and diagram for this activity.

Identify the engineering objective, required outputs and components that transfer load. Follow the path from the foot pedal through the joints and into the supports.

## Accelerator pedal · Justify an element choice

**Live response.** How would you model the foot pedal? Justify your choice of element formulation by referring to the geometry, loading, expected deformation and required results.

{{1}}
********
“Use shells because it is thin” names one property. A fuller justification, **if the specimen shows a thin surface that bends**, is “Use a shell on the reference surface so the model captures membrane and bending deformation. Check both faces near the connection if local bending stress is required.”

Apply the same reasoning to the hydraulic lever arm, base plate and nut-and-bolt connection. Check the geometry and required result in the specimen before choosing an idealisation.
********

## Accelerator pedal · Trace the load path

On the specimen assembly, mark the coordinate system, applied load, pivot, hydraulic load transfer and base restraint.

Which movement should the pivot allow? Which degrees of freedom must each connection transfer? A reference point and MPC can represent load transfer when local fastener stresses are outside the analysis objective. See @[course(Week 11 MPC tutorial)](../abaqus/Topic4/MPCs/MPCs.md).

## Accelerator pedal · Sketch a mesh

Enlarge the foot pedal in the specimen diagram. Mark where loads enter, where geometry changes and where you need to trust the stress.

- Partition to place regular elements where the geometry allows.
- Resolve the steep gradients with local refinement.
- Explain how interpolation and integration affect the result. Compare formulations on the same mesh if their influence matters.
- Check convergence of the specific displacement or stress you plan to report.

## Accelerator pedal · Change thickness

1. Establish the limits and the output that governs.
2. Build and verify a baseline mesh.
3. Vary the thickness and compare relevant outputs and mass.
4. Choose a feasible lightweight design and verify its mesh and assumptions.

Where can section properties change without redrawing the geometry? Where would a thickness change affect the physical load path or clearance?

## Accelerator pedal · Communicate a modelling strategy

Use a sketch to make the load path and restraints clear. For each component, justify the formulation from its geometry, deformation and required output. Show where to partition and refine, explain the formulation and integration choices, and state what you would verify before trusting the result.

## Bracket · A plane stress model

![L-bracket with 150 mm horizontal arm, 100 mm vertical arm, 30 mm arm width, R10 mm inside fillet, 5 mm thickness, fixed top edge and distributed 500 N end load](images/Week12_BracketProblem.svg)<!-- style="display:block; margin:auto; max-height:52vh; width:auto;" -->

Steel with $E=200$ GPa, $\nu=0.30$ and yield strength $250$ MPa. The allowable von Mises stress is **125 MPa** for a factor of safety of 2. The load acts in the plane of the bracket, with both in-plane translations fixed along the top edge.

## Bracket · Predict the critical regions

Sketch the deflected shape. Which regions need the most detail for stress? Where might the idealised boundary conditions affect the result?

{{1}}
********
The arms bend in their plane. The **radiused internal corner** creates a physical stress concentration. The termination of the fixed edge can produce a local peak driven by the support idealisation. Check these regions separately.
********

## Bracket · Does a uniform mesh suffice?

First look at downward displacement at the loaded-edge midpoint $(150,15)$ mm.

{{1-2}}
********
![Separate displacement-convergence plot for the bracket](images/Week12_Bracket_Displacement_Convergence.png)<!-- style="display:block; margin:auto; max-height:50vh; width:auto;" -->

A, B and C give **0.516**, **0.476** and **0.467 mm**. Would you accept the fine uniform mesh for deflection? Would you accept it for the yield check?
********

{{2}}
********
![Separate corner-stress convergence plot including the 125 MPa limit line](images/Week12_Bracket_Corner_Stress_Convergence.png)<!-- style="display:block; margin:auto; max-height:50vh; width:auto;" -->

A, B and C give **70.14**, **88.35** and **104.71 MPa** in the corner region. The local verification meshes approach **140 MPa**. The displacement had largely settled while the sampled corner stress was still low.
********

## Bracket · Put elements where they matter

{{0-1}}
![Five comparable bracket meshes. C is fine uniform, and D and E share a locally refined mesh.](images/Week12_Bracket_Meshes_A_to_E.png)<!-- style="display:block; margin:auto; max-height:42vh; width:auto;" -->

{{1}}
********
<!-- data-type="none" data-sortable="false" -->
| Model | Elements | End deflection magnitude (mm) | Corner von Mises (MPa) | Global factor of safety |
| --- | ---: | ---: | ---: | ---: |
| A · Coarse CPS4R | 51 | 0.516 | 70.14 | 3.49 |
| B · Medium CPS4R | 222 | 0.476 | 88.35 | 2.83 |
| C · Fine CPS4R | 825 | 0.467 | 104.71 | 2.39 |
| D · Targeted CPS4R | 480 | 0.471 | 131.71 | 1.90 |
| E · Same mesh, CPS4 | 480 | 0.451 | 136.83 | 1.83 |

D uses **42% fewer elements** than C and changes the displacement by **less than 1%**. Their stress-based decisions differ. On the shared D/E mesh, CPS4 gives the closer corner stress and the less accurate deflection.
********

## Bracket · Make the design decision

![Bracket stress contours on a common scale using the maximum saved integration-point stress per element](images/Week12_Bracket_Mises_Contours_A_to_E.png)<!-- style="display:block; margin:auto; max-height:45vh; width:auto;" -->

The resolved corner stress exceeds **125 MPa**, so this bracket fails the specified factor-of-safety requirement. Clamp stresses also changed with local refinement. Assess the physical support before relying on its local peak.

Which revision would you test first: a larger internal radius, wider arms or a thicker plate?

[Compare the displacement contours on a common scale](images/Week12_Bracket_U2_Contours_A_to_E.png)

## Return to the workflow

![Engineering modelling workflow with feedback to the idealisation and discretisation](images/Week12_ModellingWorkflow.svg)

The vessel needed the right loads and symmetry to reproduce the expected membrane behaviour. The bracket needed separate verification for displacement and stress. In both cases, the required output determined what the model had to resolve.

## Examination preparation

| Section | How to practise |
| --- | --- |
| 1 · Concepts | Explain what each formulation can represent. Use quizzes and retrieval checks to identify gaps. |
| 2 · Modelling strategy | Use the specimen to practise sketching a load path, justifying elements and restraints, and explaining meshing and verification. |
| 3 · Practical modelling and interpretation | Rebuild a familiar model, inspect reactions and outputs, and explain how you know the result is reliable. |

Use the **approved specimen paper and current exam instructions on the module eLP** for the format and arrangements. Revisit your previous lectorials and the @[course(ABAQUS tutorial library)](../abaqus/README.md).
