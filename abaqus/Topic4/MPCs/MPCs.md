<!--
author: Matthew Blacklock
email: matthew.blacklock@northumbria.ac.uk
version: 0.0.1
language: en
mode: Presentation
icon: ../../../logo.png
import: https://raw.githubusercontent.com/MINT-the-GAP/lia-board-mode/main/README.md
        ../../../common/templates.md
comment: Topic 4 - Use MPCs to represent bolts and pins.
-->

# Use MPCs to represent bolts and pins

**You need** the control lever prepared in Tutorial 3.

@[course(Topic 4 tutorial library)](../README.md) · @[course(Week 11 lesson)](../../../week11/week11.md) · @[course(Previous: Improve imported CAD for meshing)](../VirtualTopology/VirtualTopology.md)

@tutorialNavigation

## 1. Idealise the connections

![Original illustrative control lever with a rod load at A, a pin at B and a clamp at C](images/Shell_MPC_img01_LeverExample.png)

The original example uses three hole centres. A rod applies a force at **A**, **B** is supported and free to rotate in the illustration, and **C** is clamped. If the fasteners themselves are outside the scope of the analysis, a simplified connection lets you apply the load or support at a reference point.

Use the illustration to learn the connection workflow. Use the specifications supplied with your assessment for the assessed model.

## 2. Create reference points at the hole centres

Open the prepared lever model. Work on its assembly instance. In **Interaction**, select **Create Reference Point**, then use the circle centre from the geometry or enter coordinates for the centre at the opening of the hole.

![Selecting a location at the centre of the first hole](images/Shell_MPC_img02_SelectCentre.png)

{{1}}
********************
Check that the reference point sits at the centre of the hole in the same plane as the rim you intend to connect. Create a point for each hole.

![Reference point shown at the first hole centre](images/Shell_MPC_img03_ReferencePoint.png)
********************

## 3. Connect each reference point to a hole rim

In **Interaction → Create Constraint**, choose **MPC Constraint**.

![MPC Constraint selected in Create Constraint](images/Shell_MPC_img04_CreateConstraint.png)

{{1}}
********************
Select the reference point as the **control point** and the required hole edge as the **secondary region**. Select **Beam** as the MPC type. CAE applies a rigid kinematic relationship between the control point and the connected nodes. Their motion follows the reference point, including the displacement induced by its rotation.

![Hole rim selected as the secondary region](images/Shell_MPC_img05_SecondaryRim.png)
![Completed BEAM MPC at the first hole](images/Shell_MPC_img06_BeamMPC.png)
********************

{{2}}
********************
Repeat for the other two holes. Check that the selected edges are on the intended rims and that each connected node is governed by the intended constraint.

![BEAM MPCs at all three lever holes](images/Shell_MPC_img07_AllMPCs.png)
********************

## 4. Apply loads and restraints at the reference points

Use the reference points for the force and supports. In the source illustration **B** fixes translations and leaves rotations free. A hinge with a specified pin axis may instead allow rotation only about that axis. At **C**, a clamp fixes translations and rotations. The BEAM MPC transfers motion and loads in both cases. The support behaviour comes from the DOFs you restrain at the reference point.

![Original lever model showing connections and reference point conditions](images/Shell_MPC_img08_LoadsAndSupports.png)

When checking a model, inspect the deformed shape, support reactions and moment transfer against your intended restraints.

A rigid BEAM MPC can transfer loads through the model, but it restrains how the hole rim deforms. The resulting local stress peaks may differ from those around a real connection. If you need local bolt or pin bearing stresses, use a model that represents how the fastener contacts the hole.

Save your model.

@[course(Back to Week 11)](../../../week11/week11.md)
