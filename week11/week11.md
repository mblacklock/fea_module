<!--
author: Matthew Blacklock
email: matthew.blacklock@northumbria.ac.uk
version: 1.0.1
language: en
mode: Presentation
import: https://raw.githubusercontent.com/MINT-the-GAP/lia-board-mode/main/README.md
        ../common/templates.md
comment: KB5034 Week 11 pre-class preparation on thin-walled structures and shell elements.

@SolutionsHidden
<div class="week11-post-class" style="display: none;" hidden>
@end

@SolutionsVisible
{{2}}
<div class="week11-post-class">
@end

@Week11Solution: @SolutionsVisible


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


## B. LECTORIAL: In class

## Retrieval: Choosing a Shell Model

**1. A flat panel carries edge tension and bends under pressure. Which idealisation can represent both responses?**

<!-- data-solution-button="3" -->
[( )] A plane-stress model with the panel thickness assigned.
[(X)] A shell model with the panel thickness assigned.
[( )] A membrane model with a finer mesh near the loaded edges.
****************************************
A shell can represent in-plane deformation and out-of-plane bending. A plane-stress or membrane model can represent the edge tension.
****************************************

{{1}}
********************
**2. You sketch the midsurface of a 2 mm plate as a conventional shell. How do you represent its thickness?**

<!-- data-solution-button="3" -->
[( )] Offset the reference surface by 2 mm.
[( )] Sketch two surfaces 2 mm apart and assign a section to each.
[(X)] Assign a shell section with a thickness of 2 mm.
****************************************
The sketch locates the reference surface. A 2 mm shell section with the midsurface offset places the faces 1 mm either side of it.
****************************************
********************

{{2}}
********************
**3. Which result would give the strongest reason to use a local 3D solid model?**

<!-- data-solution-button="3" -->
[(X)] The stress variation through the plate thickness next to a loaded pin.
[( )] The overall deflection of a thin panel under pressure.
[( )] The in-plane stress away from a connection in a thin plate.
****************************************
A solid model can resolve the through-thickness stress near the contact. The other two results can be obtained with simpler idealisations.
****************************************
********************

## Problem: Shell Mesh Sensitivity

**LO 4.4** · Compare membrane deformation and out-of-plane bending using S4R elements.

![Clamped rectangular plate, with in-plane free-edge tension and a separate out-of-plane pressure case](images/Shell_Week11_img11_ShellMeshPlate.svg)<!-- style="display: block; width: 100%; max-width: 54rem; margin: auto;" -->

The steel plate is **120 × 40 × 2 mm**, with $E=200\,000\ \mathrm{MPa}$ and $\nu=0.30$. Use the midpoint of the clamped edge as the origin. The shell midsurface extends from $x=0$ to $120$ mm and from $y=-20$ to $+20$ mm at $z=0$. The edge at $x=0$ is clamped in both cases. For **tension**, apply **2 N/mm** uniformly along the free edge in the positive $x$ direction. For **bending**, apply **0.002 MPa** pressure on the top face.

1. Build the rectangular plate in **ABAQUS CAE** as a conventional shell. Assign the steel section and clamp the left edge. Run a static **tension** case first. Then run the **bending** case with the same geometry and clamp, and with the tension load removed.
2. Run both load cases for all four S4R meshes: $1\times1$, $3\times1$, $9\times3$ and $21\times7$. Record the signed displacement at the corner on the free edge where $y=+20$ mm, $(120,20,0)$ mm and the longitudinal stress $S_{11}$ on **SPOS** at the centre element's integration point $(60,0)$ mm. Check that the shell normal points in the positive $z$ direction.
3. For one mesh, use **Result → Section Points** to compare SPOS and SNEG for both load cases. What does the comparison tell you about membrane and bending stresses?
4. Which meshes would you trust for displacement and for stress, in each load case? Compare your reasoning with a partner.

Enter the signed results for all four meshes, including your $21\times7$ run (147 elements). Select **Plot curves** to see each result’s absolute percentage difference from your corresponding finest-mesh value. A curve needs a nonzero finest-mesh result to calculate percentages.

<!-- data-type="none" data-sortable="false" -->
| Elements | Tension $U_1$ (mm) | Tension $S_{11}$ (MPa) | Bending $U_3$ (mm) | Bending $S_{11}$ (MPa) |
| ---: | ---: | ---: | ---: | ---: |
| 1 | <span contenteditable="true" role="textbox" aria-label="Tension displacement, 1 element" data-week11-mesh-result="1-0" style="display:inline-block; min-width:6em; min-height:1.4em;"></span> | <span contenteditable="true" role="textbox" aria-label="Tension stress, 1 element" data-week11-mesh-result="1-1" style="display:inline-block; min-width:6em; min-height:1.4em;"></span> | <span contenteditable="true" role="textbox" aria-label="Bending displacement, 1 element" data-week11-mesh-result="1-2" style="display:inline-block; min-width:6em; min-height:1.4em;"></span> | <span contenteditable="true" role="textbox" aria-label="Bending stress, 1 element" data-week11-mesh-result="1-3" style="display:inline-block; min-width:6em; min-height:1.4em;"></span> |
| 3 | <span contenteditable="true" role="textbox" aria-label="Tension displacement, 3 elements" data-week11-mesh-result="3-0" style="display:inline-block; min-width:6em; min-height:1.4em;"></span> | <span contenteditable="true" role="textbox" aria-label="Tension stress, 3 elements" data-week11-mesh-result="3-1" style="display:inline-block; min-width:6em; min-height:1.4em;"></span> | <span contenteditable="true" role="textbox" aria-label="Bending displacement, 3 elements" data-week11-mesh-result="3-2" style="display:inline-block; min-width:6em; min-height:1.4em;"></span> | <span contenteditable="true" role="textbox" aria-label="Bending stress, 3 elements" data-week11-mesh-result="3-3" style="display:inline-block; min-width:6em; min-height:1.4em;"></span> |
| 27 | <span contenteditable="true" role="textbox" aria-label="Tension displacement, 27 elements" data-week11-mesh-result="27-0" style="display:inline-block; min-width:6em; min-height:1.4em;"></span> | <span contenteditable="true" role="textbox" aria-label="Tension stress, 27 elements" data-week11-mesh-result="27-1" style="display:inline-block; min-width:6em; min-height:1.4em;"></span> | <span contenteditable="true" role="textbox" aria-label="Bending displacement, 27 elements" data-week11-mesh-result="27-2" style="display:inline-block; min-width:6em; min-height:1.4em;"></span> | <span contenteditable="true" role="textbox" aria-label="Bending stress, 27 elements" data-week11-mesh-result="27-3" style="display:inline-block; min-width:6em; min-height:1.4em;"></span> |
| 147 | <span contenteditable="true" role="textbox" aria-label="Tension displacement, 147 elements" data-week11-mesh-result="147-0" style="display:inline-block; min-width:6em; min-height:1.4em;"></span> | <span contenteditable="true" role="textbox" aria-label="Tension stress, 147 elements" data-week11-mesh-result="147-1" style="display:inline-block; min-width:6em; min-height:1.4em;"></span> | <span contenteditable="true" role="textbox" aria-label="Bending displacement, 147 elements" data-week11-mesh-result="147-2" style="display:inline-block; min-width:6em; min-height:1.4em;"></span> | <span contenteditable="true" role="textbox" aria-label="Bending stress, 147 elements" data-week11-mesh-result="147-3" style="display:inline-block; min-width:6em; min-height:1.4em;"></span> |

<script input="submit" default="Plot curves" modify="false">
const counts = [1, 3, 27];
const read = (count, column) => {
  const cell = document.querySelector('[data-week11-mesh-result="' + count + '-' + column + '"]');
  const text = cell ? cell.textContent.trim().replace("−", "-") : "";
  return text !== "" && Number.isFinite(Number(text)) ? Number(text) : null;
};
const rows = counts.map(count => [count, ...[0, 1, 2, 3].map(column => read(count, column))]);
const reference = [0, 1, 2, 3].map(column => read(147, column));
const percentDifference = (value, target) => value === null || target === null || target === 0 ? null :
  Number((100 * Math.abs((value - target) / target)).toPrecision(6));
const differences = rows.map(([count, ...values]) => [
  count, ...values.map((value, column) => percentDifference(value, reference[column]))
]);
const chart = [
  "<!-- data-type='line' data-show data-title='Shell mesh sensitivity' data-xlabel='Number of elements' data-ylabel='Absolute difference from reference (%)' -->",
  "| Elements | Tension displacement | Tension stress | Bending displacement | Bending stress |",
  "| ---: | ---: | ---: | ---: | ---: |",
  ...differences.map(row => "| " + row.map(value => value ?? "").join(" | ") + " |"),
  "| 147 | " + reference.map(value => value === null || value === 0 ? "" : "0").join(" | ") + " |"
].join("\n");
const hasComparison = differences.some(row => row.slice(1).some(value => value !== null));
const content = hasComparison ? chart :
  "Enter a result for a coarser mesh and the corresponding nonzero 147-element result, then select Plot curves.";
send.dispatch("week11-shell-mesh-plots", content);
"Plot curves"
</script>

<script style="display:block" modify="false">
send.register("week11-shell-mesh-plots", content => send.liascript(content));
""
</script>

{{1}}
********************
**Reference values**

The uniform tension reference is $\sigma_x=1.00\ \mathrm{MPa}$ and $u_\mathrm{tip}=0.000600\ \mathrm{mm}$. The fully clamped edge restrains lateral contraction locally.

Treating the plate as a cantilever beam strip gives $w_\mathrm{tip}=-0.3888\ \mathrm{mm}$ and mid-length stresses of $+5.40$ and $-5.40\ \mathrm{MPa}$ on SPOS and SNEG. The strip result is a reference for comparison with the plate model.
********************

## Problem: Perforated I-Beam

![Cross-section and side view of a perforated I-beam. Three 60 mm holes are centred on the web at 250, 500 and 750 mm from the clamp.](images/Shell_Week11_img15_PerforatedIBeamProblem.svg)

The steel cantilever is **1000 mm** long and is clamped at the left end. A **1000 N** vertical load acts downwards at the centre of the free-end section. The material has $E=200\,000\ \mathrm{MPa}$ and $\nu=0.30$.

1. Model the perforated I-beam using **shell elements**.
2. Determine the maximum von Mises stress across the saved section points and the maximum vertical deflection magnitude, $|U_3|$.
3. Model the unperforated I-section with **B33 beam elements**. Record the same results and compare the tip deflection with your hand calculation.
4. Compare your results with a partner. How well do the two models agree? What can each idealisation tell you about the global response and the local stresses around the holes?

<div style="background-color: rgba(0, 126, 144, 0.14); border-left: 0.3em solid #007e90; border-radius: 0.3em; padding: 0.6em 1em; margin: 0.8em 0;">

**Quick hand check.** Before modelling, estimate the tip deflection magnitude for the unperforated cantilever. Use the supplied Euler–Bernoulli equation and second moment of area about the bending axis.

$|U_3| = \frac{PL^3}{3EI_y}, \qquad I_y = 10\,201\,570\ \mathrm{mm^4}.$

Use $P$ in N, $L$ in mm and $E$ in $\mathrm{N/mm^2}$. Keep your estimate to check the B33 tip deflection.

</div>

| Model | Maximum von Mises stress (MPa) | Maximum vertical deflection magnitude (mm) |
| --- | --- | --- |
| Shell model | <span contenteditable="true" role="textbox" aria-label="Shell maximum von Mises stress in MPa" style="display: inline-block; min-width: 7em; min-height: 1.5em; border-bottom: 1px solid #899aa3;"></span> | <span contenteditable="true" role="textbox" aria-label="Shell maximum vertical deflection in mm" style="display: inline-block; min-width: 7em; min-height: 1.5em; border-bottom: 1px solid #899aa3;"></span> |
| Beam model | <span contenteditable="true" role="textbox" aria-label="Beam maximum von Mises stress in MPa" style="display: inline-block; min-width: 7em; min-height: 1.5em; border-bottom: 1px solid #899aa3;"></span> | <span contenteditable="true" role="textbox" aria-label="Beam maximum vertical deflection in mm" style="display: inline-block; min-width: 7em; min-height: 1.5em; border-bottom: 1px solid #899aa3;"></span> |

<details>
<summary><strong>Reveal the reference results and Abaqus stress contour</strong></summary>

![Abaqus von Mises stress contour on SPOS for the perforated I-beam](images/Shell_Week11_img16_PerforatedIBeamMises.png)

Von Mises stress in MPa on the SPOS face, plotted on the undeformed geometry.

| Reference model | Maximum unaveraged von Mises stress (MPa) | Maximum vertical deflection magnitude (mm) |
| --- | ---: | ---: |
| Shell model | 7.81 | 0.193 |
| B33 beam model (20 elements) | 7.32 | 0.164 |

The B33 tip deflection magnitude is **0.164 mm** and is equal to the hand calculation. The B33 stress is the largest value at the saved integration and section points. It can change with refinement as those points move closer to the clamp. The shell can resolve stress variations around the holes. To assess an individual hole, inspect the stresses around its rim.

</details>

## Demonstration: The Same Perforated Beam as a 3D Solid

Compare the shell results and the perforated solid on the lectern PC. The prepared demonstration also includes a shear-flexible B31 beam for comparison with the B33 beam from the preceding exercise. The shell follows the web and flange midsurfaces. The solid meshes the full volume, including the flange and web thicknesses.

Open the prepared results in Abaqus/CAE **Visualization**. The [demonstration input files](files/Week11_Solid_Demo.zip) can be rerun in Abaqus/Standard.

{{1}}
********************
| Model | Structural elements | Nodal DOFs | Tip $U_3$ (mm) |
| --- | ---: | --- | ---: |
| B31 beam, plain | 20 | 3 translations + 3 rotations | −0.17654 |
| S4R shell, plain | 560 | 3 translations + 3 rotations | −0.18206 |
| S4R shell, perforated and refined | 840 | 3 translations + 3 rotations | −0.18653 |
| C3D8I solid, perforated | 368 | 3 translations | −0.18275 |

With the same viewing direction and display range, compare the stress pattern near the first hole. Use a section cut to inspect how the solid represents the flange thickness. The solid demonstration mesh uses two elements through each flange and one through the web. Its local peak is a mesh-dependent result.

Compare the meshes and equation counts as well as the solve times. These small jobs ran too quickly to establish a reliable speed ranking.
********************

## Modelling Problem: Gateshead Millennium Bridge

Allow **15 minutes** to sketch and justify your model, then **15 minutes** to compare modelling choices.

An image of the Gateshead Millennium Bridge is shown below.

![Gateshead Millennium Bridge in its raised position, annotated with supporting arch, suspension cables, walkway and railing, and pivot point](images/Shell_Week11_img14_GatesheadMillenniumBridge.png)<!-- style="display: block; width: 100%; max-width: 62rem; margin: auto;" -->

Photo by [Mike1024, public domain](https://commons.wikimedia.org/wiki/File:Gateshead_millennium_bridge_open.jpg).

<br>

Explain how you would set up a finite element model to efficiently analyse this structure. Describe and justify the element types you would use for the **supporting arch, suspension cables, walkway & railing, and pivot point** if you were modelling each component separately (they can be different) and explain how you would apply loads and boundary conditions. Sketch, explain and justify your meshing strategy for each component referring to the underlying element formulation.

Finite element models are commonly used to optimise geometric features within a structure. Explain how you could efficiently optimise the cross-section of the supporting arch based on your choice of element.

{{1}}
********************
**Check your modelling strategy**

After your attempt, compare your reasoning with a partner.

- [ ] **Element choice.** Did I justify an element type for each component and explain which behaviour it can represent?
- [ ] **Loads and restraints.** Did I show how loads transfer between the deck, cables, arch and supports, and which motions the pivot allows?
- [ ] **Meshing.** Did I sketch a mesh for each component, explain where I would refine it, and identify a result to check for convergence?
- [ ] **Optimisation.** Did I say which arch section properties I would vary and which results and constraints would guide my choice?

**Section 2 · Model setup for a real structure (30 marks)**

<div style="overflow-x: auto;">
<div class="week11-bridge-rubric" role="table" aria-label="Example Section 2 bridge marking rubric" style="display: grid; grid-template-columns: repeat(5, minmax(0, 1fr)); min-width: 86rem; border-top: 1px solid #888; border-left: 1px solid #888; color: #222; background: #fff; font-size: .93em; line-height: 1.4;">
<div role="row" style="display: contents;">
<div role="columnheader" aria-colspan="5" style="grid-column: 1 / -1; border-right: 1px solid #888; border-bottom: 1px solid #888; padding: .5em; font-weight: bold;">
Finite element modelling strategy for the Gateshead Millennium Bridge
</div>
</div>
<div role="row" style="display: contents;">
<div role="cell" aria-label="First class" style="display: flex; align-items: center; padding: .65em; border-right: 1px solid #888; border-bottom: 1px solid #888; background: #e2efda;">
A coherent and efficient strategy for all four bridge components. Element choices are justified through structural behaviour, formulation and limitations. Loads, supports and load transfer are physically consistent and avoid unnecessary restraints. Annotated sketches show component-specific meshes and refinement, with checks on the reliability of the results. Arch optimisation varies section properties efficiently and uses relevant results and constraints to justify the final choice.
</div>
<div role="cell" aria-label="Upper second" style="display: flex; align-items: center; padding: .65em; border-right: 1px solid #888; border-bottom: 1px solid #888; background: #fff;">
A sound strategy for all four components, with suitable elements and good justification. The main loads, supports and interfaces are represented appropriately. Sketches support a workable mesh, with some explanation of formulation and reliability. Arch optimisation is efficient and identifies relevant constraints. Minor omissions leave the overall approach sound.
</div>
<div role="cell" aria-label="Lower second" style="display: flex; align-items: center; padding: .65em; border-right: 1px solid #888; border-bottom: 1px solid #888; background: #fff;">
A broadly workable strategy, with incomplete justification or a weak treatment of one component. Main loads and supports are identified, with gaps in the load path or restraint reasoning. Mesh sketches are adequate and only partly linked to element formulation. The answer recognises optimisation, with limited detail about the procedure or constraints.
</div>
<div role="cell" aria-label="Third class" style="display: flex; align-items: center; padding: .65em; border-right: 1px solid #888; border-bottom: 1px solid #888; background: #fff;">
A basic strategy identifies plausible elements for the main components and some appropriate loads and supports. Justification is limited, and parts of the load path or restraint choices are unclear. Sketches show a usable starting mesh with little reasoning about refinement or reliability. The answer identifies a section property to vary, with limited explanation of how to choose the final section.
</div>
<div role="cell" aria-label="Below pass" style="display: flex; align-items: center; padding: .65em; border-right: 1px solid #888; border-bottom: 1px solid #888; background: #fce0df;">
The strategy is incomplete or contains major errors in element choice, loads or restraints. There is little explanation of component behaviour or load transfer. Mesh sketches and justifications are missing or unsuitable. Arch optimisation is missing or gives little basis for selecting a section against meaningful results and constraints.
</div>
</div>
<div role="row" style="display: contents;">
<div role="cell" style="display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); background: #f1f1f1;">
<div style="border-right: 1px solid #888; border-bottom: 1px solid #888; padding: .45em .1em; text-align: center; font-size: .87em;">
High 1st
</div>
<div style="border-right: 1px solid #888; border-bottom: 1px solid #888; padding: .45em .1em; text-align: center; font-size: .87em;">
Mid 1st
</div>
<div style="border-right: 1px solid #888; border-bottom: 1px solid #888; padding: .45em .1em; text-align: center; font-size: .87em;">
Low 1st
</div>
</div>
<div role="cell" style="display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); background: #f1f1f1;">
<div style="border-right: 1px solid #888; border-bottom: 1px solid #888; padding: .45em .1em; text-align: center; font-size: .87em;">
High 2:1
</div>
<div style="border-right: 1px solid #888; border-bottom: 1px solid #888; padding: .45em .1em; text-align: center; font-size: .87em;">
Low 2:1
</div>
</div>
<div role="cell" style="display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); background: #f1f1f1;">
<div style="border-right: 1px solid #888; border-bottom: 1px solid #888; padding: .45em .1em; text-align: center; font-size: .87em;">
High 2:2
</div>
<div style="border-right: 1px solid #888; border-bottom: 1px solid #888; padding: .45em .1em; text-align: center; font-size: .87em;">
Low 2:2
</div>
</div>
<div role="cell" style="display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); background: #f1f1f1;">
<div style="border-right: 1px solid #888; border-bottom: 1px solid #888; padding: .45em .1em; text-align: center; font-size: .87em;">
High Third
</div>
<div style="border-right: 1px solid #888; border-bottom: 1px solid #888; padding: .45em .1em; text-align: center; font-size: .87em;">
Low Third
</div>
</div>
<div role="cell" style="display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); background: #f1f1f1;">
<div style="border-right: 1px solid #888; border-bottom: 1px solid #888; padding: .45em .1em; text-align: center; font-size: .87em;">
Close fail
</div>
<div style="border-right: 1px solid #888; border-bottom: 1px solid #888; padding: .45em .1em; text-align: center; font-size: .87em;">
Fail
</div>
<div style="border-right: 1px solid #888; border-bottom: 1px solid #888; padding: .45em .1em; text-align: center; font-size: .87em;">
Poor fail
</div>
</div>
</div>
</div>
</div>

<br>

********************

@Week11Solution
<details>
<summary><strong>Worked answer</strong></summary>

**One defensible modelling approach.** The choices below follow from the results we want from the model. Other approaches can be justified if you explain how your assumptions, element choices, loads, restraints and mesh suit your analysis objective.

**Define the analysis first.** For global service deflection and member forces, model the bridge in its closed service position. If analysing lifting, use the raised or moving configuration, represent the actuator and account for the change in geometry and cable tension. Sketch the axes and show how loads pass from the walkway through the cables and arch into the pivots and foundations.

| Component | Element choice and justification | Loads, restraints and mesh |
| --- | --- | --- |
| Supporting arch | Use 3D beams for global axial force, bending and torsion. Use shells for local behaviour of a thin-walled arch section, or a solid submodel around a connection if through-thickness stress matters. | Include self-weight and actions transferred at cable connections. Refine the curved centreline until geometry and the relevant displacements or section forces stabilise. Include nodes at the cable anchors and support connections. |
| Suspension cables | Use 3D truss elements to represent the axial load carried by the cables. If a cable can go slack, use a tension-only formulation. Include pretension, geometric nonlinearity and enough segments to capture sag or large movement where relevant. | Connect the cable ends to the arch and deck at their physical anchors. Apply initial tension and cable weight when relevant. A straight idealisation can use one element when tension stays positive and distributed loading is negligible. Refine for curvature or varying tension. |
| Walkway and railing | Use shells for the deck plate to represent in-plane load, bending and load distribution. Use beams for rails, posts and stiffeners. An equivalent beam deck could be defensible if only global stiffness is required and the equivalent properties are established. | Apply pedestrian and cycle loading over the deck, plus self-weight and relevant wind or railing loads. Connect posts and cable anchors to the deck. Refine near attachments and compare deformation and stress at consistent physical locations. Use suitable element shapes and sufficient elements across curved or locally bending regions. |
| Pivot point | Use 3D solid elements to represent the complex pivot geometry for a detailed analysis. Include pin–bearing contact if local stresses are required. For a global model, use an MPC to connect the attachment region to a reference point on the pivot axis. | Refine a solid mesh around the pin, bearing surfaces and geometric transitions. In the simplified model, set the restraints or imposed rotation at the reference point to represent the pivot and operating mechanism for the chosen load case. |

**Typical meshes**

![Typical meshes for the bridge. Shorter beam elements near the arch support, truss segments along a sagging cable, rectangular deck quads refined at a cable anchor, and a fine ring of quads around a pivot bearing opening.](images/Shell_Week11_img17_BridgeMeshSchematics.svg)

Keep shell quadrilaterals regular and close to rectangular where the geometry allows. Refine where stress changes rapidly, such as around cable anchors, deck attachments and pivot contacts. The bearing-face mesh can be swept through the thickness to form brick elements where the geometry permits.

For the shell deck, use **fully integrated S4** in the refined high-stress regions and **reduced-integration S4R** elsewhere. Check that the stresses of interest stabilise with refinement.

If modelling components separately, transfer consistent interface forces or displacements from a global model and state which interface DOFs are shared. A fully fixed interface may remove the rotation that matters to the load path.

**Optimise the arch.** For a beam element with a uniform section, $EI$ is constant along the element and can be taken outside the bending stiffness integral: $\mathbf{k}_b=EI\int \mathbf{B}_b^T\mathbf{B}_b\,dx$. To try a different arch cross-section, change the beam section properties. The centreline geometry and mesh can be reused, so each new section can be tested without redrawing or remeshing the arch. Compare mass against constraints on deflection, section stress and stability, including buckling where relevant. Check promising sections using a shell model where local buckling or local stress matters. As in the I-beam investigation, the beam model can screen global deflection efficiently. The shell model can resolve how stresses vary around local geometry and connections.

</details>
</div>

## ABAQUS Problem: Control Lever

Model the aluminium control lever using **shell elements**. [Download the control lever IGES](../abaqus/Topic4/VirtualTopology/files/aft%20lever.igs).

![Control lever with a 150 N upward force at A, a pin at B and a clamp at C. The material is aluminium with Young's modulus 69 GPa and Poisson's ratio 0.33.](images/Shell_Week11_img18_AssessedControlLever.png)

- **Material.** Aluminium with $E=69\ \mathrm{GPa}$ and $\nu=0.33$.
- **Point A.** Apply the 150 N force in the direction shown.
- **Point B.** Fix all translations and leave all rotations free.
- **Point C.** Fix all degrees of freedom.

1. **Optimised thickness (5 marks).** Use your assigned yield strength $\sigma_\mathrm{yield}=[A]\ \mathrm{MPa}$ from the eLP. Optimise the thickness using the maximum stress at the clamped edge. Ignore the high stresses at the loaded end. Ensure the mesh has converged in the area of interest. Report the optimised thickness in **mm to two decimal places**.
2. **Modelling justification (5 marks).** Explain your model setup and describe and justify the element type you used. Sketch, explain and justify your meshing strategy for each component, referring to the underlying element formulation.

Follow the current eLP instructions for marking, submission and deadlines.

@[course(Virtual topology tutorial)](../abaqus/Topic4/VirtualTopology/VirtualTopology.md) · @[course(MPC tutorial)](../abaqus/Topic4/MPCs/MPCs.md)

## Further reading

@FurtherReading

@ReadingBook(@BeerBook,@BeerLibrary,```
- **Chapter 7, Stresses in Thin-Walled Pressure Vessels** covers hoop and longitudinal stresses in closed cylinders and membrane stresses in spheres.
```)

@ReadingBook(@LoganBook,@LoganLibrary,```
- **Chapter 12, Plate Bending Element** explains the bending behaviour that shell elements combine with in-plane behaviour.
```)

**Abaqus documentation**

- [Choosing a Shell Element](https://docs.software.vt.edu/abaqusv2026/English/SIMACAEELMRefMap/simaelm-c-shellelem.htm) explains when to use S4 or S4R.
- [About Shell Elements](https://docs.software.vt.edu/abaqusv2026/English/SIMACAEELMRefMap/simaelm-c-shelloverview.htm) explains reference surfaces, shell normals and face conventions.
