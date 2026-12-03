<!--
author: Matthew Blacklock
email: matthew.blacklock@northumbria.ac.uk
version: 0.0.1
language: en
mode: Presentation
icon: ../../../logo.png
import: https://raw.githubusercontent.com/MINT-the-GAP/lia-board-mode/main/README.md
        ../../../common/templates.md
comment: Topic 4 - Improve imported CAD for meshing.
-->

# Improve imported CAD for meshing

**You need** an ABAQUS installation with CAD import, such as the University installation, and the IGES below.

@[course(Topic 4 tutorial library)](../README.md) · @[course(Week 11 lesson)](../../../week11/week11.md)

@tutorialNavigation

## 1. Import the control lever

[Download the control lever IGES](files/aft%20lever.igs)

In **File → Import → Part**, choose **IGES** and select `aft lever.igs`. Keep the original import units and use the source repair settings shown below. Import as **3D deformable** and name the part **lever**. Check that the imported part has the three hole locations shown in the tutorial.

![IGES import dialog showing the source name and repair options](images/Shell_CAD_img01_ImportOptions.png)

{{1}}
********************
The source run highlights **imprecise geometry** and warns that partitioning or quad meshing with the medial-axis algorithm may fail. Identify the highlighted region. Check that the required geometry has imported and can be meshed before proceeding. If faces are missing, gaps remain or meshing fails, review the repair/import choices or seek help with the source CAD.

![Abaqus warning and highlighted region on the imported lever](images/Shell_CAD_img02_ImpreciseGeometry.png)
********************

## 2. Combine faces around a hole

Zoom in on the hole. The two narrow face divisions in the source example make a regular mesh around the hole harder to create.

![Close-up of the small radial divisions around a hole](images/Shell_CAD_img03_RadialDivisions.png)

{{1}}
********************
In **Mesh**, choose the **Part** and select **Virtual Topology → Combine Faces**. Select the neighbouring faces on either side of an unnecessary division and click **Done**. Review the prompt and accept the merge where the edge is only a mesh subdivision.

![Combine Faces in the Mesh module](images/Shell_CAD_img04_CombineFacesTool.png)
![Faces selected for the first virtual merge](images/Shell_CAD_img05_SelectFaces.png)
********************

{{2}}
********************
Check that the first division is removed from the regions used for meshing. Repeat for the second unnecessary division.

![First division removed](images/Shell_CAD_img06_FirstMerge.png)
![Faces selected for the second virtual merge](images/Shell_CAD_img07_SecondMerge.png)
********************

## 3. Seed and inspect the mesh

Apply local seeds to the edges around the hole. Refine the curved edges enough to represent the hole and use compatible seeds on neighbouring edges where a regular ring of quadrilaterals is required.

![Local Seeds tool used on the hole edges](images/Shell_CAD_img08_LocalSeeds.png)
![Original quad mesh around the hole](images/Shell_CAD_img09_HoleMesh.png)

Use **Combine Edges** if an extra vertex divides a suitable continuous edge. Keep edges or faces you need for loads, connections and material changes. Virtual topology changes the regions CAE uses for meshing. Check any underlying CAD defect separately.

Save the prepared lever model for the next tutorial.

@[course(Next: Use MPCs to represent bolts and pins)](../MPCs/MPCs.md)
