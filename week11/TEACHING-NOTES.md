# Week 11 teaching notes

## Development evidence — 3 December 2026

Commit `430e376` introduces the first pre-class draft (lesson version 0.0.1), five SVG illustrations and four canonical Topic 4 tutorials on `develop`. At this review these paths are absent from fetched remote `main`. The tracked lesson ends with the pre-class completion check; the in-class section below is planning, not implemented teaching material. Determine subsequent publication state from Git.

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

## In-class planning only

Start with a brief retrieval of the pre-class assumptions, shell DOFs and the distinction between surface and thickness integration. For LO 4.4, plan an Abaqus investigation comparing mesh sensitivity for membrane and bending deformation. Keep the result measure, location and shell section point consistent across each mesh series. For LO 4.5, select original PowerPoint cases such as the perforated plate, twisted C-section or bridge and ask students to justify element selection, assumptions, loads, restraints and outputs.
