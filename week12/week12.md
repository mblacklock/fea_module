<!--
author: Matthew Blacklock
email: matthew.blacklock@northumbria.ac.uk
version: 1.0.1
language: en
mode: Presentation
import: https://raw.githubusercontent.com/MINT-the-GAP/lia-board-mode/main/README.md
        https://raw.githubusercontent.com/MINT-the-GAP/lia-annotation/main/README.md
        ../common/templates.md
comment: KB5034 optional Week 12 online session on modelling decisions and engineering practice.

@SolutionsHidden
<div class="week12-post-class" style="display: none;" hidden>
@end

@SolutionsVisible
<div class="week12-post-class">
@end

@Week12Solutions: @SolutionsVisible


-->

# Week 12 – From Theory to Engineering Practice

@moduleTitle

## Element assumptions and analyses

![Element map showing how truss, beam, plane stress, shell and solid idealisations relate](images/Week12_ElementMap.svg)<!-- style="display:block; margin:auto; width:auto;" -->

@Week12Solutions
<details>
<summary><strong>Completed element comparison</strong></summary>

![Element idealisations grouped by dimension. A 3D solid resolves stresses in thick parts and complex joints. For thin structures, plane stress captures in-plane stretching and bending, and shells also capture out-of-plane bending. For slender members, trusses carry axial force and beams also carry bending and recover section stresses.](images/Week12_ElementAssumptions.svg)<!-- style="display:block; margin:auto; width:100%; max-height:62vh; object-fit:contain;" -->

Use the stresses your element formulation can recover when transforming stresses or applying a failure criterion.

</details>
</div>

{{1}}
********
A thin-walled cylindrical component is subjected to combined axial loading and bending. The engineer wishes to determine the stress distribution around the circumference and the bending stresses through the wall.

Which formulation is most appropriate?

<!-- data-solution-button="3" -->
[( )] Truss
[( )] Beam
[( )] Plane stress
[(X)] Shell
****************************************
The curved shell mesh resolves changes around the circumference, and section points capture membrane and bending stresses through the wall. A beam with suitable section properties may suffice for overall deformation.
****************************************
********

## Engineering modelling workflow

![Engineering problem to required results, idealisation, elements and boundary conditions, discretisation, solution, verification and interpretation, and engineering decision. Feedback arrows return to the mesh and idealisation.](images/Week12_ModellingWorkflow.svg)<!-- style="display:block; margin:auto;" -->

When an output changes with refinement, check the discretisation. If the predicted load distribution or deformed shape looks unrealistic, check the element choice, connections, loads and supports.

- **Idealisation:** Does the model represent the required geometry, loads, restraints and material response?
- **Verification:** Have we solved that idealisation accurately enough for the outputs of interest?
- **Validation:** Does the model reproduce relevant physical observations within acceptable uncertainty?
- **Decision:** Is the evidence good enough to judge the engineering requirement?

{{1}}
********
**Self-check.** A corner stress changes very little after refinement. What does that tell you?

[(X)] It supports numerical convergence of that output for the chosen idealisation.
[( )] It confirms the applied load and restraint match the real structure.
[( )] It establishes that the material will remain elastic in service.
***
Convergence addresses numerical error in the chosen model. The loads, restraints, material behaviour and physical evidence need their own checks.
***
********

## Examination preparation

**Examination format**

- Check your timetable for the examination date, time and room.
- Duration: 3 hours + 15 minutes upload time.
- Partially open book: four sides of A4 notes, either typed or handwritten.
- You will have access to:
  - The module eLP site,including weekly content (headphones are not permitted; you will not be able to play the sound of the videos)
  - ABAQUS
  - MS Word
- Electronic calculators are permitted.
- Internet access outside Blackboard and personal electronic devices, including headphones, are prohibited.
- The examination accounts for 70% of your overall module mark.

<!-- data-type="none" data-sortable="false" -->
| Section | Marks | Suggested time |
| --- | ---: | ---: |
| 1 – Short-form questions | 30 | 30 mins |
| 2 – Model setup for a real structure | 30 | 30 mins |
| 3 – ABAQUS modelling and analysis | 40 | 90 mins |

{{1}}
********
**Answering and submitting your examination**

<!-- data-type="none" data-sortable="false" -->
| Section | Questions | Answer method |
| --- | --- | --- |
| 1 | 1–15 | Blackboard test |
| 2 | 16 | Pink answer booklet |
| 3 | 17 | ABAQUS: MS Word document uploaded to Blackboard, Analytical Calc: Pink booklet |

- Answer all questions.
- Clearly label your answer booklet pages with the relevant question number.
- Use MS Word to present your ABAQUS results and answer Question 17.
- Non-ABAQUS parts of Question 17 may also be answered in the pink answer booklet.
- Name your uploaded file `KB5034_Q17_1234`, replacing `1234` with the last four digits of your student number.
- Ensure all files have uploaded correctly before submitting the Blackboard test.

********

{{2}}
********
**Examination advice**

- If you cannot immediately answer a question, move on and return to it later.
- Be concise, but provide enough detail to justify your answers.
- Use clear and precise technical report-style writing.
- Explain your modelling assumptions.
- Use sketches to support your explanations and clarify modelling decisions.
- Draw coordinate systems when discussing boundary conditions.
- Justify your choice of elements, loads, restraints and meshing strategy.
- Interpret your results rather than simply reporting numerical values.
- You do not need to memorise ABAQUS command syntax, but you should understand the keywords (e.g. `*BOUNDARY`, `*CLOAD`) and what they do.
- Revisit the weekly material, lectorial problems and quizzes.
- Attempt the sample examination paper on the module eLP.

********

## Discussion: Element choices in engineering models

{{0-1}}
********
**Formula Student**

<figure style="margin:0; display:inline-block; width:100%; vertical-align:middle; text-align:center;"><img src="images/Week12_Formula_Student_GRM.png" alt="Meshed Formula Student car showing the different component idealisations" style="display:block; margin:auto; max-width:100%; max-height:52vh; width:auto; height:auto; object-fit:contain;"></figure>

<p style="text-align:center; font-size:.8em; margin:.3em 0 .6em;">Original FE model image courtesy of GRM Consulting UK.</p>

Can you determine which element types are used for the monocoque, roll cage, wishbones and brake discs?
********

{{1-2}}
********
**Boeing 737**

<figure style="margin:0; display:inline-block; width:100%; vertical-align:middle; text-align:center;"><img src="images/Week12_Boeing737_ASIDI.jpeg" alt="Meshed Boeing 737 fuselage and detailed structural components" style="display:block; margin:auto; max-width:100%; max-height:53vh; width:auto; height:auto; object-fit:contain;"></figure>

<p style="text-align:center; font-size:.8em; margin:.3em 0 .6em;">Aircraft structural model, ASIDI, as credited on the original slide.</p>

Can you determine which element types are used for the fuselage, landing gear and floor frame?
********

{{2}}
********
**The same I-beam modelled three ways**

![The actual Week 11 B33 beam, S4R shell and C3D8I solid meshes side by side](images/Week12_IBeam_FE_Meshes.png)<!-- style="display:block; margin:auto; width:96%; max-height:45vh; object-fit:contain;" -->

Which mesh can resolve the stress around a web opening? When would you also need the stress variation through the thickness?

See @[course(Week 11 I-beam comparison)](../week11/week11.md#18).
********

## Section 2 practice: Accelerator pedal

**Model setup for an engineering structure**

<details>
<summary><strong>Assembly and problem data</strong></summary>

Shown below is an assembly of an accelerator with labelled components. The assembly consists of: foot pedal (i), hydraulic lever arm (ii), base plate (iii), nut & bolt (iv). The base plate is firmly fixed to the floor of the vehicle. The pedal is connected to the base plate via a bolt which allows the pedal to rotate freely about the x-axis. The pedal is also connected to the hydraulic reservoir via a pivot. The pivot fixes translational degrees-of-freedom, but allows the pedal to freely rotate in all directions (pivot bolt is not shown).

- The pedal has a constant thickness of 5mm, while the overall length of the pedal is 250mm.
- The hole diameters in the foot pedal are 5 & 15mm for the small and large holes.
- The base plate can be considered thick compared to the foot pedal.
- Part (iv), the nut and bolt, can be considered overdesigned and therefore a detailed stress analysis of it is not required.
- Part (ii), the hydraulic lever arm, can only deform axially.

</details>

![Accelerator assembly showing the foot pedal, hydraulic lever arm, base plate, nut and bolt, fixing bolt holes, and pedal force direction](images/Week12_AcceleratorPedal_Assembly.png)<!-- style="display:block; margin:auto; width:40%;" -->

Stress analysis is required of the pedal component for normal foot operation when the pedal cannot be compressed any further. The direction of the pedal force is indicated on the diagram.

Explain how you would set up a finite element model to efficiently analyse this structure. Describe and justify the element types you would use for the foot pedal, hydraulic lever arm and base plate (they can be different) and explain loads and boundary conditions. Explain how you would model the nut & bolt. Explain and justify your meshing strategy for each component referring to the underlying element formulation.

Finite element models are commonly used to optimise geometric features within a structure. Explain the process you would use to efficiently optimise the thickness of the foot pedal based on the element you have chosen.

## Section 3 Practice: Pressure vessel

**Engineering problem**

![Closed cylindrical vessel with a 500 mm bore, 1000 mm wall length, 4 mm initial thickness and 2 MPa internal pressure](images/Week12_VesselProblem.svg)<!-- style="display:block; margin:auto; max-width:100%; max-height:42vh; width:auto; object-fit:contain;" -->

**Objective.** Minimise the cylindrical wall thickness whilst maintaining a factor of safety of at least **2** against yielding.

Steel with $E=200$ GPa, $\nu=0.30$ and yield strength $250$ MPa.

{{1}}
********
**Model idealisation**

![The closed vessel becomes an open cylinder, then a 252 mm radius shell midsurface, then a 90-degree sector over the 500 mm half-length](images/Week12_VesselIdealisation.svg)<!-- style="display:block; margin:auto; max-width:100%; max-height:54vh; width:auto; object-fit:contain;" -->

Assign the **4 mm** thickness to the shell section. How does the thrust from the removed cap reach the wall?
********

{{2}}
********
**Loads and boundary conditions**

![Global axes and the XSYMM, YSYMM and ZSYMM edges, with radial pressure and an axial edge traction representing one quarter of the cap thrust](images/Week12_VesselLoads.svg)<!-- style="display:block; margin:auto; max-width:100%; max-height:37vh; width:auto; object-fit:contain;" -->

On each symmetry edge, restrain normal translation and the two rotations about axes in the plane. Radial expansion and axial extension at the loaded rim are free.

The internal pressure acting on the end cap generates an axial force. This force is transferred into the cylindrical wall through the cap-to-wall connection. By replacing the end cap with an equivalent distributed edge load, we preserve the axial load path without explicitly modelling the cap.

**Equivalent axial force on the quarter model.** $F_z=p\pi r_i^2/4=(2.0\,\mathrm{N/mm^2})\pi(250\,\mathrm{mm})^2/4\approx\mathbf{98.2\,\mathrm{kN}}$.

**Equivalent distributed edge load.** $q_z=F_z/(\pi R_m/2)=98{,}175\,\mathrm{N}/[\pi(252\,\mathrm{mm})/2]\approx\mathbf{248.0\,\mathrm{N/mm}}$ in $+z$, using the smooth midsurface rim.

Apply an internal pressure of 2 MPa to the shell face and a distributed edge load of 248 N/mm in the positive \(z\) direction to the end rim.

********

{{4}}
********
**Mesh and deformed shape · refined 4 mm Abaqus reference**

<figure style="margin:0; display:inline-block; width:48%; vertical-align:top; text-align:center;"><img src="images/Week12_Vessel_Abaqus_Mesh.png" alt="Native Abaqus view of the refined one-eighth shell mesh" style="display:block; margin:auto; width:100%; max-height:42vh; object-fit:contain;"><figcaption>24 × 24 S4R mesh</figcaption></figure> <figure style="margin:0; display:inline-block; width:48%; vertical-align:top; text-align:center;"><img src="images/Week12_Vessel_Abaqus_Deformed.png" alt="Abaqus overlay of the magnified deformed shell outline in green and the undeformed outline in black" style="display:block; margin:auto; width:100%; max-height:42vh; object-fit:contain;"><figcaption>Deformed outline in green · displacements magnified 500×</figcaption></figure>

Radial expansion **0.134 mm** · full-length extension **0.123 mm**.
********

{{5}}
********
<div style="display:flex; justify-content:center; align-items:flex-start; gap:1%;">

  <figure style="width:33%; margin:0; text-align:center;">
    <img src="images/Week12_Vessel_Abaqus_Hoop.png" style="width:100%; height:250px; object-fit:contain;">
    <figcaption>Hoop stress, S11 (MPa)</figcaption>
  </figure>

  <figure style="width:33%; margin:0; text-align:center;">
    <img src="images/Week12_Vessel_Abaqus_Longitudinal.png" style="width:100%; height:250px; object-fit:contain;">
    <figcaption>Longitudinal stress, S22 (MPa)</figcaption>
  </figure>

  <figure style="width:33%; margin:0; text-align:center;">
    <img src="images/Week12_Vessel_Abaqus_Mises.png" style="width:100%; height:250px; object-fit:contain;">
    <figcaption>von Mises stress (MPa)</figcaption>
  </figure>

</div>
********

{{6}}
********
**Stress verification**

<!-- data-type="none" data-sortable="false" -->
| Stress (MPa) | Week 11 thin-wall estimate | Refined Abaqus |
| --- | ---: | ---: |
| Hoop | $\sigma_\theta = \frac{pr}{t} = \frac{pD}{2t} = $ 125.00 | 124.93 |
| Longitudinal | $\sigma_z = \frac{pr}{2t} = \frac{pD}{4t} = $ 62.50 | 62.02 |
| Peak von Mises | $\sigma_{\mathrm{VM}} = \sqrt{\sigma_\theta^2 + \sigma_z^2 - \sigma_\theta\sigma_z} = \frac{\sqrt{3}\,pr}{2t} = $ 108.25 | 108.20 |

The Abaqus stresses agree with thin-wall theory within **1%**. Hoop stress is about twice the longitudinal stress.

The **SPOS** and **SNEG** stresses agree to the precision shown. The similar stresses on both faces and the nearly uniform contours indicate membrane behaviour with negligible bending.

With matched loads, the $12\times16$ mesh gives a hoop stress **0.16%** below the $24\times24$ result.
********

{{7}}
********
**Thickness optimisation**

The initial analysis shows that the 4 mm wall satisfies the required factor of safety of 2. Can we reduce the wall thickness to save mass?
- How would you investigate this efficiently using the existing shell model?
- What effect would reducing the thickness have on the stresses?
- Investigate wall thicknesses of 3.5 mm and 3.0 mm against the allowable von Mises stress of 125 MPa.
********

{{8}}
********
**Thickness comparison**

<!-- data-type="none" data-sortable="false" -->
| Wall thickness | Peak von Mises (MPa) | Factor of safety | Wall mass change |
| --- | ---: | ---: | ---: |
| 4.0 mm | 108.20 | 2.311 | Baseline |
| 3.5 mm | 123.78 | 2.020 | −12.5% |
| 3.0 mm | 144.55 | 1.729 | −25.0% |

**Efficient comparison.** With the midsurface fixed, reuse the mesh and edit the shell section thickness. Update the equivalent loads for the changed bore.

**Decision.** **3.5 mm** is the lightest tested wall that passes. It saves **12.5%** of the wall mass, with only **1.2 MPa** to spare. Take it forward as a candidate. Check minimum as-built thickness and local stresses at the cap junction before recommending it for service.
********

{{9}}
********
Having completed the finite element analysis, was FEA necessary for this problem? Under what circumstances would it become necessary?
********

## Section 3 practice: Plane stress bracket

![L-bracket with 150 mm horizontal arm, 100 mm vertical arm, 30 mm arm width, R10 mm inside fillet, 5 mm thickness, fixed top edge and distributed 500 N end load](images/Week12_BracketProblem.svg)<!-- style="display:block; margin:auto; width:50%;" -->

Steel with $E=200$ GPa, $\nu=0.30$ and yield strength $250$ MPa. The allowable von Mises stress is **125 MPa** for a factor of safety of 2. The load acts in the plane of the bracket, with both in-plane translations fixed along the top edge.

Sketch the deflected shape. Which regions need the most detail for stress? Where might the idealised boundary conditions affect the result?

{{1}}
********

**Engineering investigation**

**1. How would you determine critical regions of interest?**

<figure style="margin:0; display:inline-block; width:48%; vertical-align:top; text-align:center;"><img src="images/Week12_Bracket_Abaqus_CoarseMesh.png" alt="Abaqus coarse bracket mesh" style="display:block; margin:auto; max-width:100%; max-height:52vh; width:auto; height:auto; object-fit:contain;"><figcaption style="font-size:.85em;">Coarse mesh · CPS4R</figcaption></figure> <figure style="margin:0; display:inline-block; width:48%; vertical-align:top; text-align:center;"><img src="images/Week12_Bracket_Abaqus_CoarseStress.png" alt="Abaqus coarse von Mises stress contour on the undeformed bracket" style="display:block; margin:auto; max-width:100%; max-height:52vh; width:auto; height:auto; object-fit:contain;"><figcaption style="font-size:.85em;">Coarse von Mises stress (MPa)</figcaption></figure>

Where does the coarse result suggest you should look more closely?
********

{{2}}
********
**2. How would you partition the structure?**

<figure style="margin:0; display:inline-block; width:48%; vertical-align:top; text-align:center;"><img src="images/Week12_Bracket_Abaqus_RefinedMesh.png" alt="Abaqus mesh graded towards the bracket fillet" style="display:block; margin:auto; max-width:100%; max-height:52vh; width:auto; height:auto; object-fit:contain;"><figcaption style="font-size:.85em;">Locally refined mesh · CPS4R</figcaption></figure> <figure style="margin:0; display:inline-block; width:48%; vertical-align:top; text-align:center;"><img src="images/Week12_Bracket_Abaqus_FilletMesh.png" alt="Magnified Abaqus mesh at the internal fillet" style="display:block; margin:auto; max-width:100%; max-height:52vh; width:auto; height:auto; object-fit:contain;"><figcaption style="font-size:.85em;">Refined mesh at the fillet</figcaption></figure>

Use the partitions to concentrate smaller elements around the fillet. CPS4R uses one integration point per element. What could change if you used four-point CPS4 on the same mesh?
********

{{3}}
********
**3. Which outputs would you analyse?**

<figure style="margin:0; display:inline-block; width:48%; vertical-align:top; text-align:center;"><img src="images/Week12_Bracket_Abaqus_RefinedStress.png" alt="Abaqus refined von Mises stress contour on the undeformed bracket" style="display:block; margin:auto; max-width:100%; max-height:52vh; width:auto; height:auto; object-fit:contain;"><figcaption style="font-size:.85em;">Refined von Mises stress (MPa)</figcaption></figure> <figure style="margin:0; display:inline-block; width:48%; vertical-align:top; text-align:center;"><img src="images/Week12_Bracket_Abaqus_VerticalDisplacement.png" alt="Abaqus refined vertical displacement contour, U2" style="display:block; margin:auto; max-width:100%; max-height:52vh; width:auto; height:auto; object-fit:contain;"><figcaption style="font-size:.85em;">Refined vertical displacement (mm)</figcaption></figure>

Check von Mises stress at the fillet and near the fixed edge. Read vertical displacement at the midpoint of the loaded edge.

<details>
<summary><strong>Enlarged views of the fillet, fixed edge and loaded end</strong></summary>

<figure style="margin:0; display:inline-block; width:48%; vertical-align:top; text-align:center;"><img src="images/Week12_Bracket_Abaqus_FilletStress.png" alt="Abaqus close-up of von Mises stress at the internal fillet" style="display:block; margin:auto; max-width:100%; max-height:52vh; width:auto; height:auto; object-fit:contain;"><figcaption style="font-size:.85em;">Fillet · von Mises stress (MPa)</figcaption></figure> <figure style="margin:0; display:inline-block; width:48%; vertical-align:top; text-align:center;"><img src="images/Week12_Bracket_Abaqus_SupportStress.png" alt="Abaqus close-up of von Mises stress near the fixed edge" style="display:block; margin:auto; max-width:100%; max-height:52vh; width:auto; height:auto; object-fit:contain;"><figcaption style="font-size:.85em;">Fixed edge · von Mises stress (MPa)</figcaption></figure>

<figure style="margin:0; display:inline-block; width:100%; vertical-align:top; text-align:center;"><img src="images/Week12_Bracket_Abaqus_LoadedEndDisplacement.png" alt="Abaqus close-up of vertical displacement at the loaded end" style="display:block; margin:auto; max-width:100%; max-height:52vh; width:auto; height:auto; object-fit:contain;"><figcaption style="font-size:.85em;">Loaded end · vertical displacement (mm)</figcaption></figure>

</details>
********

{{4}}
********
**4. Does the structure meet the design requirements? What are your recommendations?**

<figure style="margin:0; display:inline-block; width:48%; vertical-align:top; text-align:center;"><img src="images/Week12_Bracket_Abaqus_CoarseStress.png" alt="Abaqus coarse von Mises stress contour on the undeformed bracket" style="display:block; margin:auto; max-width:100%; max-height:52vh; width:auto; height:auto; object-fit:contain;"><figcaption style="font-size:.85em;">Coarse von Mises stress (MPa)</figcaption></figure> <figure style="margin:0; display:inline-block; width:48%; vertical-align:top; text-align:center;"><img src="images/Week12_Bracket_Abaqus_RefinedStress.png" alt="Abaqus refined von Mises stress contour on the undeformed bracket" style="display:block; margin:auto; max-width:100%; max-height:52vh; width:auto; height:auto; object-fit:contain;"><figcaption style="font-size:.85em;">Refined von Mises stress (MPa)</figcaption></figure>

**Peak stress at the fillet:** coarse **70.14 MPa**, locally refined **131.71 MPa**, allowable **125 MPa**.

The locally refined result exceeds the allowable stress for the specified factor of safety. Consider a larger fillet radius, wider arms or a thicker plate. Check the fillet, support and deflection again after a design change.

<details>
<summary><strong>Supplementary: Convergence and the five-model comparison</strong></summary>

<figure style="margin:0; display:inline-block; width:100%; vertical-align:top; text-align:center;"><img src="images/Week12_Bracket_Abaqus_DisplacementConvergence.png" alt="Abaqus XY plot comparing midpoint displacement for the meshes" style="display:block; margin:auto; max-width:100%; max-height:52vh; width:auto; height:auto; object-fit:contain;"><figcaption style="font-size:.85em;">Downward displacement at the loaded-edge midpoint $(150,15)$ mm</figcaption></figure>

A, B and C give **0.516**, **0.476** and **0.467 mm**. The displacement had largely settled by C. The green points are separate local mesh checks. They use different distributions of elements near the fillet and along the arms.

<figure style="margin:0; display:inline-block; width:100%; vertical-align:top; text-align:center;"><img src="images/Week12_Bracket_Abaqus_StressConvergence.png" alt="Abaqus XY plot comparing corner stresses against the 125 MPa allowable value" style="display:block; margin:auto; max-width:100%; max-height:52vh; width:auto; height:auto; object-fit:contain;"><figcaption style="font-size:.85em;">Corner stress convergence</figcaption></figure>

A, B and C give **70.14**, **88.35** and **104.71 MPa** in the corner region. The finer local checks approach **140 MPa**. Mesh adequacy depends on which result you need.

<!-- data-type="none" data-sortable="false" -->
| Model | Elements | Downward midpoint deflection (mm) | Corner von Mises (MPa) | Global factor of safety |
| --- | ---: | ---: | ---: | ---: |
| A · Coarse CPS4R | 51 | 0.516 | 70.14 | 3.49 |
| B · Medium CPS4R | 222 | 0.476 | 88.35 | 2.83 |
| C · Fine CPS4R | 825 | 0.467 | 104.71 | 2.39 |
| D · Targeted CPS4R | 480 | 0.471 | 131.71 | 1.90 |
| E · Same mesh, CPS4 | 480 | 0.451 | 136.83 | 1.83 |

D uses **42% fewer elements** than C and changes the displacement by **less than 1%**. Their stress-based decisions differ. On the shared D/E mesh, CPS4 gives the closer corner stress and the less accurate deflection.

The reported corner stresses are maximum saved integration-point values in the same corner region. Model A’s global peak is **71.72 MPa** and occurs in the vertical arm. The clamp stress also changes with local refinement. Check the physical support before relying on its local peak.

</details>
********

## What can you model now?

You can use the modelling techniques from this module to analyse structures like these.

<figure style="margin:0; display:grid; grid-template-columns:1.25fr .8fr 1.6fr; gap:.4em; align-items:center;">
  <img src="images/Week12_Applications_Bridge.jpeg" alt="Finite element model of a truss bridge, credited to SimScale" style="display:block; width:100%; max-height:56vh; object-fit:contain;">
  <img src="images/Week12_Applications_Tower.png" alt="Finite element results for a tower with diagonal bracing" style="display:block; width:100%; max-height:56vh; object-fit:contain;">
  <div style="display:grid; gap:.4em;">
    <img src="images/Week12_Applications_Crack.png" alt="Finite element meshes of a cracked specimen with close-ups of the crack tip" style="display:block; width:100%; max-height:28vh; object-fit:contain;">
    <img src="images/Week12_Applications_Aircraft.png" alt="Aircraft stress contours near the wing root, credited to expertfea.com" style="display:block; width:100%; max-height:28vh; object-fit:contain;">
  </div>
</figure>

## Where next?

Build on the finite element modelling skills you developed in KB5034.

{{1}}
********

**Level 5 – Apply FEA to your own designs**

**KB5039 Integrative Engineering Approaches** · Design, analyse, manufacture and test a wing structure.

<figure style="margin:0; text-align:center;"><img src="images/Week12_KB5029_Wing.png" alt="Abaqus simulation of a wing structure above a photograph of the manufactured wing" style="display:block; margin:auto; max-width:100%; max-height:56vh; width:auto; height:auto; object-fit:contain;"></figure>

********

{{2}}
********

**Level 6 – Analyse more complex engineering systems**

- **KB6056 Mechanics of Continuous Systems** · 3D elements, multiple parts and buckling.
- **KB6055 Vibration and Control / KB6061 Vehicle Dynamics and Control** · Vibration and dynamic behaviour.

<figure style="margin:0;">
  <div style="display:grid; grid-template-columns:1fr 1fr; gap:.4em; align-items:center;">
    <div style="display:grid; gap:.4em;">
      <img src="images/Week12_Student_SuspensionBridge.png" alt="Student finite element mesh of a suspension bridge" style="display:block; width:100%; max-height:23vh; object-fit:contain;">
      <img src="images/Week12_Student_Component.png" alt="Student von Mises stress results for a component with lugs, including a close-up" style="display:block; width:100%; max-height:23vh; object-fit:contain;">
    </div>
    <img src="images/Week12_Student_Fuselage.png" alt="Student von Mises stress results around an opening in a meshed fuselage" style="display:block; width:100%; max-height:36vh; object-fit:contain;">
  </div>
</figure>

********

{{3}}
********

**Level 7 – Advanced analysis and design**

<details open>
<summary><strong>KB7059 Advanced Stress and Structural Analysis</strong> · Plasticity, fracture and fatigue</summary>

The axial behaviour you modelled with trusses can represent Z-pins bridging a crack in a composite laminate.

<figure style="margin:0; display:inline-block; width:48%; vertical-align:middle; text-align:center;"><img src="images/Week12_ZPinned_Model.png" alt="Double-cantilever test geometry and model of pins bridging the open crack" style="display:block; margin:auto; max-width:100%; max-height:30vh; width:auto; height:auto; object-fit:contain;"><figcaption style="font-size:.82em;">Double-cantilever beam model</figcaption></figure> <figure style="margin:0; display:inline-block; width:48%; vertical-align:middle; text-align:center;"><video controls playsinline preload="metadata" aria-label="Original ABAQUS simulation" src="videos/Week12_ZPinned_Simulation.mp4" poster="images/Week12_ZPinned_Poster.png" style="display:block; margin:auto; max-width:100%; max-height:30vh;"></video><figcaption style="font-size:.82em;">Original ABAQUS simulation</figcaption></figure>
[Blacklock et al., 2016 · Mode I delamination resistance](https://doi.org/10.1016/j.compositesa.2016.10.008)

</details>

<details>
<summary><strong>KB7062 Engineering Optimisation and Design</strong> · Structural optimisation and generative design</summary>

**Rib hardware and optimised designs**

<figure style="margin:0; display:inline-block; width:48%; vertical-align:middle; text-align:center;"><img src="images/Week12_A380_Rib.jpeg" alt="Manufactured rib from the original A380 slide" style="display:block; margin:auto; max-width:100%; max-height:38vh; width:auto; height:auto; object-fit:contain;"><figcaption style="font-size:.82em;">Rib hardware</figcaption></figure> <figure style="margin:0; display:inline-block; width:48%; vertical-align:middle; text-align:center;"><img src="images/Week12_A380_Optimisation_Figure.png" alt="Set of topology-, size- and shape-optimised A380 leading-edge ribs" style="display:block; margin:auto; max-width:100%; max-height:43vh; width:auto; height:auto; object-fit:contain;"><figcaption style="font-size:.82em;">Optimised leading-edge ribs</figcaption></figure>


In the Airbus A380 case study, the global wing model supplies loads to a refined rib model. Engineers use it to reduce mass while meeting strength and stiffness requirements.

<figure style="margin:0; display:inline-block; width:48%; vertical-align:middle; text-align:center;"><img src="images/Week12_A380_Local1_Figure.png" alt="Global wing-box model with magnified locally refined wing-box mesh" style="display:block; margin:auto; max-width:100%; max-height:45vh; width:auto; height:auto; object-fit:contain;"><figcaption style="font-size:.82em;">Global wing-box model and local refinement</figcaption></figure> <figure style="margin:0; display:inline-block; width:48%; vertical-align:middle; text-align:center;"><img src="images/Week12_A380_Local2_Figure.png" alt="Two optimised wing-box rib designs calculated under multiple loads" style="display:block; margin:auto; max-width:100%; max-height:43vh; width:auto; height:auto; object-fit:contain;"><figcaption style="font-size:.82em;">Optimised local rib designs</figcaption></figure>
</details>

********

{{4}}
********

**PhD – Developing new modelling capabilities**

Damage modelling and advanced FE methods.

<details open>
<summary><strong>Woven composites · Virtual testing</strong></summary>

Turn measured fibre-bundle geometry into a virtual specimen to investigate local strains and damage.

<figure style="margin:0; display:inline-block; width:100%; vertical-align:middle; text-align:center;"><img src="images/Week12_Woven_Geometry.png" alt="Experimental micro-computed tomography, one-dimensional fibre bundle representation, and 3D woven specimen mesh" style="display:block; margin:auto; max-width:100%; max-height:40vh; width:auto; height:auto; object-fit:contain;"></figure>

<figure style="margin:0; display:inline-block; width:48%; vertical-align:middle; text-align:center;"><img src="images/Week12_Woven_Pro.png" alt="Discrete-element simulation of damage in a textile composite" style="display:block; margin:auto; max-width:100%; max-height:39vh; width:auto; height:auto; object-fit:contain;"><figcaption style="font-size:.82em;">Discrete element modelling · Pro et al.</figcaption></figure> <figure style="margin:0; display:inline-block; width:48%; vertical-align:middle; text-align:center;"><img src="images/Week12_Woven_Yang.png" alt="Measured textile geometry and augmented finite element simulation fields" style="display:block; margin:auto; max-width:100%; max-height:49vh; width:auto; height:auto; object-fit:contain;"><figcaption style="font-size:.82em;">Augmented finite element method · Yang et al.</figcaption></figure>

[Cox et al., 2013 · Virtual testing pipeline](https://researchportal.northumbria.ac.uk/en/publications/a-pipeline-approach-to-developing-virtual-tests-for-composite-mat/) · [Blacklock et al., 2016 · Virtual specimens](https://researchportal.northumbria.ac.uk/en/publications/virtual-specimens-for-analyzing-strain-distributions-in-textile-c/)

</details>

<details>
<summary><strong>Composite column · Compare nonlinear crushing with a physical test</strong></summary>

Layered shells capture the folding walls. Large changes in shape, contact and material damage affect the response. Compare the simulation with the compression test.

<figure style="margin:0; display:inline-block; width:48%; vertical-align:middle; text-align:center;"><video controls playsinline preload="metadata" aria-label="Shell model simulation" src="videos/Week12_Crushing_Simulation.mp4" poster="images/Week12_Crushing_Simulation_Poster.jpeg" style="display:block; margin:auto; max-width:100%; max-height:40vh;"></video><figcaption style="font-size:.82em;">Shell model simulation</figcaption></figure> <figure style="margin:0; display:inline-block; width:48%; vertical-align:middle; text-align:center;"><video controls playsinline preload="metadata" aria-label="Physical compression test" src="videos/Week12_Crushing_Test.mp4" poster="images/Week12_Crushing_Test_Poster.jpeg" style="display:block; margin:auto; max-width:100%; max-height:40vh;"></video><figcaption style="font-size:.82em;">Physical compression test</figcaption></figure>

<p style="text-align:center; font-size:.8em; margin:.3em 0 .6em;">Original experimental video courtesy of CRC-ACS.</p>

</details>

********