<!--
author: Matthew Blacklock
email: matthew.blacklock@northumbria.ac.uk
version: 0.0.1
language: en
mode: Presentation
icon: ../../../logo.png
import: https://raw.githubusercontent.com/MINT-the-GAP/lia-board-mode/main/README.md
        ../../../common/templates.md
comment: Topic 4 - Use shell elements with an input file.
-->

# Use shell elements with an input file

**You need** the introductory input-file, job and results tutorials. Work in N–mm–MPa.

@[course(Topic 4 tutorial library)](../README.md) · @[course(Week 11 lesson)](../../../week11/week11.md)

@tutorialNavigation

## 1. Cantilever plate

![Original cantilever plate with two downward corner loads](images/Shell_Input_img01_CantileverPlate.png)

A steel plate **100 × 50 mm** and **2 mm** thick is clamped on the left. Apply **30 N in the negative $z$ direction** at each free corner. Use $E=200\,000\,\mathrm{MPa}$ and $\nu=0.30$.

Start with one conventional shell element to inspect the input-file setup and see out-of-plane bending.

## 2. Define the element and section

The four nodes lie in the $xy$ plane at $z=0$. List them in order around the plate, so the positive shell normal points along $+z$.

```text
*ELEMENT, TYPE=S4
1, 1, 2, 3, 4
*ELSET, ELSET=PLATE
1,
*SHELL SECTION, ELSET=PLATE, MATERIAL=STEEL
2.,5
```

S4 and S4R have four nodes each. S4 uses four surface integration points and S4R uses one. The shell section applies a thickness of **2 mm** and **five** Simpson integration points through that thickness. These are separate from the surface integration points.

## 3. Clamp the plate and apply the loads

The six active nodal DOFs are translations 1–3 and rotations 4–6. Nodes 1 and 4 define the clamped edge, so restrain all six DOFs at those nodes. A plane stress model from Week 10 only has translations 1 and 2.

```text
*BOUNDARY
1, 1, 6
4, 1, 6
*CLOAD
2, 3, -30.0
3, 3, -30.0
```

The load entries apply point forces directly to the out-of-plane displacement DOF at nodes 2 and 3. The negative sign gives the direction shown in the side view.

## 4. Complete input file

Copy the contents into a text file with an `.inp` extension if you want to run an edited copy.

<!-- data-readOnly="false" data-showGutter="true" data-firstLineNumber="1" data-ace-options="minLines=25 maxLines=80" style="display: block; width: 100%; --max-editor-line-count: 80; min-height: calc(26 * var(--global-font-size, 1.5rem) * var(--font-size-multiplier, 1) * 1.47);" -->
```text
*NODE
      1,           0.,           0.
      2,         100.,           0.
      3,         100.,          50.
      4,           0.,          50.
*ELEMENT, TYPE=S4
1, 1, 2, 3, 4
*ELSET, ELSET=PLATE
 1,
*SHELL SECTION, ELSET=PLATE, MATERIAL=STEEL
2.,5
*MATERIAL, NAME=STEEL
*ELASTIC
200000., 0.30
*STEP
*STATIC
*BOUNDARY
1, 1, 6
4, 1, 6
*CLOAD
2, 3, -30.0
3, 3, -30.0
*OUTPUT, FIELD, VARIABLE=PRESELECT
*OUTPUT, HISTORY, VARIABLE=PRESELECT
*END STEP
```

Trace the geometry, section, constraints, loads and output requests before you run the file.

## 5. Run the job and inspect the model

Submit the file as an input-file job and check the job status and messages. In **Visualization**, plot the deformed shape and inspect `U3`. Check that the edge stays fixed and that the two free corners deflect in the direction of the applied loads. Compare stress on the two shell faces using section points. This single-element model illustrates the workflow.

@[course(Next: Use shell elements in ABAQUS CAE)](../ShellCAE/ShellCAE.md)
