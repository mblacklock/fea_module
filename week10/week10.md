<!--
author: Matthew Blacklock
email: matthew.blacklock@northumbria.ac.uk
version: 1.0.1
mode: Presentation
import: https://raw.githubusercontent.com/MINT-the-GAP/lia-board-mode/main/README.md
        https://raw.githubusercontent.com/MINT-the-GAP/lia-annotation/main/README.md
        ../common/templates.md
comment: KB5034 Week 10 - plane stress element formulation and ABAQUS modelling; pre-class preparation.

@SolutionsHidden: <div class="week10-post-class" style="display: none;" hidden>
@SolutionsVisible: <div class="week10-post-class">
@Week10Solution: @SolutionsVisible

-->

# Week 10: Plane Stress Elements & ABAQUS Modelling

@moduleTitle

**Topic 3: 2D Stresses & Plane Stress Elements**

## Topic Learning Outcomes

By the end of this week, students will be able to:

**3.3. Derive** the stiffness matrix for plane stress elements.

**3.4. Determine** the appropriate meshing strategy for a 2D analysis in ABAQUS, taking into account the limitations of the elements in terms of shape functions and numerical integration.

## A. INDEPENDENT STUDY: Before class

**PREPARATION STARTS HERE**

Complete the **seven recordings in order** (approximately 30 minutes combined), then the **four ABAQUS tutorials** below.

Week 8 supplied the plane-stress material relationship, $\boldsymbol{\sigma}=\mathbf{D}\boldsymbol{\varepsilon}$. This week connects nodal displacements to strains and integrates their contribution to the element stiffness:

$$\mathbf{k}^{(e)}=t\int_{A^{(e)}}\mathbf{B}^{T}\mathbf{D}\mathbf{B}\,dA.$$

Follow the purpose of each step: interpolate displacement, calculate strain, map the element geometry, then integrate. Use the recordings for the derivations; the checks ask you to interpret those steps.

## Video 1: Shape Functions — Formulation Overview

**Approximately 4 minutes.**

@Panopto(fde6acd8-b66c-4ab4-ad13-b50e00820006)

[Open the recording in Panopto](https://northumbria.cloud.panopto.eu/Panopto/Pages/Viewer.aspx?id=fde6acd8-b66c-4ab4-ad13-b50e00820006)

**Look for:** The virtual-work sequence: express strain using displacement derivatives, use shape functions to express displacement through nodal values, form $\mathbf{B}$, then integrate $t\mathbf{B}^{T}\mathbf{D}\mathbf{B}$ over the element area.

{{1}}
********************
**Quick check**

Why are shape functions needed before forming the element stiffness matrix?

<!-- data-solution-button="3" -->
[(X)] They express displacement within the element in terms of nodal displacement values.
[( )] They interpolate strain directly from nodal strain values.
[( )] They relate nodal forces directly to strain without a displacement field.
****************************************
The interpolation connects the displacement field to the nodal unknowns. Differentiating it gives the strain–displacement relationship used in the stiffness integral.
****************************************
********************

## Video 2: Parametric Coordinates

**Approximately 3 minutes.**

@Panopto(d050ff26-dd17-4a85-aa5e-b50e0081ffe1)

[Open the recording in Panopto](https://northumbria.cloud.panopto.eu/Panopto/Pages/Viewer.aspx?id=d050ff26-dd17-4a85-aa5e-b50e0081ffe1)

**Look for:** How $\xi,\eta$ range from $-1$ to $+1$ in the reference element. Follow how the four nodal values lead to an interpolation containing $1$, $\xi$, $\eta$ and $\xi\eta$, rather than separate formulas for each physical element.

{{1}}
********************
**Quick check**

Why introduce parametric coordinates?

<!-- data-solution-button="3" -->
[(X)] To use a common reference element while mapping to the physical geometry.
[( )] To make every physical element a square with sides of length two.
[( )] To use reference-coordinate derivatives directly as physical-coordinate derivatives.
****************************************
The reference coordinates describe position within an element. A mapping relates them to the physical $x,y$ coordinates without changing the physical shape. Derivatives must also be transformed between the two coordinate systems.
****************************************
********************

## Video 3: Shape Functions — Deriving the Interpolation

**Approximately 8 minutes.**

@Panopto(a46f5c32-40f6-45a8-9e96-b50e0082058b)

[Open the recording in Panopto](https://northumbria.cloud.panopto.eu/Panopto/Pages/Viewer.aspx?id=a46f5c32-40f6-45a8-9e96-b50e0082058b)

**Look for:** How the four corner coordinates determine the interpolation coefficients, which are regrouped to obtain $N_1$ to $N_4$. The same shape functions describe geometry and displacement: this is the **isoparametric** approach. CPS4 functions are **bilinear**—linear in each reference coordinate separately.

{{1}}
********************
**Quick check**

What makes this element isoparametric?

<!-- data-solution-button="3" -->
[( )] The physical element must have the same square shape as the reference element.
[(X)] The same shape functions interpolate both geometry and displacement.
[( )] Geometry uses bilinear shape functions, but displacement uses a higher-order interpolation.
****************************************
The geometry uses $x=\sum_iN_ix_i$ and $y=\sum_iN_iy_i$; displacement uses $u=\sum_iN_iu_i$ and $v=\sum_iN_iv_i$. The nodal values differ, but the interpolation functions are the same.
****************************************
********************

## Video 4: Visualisation of Shape Functions

**Approximately 2 minutes.**

@Panopto(e0cb219f-2b0b-4783-afa8-b50e008208dc)

[Open the recording in Panopto](https://northumbria.cloud.panopto.eu/Panopto/Pages/Viewer.aspx?id=e0cb219f-2b0b-4783-afa8-b50e008208dc)

**Look for:** Why $N_1=1$ at node 1 and zero at the other nodes. Follow the shape-function plots and the property $N_1+N_2+N_3+N_4=1$ throughout the element.

{{1}}
********************
**Quick check**

Which statement about the shape functions is correct?

<!-- data-solution-button="3" -->
[( )] Each shape function equals one quarter throughout the element.
[(X)] Each shape function equals one at its own node and zero at the other nodes.
[( )] The shape functions sum to one only at the nodes.
****************************************
This nodal property ensures that interpolation reproduces the prescribed nodal values. Their sum is one, so equal nodal displacements also give a constant displacement throughout the element.
****************************************
********************

## Video 5: Strain–Displacement Matrix

**Approximately 2 minutes.**

@Panopto(803ab0a8-a023-4163-ae8d-b50e00820e18)

[Open the recording in Panopto](https://northumbria.cloud.panopto.eu/Panopto/Pages/Viewer.aspx?id=803ab0a8-a023-4163-ae8d-b50e00820e18)

**Look for:** How spatial derivatives of the displacement interpolation form $\mathbf{B}$, connecting nodal displacements to the strains used in the material relationship.

{{1}}
********************
**Quick check**

What does $\mathbf{B}$ do in $\boldsymbol{\varepsilon}=\mathbf{B}\mathbf{u}^{(e)}$?

<!-- data-solution-button="3" -->
[( )] It converts strain into stress at the point considered.
[( )] It interpolates displacement at the point considered from nodal displacements.
[(X)] It converts the element nodal displacements into strain at the point considered.
****************************************
$\mathbf{B}$ contains spatial derivatives of the shape functions, so it gives strain rather than displacement. The shape functions interpolate displacement; the material matrix $\mathbf{D}$ relates strain to stress.
****************************************
********************

## Video 6: Jacobian

**Approximately 5 minutes.**

@Panopto(e187e120-82c5-49c4-b307-b50e00820039)

[Open the recording in Panopto](https://northumbria.cloud.panopto.eu/Panopto/Pages/Viewer.aspx?id=e187e120-82c5-49c4-b307-b50e00820039)

**Look for:** Both roles of the Jacobian: transforming shape-function derivatives from parametric to physical coordinates when forming $\mathbf{B}$, and transforming the area integral using $\det\mathbf{J}$. Follow how its entries are calculated from the shape-function derivatives and nodal coordinates.

{{1}}
********************
**Quick check**

Why does the Jacobian determinant appear in the stiffness integral?

<!-- data-solution-button="3" -->
[(X)] It accounts for the change in area between reference and physical coordinates.
[( )] It multiplies each parametric shape-function derivative to give its physical derivative.
[( )] It supplies the Gauss integration weights, replacing the quadrature weights.
****************************************
The area transformation is $dA=\det\mathbf{J}\,d\xi\,d\eta$ for a correctly oriented mapping. Separately, the inverse Jacobian transforms parametric shape-function derivatives into physical derivatives when forming $\mathbf{B}$. The determinant scales area; it does not replace that derivative transformation or the Gauss weights.
****************************************
********************

## Video 7: Numerical Integration

**Approximately 6 minutes.**

@Panopto(e9e291eb-ba28-419f-9d38-b50e0082005f)

[Open the recording in Panopto](https://northumbria.cloud.panopto.eu/Panopto/Pages/Viewer.aspx?id=e9e291eb-ba28-419f-9d38-b50e0082005f)

**Look for:** How Gauss integration replaces an integral with a weighted sum. Compare **CPS4** (two points per reference direction, four in total) with **CPS4R** (one central point), and why distorted elements complicate integration.

{{1}}
********************
**Quick check**

What is changed by using fewer integration points?

<!-- data-solution-button="3" -->
[( )] The number of displacement degrees of freedom at each node.
[(X)] The numerical evaluation of the stiffness integral.
[( )] The order of the displacement interpolation within the element.
****************************************
Integration points sample the integral; they are not extra mesh nodes. Reduced integration uses fewer sampling points, not fewer nodal unknowns. Its accuracy depends on the formulation and mesh, so it is not automatically less accurate in every problem.
****************************************
********************

## Plane Stress Modelling in ABAQUS

Complete these **four tutorials in order**. The first two build the same plate using different workflows; the last two introduce symmetry and improve the mesh around a hole. Save your input file and CAE models as you work.

| Tutorial | Focus |
|:--|:--|
| **1. @[course(Create a plane-stress model using an input file)](../abaqus/Topic3/PlaneStressInput/PlaneStressInput.md)** | Connect the plate description to the keywords. Check node ordering, sets, plane-stress section/thickness and equivalent nodal loads. |
| **2. @[course(Create the model in ABAQUS CAE)](../abaqus/Topic3/PlaneStressCAE/PlaneStressCAE.md)** | Relate the graphical workflow to the input file. Check material/section assignment, pressure direction and the full/reduced integration element code. |
| **3. @[course(Apply symmetry boundary conditions)](../abaqus/Topic3/SymmetryBCs/SymmetryBCs.md)** | Model a quarter plate only when geometry, loading and constraints permit it. Restrain displacement normal to each symmetry cut; leave tangential displacement free. |
| **4. @[course(Partition a 2D model to aid meshing)](../abaqus/Topic3/Partitioning/Partitioning.md)** | Partition around the hole, control local seeds and element shape, and compare stress distributions. Check compatible seed counts for a swept mesh. |

## Before-class Completion Check

- [ ] I can explain how shape functions use nodal values to interpolate displacement.
- [ ] I can distinguish reference/parametric coordinates from physical coordinates.
- [ ] I can explain how $\mathbf{B}$ relates nodal displacements to strain.
- [ ] I can explain how the Jacobian relates the physical and reference coordinates and why its determinant appears in the area integral.
- [ ] I can explain why numerical integration uses weighted values at integration points.
- [ ] I have created the plane-stress plate using both an input file and ABAQUS CAE, checking thickness, loads and element type.
- [ ] I can identify symmetry cuts and apply the corresponding displacement constraints.
- [ ] I have used partitioning and local seeds to improve the mesh around a hole.

Bring your notes, saved models and any questions to the lectorial.

## B. LECTORIAL: Formulation and Modelling Decisions

**How does element formulation inform an engineering modelling decision?**

We will interpret the Jacobian, investigate element distortion and compare integration rules, then use those ideas to build and evaluate meshes for the original plate problem.

**Assessment feedback:** Discuss questions from the quiz and ABAQUS problem. Which modelling choices or results need clarification?

## Retrieval: From Shape Functions to Stiffness

Choose one answer per question. Explain your choice to a neighbour before selecting **Check**.

**1. What determines the displacement at a point inside an element?**

<!-- data-solution-button="3" -->
[( )] The displacement of the nearest node.
[(X)] A weighted sum of the nodal displacements, using the shape functions at that point.
[( )] An equal average of the nodal displacements at every point.
****************************************
The shape functions give the weights in the displacement interpolation. The weights depend on where the point lies within the element.
****************************************

**2. What is the advantage of using a reference square in parametric coordinates?**

<!-- data-solution-button="3" -->
[( )] Each quadrilateral has the same physical area when mapped from the square.
[( )] The strain–displacement matrix has the same value for every quadrilateral.
[(X)] The integration limits are the same for quadrilaterals of different shapes and sizes.
****************************************
Each physical quadrilateral maps to the same reference domain, $[-1,1]\times[-1,1]$. The Jacobian accounts for the geometry in the mapping.
****************************************

**3. What does the strain–displacement matrix $\mathbf{B}$ calculate from the nodal displacements?**

<!-- data-solution-button="3" -->
[(X)] The strains at a point in the element.
[( )] The displacements at a point in the element.
[( )] The stresses at a point in the element.
****************************************
Shape functions interpolate displacements. Their physical derivatives form $\mathbf{B}$, which gives strain. The material matrix $\mathbf{D}$ then relates strain to stress.
****************************************

**4. Which parts of the Jacobian are used to form $\mathbf{B}$ and transform the area integral?**

<!-- data-solution-button="3" -->
[( )] The determinant transforms derivatives for $\mathbf{B}$, and the inverse scales the area measure.
[(X)] The inverse transforms derivatives for $\mathbf{B}$, and the determinant scales the area measure.
[( )] The determinant scales both the derivatives and the area measure.
****************************************
The inverse Jacobian converts shape-function derivatives from parametric to physical coordinates. For a correctly oriented element, the determinant scales the differential area in the integral.
****************************************

**5. What changes when reduced integration is used for a four-node element?**

<!-- data-solution-button="3" -->
[( )] The same sampling points are used with smaller weights.
[( )] Fewer nodal displacements are used to interpolate the displacement field.
[(X)] The stiffness integrand is sampled at fewer points, with the same nodal unknowns.
****************************************
Gaussian integration approximates the stiffness integral with a weighted sum of sampled values. Reduced integration uses fewer points and retains the four-node displacement interpolation.
****************************************

## Worked Example: The Jacobian of a Rectangular Element

To evaluate the element stiffness over the reference square, use $\det\mathbf{J}$ to transform the area element: $dA=\det\mathbf{J}\,d\xi\,d\eta$.

$$\begin{aligned}
\mathbf{k}^{(e)}&=t\int_{A^{(e)}}\mathbf{B}^{T}\mathbf{D}\mathbf{B}\,dA\\
&=t\int_{-1}^{1}\int_{-1}^{1}\mathbf{B}^{T}\mathbf{D}\mathbf{B}\,\det\mathbf{J}\,d\xi\,d\eta.
\end{aligned}$$

Consider the **6 × 4** four-node rectangular element below.

![Original rectangular element with nodes 1 to 4 and coordinates](images/PlaneStress_Week10_img01_Rectangle.svg)<!-- style="width: 55%; display: block; margin: auto;" -->

$$x=\sum_{i=1}^{4}N_i x_i,\qquad y=\sum_{i=1}^{4}N_i y_i,\qquad
\mathbf{J}=\begin{bmatrix}x_{,\xi}&y_{,\xi}\\x_{,\eta}&y_{,\eta}\end{bmatrix}.$$

1. Use the shape functions and nodal coordinates to find $x(\xi,\eta)$ and $y(\xi,\eta)$. Calculate $\mathbf{J}$ and $\det\mathbf{J}$.
2. Compare the physical and reference areas. What does $\det\mathbf{J}$ tell you about the change in area?
3. How do you obtain the physical shape-function derivatives used to form $\mathbf{B}$?

@Week10Solution
<details>
<summary><strong>Worked solution: rectangular element</strong></summary>

$$\begin{aligned}
N_1&=\tfrac14(1-\xi)(1-\eta),&N_2&=\tfrac14(1+\xi)(1-\eta),\\
N_3&=\tfrac14(1+\xi)(1+\eta),&N_4&=\tfrac14(1-\xi)(1+\eta).
\end{aligned}$$

The nodal coordinates give

$$x=6(N_2+N_3)=3(1+\xi),\qquad y=4(N_3+N_4)=2(1+\eta).$$

Hence

$$\mathbf{J}=\begin{bmatrix}3&0\\0&2\end{bmatrix},\qquad \boxed{\det\mathbf{J}=6}.$$

The coordinate derivatives are constant across the rectangle. The reference square has area 4 and the physical rectangle has area 24, giving the constant area scale $24/4=6$. For this element, the determinant in the stiffness integral is therefore a constant factor of 6.

To form $\mathbf{B}$, use the inverse Jacobian to convert the derivatives:

$$\begin{bmatrix}N_{i,x}\\N_{i,y}\end{bmatrix}
=\mathbf{J}^{-1}\begin{bmatrix}N_{i,\xi}\\N_{i,\eta}\end{bmatrix}
=\begin{bmatrix}1/3&0\\0&1/2\end{bmatrix}\begin{bmatrix}N_{i,\xi}\\N_{i,\eta}\end{bmatrix}.$$

</details>
</div>

## Problem: The Jacobian Determinant of a Parallelogram

![Original parallelogram element](images/PlaneStress_Week10_img02_Parallelogram.svg)<!-- style="width: 65%; display: block; margin: auto;" -->

The determinant is constant across this parallelogram. Use the nodal coordinates and the reference square $[-1,1]\times[-1,1]$ to find $\det\mathbf{J}$ from the two areas.

<div style="max-width: 26rem;">

**Enter $\det\mathbf{J}$ as a decimal.**

<!-- data-solution-button="3" -->
[[1.5]]
<script>
const raw = "@input".trim();
const value = Number(raw);
raw.length > 0 && Number.isFinite(value) && Math.abs(value - 1.5) <= 0.001
</script>
****************************************
Correct. The determinant is the ratio of the physical area to the reference area for this element.
****************************************

</div>

@Week10Solution
<details>
<summary><strong>Worked solution: parallelogram</strong></summary>

The parallelogram has base $3$ and perpendicular height $2$, so its area is $6$. The reference square has area $2\times2=4$. Since the determinant is constant and the node order gives positive orientation,

$$\boxed{\det\mathbf{J}=\frac{A_{\mathrm{xy}}}{A_{\mathrm{\xi\eta}}}=\frac{6}{4}=1.5}.$$

</details>
</div>

## Problem: Investigating Element Distortion

Compare a rectangle, a non-rectangular parallelogram and a general quadrilateral. Watch the symbolic expressions; display the CPS4/CPS4R integration points.

**Your investigation.** Start from **Reset 6 × 4**:

1. Create a rectangle and examine its Jacobian determinant.
2. Create a parallelogram that is not rectangular. Is the determinant still constant?
3. Move one node to create a general quadrilateral. How does the determinant change?
4. Which geometries give a constant determinant, and which give dependence on $\xi$ and/or $\eta$?
5. Looking at the stiffness integral, predict which geometries could make its integration more challenging. Revisit your prediction after the Gaussian investigation.

   $$\mathbf{k}^{(e)}=t\int_{-1}^{1}\int_{-1}^{1}\mathbf{B}^{T}\mathbf{D}\mathbf{B}\,\det\mathbf{J}\,d\xi\,d\eta.$$

Compare your observations and reasoning with a neighbour. Use **Edit node coordinates** if you want to set up an exact parallelogram.

<iframe src="https://mblacklock.github.io/fea_module/interactive/jacobian_interactive.html" title="Interactive Jacobian and element distortion" width="100%" height="800" style="border: none;"></iframe>

{{1}}
********************
**Discussion: Geometry and the Stiffness Integral**

- **Rectangles and parallelograms:** constant Jacobian matrix and determinant.
- **General distorted quadrilaterals:** the determinant varies with parametric position, making the stiffness integrand more complicated.

How could we check whether a numerical integration rule gives an accurate estimate? Next, compare rules for functions whose exact integrals we know.
********************

## Problem: Compare Gaussian Integration Rules

For each original function, calculate the **exact integral**, the **one-point estimate** and the **two-point estimate** over $[-1,1]$:

$$F_A(x)=6x+2,\qquad F_B(x)=3x^2+2x+5.$$

$$I=\int_{-1}^{1}F(x)\,dx\approx\sum_{i=1}^{P}w_iF(x_i).$$

| Rule | Points $x_i$ | Weights $w_i$ |
|:--|:--|:--|
| $P=1$ | $0$ | $2$ |
| $P=2$ | $-1/\sqrt3,\;+1/\sqrt3$ | $1,\;1$ |

**Compare your results:** Which rule is exact for each function? Why does the quadratic need more sampling points?

Enter values to within **0.001** when checking.

<div style="display: flex; flex-wrap: wrap; gap: 1rem 3rem;">
<div style="flex: 1 1 18rem; max-width: 26rem; min-width: 0;">

**Function $F_A$**

**Exact integral:**

<!-- data-solution-button="3" -->
[[4]]
<script>
const raw = "@input".trim(); const value = Number(raw);
raw.length > 0 && Number.isFinite(value) && Math.abs(value - 4) <= 0.001
</script>
****************************************
Correct. Compare the exact value and both integration estimates.
****************************************

**One-point estimate:**

<!-- data-solution-button="3" -->
[[4]]
<script>
const raw = "@input".trim(); const value = Number(raw);
raw.length > 0 && Number.isFinite(value) && Math.abs(value - 4) <= 0.001
</script>
****************************************
Correct. Compare the exact value and both integration estimates.
****************************************

**Two-point estimate:**

<!-- data-solution-button="3" -->
[[4]]
<script>
const raw = "@input".trim(); const value = Number(raw);
raw.length > 0 && Number.isFinite(value) && Math.abs(value - 4) <= 0.001
</script>
****************************************
Correct. Compare the exact value and both integration estimates.
****************************************

</div>
<div style="flex: 1 1 18rem; max-width: 26rem; min-width: 0;">

**Function $F_B$**

**Exact integral:**

<!-- data-solution-button="3" -->
[[12]]
<script>
const raw = "@input".trim(); const value = Number(raw);
raw.length > 0 && Number.isFinite(value) && Math.abs(value - 12) <= 0.001
</script>
****************************************
Correct. Compare the exact value and both integration estimates.
****************************************

**One-point estimate:**

<!-- data-solution-button="3" -->
[[10]]
<script>
const raw = "@input".trim(); const value = Number(raw);
raw.length > 0 && Number.isFinite(value) && Math.abs(value - 10) <= 0.001
</script>
****************************************
Correct. Compare the exact value and both integration estimates.
****************************************

**Two-point estimate:**

<!-- data-solution-button="3" -->
[[12]]
<script>
const raw = "@input".trim(); const value = Number(raw);
raw.length > 0 && Number.isFinite(value) && Math.abs(value - 12) <= 0.001
</script>
****************************************
Correct. Compare the exact value and both integration estimates.
****************************************

</div>
</div>

@Week10Solution
<details>
<summary><strong>Worked solution: exact and Gaussian integrals</strong></summary>

**Linear function**

$$I_A=[3x^2+2x]_{-1}^{1}=5-1=4.$$

$$G_{1,A}=2F_A(0)=4,$$

$$G_{2,A}=\left(-\frac6{\sqrt3}+2\right)+\left(\frac6{\sqrt3}+2\right)=4.$$

**Quadratic function**

$$I_B=[x^3+x^2+5x]_{-1}^{1}=7-(-5)=12.$$

$$G_{1,B}=2F_B(0)=10,$$

$$G_{2,B}=\left(6-\frac2{\sqrt3}\right)+\left(6+\frac2{\sqrt3}\right)=12.$$

One-point integration misses the quadratic contribution: $10$ rather than $12$, an underestimate of $16.7\%$. Two-point integration is exact for both functions.

A $P$-point Gauss–Legendre rule integrates polynomials up to degree $2P-1$ exactly over $[-1,1]$: degree 1 for one point and degree 3 for two points. The integration rule, rather than merely the number of nodes in an FE mesh, determines this exactness.

</details>
</div>

## Problem: Investigating Gaussian Integration

**Investigate in pairs — 8 minutes.** Predict before changing the controls:

1. Check the two functions you have just calculated using one and two points.
2. Select $x^n$. Compare $x^2$ and $x^4$ using one, two and three points. Which rules are exact?
3. Try an odd power. Does an exact result for this particular function prove that the rule integrates every polynomial of that degree exactly?
4. Explain how increasing the number of integration points changes the range of functions integrated exactly. Revisit your prediction about distorted elements.

<iframe src="https://mblacklock.github.io/fea_module/interactive/gaussian_integration_interactive.html" title="Interactive Gaussian integration" width="100%" height="680" style="border: none;"></iframe>

<details>
<summary><strong>Connect the two investigations</strong></summary>

A $P$-point Gauss–Legendre rule is exact for every polynomial through degree $2P-1$. Over $[-1,1]$, odd powers such as $x^7$ also integrate to zero because the areas above and below the axis cancel. Even the one-point rule gets $x^7$ right because the centre sample is zero.

For the element stiffness integral, geometry affects both $\mathbf{B}$ and $\det\mathbf{J}$. Distortion makes the integrand more complicated, so the same integration rule may become less accurate. A constant determinant does not, by itself, establish the accuracy of the whole FE model.

</details>

## Discussion: Gaussian Integration and Finite Elements

$$\mathbf{k}^{(e)}=t\int_{-1}^{1}\int_{-1}^{1}\mathbf{B}^{T}\mathbf{D}\mathbf{B}\,\det\mathbf{J}\,d\xi\,d\eta.$$

![CPS4R and CPS4 integration point layouts on the reference square](images/PlaneStress_Week10_img03_IntegrationPoints.svg)<!-- style="width: 90%; display: block; margin: auto;" -->

For **CPS4R**, the point is $(0,0)$. For **CPS4**, use all combinations $(\pm1/\sqrt3,\pm1/\sqrt3)$.

**1. Why use numerical integration to evaluate the element stiffness?**

<!-- data-solution-button="3" -->
[( )] The integration points provide extra nodal displacements for the element.
[(X)] A weighted sum of integrand values is practical even when the integral is difficult to evaluate analytically.
[( )] The reference coordinates make the stiffness integrand constant across the element.
****************************************
The Gauss rule evaluates the stiffness integrand at selected points and multiplies each value by its weight. The reference square gives fixed integration limits, while the integrand can still vary across it.
****************************************

**2. What is the trade-off when using CPS4R instead of CPS4?**

<!-- data-solution-button="3" -->
[(X)] Fewer integration points can speed up the calculation, but the stiffness integral may be less accurate.
[( )] Fewer integration points can speed up the calculation and increase integration accuracy.
[( )] Both rules take the same amount of integration work because the elements have the same number of nodes.
****************************************
CPS4R evaluates the stiffness integrand at one point per element. CPS4 uses four. Fewer evaluations reduce the integration work, but one point can miss how the integrand varies across the element.
****************************************

**3. How do mesh size and element shape affect accuracy, even with full integration?**

<!-- data-solution-button="3" -->
[( )] Only element size matters. Full integration compensates for distorted shapes.
[( )] Only element shape matters. Well-shaped elements capture stress gradients at any size.
[(X)] Large elements can miss steep stress gradients, and distorted elements can reduce the accuracy of the result.
****************************************
Use smaller elements where stress changes rapidly and check that they have suitable shapes. Full integration evaluates the stiffness for the mesh you give it. The size and shape of those elements still affect the result.
****************************************

**4. How does element distortion affect Gauss integration?**

![A rectangular element and a distorted quadrilateral with mapped xi and eta directions](images/PlaneStress_Week10_img12_ElementDistortion.svg)<!-- style="width: 90%; display: block; margin: auto;" -->

Use the **same Gauss rule** for both elements. In which element does $\det\mathbf{J}$ vary from point to point? How could that affect the accuracy of the stiffness integral?

<details>
<summary><strong>Connect the Jacobian to the Gauss sum</strong></summary>

Each Gauss point contributes its weight times the stiffness integrand at that point:

$$\mathbf{k}^{(e)}\approx t\sum_{i=1}^{P}\sum_{j=1}^{P}w_iw_j
\left[\mathbf{B}^{T}\mathbf{D}\mathbf{B}\,\det\mathbf{J}\right]_{(\xi_i,\eta_j)}.$$

- **Rectangle or parallelogram.** $\det\mathbf{J}$ is constant and can come outside the sum. For this four-node element with constant material properties and thickness, the stiffness integrand is at most degree 2 in each of $\xi$ and $\eta$. A $2\times2$ Gauss rule is exact through degree 3 in each direction, so it integrates the stiffness exactly.
- **Distorted quadrilateral.** $\det\mathbf{J}$ varies across the reference square, so we evaluate it at each Gauss point. $\mathbf{B}$ uses $\mathbf{J}^{-1}$, so the stiffness integrand can involve division by $\det\mathbf{J}$. It can become a ratio of polynomials, and the degree-3 exactness guarantee no longer applies.

</details>

## Modelling: Investigating Meshing Strategies

**LO 3.4. Determine** the appropriate meshing strategy for a 2D analysis in ABAQUS, taking into account the limitations of the elements in terms of shape functions and numerical integration.

**Can you obtain a reliable stress prediction using as few elements as possible?**

![Steel plate with a centred hole under vertical tensile loading](images/PlaneStress_Week10_img04_PlateProblem.svg)<!-- style="width: 75%; display: block; margin: auto;" -->

Use the original **100 × 100 mm** plate, central **6 mm diameter hole**, thickness **0.1 mm**, and equal **50 MPa tensile tractions** on the top and bottom edges. $E=200$ GPa; $\nu=0.30$.

Build your own **quarter-plate plane stress model** in ABAQUS using the dimensions, material and loading shown above.

Check the model before meshing: $u_x=0$ on the vertical symmetry cut and $u_y=0$ on the horizontal cut. Tangential motion, the hole boundary and the unloaded outer edge remain free.

## Investigation: Coarse, Global and Local Meshes

**Apply your pre-class modelling skills; make and justify your own meshing decisions.**

| Strategy | Investigate |
|:--|:--|
| Coarse baseline | Choose CPS4 or CPS4R, mesh and run. Where are geometry and stress gradients poorly resolved? |
| Global refinement | Refine the whole model at least twice. How much does the maximum stress change, and how many elements does each improvement cost? |
| Local refinement | Partition and seed around the hole. Can you obtain comparable stability in the peak stress with substantially fewer elements? Refine locally again to check. |

Keep the element type fixed while comparing mesh refinements. Inspect element shapes and mesh transitions. Choose your own seed sizes.

**Checkpoint:** compare your baseline and refinement plan with a neighbour before continuing.

**Compare CPS4 and CPS4R.** Choose one of your completed meshes and run it again with the other element type. Keep the mesh, geometry, loading and stress extraction the same. Record how the result changes when only the element formulation changes.

<details>
<summary><strong>Extension: element distortion</strong></summary>

Compare a good local mesh with a more distorted transition. Relate the differences to the Jacobian investigation.

</details>

## Record, Compare and Recommend

Click a blank cell to enter your results. Keep a copy in your notes or use the [blank results CSV](files/Week10_Mesh_Results.csv).

| Mesh strategy | Element type | Number of elements | Maximum S, Mises (MPa) | Quality / accuracy observations |
|:--|:--|:--|:--|:--|
| Coarse baseline | <span contenteditable="true" role="textbox" aria-label="Element type for coarse baseline" style="display:inline-block; min-width:5em; min-height:1.5em; border-bottom:1px solid #899aa3;"></span> | <span contenteditable="true" role="textbox" aria-label="Number of elements for coarse baseline" style="display:inline-block; min-width:5em; min-height:1.5em; border-bottom:1px solid #899aa3;"></span> | <span contenteditable="true" role="textbox" aria-label="Maximum von Mises stress in MPa for coarse baseline" style="display:inline-block; min-width:6em; min-height:1.5em; border-bottom:1px solid #899aa3;"></span> | <span contenteditable="true" role="textbox" aria-label="Observations for coarse baseline" style="display:inline-block; min-width:10em; min-height:1.5em; border-bottom:1px solid #899aa3;"></span> |
| Global refinement 1 | <span contenteditable="true" role="textbox" aria-label="Element type for global refinement 1" style="display:inline-block; min-width:5em; min-height:1.5em; border-bottom:1px solid #899aa3;"></span> | <span contenteditable="true" role="textbox" aria-label="Number of elements for global refinement 1" style="display:inline-block; min-width:5em; min-height:1.5em; border-bottom:1px solid #899aa3;"></span> | <span contenteditable="true" role="textbox" aria-label="Maximum von Mises stress in MPa for global refinement 1" style="display:inline-block; min-width:6em; min-height:1.5em; border-bottom:1px solid #899aa3;"></span> | <span contenteditable="true" role="textbox" aria-label="Observations for global refinement 1" style="display:inline-block; min-width:10em; min-height:1.5em; border-bottom:1px solid #899aa3;"></span> |
| Global refinement 2 | <span contenteditable="true" role="textbox" aria-label="Element type for global refinement 2" style="display:inline-block; min-width:5em; min-height:1.5em; border-bottom:1px solid #899aa3;"></span> | <span contenteditable="true" role="textbox" aria-label="Number of elements for global refinement 2" style="display:inline-block; min-width:5em; min-height:1.5em; border-bottom:1px solid #899aa3;"></span> | <span contenteditable="true" role="textbox" aria-label="Maximum von Mises stress in MPa for global refinement 2" style="display:inline-block; min-width:6em; min-height:1.5em; border-bottom:1px solid #899aa3;"></span> | <span contenteditable="true" role="textbox" aria-label="Observations for global refinement 2" style="display:inline-block; min-width:10em; min-height:1.5em; border-bottom:1px solid #899aa3;"></span> |
| Local refinement 1 | <span contenteditable="true" role="textbox" aria-label="Element type for local refinement 1" style="display:inline-block; min-width:5em; min-height:1.5em; border-bottom:1px solid #899aa3;"></span> | <span contenteditable="true" role="textbox" aria-label="Number of elements for local refinement 1" style="display:inline-block; min-width:5em; min-height:1.5em; border-bottom:1px solid #899aa3;"></span> | <span contenteditable="true" role="textbox" aria-label="Maximum von Mises stress in MPa for local refinement 1" style="display:inline-block; min-width:6em; min-height:1.5em; border-bottom:1px solid #899aa3;"></span> | <span contenteditable="true" role="textbox" aria-label="Observations for local refinement 1" style="display:inline-block; min-width:10em; min-height:1.5em; border-bottom:1px solid #899aa3;"></span> |
| Local refinement 2 | <span contenteditable="true" role="textbox" aria-label="Element type for local refinement 2" style="display:inline-block; min-width:5em; min-height:1.5em; border-bottom:1px solid #899aa3;"></span> | <span contenteditable="true" role="textbox" aria-label="Number of elements for local refinement 2" style="display:inline-block; min-width:5em; min-height:1.5em; border-bottom:1px solid #899aa3;"></span> | <span contenteditable="true" role="textbox" aria-label="Maximum von Mises stress in MPa for local refinement 2" style="display:inline-block; min-width:6em; min-height:1.5em; border-bottom:1px solid #899aa3;"></span> | <span contenteditable="true" role="textbox" aria-label="Observations for local refinement 2" style="display:inline-block; min-width:10em; min-height:1.5em; border-bottom:1px solid #899aa3;"></span> |
| Repeat of a mesh above with the other element type | <span contenteditable="true" role="textbox" aria-label="Element type for matched CPS4 and CPS4R comparison" style="display:inline-block; min-width:5em; min-height:1.5em; border-bottom:1px solid #899aa3;"></span> | <span contenteditable="true" role="textbox" aria-label="Number of elements for matched CPS4 and CPS4R comparison" style="display:inline-block; min-width:5em; min-height:1.5em; border-bottom:1px solid #899aa3;"></span> | <span contenteditable="true" role="textbox" aria-label="Maximum von Mises stress in MPa for matched CPS4 and CPS4R comparison" style="display:inline-block; min-width:6em; min-height:1.5em; border-bottom:1px solid #899aa3;"></span> | <span contenteditable="true" role="textbox" aria-label="Observations for matched CPS4 and CPS4R comparison" style="display:inline-block; min-width:10em; min-height:1.5em; border-bottom:1px solid #899aa3;"></span> |

For this investigation, compare the maximum **S, Mises at element integration points over the whole quarter plate**. Use the same output position and region for every run. Do not mix this with averaged nodal contour maxima; retain consistent extrapolation/averaging settings for any contour comparisons.

Plot maximum stress against element count, distinguishing global and local refinement. Explain:

1. Which strategy gives the most useful improvement per additional element?
2. What evidence supports the reliability of your final result? What remains uncertain?
3. Which mesh and element type would you recommend, and why?

Compare recommendations with another pair before viewing the original results.

## Plate Study: Compare Mesh Strategies

Compare your investigation with the advantages and limitations of each original mesh. **Advance one step at a time during the discussion.**

{{1}}
********************
**1. Coarse mesh and global refinement**

![Original coarse mesh and stress contour, approximately 250 elements](images/PlaneStress_Week10_img05_CoarseMeshStress.png)<!-- style="width: 75%; display: block; margin: auto;" -->

![Original globally refined mesh, approximately 12500 elements](images/PlaneStress_Week10_img06_GlobalRefinement.png)<!-- style="width: 75%; display: block; margin: auto;" -->

Where does the coarse mesh miss important detail? Where does global refinement spend elements that may contribute little to the peak-stress prediction?

********************

{{2}}
********************
**2. Partitioning and local refinement**

![Original partition around the hole in the quarter plate](images/PlaneStress_Week10_img07_PartitionedPlate.png)<!-- style="width: 55%; display: block; margin: auto;" -->

![Original local seeds and mesh transition around the hole](images/PlaneStress_Week10_img08_LocalRefinement.png)<!-- style="width: 80%; display: block; margin: auto;" -->

![Original locally refined stress contour, approximately 450 elements](images/PlaneStress_Week10_img09_LocalMeshStress.png)<!-- style="width: 80%; display: block; margin: auto;" -->

How does this mesh concentrate resolution near the hole? What would you inspect before accepting its stress result?

********************

{{3}}
********************
**3. Original stress convergence plot**

![Original stress convergence illustration approaching 150 MPa](images/PlaneStress_Week10_img10_StressConvergence.png)<!-- style="width: 85%; display: block; margin: auto;" -->

The original coarse contour peaks at approximately **128 MPa**; the locally refined contour reaches approximately **150 MPa**. Does the plot support your refinement strategy? What additional information would you want before claiming convergence?

These original contours use **S, Mises (Avg: 75%)**, whereas your table uses integration-point values. Treat the figures as illustrative comparisons, not numerical targets for your runs. Compare the **same stress measure, location and output treatment** as your mesh is refined. Explain how you would judge whether successive changes are sufficiently small for the engineering purpose.

********************

@Week10Solution
<details>
<summary><strong>Post-class reference: modelling decisions</strong></summary>

Plane stress is appropriate for this thin plate under in-plane traction. The geometry and loading are symmetric about both centre lines, permitting a quarter model. On the vertical symmetry cut set $u_x=0$; on the horizontal cut set $u_y=0$. Tangential displacement remains free. The hole boundary and unloaded outer side are traction-free.

A four-node plane-stress quadrilateral is consistent with the tutorial approach. A CPS4 or CPS4R choice must be justified using the integration behaviour discussed above, element quality and refinement evidence; the source images do not establish which code produced these results.

Partition around the hole, use local edge seeds to resolve its curvature and stress gradient, and transition to a coarser mesh away from the concentration. Inspect distorted elements and compare successive local refinements with consistent stress output. The source contours show **S, Mises (Avg: 75%)**: do not silently compare an averaged contour maximum with an integration-point stress or a different component.

The original approximately 250-element contour shows 128.1 MPa; the approximately 450-element local-refinement contour shows 149.8 MPa. The approximately 12,500-element image illustrates global refinement but supplies no separate numerical stress result. The convergence plot is illustrative and has no numerical element-count ticks; it is not a tabulated convergence record or a prescribed tolerance.

</details>
</div>

## ABAQUS Problem

Apply the same modelling checks to your assigned ABAQUS problem: use your own **A, B and C values** and the exact current eLP instructions. The fixed-value class results are not answers to your assessed model.

![Assessed steel plate: side length A, centred hole diameter B and tensile traction C](images/PlaneStress_Week10_img13_AssessedPlate.svg)<!-- style="width: 75%; display: block; margin: auto;" -->

- Check geometry, units, loading, supports and permitted symmetry before meshing.
- Justify element formulation, refinement strategy and the reliability of the requested result.
- Check the requested stress measure, output treatment and rounding. Keep your input (`.inp`) and message (`.msg`) files for the portfolio.
- Follow the current quiz and coursework deadlines on Blackboard.

## In-class Completion Check

- [ ] I can explain how interpolation, $\mathbf{B}$, $\mathbf{D}$ and integration contribute to element stiffness.
- [ ] I can interpret the Jacobian's derivative and area transformations.
- [ ] I can explain which quadrilateral shapes have a constant Jacobian and which have a Jacobian that varies across the element.
- [ ] I can apply a Gaussian rule and explain why its accuracy depends on the integrand.
- [ ] I can justify an element type and compare global with local refinement using consistent stress output.
- [ ] I can defend a mesh recommendation using my results and recognise its limitations.

## After Class

Complete the current quiz and ABAQUS problem using the instructions and deadlines on Blackboard. Bring unresolved questions to the teaching team.

Revisit the worked calculations and compare your modelling justification with the class discussion when the post-class solutions are released.

The next two pages are Section 2 exam practice. More than one modelling approach can be valid, so there’s no single worked solution. Sketch and justify your model, then compare your approach with a classmate. Which assumptions differ, and how might those differences affect your results?

You can ask the teaching team for help at any point, whether you’re getting started or would like feedback on your approach.

## Problem: A Perforated Plate Under Two Loads

A thin plate with three holes is supported by a pin at the centre of the bottom edge and rollers at both bottom corners. The top edge carries a uniformly distributed load. The supports stay the same in both cases.

![Three-hole plate with a central pin and corner rollers, under vertical tension in case a and oblique compression in case b](images/PlaneStress_Week10_img11_AssessmentDiscussion.svg)<!-- style="width: 95%; display: block; margin: auto;" -->

1. For **case (a)**, how would you model the plate efficiently? Choose an element type and state your assumptions. Identify any symmetry you can use.
2. Show the support and symmetry boundary conditions you would apply to your model. Where would you refine the mesh, and how would you check the predicted stress?
3. For **case (b)**, how would you change the model when the top edge is loaded in oblique compression? Consider the load components, any symmetry you can still use, and whether out-of-plane buckling needs a separate check.

## Problem: A Pinned Steel Tension Link

A thin, flat steel link ties a piece of machinery to its frame. A pin passes through a hole at each end. At each pin, the load is shared equally by matching clevis plates on the two faces of the link, so the pull acts in the mid-plane. The engineer wants to estimate the **increase in distance between the pins** and check the **stress around the pin holes**.

<div style="display: flex; flex-wrap: wrap; align-items: center; gap: 1.2rem;">
<div style="flex: 1; min-width: min(100%, 13rem); text-align: center;">

![Red Sealey link plate with a pin hole at each end](images/PlaneStress_Week10_img15_SealeyLinkPhoto.png)<!-- style="width: 100%; display: block;" -->

*Similar link. [Photo: Sealey DH03.V2-27](https://www.sealey.co.uk/link-dh03-v2-27/).*

</div>
<div style="flex: 2; min-width: min(100%, 22rem);">

![Flat steel tension link with a hole at each end, loaded in opposite directions by its pins](images/PlaneStress_Week10_img14_TensionLink.svg)<!-- style="width: 100%; display: block;" -->

</div>
</div>

Sketch and justify an efficient FE model.

1. What element type would you use for the link? Explain your assumptions. Would a simple model for pin-to-pin extension also give you the stress around each hole?
2. Sketch how you would transfer the load through the loaded pin hole and restrain the anchored end. What symmetry could you use?
3. Sketch where you would refine the mesh. Explain how the element formulation affects your mesh choice and how you would check convergence.
4. How would you compare different widths of the link’s central section while checking that the extension and stresses stay acceptable?
