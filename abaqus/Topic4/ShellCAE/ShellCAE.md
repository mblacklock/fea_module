<!--
author: Matthew Blacklock
email: matthew.blacklock@northumbria.ac.uk
version: 0.0.1
language: en
mode: Presentation
icon: ../../../logo.png
import: https://raw.githubusercontent.com/MINT-the-GAP/lia-board-mode/main/README.md
        ../../../common/templates.md
comment: Topic 4 - Use shell elements in ABAQUS CAE.
-->

# Use shell elements in ABAQUS CAE

**You need** Tutorial 1 and the General guides on creating and viewing a job.

@[course(Topic 4 tutorial library)](../README.md) · @[course(Week 11 lesson)](../../../week11/week11.md)

@tutorialNavigation

## 1. Create a 3D deformable shell

Use the **100 × 50 mm** cantilever geometry from Tutorial 1. Sketch it in the $xy$ plane. This tutorial uses pressure over the plate face so you can practise selecting a shell side.

In **Part → Create Part**, select **3D**, **Deformable** and **Shell → Planar**.

![Create Part with a 3D deformable planar shell](images/Shell_CAE_img01_CreatePart.png)

## 2. Assign a homogeneous shell section

In **Property**, create an elastic steel material with $E=200\,000\,\mathrm{MPa}$ and $\nu=0.30$. Create a **Shell → Homogeneous** section integrated during analysis.

![Shell and Homogeneous selected in Create Section](images/Shell_CAE_img02_CreateSection.png)

{{1}}
********************
Set the thickness to **2 mm** to match the Tutorial 1 plate. The original screenshot shows **0.1 mm** to illustrate where thickness is entered. Use the default five through-thickness Simpson points.

![Edit Section dialog showing the thickness field and section integration settings](images/Shell_CAE_img03_EditSection.png)

Assign the section to the shell face and leave **Shell Offset** set to **Middle surface**.

![Shell section assignment with middle surface offset](images/Shell_CAE_img04_SectionAssignment.png)
********************

## 3. Clamp the left edge and apply pressure

Create an instance in **Assembly** and a **Static, General** step. In **Load**, apply **Encastre** to the left edge. The clamp fixes three translations and three rotations. The Week 10 plane stress clamp only restrained the two in-plane translations.

{{1}}
********************
In the static step, create a **Pressure** load on the plate face. The original screenshots illustrate the two sides CAE offers when selecting the surface.

![First selectable side of the shell highlighted in brown](images/Shell_CAE_img05_FirstPressureSide.png)
![Opposite side highlighted in purple](images/Shell_CAE_img06_SecondPressureSide.png)

For this practice model use **0.012 MPa** on the **underside** to produce an upward load. The pressure magnitude gives a resultant of $0.012\times100\times50=60\,\mathrm N$. Tutorial 1 put the load at the free corners and in the opposite direction, so its results will differ.

Positive pressure pushes into the selected side. Check the arrows, as the side to select depends on the shell orientation. The purple side is the underside in the source example.

![Side view of the source model showing the pressure arrows](images/Shell_CAE_img07_PressureArrows.png)
********************

## 4. Mesh the part and run the job

In **Mesh**, seed the plate for a quadrilateral mesh. For the 100 × 50 mm sketch, a **10 mm** global seed is a starting mesh for this exercise. In **Assign Element Type**, choose **Standard → Shell**, linear quadrilateral, with **Reduced integration** selected for **S4R**. Clearing that selection gives **S4**. Generate the mesh and submit a job.

![Shell element type dialog with Reduced integration selected](images/Shell_CAE_img08_ElementType.png)

## 5. Inspect displacement and stress

In **Visualization**, show the deformed shape and plot `U3`. Check that the plate bends upwards away from the clamp. Check the deformation scale when interpreting the picture.

{{1}}
********************
Plot `S` and select the desired section point for **SNEG** or **SPOS**. Inspect a signed in-plane stress component as well as von Mises stress. The part bends, so the in-plane stress components can differ on the two faces. The source screenshot shows how the section point appears in the legend. Its numerical values are for the source illustration.

![Illustrative shell stress contour on SNEG from the original CAE tutorial](images/Shell_CAE_img09_StressOutput.png)
********************

Save your model for the lectorial.

@[course(Next: Improve imported CAD for meshing)](../VirtualTopology/VirtualTopology.md)
