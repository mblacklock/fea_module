<!--
author: Matthew Blacklock
email: matthew.blacklock@northumbria.ac.uk
version: 0.0.1
language: en
mode: Presentation
import: https://raw.githubusercontent.com/MINT-the-GAP/lia-board-mode/main/README.md
        ../common/templates.md
comment: KB5034 Week 11 pre-class preparation on thin-walled structures and shell elements.
-->

# Week 11: Thin-Walled Structures & Shell Elements

@moduleTitle

**Topic 4: Thin-Walled Structures & Shell Elements**

## Topic Learning Outcomes

<br>

**4.1. Design** thin-walled structures for engineering applications.

**4.2. Outline** the assumptions for the shell element formulation.

**4.3. Contrast** the features of truss, beam and plane stress elements in relation to shell elements.

**4.4. Assess** the mesh sensitivity of the shell element formulation in ABAQUS for in-plane and bending deformation.

**4.5. Determine** when modelling with shell elements is appropriate for real engineering structures.

## A. INDEPENDENT STUDY: Before class

The pre-class work covers thin-wall calculations, shell assumptions and element comparison (4.1–4.3). In class you will investigate mesh sensitivity (4.4) and justify modelling choices for engineering structures (4.5).

## Thin-Walled Structures

Aircraft skins, tanks, pipework and sheet-metal panels have a small thickness compared with their other dimensions. A shell model represents the wall by a surface with assigned thickness. This can avoid meshing several layers of solid elements through the thickness when the required results are wall deflection and in-plane stresses.

Before choosing the idealisation, consider the **geometry**, how the **loads and supports** act, and which **results** are needed. A thin panel can carry in-plane load and bend under pressure. A local joint may also need a detailed representation if the stress through the thickness is important.

<div class="week11-structure-photos" style="display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 0.65rem 1.25rem; max-width: 60rem; margin: 1rem auto; text-align: center;">
<div>

![B-17 fuselage skin, ring frames and longitudinal stiffeners seen from inside the aircraft](images/Shell_Week11_img06_AircraftFuselage.jpg)<!-- style="display: block; width: 100%; aspect-ratio: 3 / 2; object-fit: contain; margin: 0;" -->

<strong>Aircraft fuselage skin and frames</strong><br><small><a href="https://commons.wikimedia.org/wiki/File:B17GSentimentalJourneyFuselageJan09.jpg">Grant Brummett</a> · <a href="https://creativecommons.org/licenses/by-sa/3.0/">CC BY-SA 3.0</a></small>

</div>
<div>

![Suzuki Alto body shell cutaway with pressed metal panels and openings](images/Shell_Week11_img07_AutomotiveBodyShell.jpg)<!-- style="display: block; width: 100%; aspect-ratio: 3 / 2; object-fit: contain; margin: 0;" -->

<strong>Automotive body shell cutaway</strong><br><small><a href="https://commons.wikimedia.org/wiki/File:Suzuki_Alto_%28GF%29_hatchback%2C_body_in_white_%282010-10-16%29_01.jpg">OSX</a> · Public domain</small>

</div>
<div>

![Two spherical storage vessels at an industrial plant](images/Shell_Week11_img08_SphericalPressureVessels.jpg)<!-- style="display: block; width: 100%; aspect-ratio: 3 / 2; object-fit: contain; margin: 0;" -->

<strong>Spherical pressure vessels</strong><br><small><a href="https://www.geograph.org.uk/photo/1401833">Mick Garratt</a> · <a href="https://creativecommons.org/licenses/by-sa/2.0/">CC BY-SA 2.0</a></small>

</div>
<div>

![Aluminium cola can with its cylindrical wall and rolled rim visible](images/Shell_Week11_img09_AluminiumDrinksCan.jpg)<!-- style="display: block; width: 100%; aspect-ratio: 3 / 2; object-fit: contain; margin: 0;" -->

<strong>Aluminium drinks can</strong><br><small><a href="https://commons.wikimedia.org/wiki/File:A_can_of_cola_on_a_car.jpg">Wikimedia Commons</a> · <a href="https://creativecommons.org/publicdomain/zero/1.0/">CC0 1.0</a></small>

</div>
</div>

## Membrane and Bending Behaviour

![Membrane stretching, compression and shear, and plate sections under bending and combined loading](images/Shell_Week11_img01_MembraneBending.svg)

**Membrane deformation** takes place within the surface. It includes in-plane stretching, compression and shear. The plane stress elements used in Weeks 8–10 model this behaviour in a flat surface.

**Bending** changes the surface curvature. For pure bending of a homogeneous plate, one side stretches and the other compresses. When membrane and bending loads act together, the membrane strain shifts that through-thickness strain distribution.

{{1}}
********************
**Quick check**

A flat thin panel carries edge tension and pressure across its broad face. Which behaviour should its model permit?

<!-- data-solution-button="3" -->
[( )] Membrane deformation only, because the panel is thin.
[(X)] Both membrane deformation and out-of-plane bending.
[( )] Out-of-plane bending only, because the applied pressure is normal to the panel.
****************************************
The edge load produces membrane tension. The pressure can bend the panel. A shell can represent both behaviours.
****************************************
********************

## Thin-Walled Pressure Vessels

![Cylindrical and spherical vessel sections showing gauge pressure, inner radius, wall thickness and membrane stress directions](images/Shell_Week11_img02_PressureVessels.svg)

Let $p$ be internal gauge pressure relative to the outside, $r=d/2$ the **internal** radius and $t$ the wall thickness. A common thin-wall check is $r/t\geq 10$.

| Vessel and stress direction | Membrane stress | Force balance |
| --- | ---: | --- |
| Cylinder, hoop (circumferential) | $\sigma_h=pr/t$ | Split a length $L$ along its axis. Pressure on the projected area $2rL$ is balanced by tension in two wall strips of area $tL$. |
| Closed cylinder, longitudinal (axial) | $\sigma_l=pr/(2t)$ | Pressure on an end area $\pi r^2$ is balanced by axial tension in a wall area of approximately $2\pi rt$. |
| Sphere, either tangential direction | $\sigma=pr/(2t)$ | A cut through the centre has the same projected area and wall area as the cylinder end cut. Spherical symmetry gives the same stress in all tangential directions. |

Radial stress varies from $-p$ at the inner wall to approximately zero at the outer wall when measured relative to the external pressure. It is small compared with the membrane stresses when the wall is thin, so we approximate $\sigma_r\approx 0$.

Use these elastic membrane estimates for smooth, uniformly pressurised walls with small deformations. Evaluate cylindrical wall stresses away from ends, supports, openings and abrupt changes in geometry, where local bending and stress concentrations can matter.

## Problem: Pressure Vessel Design

A closed-ended cylindrical vessel has an **internal diameter of 500 mm** and is subjected to an **internal gauge pressure of 2 MPa**. The material yield strength is **250 MPa** and the required factor of safety against yielding is **2**.

Away from the end caps, uniform internal pressure produces no shear stress in the hoop and longitudinal directions. The two in-plane normal stresses are therefore **principal stresses**: $\sigma_1=\sigma_h$ and $\sigma_2=\sigma_l$. The thin-wall approximation gives $\sigma_r\approx 0$, so we can use the Week 9 plane-stress von Mises equation:

$$\sigma_{\mathrm{vM}}=\sqrt{\sigma_1^2-\sigma_1\sigma_2+\sigma_2^2}.$$

1. Use the **von Mises criterion** from Week 9 to calculate the minimum wall thickness against yielding. Enter the calculated thickness in mm.
2. Use the resulting $r/t$ to check the thin-wall assumption.

<div style="max-width: 28rem;">

**Calculated minimum thickness (mm)**

<!-- data-solution-button="3" -->
[[3.4641]]
<script>
const value = Number("@input");
Number.isFinite(value) && (Math.abs(value - 2 * Math.sqrt(3)) <= 0.002 || value === 3.46 || value === 3.47)
</script>
****************************************
Correct. The calculated thickness is approximately $3.464\,\mathrm{mm}$. Use the unrounded value for the thin-wall check.
****************************************

</div>

<details>
<summary><strong>Worked solution</strong></summary>

The allowable von Mises stress is $\sigma_Y/2=125\,\mathrm{MPa}$. Use $r=250\,\mathrm{mm}$ and $p=2\,\mathrm{N/mm^2}$. With $t$ in mm, the hoop and longitudinal stresses are $500/t$ and $250/t$ in MPa.

The hoop and longitudinal directions are principal directions. With $\sigma_r\approx0$, the plane stress form of von Mises gives

$$
\sigma_{\mathrm{vM}}
=\sqrt{\sigma_h^2-\sigma_h\sigma_l+\sigma_l^2}
=\frac{\sqrt{500^2-500(250)+250^2}}{t}
=\frac{250\sqrt{3}}{t}\,\mathrm{MPa}.
$$

Setting $\sigma_{\mathrm{vM}}=125\,\mathrm{MPa}$ gives $t_{\min}=2\sqrt{3}\,\mathrm{mm}\approx3.464\,\mathrm{mm}$. Then $r/t_{\min}\approx72.2$, which satisfies $r/t\geq10$.

If choosing a thickness to two decimal places for this calculation, round up to $3.47\,\mathrm{mm}$. A complete vessel design also considers design codes, joints, tolerances, corrosion and cyclic loading.

</details>

## Shell Element Assumptions

A conventional shell uses nodes on a **reference surface** and an assigned thickness. The **midsurface** lies halfway between the two faces and is the usual reference. An offset locates the reference surface elsewhere through the thickness, for example when the geometry describes one face.

![Undeformed plate section and bent sections with and without transverse shear](images/Shell_Week11_img03_ShellKinematics.svg)

The shell surface can stretch in its plane and change curvature. A line initially normal to the midsurface remains straight in the simplified kinematics:

- In **classical thin-shell theory**, the line stays perpendicular to the bent midsurface. Transverse shear deformation is neglected.
- A **general-purpose shear-flexible shell** can allow the line to rotate relative to the surface normal. It can represent transverse shear deformation.

The normal stress through the thickness is treated as negligible in the shell material response, $\sigma_{nn}\approx0$. In-plane stretching can still change the thickness through the Poisson effect.

## Shell Element Degrees of Freedom

![Three translation directions and three rotation axes at a node on a flat shell](images/Shell_Week11_img04_ShellDOFs.svg)

A conventional shell (Abaqus: S4 and S4R) node has **six degrees of freedom**. The translations along $x$, $y$ and $z$ are $u$, $v$ and $w$ (Abaqus: U1, U2, U3). The rotations about those axes are $\theta_x$, $\theta_y$ and $\theta_z$ (Abaqus: UR1, UR2, UR3).

For a flat shell in the $xy$ plane, $w$ is the out-of-plane displacement. The rotations $\theta_x$ and $\theta_y$ allow the shell section to tilt as it bends. The rotation $\theta_z$ is about the shell normal in this orientation. A plane stress (Abaqus: CPS4, CPS4R) node has only $u$ and $v$.

{{1}}
********************
**Quick check**

Which DOFs should be restrained along a fully clamped edge of this conventional shell?

<!-- data-solution-button="3" -->
[( )] The three translations only.
[( )] The out-of-plane translation and the two rotations about in-plane axes only.
[(X)] All three translations and all three rotations.
****************************************
A full clamp prevents both movement and rotation of the edge. In a plane stress model, only the two in-plane translations are available to restrain.
****************************************
********************

## Influence of Thickness on Stiffness

For a homogeneous, isotropic elastic plate, **membrane stiffness per unit width** is proportional to $t$. The **bending rigidity matrix** is the plane-stress material matrix $\mathbf{D}$ multiplied by $t^3/12$.

$$\mathbf{D}_{\mathrm{shell}}=\frac{t^3}{12}\mathbf{D}.$$

<details>
<summary><strong>Compare element stiffness</strong></summary>

| Element | Element stiffness matrix $\mathbf{K}^{(e)}$ |
| --- | --- |
| Truss (axial) | $\displaystyle\int_0^{L_e}\mathbf{B}^{T}(EA)\mathbf{B}\,dx$ |
| Beam (axial + bending) | $\displaystyle\int_0^{L_e}\mathbf{B}_a^{T}(EA)\mathbf{B}_a\,dx+\int_0^{L_e}\mathbf{B}_b^{T}(EI)\mathbf{B}_b\,dx$ |
| Plane stress | $\displaystyle t\int_{A_e}\mathbf{B}^{T}\mathbf{D}\mathbf{B}\,dA$ |
| Flat shell (membrane + bending) | $\displaystyle t\int_{A_e}\mathbf{B}_m^{T}\mathbf{D}\mathbf{B}_m\,dA+\int_{A_e}\mathbf{B}_b^{T}\mathbf{D}_{\mathrm{shell}}\mathbf{B}_b\,dA$ |

$$
\mathbf{D}=\frac{E}{1-\nu^2}
\begin{bmatrix}
1 & \nu & 0\\
\nu & 1 & 0\\
0 & 0 & (1-\nu)/2
\end{bmatrix}.
$$

</details>

{{1}}
********************
**Quick check**

If the plate thickness doubles and the material and in-plane geometry stay the same, how do these stiffnesses change?

<!-- data-solution-button="3" -->
[( )] Both double.
[(X)] Membrane stiffness doubles and bending rigidity increases by a factor of eight.
[( )] Membrane stiffness doubles and bending rigidity increases by a factor of four.
****************************************
Membrane stiffness scales with $t$ and bending rigidity scales with $t^3$, so the respective factors are $2$ and $2^3=8$.
****************************************
********************

## What Does a Shell Element Add?

![Truss and beam lines, plane stress and shell surfaces, and a solid volume. Truss connects to beam through axial behaviour. Plane stress and beam connect to shell through in-plane behaviour and bending.](images/Shell_Week11_img10_ElementIdealisations.svg)

- **Truss and beam elements** represent members by lines. A truss carries axial load, and a beam also bends. A shell represents the surface itself, so it can show how bending and stress vary across a panel.
- **Plane stress elements** represent deformation in the plane of a flat panel. A shell also allows the panel to bend out of plane.
- **3D solid elements** represent the full volume. They can be useful when local through-thickness stresses are needed, for example at a joint.

## Shell Elements in ABAQUS

![Four surface sampling points for S4, one for S4R, and a section showing five through-thickness points and the shell normal](images/Shell_Week11_img05_ShellIntegration.svg)

**S4** and **S4R** are four-node conventional quadrilateral shells. S4 has four in-surface integration locations ($2\times2$). S4R has one. This is the full versus reduced integration distinction seen for plane stress elements. The shell section specifies the plate thickness and separately controls section integration **through** that thickness.

A shell has two faces. Abaqus calls the face on the side indicated by the normal arrow **SPOS** and the other face **SNEG**. When you apply a positive surface pressure in CAE, it pushes from the selected face towards the shell. For example, if the normal arrow points up, pressure applied to **SPOS** pushes down.

Bending can put one face in tension and the other in compression. To read the stress on a particular face, select the corresponding through-thickness section point in the results. When comparing meshes, read the same stress component on the same face and at the same location.

{{1}}
********************
**Quick check**

You change S4 to S4R and keep the same shell section. What changes?

<!-- data-solution-button="3" -->
[(X)] The in-surface integration rule.
[( )] The number of section points through the thickness.
[( )] The side from which the shell normal points outwards.
****************************************
S4R changes the surface quadrature. The section still controls the thickness quadrature, and the element orientation controls the normal.
****************************************
********************

## ABAQUS Tutorials

Complete these tutorials in order and save your models as you go.

1. @[course(Use shell elements with an input file)](../abaqus/Topic4/ShellInput/ShellInput.md). Inspect and run a cantilever plate model. Identify the shell section, the clamp and the two out-of-plane loads. Practise verifying the input file, a skill you also need when reviewing AI-generated models.
2. @[course(Use shell elements in ABAQUS CAE)](../abaqus/Topic4/ShellCAE/ShellCAE.md). Create a conventional shell, assign thickness, apply pressure to the intended side and inspect displacement and surface stress.
3. @[course(Improve imported CAD for meshing)](../abaqus/Topic4/VirtualTopology/VirtualTopology.md). Prepare the imported control lever using virtual topology and local seeding.
4. @[course(Use MPCs to represent bolts and pins)](../abaqus/Topic4/MPCs/MPCs.md). Continue with the same lever. Create hole-centre reference points and use BEAM MPCs to transfer loads and restraints.

@[course(Topic 4 tutorial library)](../abaqus/Topic4/README.md)

## Before-Class Completion Check

<br>
- [ ] I can calculate thin-wall membrane stresses and check whether the thin-wall approximation applies.
- [ ] I can distinguish membrane deformation from bending and explain how changing thickness affects both stiffnesses.
- [ ] I can explain the shell reference surface, the main kinematic assumptions and the six nodal DOFs.
- [ ] I can compare truss, beam, plane stress, shell and solid idealisations.
- [ ] I can set up a shell model in ABAQUS, select S4 or S4R, check the pressure direction and identify the stress output side.
- [ ] I can prepare the lever geometry using virtual topology and explain when to retain a feature.
- [ ] I can create a hole-centre reference point and explain what a BEAM MPC transfers.

Bring your saved models and any questions to the lectorial.
