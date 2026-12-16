# Week 11 teaching notes

## Development evidence — 3 December 2026

Commit `430e376` introduces the first pre-class draft (lesson version 0.0.1), five SVG illustrations and four canonical Topic 4 tutorials on `develop`. At this review these paths are absent from fetched remote `main`. That draft ended with the pre-class completion check. Determine subsequent publication state from Git.

This week deliberately uses illustrated reading and checks instead of the six legacy recordings. This is a week-specific delivery decision, not a requirement to replace recordings elsewhere.

## Page 4 photograph credits

The supplied reference pages guided subject selection. The repository copies below have documented redistribution terms. The licence listed applies to each photograph.

| Repository image | Original photograph and credit | Licence | Repository rendition |
| --- | --- | --- | --- |
| `Shell_Week11_img06_AircraftFuselage.jpg` | [B17GSentimentalJourneyFuselageJan09.jpg](https://commons.wikimedia.org/wiki/File:B17GSentimentalJourneyFuselageJan09.jpg) by Grant Brummett | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) | Wikimedia Commons 960 px rendition of the [Flickr original](https://www.flickr.com/photos/grantbrummett/3429330733/) |
| `Shell_Week11_img07_AutomotiveBodyShell.jpg` | [Suzuki Alto (GF) hatchback, body in white (2010-10-16) 01.jpg](https://commons.wikimedia.org/wiki/File:Suzuki_Alto_%28GF%29_hatchback%2C_body_in_white_%282010-10-16%29_01.jpg) by OSX | Public domain dedication by the photographer | Cropped and resized to 960 × 640 |
| `Shell_Week11_img08_SphericalPressureVessels.jpg` | [A Pair of Spherical Tanks](https://www.geograph.org.uk/photo/1401833) by Mick Garratt | [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/) | Geograph’s credited 640 px rendition, with the embedded credit retained |
| `Shell_Week11_img09_AluminiumDrinksCan.jpg` | [A can of cola on a car.jpg](https://commons.wikimedia.org/wiki/File:A_can_of_cola_on_a_car.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) | Photographer uncredited. [Source listed by Commons](https://publicdomainq.net/diet-pepsi-aluminum-can-0071651/). Cropped and resized to 960 × 640 |

## Pre-class draft 0.0.1

The six legacy recordings are replaced by concise illustrated reading, conceptual checks and one independent analytical problem. The intended preparation is **20–25 minutes** for theory and analysis, plus **about 90 minutes** for the four tutorials in the original lectorial plan. Allow **about 110–115 minutes** in total, excluding software setup and troubleshooting. The tutorial estimates are planning figures and have yet to be timed with students.

| Outcome | Pre-class preparation | Lectorial plan |
| --- | --- | --- |
| 4.1 Design thin-walled structures for engineering applications. | Calculate membrane stresses and use a yield criterion to size a thin cylindrical wall. | Retrieve the assumptions and relate them to the applications. |
| 4.2 Outline the assumptions for the shell element formulation. | Reference surface, section thickness, plane-stress material response, kinematics, DOFs and integration. | Check what these assumptions allow students to model. |
| 4.3 Contrast the features of truss, beam and plane stress elements in relation to shell elements. | Contrast what shell elements represent with line elements and plane stress elements. | Explain element choice in the context of a physical structure. |
| 4.4 Assess the mesh sensitivity of the shell element formulation in ABAQUS for in-plane and bending deformation. | Practise creating, loading and inspecting shells. | Compare mesh sensitivity under membrane and bending deformation. |
| 4.5 Determine when modelling with shell elements is appropriate for real engineering structures. | Introduce how geometry, loads, supports and outputs affect the idealisation. | Justify modelling choices in engineering problems from the original PowerPoint. |

The learning outcome wording follows slide 3 of the original Week 11 PowerPoint. The older lectorial plan has inconsistent week/topic headings. The preparation retains enough mathematics to predict stiffness changes, interpret integration and make a sizing calculation. The shell stiffness derivation in the original resources is outside this draft.

The draft distinguishes the classical no-transverse-shear kinematic assumption from the shear-flexible general-purpose elements. Negligible transverse normal stress does not imply zero transverse strain. A 3D solid can represent bending through its displacement field. Independent nodal rotations are characteristic of the conventional shell and beam idealisations covered here.

## Analytical answer

The internal radius is $250\,\mathrm{mm}$ and $p=2\,\mathrm{N/mm^2}$. With thickness $t$ in mm, $\sigma_h=500/t$ MPa and $\sigma_l=250/t$ MPa, both tensile. Under the membrane assumption $\sigma_r\approx 0$, the von Mises stress is $(250\sqrt{3})/t$ MPa. The stress limit against yielding is $250/2=125$ MPa.

- Minimum calculated thickness $t=2\sqrt3=3.4641016\,\mathrm{mm}$. Selecting a thickness to two decimals requires rounding upwards to $3.47\,\mathrm{mm}$.
- At the theoretical minimum, $\sigma_h\approx144.34$ MPa, $\sigma_l\approx72.17$ MPa and $\sigma_{\mathrm{vM}}=125$ MPa. Compare the equivalent stress with the uniaxial limit.
- $r/t\approx72.17$ at the minimum. This exceeds the thin-wall guideline of 10.
- Doubling thickness at fixed material properties and in-plane geometry doubles membrane stiffness and increases plate bending rigidity by a factor of eight.

The cylinder calculations use the internal radius consistently. The gauge-pressure model treats radial stress as varying from $-p$ at the inner surface to zero at the outer surface. The worked answer is an elastic membrane sizing check. Applicable pressure vessel design requirements need separate consideration. [Purdue thin-walled vessel force balances](https://www.purdue.edu/freeform/me323/wp-content/uploads/sites/2/2023/07/pressure_vessels-1.pdf#page=1) · [University of Illinois pressure vessel mechanics](https://mechref.engr.illinois.edu/sol/pressure.html)

## Tutorials and source decisions

| Order and estimate | Original resource in ABAQUS tutorials | Adaptation |
| --- | --- | --- |
| 1. Shell input file, 15 min | `Wk11_1_Using shell elements with an input file.docx` and `Shell_ImprovingFixingImportedCAD/shell.inp` | Retain the 100 × 50 × 2 mm cantilever plate, steel data, full clamp and two −30 N corner forces. Copy the original input file and reproduce it as editable text. Explain the DOFs and separate the in-surface and through-thickness integration rules. Keep this tutorial required to develop skills for inspecting and verifying input files, including AI-generated models. |
| 2. Shell CAE, 30 min | `Wk11_2_Using shell elements in ABAQUS CAE.docx` | Preserve the original nine screenshots and shell/pressure workflow. The lecturer-supplied outline specifies a 200 mm plate tapering along its lower edge from 50 mm at the clamp to 20 mm at the free end. The exercise uses 2 mm thickness, 0.012 MPa underside pressure and a starting 10 mm structured mesh. The screenshot thickness of 0.1 mm and contour values remain illustrative. |
| 3. Virtual topology, 15 min | `Wk11_4_Improving and fixing imported CAD files.docx`, `aft lever.igs` and `lever.jnl` | Replace the stale `Tapered_Beam.igs` reference with the actual lever resource. Verify the import warning and preserve geometry needed for modelling. Use virtual topology to simplify meshing regions, with the original nine screenshots. |
| 4. MPCs, 30 min | `Wk11_3_Using MPCs.docx` | Move after CAD preparation. Keep the illustrative lever and eight images. Distinguish the rigid BEAM relationship from the restraint at the reference point. The original example's pin fixes translations and leaves rotations free. A hinge about a specified pin axis is a different restraint. Neither idealisation resolves fastener contact or bearing stress. |

The two local copies of `aft lever.igs` have identical SHA-256 hashes. The IGES header identifies a CATIA export in mm, and the original `lever.jnl` explicitly imports this filename as the 3D deformable control lever. Tutorial 3 owns the download. The current Topic 4 assessed problem uses this lever context, shell elements and the same support terminology. The tutorial teaches the setup workflow. Keep the assessed sizing, stress extraction, convergence and modelling justification in the assessment.

S4 uses four in-surface integration locations and S4R one. The five points in the tutorial section use Simpson's rule and include the two faces. SPOS and SNEG are identified relative to the local normal. The CAE pressure workflow uses positive surface pressure on the selected side, so verify the arrows and normal. [Abaqus shell selection](https://docs.software.vt.edu/abaqusv2026/English/SIMACAEELMRefMap/simaelm-c-shellelem.htm) · [Abaqus shell faces and output](https://docs.software.vt.edu/abaqusv2026/English/SIMACAEELMRefMap/simaelm-c-shelloverview.htm) · [Abaqus shell section integration](https://docs.software.vt.edu/abaqusv2026/English/SIMACAEELMRefMap/simaelm-c-usingshellsection.htm)

Confirm the part and any CAD warning before changing the meshing regions. The original BEAM MPC uses the reference point as control and the rim as secondary. Keep these rim selections available when creating virtual topology. [Abaqus virtual topology](https://docs.software.vt.edu/abaqusv2026/English/SIMACAECAERefMap/simacae-c-vtoconceptswhatto.htm) · [Abaqus MPC setup](https://docs.software.vt.edu/abaqusv2026/English/SIMACAECAERefMap/simacae-t-itnhelptopicmultipoint.htm)

## Verification and lecturer review before release

- Checked the equations independently and validated all local navigation and asset paths. In the local LiaScript renderer, the four quick checks revealed with working feedback, the pressure vessel checker rejected a wrong answer and accepted the calculated thickness, and the worked solution opened from its collapsed state. The five SVGs, both indices and all four tutorials rendered. The input file was editable with all 25 lines visible at the tested viewport. The external Board Mode import was stubbed for the offline preview.

- The original `shell.inp` completed in Abaqus/Standard 2024 Learning Edition with zero solver warnings or errors. The two free corners moved in negative $z$, the clamp held, the vertical reaction balanced the 60 N total load and the output database contained both surface section points. The launcher reported a directory cleanup error after the run.
- The tapered S4R pressure model built using the CAE scripting API completed in Abaqus/Standard. The face normal was $+z$, the underside pressure produced positive $U_3$ and the clamp reaction balanced the 84 N upward load. Both surface section points were available. The numerical solver outputs are verification evidence and are not supplied as exercise answers.
- The local Learning Edition did not expose IGES import. Before release, rehearse Tutorial 3 on the University installation. Check the imported surfaces and warnings, the virtual merges, local seeding and mesh around the hole. Continue with the saved part in Tutorial 4 and verify that the rim selections survive the merges and that the reference points, constraints and reactions behave as intended.
- Review the draft page by page. Confirm whether the combined preparation time is manageable, whether the illustrative CAE load is pitched appropriately and whether to provide a suggested order across separate study sessions.

## Week 12 revision reference

The following comparison table is saved for Week 12 exam preparation. Week 11 page 11 gives a short shell-focused comparison for LO 4.3.

| Element | Geometric idealisation | Deformation represented | Nodal translations / independent rotations | Typical use and limitation |
| --- | --- | --- | --- | --- |
| Truss (T2D2 / T3D2) | Line with area | Axial stretch and compression | 2 / 0 in 2D, 3 / 0 in 3D | Pin-jointed member. No member bending. |
| Beam (B21 / B23; B31 / B33) | Line with section properties | Axial deformation and bending, with torsion for spatial beams | 2 / 1 in 2D, 3 / 3 in 3D | Slender member. Section properties represent the cross-section rather than resolving its local stress field. |
| Plane stress (CPS4 / CPS4R) | Flat 2D area with thickness | In-plane stretching, compression and shear | 2 / 0 | Thin flat plate loaded in-plane. No out-of-plane bending. |
| Conventional shell (S4 / S4R) | Flat or curved reference surface with thickness | Membrane deformation and bending | 3 / 3 | Plate, skin or vessel wall. Limited representation of local through-thickness stress. |
| 3D solid (C3D8 / C3D8R) | 3D volume | Three-dimensional deformation, including bending | 3 / 0 | Thick components or local 3D stresses. Bending is represented by the displacement field and needs adequate mesh resolution through the thickness. |

## In-class delivery and verified models

The 150-minute sequence adds retrieval (10), plate mesh sensitivity (15), I-beam investigation (55), solid demonstration (10), break (10), bridge practice (35) and assessed control lever briefing (15). The released pre-class lesson is unchanged. LO 4.4 is assessed informally through the plate comparison. The beam, shell and solid comparisons and bridge practice develop LO 4.3 and 4.5.

### Timing and use of the models

- **Plate, 15 minutes.** Build the rectangular shell in CAE and run tension before bending. Allow about five minutes for setup, then share the mesh runs across pairs and compare results. Run both load cases at all four mesh sizes, including $21\times7$. Students use their own finest-mesh values to normalise the plot. The verification values below are for lecturer checks. For input-file workflows, the earlier verification decks used `CLOAD, OP=NEW` to remove the tension load before applying pressure.
- **I-beam, 55 minutes.** Allow about 35 minutes for the perforated shell, 10 minutes for the unperforated B33 beam and 10 minutes for comparison. Give students time to decide how to build and mesh the shell before offering support. Keep time for the modelling discussion and subsequent solid demonstration.
- **Solid demo, 10 minutes.** The student lesson links to the [verified standalone perforated 3D solid input](files/IBeam_Solid_Holes_16.inp). Keep complete B31, B33 and shell models and solver results as local lecturer resources, including after class. Transfer the lecturer ODB archive to the lectern PC and check compatibility with its Abaqus installation. The archived ODBs were generated with 2024 Learning Edition.

The complete demonstration input archive is retained locally under ignored `output/Week11_Solid_Demo_Lecturer_Inputs.zip`, alongside `output/Week11_Lectern_Results.zip`. Verified B31, shell and solid decks and solver outputs are also under ignored `tmp/week11-class/verified/`, with both B33 runs in `tmp/week11-class/b33-ibeam/`. Student release materials include the standalone solid deck, numerical comparisons and contour. Previously published archives remain in Git history.
- **Bridge, 35 minutes.** Give 20 minutes for an attempt and 15 for discussion. Reveal alternatives in discussion only as needed. Click 1 reveals the self-check and rubric in either solution setting. Set `@Week11Solution: @SolutionsHidden` for class so the next click advances to the next page. For post-class release, set `@Week11Solution: @SolutionsVisible` so click 2 reveals the collapsed worked-answer dropdown. The page 18 contour is available independently.
- **Assessed control lever, 15 minutes.** Introduce the Topic 4 problem, confirm the current eLP instructions and help students identify the geometry, load, supports and stress region of interest. Use the virtual topology and MPC tutorials for setup practice.

### Rectangular shell plate

Abaqus/Standard 2024 Learning Edition completed all four S4R jobs. Every mesh puts an in-surface integration point at $(60,0)$ mm. Read signed longitudinal stress there and displacement at the common free corner $(120,20,0)$ mm. The fully fixed left edge gives the same restraint in both runs. The nominal resultants are 80 N in tension and 9.6 N downwards in bending. Clamp reactions verified both.

| Mesh | Tension $U_1$ (mm) | Tension $S_{11}$, SPOS / SNEG (MPa) | Bending $U_3$ (mm) | Bending $S_{11}$, SPOS / SNEG (MPa) |
| --- | ---: | --- | ---: | --- |
| 1 × 1 | 0.00059997 | 1.0000 / 1.0000 | −0.38826 | +10.800 / −10.800 |
| 3 × 1 | 0.00059993 | 1.0000 / 1.0000 | −0.38574 | +6.000 / −6.000 |
| 9 × 3 | 0.00059762 | 0.9995 / 0.9995 | −0.37512 | +5.501 / −5.501 |
| 21 × 7 | 0.00059754 | 0.9999 / 0.9999 | −0.37514 | +5.415 / −5.415 |

The new $1\times1$ S4R run completed both load steps with zero analysis warnings or errors. Its ODB confirmed the reactions and centre stress values. Abaqus reported a filesystem cleanup error after the solve and the ODB was readable. Relative to the $21\times7$ reference, the single element's tension displacement differed by about 0.4% and the tension stress by about 0.01%. In bending, the tip deflection magnitude differed by about 3.5% and the sampled stress by about 99%. Keep the $1\times1$ mesh as a deliberately coarse starting point. Use one mesh to compare both faces for both load cases, then track SPOS only during refinement. The matched locations make it possible to discuss why the mesh can be adequate for one output and inadequate for another.

**Analytical verification for lecturer use.** The student activity compares meshes against the 21 × 7 numerical result from the student’s run. Tension reference $\sigma_x=2/2=1\ \mathrm{MPa}$ and $u=\sigma_x L/E=0.000600\ \mathrm{mm}$. For the beam-strip reference, $q=pb=0.08\ \mathrm{N/mm}$ and $I=bt^3/12=26.667\ \mathrm{mm^4}$. Then $w_\mathrm{tip}=-qL^4/(8EI)=-0.3888\ \mathrm{mm}$ and $|\sigma_x|=q(L-x)^2(t/2)/(2I)=5.40\ \mathrm{MPa}$ at mid-length. The clamped plate also restrains transverse contraction and curvature locally. Treat the beam strip as a comparison, with the refined plate serving as the numerical reference for this task.

### I-beam reference, connectivity and load transfer

Page 18 poses the perforated cantilever problem before students choose an idealisation. The solid demonstration follows directly. Keep the [web opening diagram](images/Shell_Week11_img13_IBeamWebHoles.svg) available for lecturer support. The [section and reference-surface diagram](images/Shell_Week11_img12_IBeamIdealisations.svg) is available for the subsequent discussion. The archived B31 demonstration model uses a 50 mm seed and $\mathbf n_1=(0,1,0)$. The dimensions in the brief work as supplied. The physical I-section has depth $150+8=158$ mm and clear web height $150-8=142$ mm. The area is $2310\ \mathrm{mm^2}$ and the second moment for bending about $y$ is

$$I_y=2\left[\frac{100(8)^3}{12}+(100)(8)(75)^2\right]+\frac{5(142)^3}{12}=10\,201\,570\ \mathrm{mm^4}.$$

Euler–Bernoulli theory gives $|U_3|=0.16337$ mm and nominal outer-fibre root stress $PL(79)/I_y=7.74$ MPa. The B31 model includes transverse shear flexibility, one reason for its larger displacement. The shell web reaches the flange midsurfaces so it can share nodes. Its idealised web spans 150 mm, whereas the physical solid uses 142 mm of clear web. The thin-shell idealisation gives a small difference in sectional properties and junction behaviour.

The CAE geometry check created five connected faces with separate 5 mm web and 8 mm flange sections. Each of the two common junction edges belongs to three faces. A native 25 mm free quad-dominated mesh generated 560 S4R elements for the plain shape. The perforated native geometry with 16 seeds per hole generated 703 elements (S4R and S3). The run-ready perforated decks use mapped all-quad webs for repeatable comparison. Their coarse and fine rims have eight and 24 segments, respectively. Hole diameters are 60 mm, on the neutral-axis centreline at $x=250$, $500$ and $750$ mm. Use the coarse and refined outputs to demonstrate mesh sensitivity. Two meshes alone cannot establish a converged local peak.

Abaqus/Standard 2024 Learning Edition ran the unperforated I-section with one and 20 B33 elements and no solver warnings or errors. Both gave $U_3=-0.163700$ mm at the tip, about 0.20% greater in magnitude than the hand calculation. The clamp reactions were $+1000$ N vertically and $-1.00\times10^6$ N mm about $y$. The maximum unaveraged von Mises stress across saved points was 6.5363 MPa for one element and 7.3250 MPa for 20 elements. In both cases it was on the lower flange at the first axial integration point, which moved from $x=112.70$ to $x=5.64$ mm with refinement. The nominal hand value at the outer fibre at the clamp uses a different position from the saved B33 output. [Abaqus beam cross-section output points](https://docs.software.vt.edu/abaqusv2026/English/SIMACAEELMRefMap/simaelm-c-beamcrosssectlib.htm)

The beam carries −1000 N at its centroid. The shell and solid have the same load at a centroidal reference point distributed across the free-end nodes. Those node clouds are symmetric across the section. The restraints and loads are balanced vertically to solver precision and the orthogonal reference-point translations were negligible. The distributing coupling allows relative motion between the coupled nodes. Avoid using stresses at the coupling or fixed edge as the main comparison. [Abaqus I-profile parameters](https://docs.software.vt.edu/abaqusv2026/English/SIMACAEKERRefMap/simaker-c-iprofilepyc.htm) · [Abaqus distributing coupling](https://docs.software.vt.edu/abaqusv2025/English/SIMACAECSTRefMap/simacst-c-coupling.htm)

| Job | Structural nodes¹ | Structural elements | Abaqus equations | Tip $U_3$ (mm) | Web von Mises near hole 1² (MPa) | Solver CPU³ (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| B31, plain | 21 | 20 | 126 | −0.17654 | — | 0.10 |
| S4R, plain | 614 | 560 | 3696 | −0.18206 | — | 0.10 |
| S4R, holes, coarse | 385 | 336 | 2322 | −0.19139 | 4.01 | 0.00 |
| S4R, holes, fine | 929 | 840 | 5586 | −0.18653 | 6.25 | 0.20 |
| C3D8I, holes | 767 | 368 | 2310 | −0.18275 | 6.55 | 0.10 |

¹ Excludes the reference and internally generated coupling nodes. Equation counts are the solver's reported values and include model bookkeeping.
² Largest unaveraged von Mises value on either saved shell face, or at solid integration points, among web elements with centroids within 65 mm of the first hole centre in the $xz$ projection. This statistic describes the two discretisations and their sampling. It is not a converged stress concentration factor. A fixed surface path or more refinement is needed for quantitative agreement.
³ One local run each, using the solver stage's rounded `TOTAL CPU TIME`. These times are too small to rank efficiency reliably. The solid has fewer elements than the fine shell because its mesh is much coarser. Compare resolution, equations and the output required before comparing cost.

The C3D8I solid has two elements through each flange and one through the web. The first hole is represented by 16 straight rim segments. Its integration points sample the through-thickness stress field inside those bricks. Demonstrate this using a section cut. This under-1000-node mesh is adequate for a global demonstration and should be refined through the web and around the rim before relying on its local values. The refined shell tip magnitude is about 2.5% above the plain shell result, while the hole-region stress rises by about 56% from the coarse perforated shell to the refined one. The compared jobs completed with no Abaqus input or analysis warnings.

For a signed stress comparison near midspan, the B31 section at $x=525$ mm reports $S_{11}=-3.50$ MPa on the lower flange and $+3.50$ MPa on the upper flange. On the plain shell upper flange at $(512.5,12.5,75)$ mm, the same component is $+3.34$ MPa on SNEG and $+3.71$ MPa on SPOS. The models sample nearby but different positions. The beam reports section-point values from its profile. The shell gives stresses across the flange and on each face.

The page 18 contour was exported from a fresh 2024 Learning Edition run of the refined perforated S4R input. The run completed with zero warnings or errors and reproduced the −0.18653 mm tip deflection. The plot shows SPOS von Mises stress on undeformed geometry, with the Abaqus 75% nodal averaging setting shown in the legend. Page 18 compares whole-model maxima and uses B33 for the student beam model. The archived demonstration runs returned an unaveraged peak von Mises stress of 7.18 MPa for B31 and 7.81 MPa for the refined shell when checking all saved section points. The largest nodal vertical deflection magnitudes were 0.17654 and 0.19303 mm respectively. The shell tip reference-point displacement in the table above is an end-section average. The hole-region peak is a separate stress measure.

### Bridge question and photograph

Recovered the annotated figure and question from slide 20 of `KB5034_Week_11_Thin Walled Structures & Shell Elements.pptx`. The supplied screenshots match the teaching slide. The lesson uses the original question text, with the bridge name spelt **Millennium**, and the image is cropped to the original annotated photograph. The photograph is by Mike1024 and was released into the public domain. The component annotations are from the module teaching slide. The bridge page includes a practice version of the Section 2 rubric behind the same click as the self-check. It retains the 30-mark overall judgement and band descriptors, with wording adapted to the bridge. [Original bridge photo and licence](https://commons.wikimedia.org/wiki/File:Gateshead_millennium_bridge_open.jpg)

On 10 December 2026, a separate illustrative closed-position global model was added in `files/Gateshead_Bridge_Illustrative.inp`, generated from `files/build_gateshead_bridge.py`. Its assumptions and use are documented in `files/Gateshead_Bridge_Illustrative.md`. It is a teaching example with assumed dimensions and sections, not a calibrated model of the real bridge. The lesson's 35-minute modelling-choice activity is unchanged and does not link the model. Abaqus 2025 completed input processing with no input errors. It issued a generic 2D solid-section thickness warning and a beam-curvature warning for ten elements. The static solve remained at its first increment after several minutes, so the job was stopped. A separate run of the existing Week 1 `intro.inp` also stalled at its first increment in this Abaqus 2025 setup, indicating a local solver problem. No numerical bridge results or reaction balance are verified; check beam orientations and complete a solver run before using output in teaching.

### Topic 4 assessment source and checks

The control lever specification and original annotated figure come from page 5 of `Assessment/2026-27/001/Quiz PDFs/ABAQUS Problems.pdf`. The figure crop includes the material, force and restraints and excludes the answer annotation. The canonical IGES in the virtual topology tutorial matches both original tutorial copies after normalising line endings. The virtual topology and MPC tutorials cover the geometry and connection setup. The assessment asks students to select and justify their element and mesh, establish convergence near the clamp and optimise thickness for the assigned yield strength.

Confirm the current eLP marking and submission arrangements before release. The problem sheet gives five marks for thickness and five for modelling justification, while the general coursework brief describes ten marks for a correct numerical answer. The problem sheet does not specify the stress invariant, section point, averaging method or convergence tolerance. The lesson preserves the source wording for the stress check and directs students to the current eLP instructions. It includes the problem data and requirements only.

### Lecturer review

Confirm which version runs on the lectern PC and copy across the prepared result archive. Decide whether the class will do the 55-minute I-beam work as pairs building both models or split responsibilities. Rehearse the comparison using the same contour range on the same web region and section point for the shells.
