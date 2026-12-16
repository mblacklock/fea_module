# Week 12 teaching notes

Version 0.0.1 is a draft for review and rehearsal. This is an optional online Teams session, with about 50 live attendees expected from a cohort of 150. Use LiaScript as the lesson, Teams for the meeting and recording, a LiaScript retrieval question and Microsoft Forms in Teams for the pedal response, OneNote for annotation and ABAQUS for lecturer demonstrations. Students can complete the session without running ABAQUS. The session consolidates taught methods and uses research examples to show how they extend to engineering practice.

## Running order

| Segment | Allowance | Where to spend the time |
| --- | ---: | --- |
| Module synthesis | 20 min | Use the 3D, 2D and 1D synthesis slide to compare idealisations, then use the shell multiple-choice question and introduce the workflow. |
| Engineering examples for Section 2 | 5 min | Use Formula Student or the Boeing 737 to identify element choices before asking students to propose their own. |
| Accelerator pedal | 25 min | Show the specimen assembly and question on page 5. Collect a foot pedal justification, then sketch loads and compare modelling options. |
| Break | 10 min | Prepare ABAQUS and the sector sketch. |
| Pressure vessel | 30 min | Build the reduced S4R model live, then compare it with the hand estimate and prepared thickness results. |
| Plane stress bracket | 25 min | Use the existing Abaqus views to move from the coarse result to a refined mesh and a design decision. |
| Where next? | 15 min | Show how the module’s methods extend to optimisation, composites and nonlinear modelling. Use the four examples as a short showcase. |
| Conclusion and examination guidance | 10 min | Return to the workflow and direct students to the approved examination information. |
| Total | 140 min | The 150-minute allocation leaves 10 minutes for overruns or questions. |

If time is short, show just one or two examples on the Where next? page. The rib hardware and textile damage figures are available in optional dropdowns. Use the prepared pressure vessel ODB if the live build overruns. Keep the coarse-versus-refined bracket decision. The convergence detail is optional.

## Synthesis and research prompts

- Ask what the engineer needs to know before requesting an element type. Look for overall response versus local stress. Typical misconceptions are that shells cannot represent in-plane loads, that plane stress cannot bend in-plane, and that a beam gives no section stress. Stress recovery uses the assumptions of each formulation.
- Ask what changes between CPS4 and CPS4R. Expect the integration rule, with the same four displacement nodes. Ask which output must converge and how the mesh represents local geometry.
- Use the Formula Student model to identify the element types used in each of the four components named on the slide. The Boeing 737 is an optional comparison. Ask students to identify the element types in its fuselage, landing gear and floor frame.
- Use the A380 global wing-box and local meshes to ask what each level must capture before judging an altered design. Use the three research examples to distinguish verification from validation. For crushing, compare collapse shape and force–displacement history as two separate checks.

### Preview and media permissions

Open `week12/week12.md` in LiaScript Preview from the repository root. Its figures and videos load from `week12/images/` and `week12/videos/`. This revision is local. Confirm permission to redistribute the credited third-party media before pushing a copy that includes those assets to the public repository.

### Original asset audit

Source: `Sessions/KB5034_Week_12_3D Modelling & Exam Preparation.pptx`.

| Slide | Original visual | LiaScript page and status |
| --- | --- | --- |
| 2–4 | FE overview collage, examples of student work and three nonlinear topics | The overview collage and student work are omitted. The nonlinear slide originally used text. Page 10 illustrates geometric, material and contact effects through the original crushing comparison. |
| 5–6 | Z-pinned double-cantilever model, results and embedded ABAQUS animation | Page 10 reveals the model and the original 8.2 s MP4 with attribution. |
| 7–8 | Tomography-to-mesh workflow, discrete-element model and augmented FE results | Page 10 reveals the workflow, including the virtual specimen geometry, and the Pro et al. and Yang et al. figures. The two institutional logos on slide 7 are omitted. The workflow EMF was rasterised for browser use. |
| 9 | Layered shell crushing model and experiment | Page 10 includes the two original stills as video posters. The deck contains stills. The matching simulation AVI and CRC-ACS test WMV were found beside it in `Sessions/` and converted locally to MP4 for browser playback. |
| 11–13, 24 | Element illustrations and I-beam comparison | Page 2 starts with the existing element map. Click 1 opens the shell retrieval question. The completed comparison appears in a collapsed dropdown when `@Week12Solutions` is set to `@SolutionsVisible`. Page 4 shows rendered connectivity from the actual Week 11 B33, S4R and C3D8I meshes side by side. The legacy case-setting diagram and equations are omitted. |
| 14–19 | Legacy bracket problem and solver results | Pages 8–9 use the original sequence of engineering questions with Abaqus exports from the verified Week 12 bracket models. |
| 20 | Boeing 737 airframe and component models | Page 4 includes the ASIDI image as an optional comparison. |
| 21 | Formula Student meshed vehicle | Page 4 includes the original GRM Consulting UK image. The generic car photograph is no longer used on a page. |
| 22–23 | Rib hardware, optimised leading-edge ribs, wing-box assembly, global model and refined local designs | Page 10 shows the global and local case-study figures, with the hardware photograph and optimised ribs in a dropdown. Screenshots are cropped around the engineering figures. The deck does not identify the hardware photograph as a pre-optimisation baseline. The general wing-box component illustration remains in the local extracts. The separate A400M example from the same slide is omitted. |
| Approved specimen | Accelerator pedal assembly | Page 5 uses the specimen text and assembly diagram supplied by the module leader. The enlarged pedal is a crop of that drawing for the mesh discussion. |

## Microsoft Forms in Teams

The shell retrieval question runs in LiaScript. Ask students to select an answer before discussing the feedback.

Prepare the open-text pedal prompt in the scheduled meeting and check anonymous responses in a practice meeting. [Microsoft guidance](https://support.microsoft.com/en-us/forms/poll-attendees-during-a-teams-meeting)

**Prompt.** How would you model the foot pedal? Justify your choice of element formulation by referring to the geometry, loading, expected deformation and required results. Read two short responses and ask students to make the assumptions explicit.

If Forms is unavailable, invite two spoken or chat responses, then annotate in OneNote. Avoid showing an identified student response on the recording.

## Pressure vessel live build

Take the break after the accelerator pedal discussion. Resume on the pressure vessel problem.

Detailed settings, model names and force checks are in the local `output/week12-pressure-vessel/LECTURER-REFERENCE.md`. The backup is `models/Week12_PressureVessel.cae` within that folder. The blank sector PNG is in the same output folder under `diagrams/`; insert it into OneNote before the session.

- Ask students to identify hoop stress, axial thrust and three planes of symmetry before showing the shell idealisation. Sketch a 90° arc at radius 252 mm, extrude 500 mm, assign a 4 mm steel shell section and use S4R.
- Use XSYMM and YSYMM on the two axial cut edges, and ZSYMM at mid-length. Ask which translations and rotations remain free. Positive pressure on the inner SNEG face acts outward with the backup model's outward normals.
- **T40_Live:** apply nominal 2 MPa and a +z General shell edge traction of 248.016 N/mm along the loaded rim. This represents one quarter of the force on one cap. Set the cylindrical orientation, use a 12 × 16 mesh and inspect the material axes. Seek hoop $S_{11}$ and axial $S_{22}$, SPOS/SNEG agreement and balanced reactions. The rounded live-model values are 125.73 MPa hoop, 62.00 MPa axial and 108.89 MPa peak von Mises.
- The displayed refined-reference values come from the separate matched-resultant model. Its pressure is scaled to the bore area projected onto the shell reference surface, and its edge traction accounts for the meshed rim's chord lengths. The **0.16%** mesh comparison uses the matched-resultant medium and refined cases, not T40_Live. Keep these details in reserve if students ask why the live results differ.
- Ask which wall passes the 125 MPa limit, then reveal the fixed-midsurface table. While 3.5 mm meets the requirement in the tested membrane model, the margin is small and the missing cap-junction effects matter to any physical design assessment.

Use `T40_Live.odb` if the job fails, and use the lesson reference figures if neither the viewer nor screen sharing works.

## Accelerator pedal · Source and annotation

The supplied specimen question and labelled assembly are on page 5. The question uses the supplied wording. The original exam submission paragraph is available in a separate dropdown.

For OneNote, insert `images/Week12_AcceleratorPedal_Assembly.png` for the load and constraint sketch, and `images/Week12_AcceleratorPedal_FootPedal.png` for the mesh sketch. Mark the applied force, the single free rotation at the base bolt, the translation restraints at the hydraulic pivot, and load transfer into the fixed base. On the enlarged pedal, distinguish the stress concentrations around holes and changes in profile from local effects at idealised loads and restraints.

## Bracket engineering investigation

Use the verified **500 N**, **10 mm fillet** case. The teaching views are native Abaqus/Viewer exports from the solved `A_Coarse.odb` and `D_Local.odb`. Keep those two ODBs open for the live session. The images use undeformed geometry, a common **0–150 MPa** stress scale with nodal averaging disabled, and a common **−0.55 to +0.05 mm** scale for the vertical displacement views.

1. Identify candidate regions in the coarse output. The fillet is a physical stress concentration. The fixed-edge transition is a separate place to check because its peak depends on how the support is represented.
2. Show how the existing partitions allow local seeding at the fillet. Both A and D use CPS4R. Use the same-mesh D–E comparison in the supplement to discuss one versus four integration points.
3. Compare the refined stress and vertical displacement contours. Open the enlarged fillet, fixed edge and loaded-end views as needed. Read the design stress from the saved integration-point values and the displacement at the loaded-edge midpoint.
4. Compare the **70.14 MPa** coarse fillet result and **131.71 MPa** locally refined fillet result against **125 MPa**. The refined model fails the specified factor of safety. Ask which design change they would test and what else they would check.

The supplement retains both convergence plots, the A–E results and the quantitative comparison. The graphs were plotted in Abaqus/Viewer from the verified ODB-derived CSV. See `output/week12-plane-stress-bracket/LECTURER-REFERENCE.md` and `solver_results.csv` for the full verification record.

## Rehearsal and confidentiality

- Check the Teams pedal prompt, recording settings, shared-window visibility and audio. Have the two OneNote case assets open alongside the lesson. The standalone Classroom experiment is outside the delivery plan.
- Use the approved eLP instructions to verify the current examination arrangements. The public module description confirms a timed electronic examination but does not verify this sitting's details. The lesson gives preparation guidance and avoids dates, mark splits and procedural claims from the legacy slides. [Northumbria module description](https://www.northumbria.ac.uk/study-at-northumbria/courses/beng-hons-mechanical-engineering-uusmer1?alttemplate=df847541-4f68-426a-8940-4c60ff4c5262&moduleslug=kb5034-mechanics-and-finite-element-analysis&y=2027)
- Use the case-study figures as the fallback if screen sharing, OneNote or ABAQUS is unavailable. Advance the LiaScript clicks during the recording, and tell students how to reveal the references later. These formative answers are included in the lesson source. Keep solver databases, decks and restricted materials in the ignored output folders.
- Confirm the backup CAE/ODB opens on the machine used for the session. The case-study runs were verified in ABAQUS 2024 Learning Edition and were not rerun for lesson implementation.

## Lesson asset register

- `Week12_ModellingWorkflow.svg` shows the iterative workflow. `Week12_ElementMap.svg` is a local copy of the Week 11 element map.
- `Week12_IBeam_FE_Meshes.png` shows the actual Week 11 input-deck meshes at a common viewing angle. The beam model is unperforated. The shell and solid models resolve the web holes.
- `Week12_VesselProblem.svg` and `Week12_VesselSector.svg` are the verified vessel study diagrams. `Week12_BracketProblem.svg` documents the verified bracket geometry. The `Week12_Bracket_Abaqus_*.png` files are native Viewer exports. The OneNote blank bracket is in the local bracket output folder if needed.
- Version 0.0.1 is directly previewable at `week12/week12.md`. Outbound course links reuse the shared navigation macro. Previous weeks and production navigation have not been edited.


## Draft checks

Before the standalone interpolation page was removed, the lesson and its staged reveals were checked at 1366 × 900 in LiaScript Presentation mode. The original Z-pin animation and both converted crushing clips advanced in the embedded players. The engineering self-check, staged results, image decoding and library link passed. The current eLP instructions, Teams pedal prompt, recording permissions and OneNote arrangements still require a lecturer check. The pressure-vessel and bracket activities and numerical results were retained as the pages were consolidated.
