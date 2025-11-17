![](media/image3.jpeg)

![](media/image6.png)Analytical solution for arbitrary large deflection
of geometrically exact beams using the homotopy analysis method

Pedram Khaneh Masjedi [^1] <sup>,</sup> ∗, Paul M. Weaver

*Bernal* *Institute,* *School* *of* *Engineering,* *University* *of*
*Limerick,* *Limerick,* *Ireland*

a r t i c l e i n f o

*Article* *history:*

Received 24 July 2021

Revised 11 October 2021

Accepted 28 October 2021 Available online 12 November 2021

*Keywords:*

Analytical solution

Large deflection

Homotopy analysis method Geometrically exact beam

<table style="width:17%;">
<colgroup>
<col style="width: 17%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"><blockquote>
<p>∗ Corresponding author.</p>
</blockquote></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

a b s t r a c t

Beam-like compliant elements have found wide-ranging application in many
fields of en- gineering and science often where 3D large deflections can
be of concern such as soft robotics, DNA mechanics and helicopter/wind
turbine rotor blades. The homotopy analysis method (HAM) is used for the
first time to obtain a novel analytical solution in converged series
form for the arbitrary large deflection of geometrically exact beams
subject to both

conservative and follower loading scenarios. The homotopy analysis
method, which offers desirable characteristics such as being free from
small or large parameters, coupled with auxiliary parameters controlling
convergence, is applied directly to the intrinsic govern- ing equations
of a geometrically exact beam theory. The system of first-order
differential governing equations of geometrically exact beams with
intrinsic formulation is free from rotation and displacement variables,
and offers a low degree of nonlinearity (quadratic at most) and compact
mathematical form, making it suitable for analytical solutions. Due to
the relatively poor convergence of the original HAM algorithm, the
iterative HAM tech- nique is employed which is known to accelerate
convergence and to improve the compu- tational efficiency of the
homotopy analysis method. The obtained homotopy series offers a number
of novel features in the context of the analytical solutions for the
large deflec- tion of beams, including (a) the direct calculation of
internal forces and moments which is significant for engineering design
purposes, (b) being able to capture 3D deflections, (c) considering
transverse shear effects which can be important for thicker beams or
when the Young’s modulus to shear modulus ratio is significant (such as
composite materials) and (d) considering conservative and follower tip
and distributed loads, in a unified framework. In order to investigate
the efficacy, applicability and accuracy of the proposed method, a
number of numerical examples are considered in which a cantilever beam
subject to tip or distributed loads undergoes large deflection. Large
deflection results for both conservative and follower loads are compared
against those of less comprehensive analytical solutions as well as
against numerical methods including finite element and Chebyshev
collocation methods where good agreement is observed. These results
demonstrate the applicability and effectiveness of HAM for the large
deflection analysis of geometrically exact beams.

© 2021 Elsevier Inc. All rights reserved.

> *E-mail* *address:* pedram.masjedi@itcarlow.ie (P.K. Masjedi).

# 1. Introduction 

Beam theories are employed as efficient mathematical models for
simulation in various fields of engineering and sci- ence. In many of
these applications large deflections are involved and consequently,
developing appropriate nonlinear beam models and associated analytical
and numerical solutions has been of much interest. Among many nonlinear
beam models, geometrically exact beams (GEB) in which no simplifying
assumptions are made for the kinematical field, has been shown to be
versatile and applicable in many applications where they can capture
arbitrarily large deflections \[1\] . Geometrically exact beam theory
with intrinsic formulation, as distinct from displacement-based
formulation such as those proposed in \[2–5\] to name just a few,
excludes displacement variables and also bypasses use of finite
rotations and its associated issues including the parameterisation and
interpolation of finite rotations \[6\] and objectivity of the strain
field \[7\] . While intrinsic formulation offers a number of significant
advantages over more commonly-used displacement-based formulations, such
as low-order geometric nonlinearity, compact mathematical form and
bypassing the need for parameterisation of rotations \[8\] , they are
applicable to statically determinate beams only since it is not possible
to express boundary conditions without displacement and rotation
variables for statically indeterminate beams \[9\] . For a more
comprehensive list of papers in the context of nonlinear beams, readers
are referred to \[1\] .

Many numerical solutions have been proposed for geometrically exact
beams with intrinsic formulation. Hodges \[8\] pro- posed an
energy-conserving finite difference scheme which was further extended to
statically indeterminate beams by Sotoudeh and Hodges \[9\] ,
introducing an incremental method consisting of sets of linearised
governing equations about a known state in terms of incremental
variables in conjunction with linearised strain-displacement/rotation
equations. Based on Legendre polynomials, the Galerkin and
variable-order finite element methods were proposed by Patil and Al-
thoff \[10\] and Patil and Hodges \[11\] , respectively for the analysis
of GEB with intrinsic formulation. Masjedi and Ovesy \[12,13\]
introduced the Chebyshev collocation method for the large deflection
analysis of GEB with intrinsic formulation and Masjedi et al. \[14\]
employed a similar approach for the nonlinear analysis of functionally
graded porous beams. Amoozgar and Shahverdi \[15\] proposed the
generalised differential quadrature method (DQM) for the static and
dynamic analysis of GEB with intrinsic formulation. However, no
analytical solution is yet available in the literature for GEB.

Analytical solutions expressed in symbolic expressions, offer direct
solutions to the problem without the discretisation of variables while
avoiding difficulties in mesh/grid generation and numerical
instabilities commonly encountered in numerical methods. In the context
of analytical solutions for the large deflection of beams, using
elliptical integrals, analytical solutions were proposed for cantilever
beams subject to conservative tip loads by Bisshopp and Drucker \[16\]
and non-conservative tip loads by Rao and Rao \[17\] . Zakharov et al.
\[18\] employed Jacobi elliptic functions to present closed-form
solutions for the displacement of a cantilever beam subject to follower
tip loads with an arbitrary fixed orientation. Mohyeddin and Fereidoon
\[19\] obtained an analytical solution for the three-point bending
problem of a simply supported beam. Batista \[20,21\] proposed
analytical solutions for the planar large deflection of cantilever beams
under tip loads based on Euler- Bernoulli and Timoshenko theories,
respectively, using Jacobi elliptic functions. More recently, Barbieri
\[22\] presented an analytical solution for the large deflection of a
transversely shear-rigid and inextensible cantilever elastica subject to
follower distributed loads.

Homotopy methods are powerful tools for solving nonlinear system of
algebraic equations \[23,24\] . The homotopy anal- ysis method (HAM) is
an analytical approach proposed by Liao \[25,26\] for solving nonlinear
differential equations. HAM offers advantages like being independent of
small or large parameters, being able to use different basis functions
and in- troducing auxiliary parameters to control the convergence
region, compared to other analytical methods such as Adomian’s
decomposition method, δ-expansion method and Lyapunov’s artificial small
parameter method \[26\] . HAM has been used in the context of solid
mechanics, such as in \[27–33\] for solving nonlinear plate problems.
HAM was also employed to solve the planar nonlinear deflections of
cantilever Euler-Bernoulli beams for the specific cases of conservative
tip load by Wang et al. \[34\] , follower tip load by Kimiaeifar et al.
\[35\] and conservative distributed loads by Maleki et al. \[36\] .
Kimiaeifar et al. \[37\] obtained the HAM series solution for nonlinear
Bernoulli-Euler beams with variable flexural rigidity subject to a
static co-planar follower load and Lin et al. \[38\] applied HAM to
obtain an analytical solution for an axially functionally graded
cantilever beam subject to a conservative tip load.

All the aforementioned analytical solutions in the context of beam
problems are restricted to in-plane problems and a particular loading
case. Specifically, the solutions based on HAM are valid only for the
in-plane problem of Euler-Bernoulli beams and limited to a specific type
of load. It is worth mentioning that in many real-life problems such as
soft robotics, DNA mechanics and helicopter rotor or turbine blades, 3D
large deflections arise and planar analyses do not adequately rep-
resent such problems. Additionally, transverse shear effects become
increasingly important for the appropriate treatment of beams with
thicker cross-sections or higher values of Young’s modulus to shear
modulus ratio (such as composite materials) which necessitates the use
of Timoshenko beam theory. For a comparison of Euler-Bernoulli and
Timoshenko theories for the large deflection analysis of beams, readers
are referred to \[14\] . Thus, in order to address these specific
limitations, GEB with intrinsic formulation is analysed herein which
enables arbitrary 3D large deflections of Timoshenko beams to be cap-
tured under the action of follower and conservative loads.
Displacement-based formulations governing 3D large deflection of beams
can be mathematically cumbersome and therefore not suited to an
analytical approach. In contrast, intrinsic for- mulation which is
force-based, offers a compact mathematical form making it more
advantageous in facilitating analytical solutions. In order to consider
conservative and follower loads simultaneously, since the proposed
formulation is expressed in a moving reference frame, auxiliary
equations are required to retain the orientation of conservative loads.
This require-

> <img src="media/image7.png" style="width:3.39in;height:3.20333in" />
>
> **Fig.** **2.** Cantilever subject to a tip load.
>
> **Table** **1**
>
> Comparison of available analytical solutions (excluding HAM solutions)
> for the large deflection of beams.

Beam Theory Kinematics Conservative Load Follower Load

<table style="width:62%;">
<colgroup>
<col style="width: 8%" />
<col style="width: 4%" />
<col style="width: 8%" />
<col style="width: 4%" />
<col style="width: 7%" />
<col style="width: 4%" />
<col style="width: 12%" />
<col style="width: 4%" />
<col style="width: 6%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"></th>
<th style="text-align: left;">EBT</th>
<th style="text-align: left;">TBT</th>
<th style="text-align: left;">2D</th>
<th style="text-align: left;">3D</th>
<th style="text-align: left;">DL</th>
<th style="text-align: left;">TL</th>
<th style="text-align: left;">DL</th>
<th style="text-align: left;">TL</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><blockquote>
<p>[16]</p>
</blockquote></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
</tr>
<tr>
<td style="text-align: left;"><blockquote>
<p>[17]</p>
</blockquote></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"><blockquote>
<p>[18]</p>
</blockquote></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"><blockquote>
<p>[19]</p>
</blockquote></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
</tr>
<tr>
<td style="text-align: left;"><blockquote>
<p>[20]</p>
</blockquote></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"><blockquote>
<p>[21]</p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"><blockquote>
<p>[22]</p>
</blockquote></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
</tr>
<tr>
<td style="text-align: left;"><blockquote>
<p>Present</p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
</tbody>
</table>

> EBT: Euler-Bernoulli Beam Theory TBT: Timoshenko Beam Theory DL:
> Distributed Load TL: Tip/Concentrated Load

ment adds complexity to the problem of finding an analytical solution
for the problem. Therefore, the main contributions of current work are
(a) to obtain an analytical solution in terms of converged series for
the arbitrary 3D large deflections of determinate Timoshenko beams
subject to both conservative and non-conservative loads; and (b) to
investigate the ac- curacy and applicability of the proposed method. The
proposed approach being able to capture 3D large deflections and
rotations for conservative and follower, tip and distributed loading
scenarios in a unified framework, advances the available analytical
solutions which are restricted to in-plane problems and one specific
type of load. In addition, in the proposed approach the internal forces
and moments of the beam are calculated directly which increases the
accuracy compared to the displacement-based formulations where these
quantities are calculated by the differentiation of displacement field.
In order to further highlight the new contributions of the current work
a comparison is made in ( Tables 1 ) and ( 2 ) among different
analytical solutions available in the literature and the proposed
approach.

It is worth mentioning that choosing appropriate auxiliary parameters of
HAM for a system of nonlinear equations to obtain converged results
within a range of acceptable computational costs, can be quite
challenging. Therefore, in order to address this difficulty, an
iterative algorithm \[39\] is utilised to improve the convergence rate
and computational costs of

> <img src="media/image8.png" style="width:2.32333in;height:7.67667in" />
>
> **Fig.** **3.** Distribution of internal forces and moment for the
> cantilever beam under the action of a follower tip load ( λ= 10 ).
>
> <img src="media/image9.png" style="width:2.32333in;height:7.49333in" />
>
> **Fig.** **4.** Distribution of internal forces and moment for the
> cantilever beam under the action of a conservative tip load ( λ= 10 ).

HAM. The iterative HAM (iHAM) improves convergence by using the method
of successive approximation. However, as the number of iterations
increases the number of series terms increases exponentially. Thus, to
keep the number of series terms limited and to improve computational
efficiency, at each step the solution is expressed by the Chebyshev
series approxima- tion with up to 10 terms.

The paper is outlined as follows. Section 2 describes the governing
equations of GEB with intrinsic formulation. In

Section 3 the concept of HAM is introduced for a system of differential
equations and is then applied to obtain a series

> <img src="media/image10.png" style="width:2.49in;height:5.42in" />
>
> **Table** **2**
>
> Comparison of available HAM solutions for the large deflection of
> beams.

Beam Theory Kinematics Conservative Load Follower Load

<table style="width:62%;">
<colgroup>
<col style="width: 8%" />
<col style="width: 4%" />
<col style="width: 8%" />
<col style="width: 4%" />
<col style="width: 7%" />
<col style="width: 4%" />
<col style="width: 12%" />
<col style="width: 4%" />
<col style="width: 6%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"></th>
<th style="text-align: left;">EBT</th>
<th style="text-align: left;">TBT</th>
<th style="text-align: left;">2D</th>
<th style="text-align: left;">3D</th>
<th style="text-align: left;">DL</th>
<th style="text-align: left;">TL</th>
<th style="text-align: left;">DL</th>
<th style="text-align: left;">TL</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><blockquote>
<p>[34]</p>
</blockquote></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
</tr>
<tr>
<td style="text-align: left;"><blockquote>
<p>[35]</p>
</blockquote></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"><blockquote>
<p>[36]</p>
</blockquote></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
</tr>
<tr>
<td style="text-align: left;"><blockquote>
<p>[37]</p>
</blockquote></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"><blockquote>
<p>[38]</p>
</blockquote></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
</tr>
<tr>
<td style="text-align: left;"><blockquote>
<p>Present</p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"><blockquote>
<p>-</p>
</blockquote></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
</tbody>
</table>

> EBT: Euler-Bernoulli Beam Theory TBT: Timoshenko Beam Theory DL:
> Distributed Load TL: Tip/Concentrated Load

solution. Section 4 considers a number of numerical examples where the
accuracy and convergence of the proposed solu- tion are examined.
Finally, some conclusions are drawn in the last section.

# 2. Geometrically exact beam governing equations 

The deformed and undeformed configurations of a beam are depicted in
Fig. 1 . The unit vectors ***I*** <sub>1</sub> , ***I*** <sub>2</sub>
and ***I*** <sub>3</sub> refer to the fixed reference frame. The unit
vectors ***e*** <sub>1</sub> , ***e*** <sub>2</sub> and ***e***
<sub>3</sub> are attached to the beam reference line in the undeformed
state where ***e*** <sub>1</sub> is tangent to the beam reference line.
The unit vectors ***e*** <sub>2</sub> and ***e*** <sub>3</sub>
constitute the cross-sectional plane of the beam. Due to the shear
deformations of the beam cross-section the unit vector
<img src="media/image11.png" style="width:0.1in;height:0.12667in" /> is
not necessarily tangent to the beam reference

> <img src="media/image12.png" style="width:2.66333in;height:6.89667in" />

line in the deformed state. The terms ***r*** <sub>0</sub> and ***R***
<sub>0</sub> are the position vectors of the beam reference line in the
undeformed and deformed configurations, respectively and ***u***
<sub>0</sub> is the displacement vector of the beam reference line. The
governing equations for a geometrically exact beam with intrinsic
formulation are briefly restated as follows \[12\] :

> ***F***<img src="media/image13.png" style="width:0.80333in;height:0.13333in" />
> ,

***M***<img src="media/image14.png" style="width:0.51333in;height:0.12333in" />
<img src="media/image15.png" style="width:0.71667in;height:0.17in" /> ,
∼ (2.1)

where ()<img src="media/image16.png" />is the derivative with respect to
the beam reference line *x* <sub>1</sub> , ” ” is the cross-product
operator (for the definition please see \[1,12\] ) and vector κ is the
curvature of beam. ***F*** and ***M*** are the internal forces and
moments and ***f*** and ***m*** are the external applied distributed
forces and moments, respectively. The boundary conditions for a
cantilever beam are expressed as

***F***\| *x* 1 = = ***F*** *tip* ***M*** \|
<img src="media/image17.png" style="width:0.18667in" /> = ***M**tip* ,
(2.2)

> <img src="media/image18.png" style="width:2.32333in;height:7.79333in" />
>
> **Fig.** **8.** Distribution of internal forces and moment for the
> cantilever beam under the action of a distributed follower load ( λ=
> 20 ).
>
> <img src="media/image19.png" style="width:2.35333in;height:7.81333in" />
>
> **Fig.** **9.** Distribution of internal forces and moment for the
> cantilever beam under the action of a distributed conservative load (
> λ= 20 ).
>
> <img src="media/image20.png" style="width:2.87333in;height:5.41667in" />

where ***F*** <sup>*tip*</sup> and ***M*** <sup>*tip*</sup> are the
vectors of tip force and moment loads, respectively and is the length of
beam.

Eqs. (2.1) are expressed in the moving reference frame ***e*** ∗ \[12\]
, so in order to retain the orientation of conservative dead weight
loads, a set of auxiliary equations corresponding to a unit gravity
vector ***g***, a unit vector which has a fixed orientation in the fixed
reference frame ***I*** with components \[0 0 − 1\] <sup>*T*</sup> , is
introduced

<img src="media/image21.png" style="width:0.23333in;height:0.32333in" />
<img src="media/image22.png" style="width:0.64in;height:0.12333in" /> +
κ (2.3)

subject the boundary conditions

***g***\| <sub>*x* 1</sub> =0 = −***e*** 3 , (2.4)

where ***e***<sub>3</sub> = \[0 0 1\] <sup>*T*</sup> . In other words,
Eq. (2.3) , reflects the change of gravity vector components in the
moving reference frame along the beam span.

> Equations (2.1) and (2.3) can be written in component form as:
>
> <img src="media/image23.png" style="width:2.78in;height:1.34333in" />
> ,
>
> ,

*M* = ,

> <img src="media/image24.png" style="width:3.04in;height:5.41667in" />
>
> <img src="media/image25.png" style="width:1.11in;height:0.14in" /> ,

<img src="media/image26.png" style="width:1.11in;height:0.14in" /> ,
(2.5)

in which, κ<sub>1</sub> is the twist, κ<sub>2</sub> , κ<sub>3</sub> are
the beam curvatures and γ<sub>11</sub> is the axial strain and
γ<sub>12</sub> and γ<sub>13</sub> are the shear strains. In the presence
of a distributed conservative dead weight load *f* *<sub>g</sub>* ,
distributed loads can be written as

> *f* <sub>1</sub> = *f* 1 + *f* *g* *g* 1 , *f* <sub>2</sub> = *f* 2 +
> *f* *g* *g* 2 ,

*f* <sub>3</sub> = *f* <sub>3</sub> + *f* *g* *g* <sub>3</sub> , (2.6)

where *f* *<sub>i</sub>* , *i* = 1 , 2 , 3 are follower distributed
loads. It is noted that in the current approach, concentrated loads with
arbitrary span-wise locations cannot be captured. However, using
singularity functions the current approach can be readily extended to
enable simulating concentrated loads with arbitrary span-wise locations.

> <img src="media/image27.png" style="width:2.31667in;height:7.73in" />

13. 1

> <img src="media/image28.png" style="width:2.29333in;height:7.70667in" />

14. 3

> <img src="media/image29.png" style="width:2.29333in;height:7.73in" />

15. 5

> <img src="media/image30.png" style="width:4.94333in;height:2.47333in" />
>
> **Fig.** **16.** Distribution of internal moments for the cantilever
> beam under the action of a combined tip load ( λ= 1 ).
>
> <img src="media/image31.png" style="width:4.88333in;height:2.43667in" />
>
> **Fig.** **17.** Distribution of internal moments for the cantilever
> beam under the action of a combined tip load ( λ= 3 ).
>
> <img src="media/image32.png" style="width:4.88333in;height:2.47667in" />
>
> **Fig.** **18.** Distribution of internal moments for the cantilever
> beam under the action of a combined tip load ( λ= 5 ).
>
> <img src="media/image33.jpg" style="width:5.23667in;height:5.69714in" />
>
> **Fig.** **19.** 3D large deflection of the cantilever subject to
> combined tip loads.

Constitutive equations for an isotropic homogeneous beam, with doubly
symmetric cross sections, zero initial twist and curvature, coincident
shear centre, tension centre and mass centre can be expressed as

> <img src="media/image34.png" style="width:2.95in;height:0.99in" />

, (2.7)

where *E* is the elastic modulus, *G* is the shear modulus defined as
*G* = *E*/ 2(1 + ν) where ν is the Poisson’s ratio, *A* is the
cross-sectional area, *A* <sub>2</sub> = *c* <sub>2</sub> *A* and *A*
<sub>3</sub> = *c* <sub>3</sub> *A* in which *c* <sub>2</sub> and *c*
<sub>3</sub> are the shear correction factors, *I* <sub>2</sub> and *I*
<sub>3</sub> are the cross- sectional second moments of area and *J* is
the St. Venant torsion constant. The analytical formulations for *c*
<sub>2</sub> and *c* <sub>3</sub> for rectangular cross-sections are
given by \[1\] as

> <img src="media/image35.png" style="width:3.66667in;height:0.45667in" />
> *c*,
>
> <img src="media/image36.png" style="width:3.89in;height:0.56in" />

*c*, (2.8)

in which *a* and *b* are the width and thickness of cross-section,
respectively.

> Introducing constitutive Eq. (2.7) into (2.5) , strains and curvatures
> are eliminated and we obtain
>
> <img src="media/image37.png" style="width:2.92333in;height:2.17667in" /><img src="media/image38.png" style="width:1.24667in;height:0.27667in" />1
>
> 2
>
> 3

*M* ,

> <img src="media/image39.png" style="width:1.24667in;height:0.28333in" />
> ,

<img src="media/image40.png" style="width:1.27333in;height:0.28333in" />
(2.9)

It is also worth mentioning that the expression in Eqs. (2.9) can be
specialised to a generalised Euler-Bernoulli theory by: (a) Setting the
governing differential equations in 6 × 6 flexibility form; (b) Setting
the shear forces equal to zero from the constitutive law to form the 4 ×
4 matrix of stiffness constants; and (3) Inverting the 4 × 4 matrix of
stiffness constants to form the 4 × 4 flexibility matrix of elastic
constants for the generalised Euler-Bernoulli theory. As a
post-processing step the displacement field is retrieved using the
following relations

¯ , 1 = −κ ¯ , (2.10)

*R*<img src="media/image41.png" style="width:0.9in;height:0.15in" /> ,

where ¯ is the matrix of linear transformation from inertial reference
frame to deformed frame, *R* <sub>0</sub> = \[ *R* <sub>1</sub> , *R*
<sub>2</sub> , *R* <sub>3</sub> \] <sup>*T*</sup> and *e* <sub>1</sub> =
\[1 , 0 , 0\] <sup>*T*</sup> . The deformed beam vector position ***R***
<sub>0</sub> is obtained by integrating Eq. (2.10) . Obviously, for the
cantilever beam in the current work, then at the clamped end; *R*
<sub>0</sub> \| *<sub>x</sub>* 1 =0 = \[0 , 0 , 0\] .

> In the following section HAM is used to find an analytical solution to
> Eqs. (2.9) .

# 3. Homotopy analysis method 

## 3.1. Some preliminaries 

The fundamental tenet of HAM is to construct a homotopy for the solution
of a nonlinear differential equation with an embedding parameter *q* ,
that varies from 0 to 1, and in doing so the solution varies from an
initial guess to the exact solution \[26\] . Assume that the system of
nonlinear Eqs. (2.9) is expressed as

N *<sub>i</sub>* \[*Y* *<sub>i</sub>* (*x* <sub>1</sub> ) \] = 0 , *i* =
1 , 2 , . . . , 9 (3.1)

where N *<sub>i</sub>* are nonlinear operators and *Y* *<sub>i</sub>*
are the unknown functions *F* <sub>1</sub> , *F* <sub>2</sub> , *F*
<sub>3</sub> , *M* <sub>1</sub> , *M* <sub>2</sub> , *M* <sub>3</sub> ,
*g* <sub>1</sub> , *g* <sub>2</sub> , *g* <sub>3</sub> and *x*
<sub>1</sub> denotes the beam reference axis. The so-called ”zero-order
deformation” can be constructed as \[26\]

( 1 − *q* <sup>)</sup>L <sub>*i*</sub> \[φ <sub>*i*</sub> ( *x*
<sub>1</sub> ;*q* ) −*Y* <sub>*i*, 0</sub> (*x* <sub>1</sub> ) \] = *qh*
<sub>*i*</sub> *H* <sub>*i*</sub> (*x* <sub>1</sub> ) N <sub>*i*</sub>
\[φ <sub>*i*</sub> ( *x* <sub>1</sub> ;*q* )\] , (3.2)

where *q* ∈ \[0 , 1\] is the embedding parameter, L *<sub>i</sub>* are
the auxiliary linear operators, φ*<sub>i</sub>* ( *x* <sub>1</sub> ; *q*
) are the unknown functions, *Y* <sub>*i*,</sub> <sub>0</sub> (*x*
<sub>1</sub> ) are the initial approximations of *Y*
*<sub>i</sub>*<img src="media/image42.png" style="width:0.57in;height:0.11667in" />
are the arbitrary auxiliary parameters and *H*
*<sub>i</sub>*<img src="media/image43.png" style="width:0.41333in;height:0.11333in" />
are the auxiliary functions. When *q* = 0 , we have

φ*<sub>i</sub>* ( *x* <sub>1</sub> ; 0 ) = *Y* <sub>*i*,</sub>
<sub>0</sub> (*x* <sub>1</sub> ), (3.3)

and when *q* = 1

φ*<sub>i</sub>* ( *x* <sub>1</sub> ; 1 ) = *Y* *<sub>i</sub>* (*x*
<sub>1</sub> ) , (3.4)

which implies that by increasing the value of the embedding parameter
*q* from 0 to 1, unknown functions φ*<sub>i</sub>* ( *x* <sub>1</sub> ;
*q* ) vary from the initial approximations *Y* <sub>*i*,</sub>
<sub>0</sub> (*x* <sub>1</sub> ) to the exact solutions *Y*
*<sub>i</sub>* (*x* <sub>1</sub> ) . Expanding φ*<sub>i</sub>* ( *x*
<sub>1</sub> ; *q* ) in a power series in *q* , we write

> <img src="media/image44.png" style="width:1.29in;height:0.13333in" />+
> ∞ *Y* *i*<sub>,</sub>*m* (*x* 1 ) *q* <sup>*m*</sup> , (3.5) *m* =1

where

*Y*
<sub>*i*,*m*</sub><img src="media/image45.png" style="width:0.95in;height:0.19in" />.
(3.6)

While HAM allows freedom in choosing the initial guesses *Y*
<sub>*i*,</sub> <sub>0</sub> (*x* <sub>1</sub> ) , auxiliary linear
operators L *<sub>i</sub>* , auxiliary parameters *h* *<sub>i</sub>* and
auxiliary functions *H*(*x* <sub>1</sub> ) , when they are chosen
suitably, then the series (3.5) converges for *q* = 1 , so considering
(3.4) one can write

> <img src="media/image46.png" style="width:1.65667in;height:0.14667in" />

*Y* *<sub>i</sub>* (3.7)

> For reasons of brevity we define vector

−→*Y* <sub>*i*,*n*</sub> (*x* <sub>1</sub> ) = \[*Y* <sub>*i*,</sub>
<sub>0</sub> (*x* <sub>1</sub> ) , *Y* <sub>*i*,</sub> <sub>1</sub> (*x*
<sub>1</sub> ) , *Y* <sub>*i*,</sub> <sub>2</sub> (*x* <sub>1</sub> ) ,
. . . , *Y* <sub>*i*,*n*</sub> (*x* <sub>1</sub> ) \]. (3.8)

Differentiating Eq. (3.2) *m* times with respect to *q* and dividing
them by *m* ! and setting *q* = 0 , we obtain the *m* -th order
deformation equations as

L *<sub>i</sub>* \[*Y* <sub>*i*,*m*</sub> (*x* <sub>1</sub> ) −χ*m* *Y*
<sub>*i*,*m*</sub> −1 (*x* <sub>1</sub> ) \] = *h* *<sub>i</sub>* *H*
*<sub>i</sub>*<img src="media/image47.png" style="width:1.31in;height:0.26in" />,
(3.9)

<img src="media/image48.png" style="width:2.11667in;height:0.26333in" /><img src="media/image49.png" style="width:1.97333in;height:0.12333in" />where

*R* <sub>*i*,*m*</sub>, (3.10)

and

> , *m* ≤ 1 ,
>
> <img src="media/image50.png" style="width:0.46667in;height:0.34333in" />(3.11)
> 1 , *m* \> 1 .
>
> Finally, the solution of *m* -th order deformation (3.9) can be
> written as

<img src="media/image51.png" style="width:2.34in;height:0.26in" /> *Y*
<sub>*i*,*m*</sub> (*x* <sub>1</sub> ) = χ<sub>*m*</sub> *Y*
<sub>*i*,*m* </sub>−→ . (3.12)

## 3.2. Application to intrinsic formulation 

> In order to solve Eq. (2.9) with HAM, we choose the linear operators
> as follows

L *<sub>i</sub>* = ∂φ*<sup>i</sup>*<sub>∂</sub>
<sup>(</sup>*<sub>x</sub>* *<sup>x</sup>* 1 <sup>1</sup> ;<sup>*q*
)</sup> , *i* = *F* <sub>1</sub> , *F* <sub>2</sub> , *F* <sub>3</sub> ,
*M* <sub>1</sub> , *M* <sub>2</sub> , *M* <sub>3</sub> , *g*
<sub>1</sub> , *g* <sub>2</sub> , *g* <sub>3</sub> (3.13)

with the property

L *<sub>i</sub>* \[*C* *<sub>i</sub>* \] = 0 , *i* = *F* <sub>1</sub> ,
*F* <sub>2</sub> , *F* <sub>3</sub> , *M* <sub>1</sub> , *M*
<sub>2</sub> , *M* <sub>3</sub> , *g* <sub>1</sub> , *g* <sub>2</sub> ,
*g* <sub>3</sub> (3.14)

<img src="media/image52.png" style="width:3.71333in;height:0.96667in" />where
*C* *<sub>i</sub>* are the constants of integration. Then, we define the
nonlinear operators as

> <img src="media/image53.png" style="width:3.58333in;height:1.35667in" />∂φ
>
> ,
>
> <img src="media/image54.png" style="width:2.49667in;height:0.29in" />∂φ*<sub>M</sub>*

N *M* <sub>3</sub> = *M* <sub>1</sub> ( *x* 1 ;*q* )

> <img src="media/image55.png" style="width:3.04333in;height:0.34333in" />
> ,

<img src="media/image56.png" style="width:3.61333in;height:0.28667in" />*q*
),

<img src="media/image57.png" style="width:3.31in;height:0.29in" />*q* ),

N
*<sub>g</sub>*<img src="media/image58.png" style="width:2.88333in;height:0.29in" />*<sub>g</sub>*
<sub>1</sub> ( *x* <sub>1</sub> ;*q* ). (3.15)

> More details of the general series solution of Eq. (2.9) are given in
> Appendix A .

## 3.3. Some remarks on iterative HAM implementation 

The convergence and accuracy of HAM highly relies on the choice of
initial guesses as well as auxiliary parameters *h* *<sub>i</sub>* .
Generally, a better choice of initial guess (i.e. a closer guess to the
exact solution), results in better accuracy and convergence. Based on
this premise and in order to enhance the convergence behaviour of HAM,
an iterative algorithm is used \[39\] in which the initial guesses are
updated at each iteration by employing the solution of the previous step
as the initial guess of the current step. Additionally, in order to
improve computational efficiency, the solution is expressed at each step
by the Chebyshev series approximation which allows the number of
polynomial terms to be limited, so we re-write Eq. (3.7) as

*N<sup>t</sup>*

*Y* *<sub>i</sub>* (*x* <sub>1</sub> ) ≈ *Y* *<sub>i</sub>* (*x*
<sub>1</sub> ) = *<sup>b</sup>*<sub>2</sub> <sup><u>0</u> ,</sup>
<sup>*<u>i</u>*</sup>
<img src="media/image59.png" style="width:0.26333in;height:0.12333in" />
*b* <sub>*m*,*i*</sub> *T* *<sub>m</sub>* (*x* <sub>1</sub> ) , (3.16)

> *m* =1

where *Y* *<sub>i</sub>* (*x* <sub>1</sub> ) is the approximated
Chebyshev series, *T* *<sub>m</sub>* (*x* <sub>1</sub> ) denotes the *m*
-th Chebyshev polynomials of the first kind, *N<sub>t</sub>* is the
number of Chebyshev polynomials and

*b*
<sub>*m*,*i*</sub><img src="media/image60.png" style="width:2.09333in;height:0.28333in" />.
(3.17)

In the iterative HAM (iHAM), as the order of deformation equations
increases the computational time increases exponen- tially. So in order
to keep the computational time to a reasonable level, second and
third-order deformation equations are considered which are shown in the
next section to be sufficient to achieve good accuracy. It is also noted
that for simplicity it is assumed that *h* *F* 1 = *h* *F* 2 = *h* *F* 3
= *h* *F* , *h* *M* 1 = *h* *M* 2 = *h* *M* 3 = *h* *M* and *h* *g*
<sub>1</sub> = *h* *g* <sub>2</sub> = *h* *g* <sub>3</sub> = *h* *g* .

In the following section, a number of numerical examples are considered
to investigate the accuracy and convergence behaviour of the proposed
methodology and results are compared against those from numerical
methods.

# 4. Numerical results 

To show the validity, accuracy and convergence of the proposed solution
for the large deflection analysis of beams, a number of test cases are
presented and the results obtained based on the proposed method are
compared against numerical results available in the literature. For all
numerical examples, the following characteristics are used *L* = 1 m,
*a* = 0 . 01 m, *b* = 0 . 01 m, *E* = 70 GPa , <sup>ν</sup> = 0 . 33 .

> In order to study the accuracy and convergence of iHAM, the square
> residual error is defined as
>
> <img src="media/image61.png" style="width:1.15in;height:0.29667in" />

*<sub>i</sub>* , *i* = *F* <sub>1</sub> , *F* <sub>2</sub> , *F*
<sub>3</sub> , *M* <sub>1</sub> , *M* <sub>2</sub> , *M* <sub>3</sub> ,
*g* <sub>1</sub> , *g* <sub>2</sub> , *g* <sub>3</sub> (4.1)

It is worth mentioning that since Eqs. (2.1) are expressed in a moving
frame, in the case of a follower load for which the orientation of load
is fixed with respect to the moving frame, Eqs. (2.1) are sufficient to
solve the problem. However, in the case of conservative loads, the
orientation of the load varies with respect to the moving frame, so
auxiliary Eqs. (2.3) are solved in conjunction with Eqs. (2.1) . It is
also noted that under the action of conservative and follower loads,
elastic insta- bility (buckling) and dynamic instability (flutter) may
occur, respectively. However, the purpose of this work is to show the
applicability and accuracy of HAM for the large deflection analysis of
GEB. Thus, it is assumed that neither failure in the material nor any
kind of elastic and dynamic instability occurs while beam undergoes
large deflections.

## 4.1. Cantilever subject to conservative and follower tip loads 

A cantilever beam subject to both conservative and follower tip load *F*
<sub>3</sub>*<sup>tip</sup>* ( Fig. 2 ) is considered. It is noted that
for the conservative load case, then up to third-order deformation
equations with auxiliary parameters *h* *<sub>F</sub>* = *h*
*<sub>M</sub>* = *h* *<sub>g</sub>* = −0 . 1 , and for

> **Table** **3**
>
> Square residual error for the cantilever subject to a follower tip
> load.

<table style="width:52%;">
<colgroup>
<col style="width: 9%" />
<col style="width: 35%" />
<col style="width: 1%" />
<col style="width: 3%" />
<col style="width: 0%" />
<col style="width: 1%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"><blockquote>
<p>Iteration</p>
</blockquote></th>
<th style="text-align: left;"><em>F</em> <sub>1</sub></th>
<th colspan="2" style="text-align: left;"><em>F</em> <sub>3</sub></th>
<th colspan="2" style="text-align: left;"><em>M</em> <sub>2</sub></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"><img src="media/image62.png"
style="width:3.05333in;height:0.51333in" /></td>
<td colspan="2" style="text-align: left;"></td>
<td colspan="2" style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"><blockquote>
<p>Iteration</p>
</blockquote></td>
<td colspan="2" style="text-align: left;"><blockquote>
<p><em>F</em> <sub>1</sub></p>
</blockquote></td>
<td colspan="2" style="text-align: left;"><em>F</em> <sub>3</sub></td>
<td style="text-align: left;"><em>M</em> <sub>2</sub></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td colspan="2" style="text-align: left;"><img src="media/image63.png"
style="width:3.05333in;height:0.51333in" /></td>
<td colspan="2" style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"><blockquote>
<p>Iteration</p>
</blockquote></td>
<td colspan="2" style="text-align: left;"><blockquote>
<p><em>F</em> <sub>1</sub></p>
</blockquote></td>
<td colspan="2" style="text-align: left;"><em>F</em> <sub>3</sub></td>
<td style="text-align: left;"><em>M</em> <sub>2</sub></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td colspan="2" style="text-align: left;"><img src="media/image64.png"
style="width:3.05333in;height:0.63333in" /></td>
<td colspan="2" style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"><blockquote>
<p>Iteration</p>
</blockquote></td>
<td colspan="2" style="text-align: left;"><blockquote>
<p><em>F</em> <sub>1</sub></p>
</blockquote></td>
<td colspan="2" style="text-align: left;"><em>F</em> <sub>3</sub></td>
<td style="text-align: left;"><em>M</em> <sub>2</sub></td>
</tr>
<tr>
<td style="text-align: left;"><blockquote>
<p>10 15 20 25</p>
</blockquote></td>
<td style="text-align: left;"><p>1 . 23 × 10 <sup>2</sup></p>
<p>1 . 72 × 10 −<sup>2</sup></p>
<p>1 . 68 × 10 −<sup>2</sup></p>
<p>1 . 68 × 10 −<sup>2</sup></p></td>
<td colspan="2" style="text-align: left;"><p>1 . 17 × 10
<sup>2</sup></p>
<p>7 . 50 × 10 −<sup>1</sup> 7 . 55 × 10 −<sup>1</sup></p>
<p>7 . 55 × 10 −<sup>1</sup></p></td>
<td colspan="2" style="text-align: left;"><p>1 . 52 × 10</p>
<p>6 . 37 × 10 −<sup>2</sup></p>
<p>6 . 46 × 10 −<sup>2</sup></p>
<p>6 . 46 × 10 −<sup>2</sup></p></td>
</tr>
</tbody>
</table>

the follower load case, up to second-order deformation equations with
auxiliary parameters *h* *<sub>F</sub>* = *h* *<sub>M</sub>* = −1 , *h*
*<sub>g</sub>* = −0 . 1 are used and ten Chebyshev polynomials are
employed to approximate the solution, i.e. *N<sub>t</sub>* = 10 . Tables
3 and 4 show the square

<img src="media/image65.png" style="width:0.19333in;height:0.14in" />*F*
residual errors for various number of iterations and different load
levels λ = <sub>*EI*</sub> 2 . Generally, it is observed that for the
follower load case fewer iterations are required to reach convergence
compared to the conservative load case. Additionally, for lower load
levels, since the initial guess for the first iteration, which is based
on the linear solution, is closer to the nonlinear solution, fewer
iterations are required. Figs. (3 ) and ( 4 ) show the distribution of
non-zero variables *F* <sub>1</sub> , *F* <sub>3</sub> and *M*
<sub>2</sub> for load level λ = 10 , based on the converged results of
iHAM and the Chebyshev collocation method (CCM). Excellent agreement is
observed between the two sets of results. Tip positions and deformed
configurations are depicted in Figs. (5 ) and ( 6 ) for various load
levels λ. The values for tip position obtained using iHAM are compared
against those obtained based on the exact closed-form solutions \[17\] ,
CCM \[12,13\] and finite element method \[40\] for various load levels
λ. While there is excellent agreement between exact solutions, CCM and
iHAM results, small deviations are observed between FEM results and
those obtained from the exact solutions, specifically for the higher
load levels in which larger rotations are involved. This may be
attributed partially to the fact that the kinematical assumptions used
in \[40\] are based on simplified moderate stretch and rotations,
whereas the kinematics in the current work is exact, i.e. there are no
simplifying assumptions in the kinematical descriptions. Consequently,
the results obtained from the proposed approach match the exact results
more closely compared to those obtained by \[40\] , suggesting that the
former is more accurate.

## 4.2. Cantilever subject to conservative and follower distributed loads 

A cantilever beam under the action of conservative and follower
distributed loads *f* <sub>3</sub> ( Fig. 7 ) is considered. For both
cases, second-order deformation equations with auxiliary parameters *h*
*<sub>F</sub>* = *h* *<sub>M</sub>* = −1 , *h* *<sub>g</sub>* = −0 . 1
are used and ten Chebyshev polynomials are employed to approximate the
solution, i.e. *N<sub>t</sub>* = 10 . The square residual errors are
given in Tables 5 and

> <img src="media/image66.png" style="width:0.42333in;height:0.19667in" /><img src="media/image67.png" />

6 for various number of iterations and different load levels . Similar
to the case of tip load, the follower load case requires fewer
iterations to achieve convergence compared to the conservative load case
and for lower load levels fewer iterations are required. The
distribution of *F* <sub>1</sub> , *F* <sub>3</sub> and *M* <sub>2</sub>
is depicted in Figs. (8 ) and ( 9 ) for a load level λ = 20 , based on
iHAM and CCM solutions and excellent agreement is observed between the
two. Tip positions and deformed configurations are shown in Figs. (10 )
and ( 11 ) and the tip positions are compared against CCM \[12,13\] and
finite element method \[40\] where results for various load levels λ
show close agreement between them. Similar to the tip load case, small
differences are observed between FEM results and those obtained from CCM
and iHAM which can be attributed to the different mathematical
formulation used in \[40\] . However, it has already been discussed in
the previous section how the results of the proposed approach are more
accurate compared to those of \[40\] .

> **Table** **4**
>
> Square residual error for the cantilever subject to a conservative tip
> load.

<table style="width:76%;">
<colgroup>
<col style="width: 6%" />
<col style="width: 10%" />
<col style="width: 10%" />
<col style="width: 43%" />
<col style="width: 1%" />
<col style="width: 0%" />
<col style="width: 0%" />
<col style="width: 0%" />
<col style="width: 0%" />
<col style="width: 1%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"><blockquote>
<p>Iteration</p>
</blockquote></th>
<th style="text-align: left;"><em>F</em> <sub>1</sub></th>
<th colspan="2" style="text-align: left;"><em>F</em> <sub>3</sub></th>
<th colspan="2" style="text-align: left;"><em>M</em> <sub>2</sub></th>
<th colspan="2" style="text-align: left;"><em>g</em> <sub>1</sub></th>
<th colspan="2" style="text-align: left;"><em>g</em> <sub>3</sub></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td colspan="2" style="text-align: left;"><img src="media/image68.png"
style="width:4.72667in;height:0.87in" /></td>
<td colspan="2" style="text-align: left;"></td>
<td colspan="2" style="text-align: left;"></td>
<td colspan="2" style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"><blockquote>
<p>Iteration</p>
</blockquote></td>
<td colspan="2" style="text-align: left;"><blockquote>
<p><em>F</em> <sub>1</sub></p>
</blockquote></td>
<td colspan="2" style="text-align: left;"><em>F</em> <sub>3</sub></td>
<td colspan="2" style="text-align: left;"><em>M</em> <sub>2</sub></td>
<td colspan="2" style="text-align: left;"><em>g</em> <sub>1</sub></td>
<td style="text-align: left;"><em>g</em> <sub>3</sub></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td colspan="2" style="text-align: left;"></td>
<td colspan="2" style="text-align: left;"><img src="media/image69.png"
style="width:4.72667in;height:0.87in" /></td>
<td colspan="2" style="text-align: left;"></td>
<td colspan="2" style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"><blockquote>
<p>Iteration</p>
</blockquote></td>
<td colspan="2" style="text-align: left;"><blockquote>
<p><em>F</em> <sub>1</sub></p>
</blockquote></td>
<td colspan="2" style="text-align: left;"><em>F</em> <sub>3</sub></td>
<td colspan="2" style="text-align: left;"><em>M</em> <sub>2</sub></td>
<td colspan="2" style="text-align: left;"><em>g</em> <sub>1</sub></td>
<td style="text-align: left;"><em>g</em> <sub>3</sub></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td colspan="2" style="text-align: left;"></td>
<td colspan="2" style="text-align: left;"><img src="media/image70.png"
style="width:4.72667in;height:0.87in" /></td>
<td colspan="2" style="text-align: left;"></td>
<td colspan="2" style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"><blockquote>
<p>Iteration</p>
</blockquote></td>
<td colspan="2" style="text-align: left;"><blockquote>
<p><em>F</em> <sub>1</sub></p>
</blockquote></td>
<td colspan="2" style="text-align: left;"><em>F</em> <sub>3</sub></td>
<td colspan="2" style="text-align: left;"><em>M</em> <sub>2</sub></td>
<td colspan="2" style="text-align: left;"><em>g</em> <sub>1</sub></td>
<td style="text-align: left;"><em>g</em> <sub>3</sub></td>
</tr>
<tr>
<td style="text-align: left;"><blockquote>
<p>20</p>
<p>30</p>
<p>40</p>
<p>50</p>
<p>60</p>
<p>70</p>
</blockquote></td>
<td style="text-align: left;"><ol start="2" type="1">
<li><p>. 95 × 10 <sup>5</sup></p></li>
<li><p>. 08 × 10 −<sup>1</sup> 8 . 72 × 10 −<sup>3</sup> 5 . 77 × 10
−<sup>3</sup> 5 . 34 × 10 −<sup>3</sup></p></li>
</ol>
<p>5 . 27 × 10 −<sup>3</sup></p></td>
<td colspan="2" style="text-align: left;"><p>3 . 05 × 10
<sup>4</sup></p>
<p>2 . 48 × 10 −<sup>1</sup></p>
<p>1 . 55 × 10 −<sup>1</sup></p>
<p>1 . 52 × 10 −<sup>1</sup></p>
<p>1 . 52 × 10 −<sup>1</sup></p>
<p>1 . 53 × 10 −<sup>1</sup></p></td>
<td colspan="2" style="text-align: left;"><ol start="7" type="1">
<li><p>. 98 × 10 <sup>4</sup></p></li>
<li><p>. 70 × 10 −<sup>3</sup></p></li>
</ol>
<p>6 . 00 × 10 −<sup>4</sup></p>
<p>5 . 92 × 10 −<sup>4</sup></p>
<p>5 . 89 × 10 −<sup>4</sup></p>
<p>5 . 86 × 10 −<sup>4</sup></p></td>
<td colspan="2" style="text-align: left;"><p>2 . 41 × 10
−<sup>1</sup></p>
<p>9 . 64 × 10 −<sup>7</sup></p>
<p>2 . 69 × 10 −<sup>8</sup></p>
<p>1 . 69 × 10 −<sup>8</sup></p>
<p>1 . 57 × 10 −<sup>8</sup></p>
<p>1 . 56 × 10 −<sup>8</sup></p></td>
<td colspan="2" style="text-align: left;"><p>1 . 59 × 10
−<sup>1</sup></p>
<p>7 . 36 × 10 −<sup>7</sup></p>
<p>4 . 53 × 10 −<sup>7</sup></p>
<p>4 . 48 × 10 −<sup>7</sup></p>
<p>4 . 48 × 10 −<sup>7</sup></p>
<p>4 . 48 × 10 −<sup>7</sup></p></td>
</tr>
</tbody>
</table>

> **Table** **5**

Square residual error for the cantilever subject to a follower load.

<table style="width:49%;">
<colgroup>
<col style="width: 9%" />
<col style="width: 33%" />
<col style="width: 3%" />
<col style="width: 3%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"><blockquote>
<p>Iteration</p>
</blockquote></th>
<th style="text-align: left;"><em>F</em> <sub>1</sub></th>
<th style="text-align: left;"><em>F</em> <sub>3</sub></th>
<th style="text-align: left;"><em>M</em> <sub>2</sub></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"><img src="media/image71.png"
style="width:2.95667in;height:0.51333in" /></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"><blockquote>
<p>Iteration</p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p><em>F</em> <sub>1</sub></p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p><em>F</em> <sub>3</sub></p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p><em>M</em> <sub>2</sub></p>
</blockquote></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"><img src="media/image72.png"
style="width:2.95667in;height:0.51667in" /></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"><blockquote>
<p>Iteration</p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p><em>F</em> <sub>1</sub></p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p><em>F</em> <sub>3</sub></p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p><em>M</em> <sub>2</sub></p>
</blockquote></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"><img src="media/image73.png"
style="width:2.95667in;height:0.51333in" /></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"><blockquote>
<p>Iteration</p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p><em>F</em> <sub>1</sub></p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p><em>F</em> <sub>3</sub></p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p><em>M</em> <sub>2</sub></p>
</blockquote></td>
</tr>
<tr>
<td style="text-align: left;"><blockquote>
<p>5</p>
<p>10 15</p>
</blockquote></td>
<td style="text-align: left;"><p>5 . 96 × 10 <sup>2</sup></p>
<p>2 . 27 × 10 −<sup>1</sup></p>
<p>2 . 34 × 10 −<sup>1</sup></p></td>
<td style="text-align: left;"><p>2 . 40 × 10</p>
<p>4 . 13 × 10 −<sup>1</sup></p>
<p>4 . 22 × 10 −<sup>1</sup></p></td>
<td style="text-align: left;"><p>2 . 20 × 10</p>
<p>2 . 22 × 10 −<sup>2</sup></p>
<p>2 . 22 × 10 −<sup>2</sup></p></td>
</tr>
</tbody>
</table>

> **Table** **6**
>
> Square residual error for the cantilever subject to a distributed
> conservative load.

<table style="width:71%;">
<colgroup>
<col style="width: 7%" />
<col style="width: 5%" />
<col style="width: 46%" />
<col style="width: 4%" />
<col style="width: 0%" />
<col style="width: 2%" />
<col style="width: 3%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"><blockquote>
<p>Iteration</p>
</blockquote></th>
<th style="text-align: left;"><em>F</em> <sub>1</sub></th>
<th style="text-align: left;"><em>F</em> <sub>3</sub></th>
<th style="text-align: left;"><em>M</em> <sub>2</sub></th>
<th colspan="2" style="text-align: left;"><em>g</em> <sub>1</sub></th>
<th style="text-align: left;"><em>g</em> <sub>3</sub></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"><img src="media/image74.png"
style="width:4.61in;height:0.75333in" /></td>
<td style="text-align: left;"></td>
<td colspan="2" style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"><blockquote>
<p>Iteration</p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p><em>F</em> <sub>1</sub></p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p><em>F</em> <sub>3</sub></p>
</blockquote></td>
<td colspan="2" style="text-align: left;"><blockquote>
<p><em>M</em> <sub>2</sub></p>
</blockquote></td>
<td style="text-align: left;"><em>g</em> <sub>1</sub></td>
<td style="text-align: left;"><blockquote>
<p><em>g</em> <sub>3</sub></p>
</blockquote></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"><img src="media/image75.png"
style="width:4.61in;height:0.75333in" /></td>
<td colspan="2" style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"><blockquote>
<p>Iteration</p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p><em>F</em> <sub>1</sub></p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p><em>F</em> <sub>3</sub></p>
</blockquote></td>
<td colspan="2" style="text-align: left;"><blockquote>
<p><em>M</em> <sub>2</sub></p>
</blockquote></td>
<td style="text-align: left;"><em>g</em> <sub>1</sub></td>
<td style="text-align: left;"><blockquote>
<p><em>g</em> <sub>3</sub></p>
</blockquote></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"><img src="media/image76.png"
style="width:4.61in;height:0.75333in" /></td>
<td colspan="2" style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"><blockquote>
<p>Iteration</p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p><em>F</em> <sub>1</sub></p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p><em>F</em> <sub>3</sub></p>
</blockquote></td>
<td colspan="2" style="text-align: left;"><blockquote>
<p><em>M</em> <sub>2</sub></p>
</blockquote></td>
<td style="text-align: left;"><em>g</em> <sub>1</sub></td>
<td style="text-align: left;"><blockquote>
<p><em>g</em> <sub>3</sub></p>
</blockquote></td>
</tr>
<tr>
<td style="text-align: left;"><blockquote>
<p>10</p>
<p>20</p>
<p>30</p>
<p>40</p>
<p>50</p>
</blockquote></td>
<td style="text-align: left;"><p>2 . 45 × 10 <sup>5</sup></p>
<blockquote>
<p>122.04</p>
<p>0.70</p>
</blockquote>
<p>4 . 07 × 10 −<sup>2</sup></p>
<p>2 . 62 × 10 −<sup>2</sup></p></td>
<td style="text-align: left;"><p>3 . 73 × 10 <sup>4</sup></p>
<blockquote>
<p>383.83</p>
<p>0.16</p>
</blockquote>
<p>8 . 35 × 10 −<sup>3</sup></p>
<p>5 . 11 × 10 −<sup>3</sup></p></td>
<td style="text-align: left;"><p>9 . 26 × 10 <sup>3</sup></p>
<blockquote>
<p>2.49</p>
</blockquote>
<p>6 . 42 × 10 −<sup>3</sup></p>
<ol type="1">
<li><p>. 55 × 10 −<sup>3</sup></p></li>
<li><p>. 00 × 10 −<sup>3</sup></p></li>
</ol></td>
<td colspan="2" style="text-align: left;"><p>2 . 74 × 10
−<sup>1</sup></p>
<p>1 . 06 × 10 −<sup>3</sup></p>
<p>1 . 13 × 10 −<sup>5</sup></p>
<p>6 . 45 × 10 −<sup>6</sup></p>
<p>6 . 32 × 10 −<sup>6</sup></p></td>
<td style="text-align: left;"><p>6 . 33 × 10 −<sup>2</sup></p>
<ol start="6" type="1">
<li><p>. 39 × 10 −<sup>4</sup></p></li>
<li><p>. 32 × 10 −<sup>6</sup></p></li>
</ol>
<p>3 . 79 × 10 −<sup>6</sup></p>
<p>3 . 82 × 10 −<sup>6</sup></p></td>
</tr>
</tbody>
</table>

## 4.3. Cantilever subject to a combined tip load 

A cantilever subject to a combined follower tip load *F* <sub>2</sub> =
40 λ and *M* <sub>2</sub> = 40 πλ ( Fig. 12 ) which undergoes a 3D large
deflection and rotation, is considered. Second-order deformation
equations and auxiliary parameters *h* *<sub>F</sub>* = *h*
*<sub>M</sub>* = −0 . 3 are assumed and eight Chebyshev polynomials are
employed to approximate the solution, i.e. *N<sub>t</sub>* = 8 . Table 7
shows the square residual errors for various number of iterations and
load levels λ = 1 , 3 , 5 . As expected, more iterations are required to
obtain convergence for higher load levels. A comparison of iHAM and CCM
solutions is given in Figs. (13 ) through ( 18 ) for the distribution of
internal forces and moments and very close agreement is observed between
the two. Figs. (19 ) show the deformed configurations of the cantilever.
As load level λ increases, the cantilever becomes increasingly inclined
in a helical shape.

## 4.4. Some remarks 

The computational cost of HAM and CCM highly depends on the type and
level of the applied load. In our experience it is not possible to give
a general rule in comparing the computational efficiency of HAM and CCM.
The authors believe that it is not straightforward and reasonable to
compare the computational cost of HAM and the numerical methods used for
comparison purposes in the current work, including CCM and FEM, due to
the different formulations used in these methodologies to treat and
solve a system of nonlinear differential equations and consequently to
develop the relevant computer codes. For examples in CCM and FEM the
problem is discretised and the residuals are minimised to solve the
problem whereas HAM solves the problem directly and in an iterative
manner using a symbolic coding approach without discretising the
variables.

It is also worth mentioning that the numerical results shown in previous
sections are highly influenced by stiffness properties and the level and
type of the applied load which determine the nonlinear distribution of
internal forces and moments and hence the level of rotations and
deflections of the beam. The obtained converged series are highly
complicated functions of the applied load and stiffness properties and
therefore studying the effects of these parameters on the nonlinear
behaviour of beams are almost impossible intuitively.

> **Table** **7**
>
> Square residual error for the cantilever subject to a combined tip
> load.

<table style="width:77%;">
<colgroup>
<col style="width: 8%" />
<col style="width: 3%" />
<col style="width: 48%" />
<col style="width: 3%" />
<col style="width: 5%" />
<col style="width: 8%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"><blockquote>
<p>Iteration</p>
</blockquote></th>
<th style="text-align: left;"><em>F</em> <sub>1</sub></th>
<th style="text-align: left;"><em>F</em> <sub>2</sub></th>
<th style="text-align: left;"><em>F</em> <sub>3</sub></th>
<th style="text-align: left;"><em>M</em> <sub>2</sub></th>
<th style="text-align: left;"><em>M</em> <sub>3</sub></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"><img src="media/image77.png"
style="width:4.69in;height:0.63333in" /></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"><blockquote>
<p>Iteration</p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p><em>F</em> <sub>1</sub></p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p><em>F</em> <sub>2</sub></p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p><em>F</em> <sub>3</sub></p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p><em>M</em> <sub>2</sub></p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p><em>M</em> <sub>3</sub></p>
</blockquote></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"><img src="media/image78.png"
style="width:4.69in;height:0.63333in" /></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"><blockquote>
<p>Iteration</p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p><em>F</em> <sub>1</sub></p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p><em>F</em> <sub>2</sub></p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p><em>F</em> <sub>3</sub></p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p><em>M</em> <sub>2</sub></p>
</blockquote></td>
<td style="text-align: left;"><blockquote>
<p><em>M</em> <sub>3</sub></p>
</blockquote></td>
</tr>
<tr>
<td style="text-align: left;"><blockquote>
<p>40</p>
<p>60</p>
<p>80</p>
<p>100 120</p>
</blockquote></td>
<td style="text-align: left;"><p>1 . 39 × 10 <sup>5</sup></p>
<p>7 . 91 × 10 <sup>2</sup></p>
<p>1 . 35 × 10</p>
<blockquote>
<p>3.98</p>
<p>3.86</p>
</blockquote></td>
<td style="text-align: left;"><p>1 . 77 × 10 <sup>3</sup></p>
<p>9 . 89 × 10</p>
<blockquote>
<p>1.87</p>
</blockquote>
<p>6 . 50 × 10 −<sup>1</sup> 5 . 84 × 10 −<sup>1</sup></p></td>
<td style="text-align: left;"><p>2 . 40 × 10 <sup>4</sup></p>
<ol type="1">
<li><p>. 02 × 10 <sup>3</sup></p></li>
<li><p>. 12 × 10</p></li>
</ol>
<blockquote>
<p>6.29</p>
<p>5.78</p>
</blockquote></td>
<td style="text-align: left;"><p>1 . 07 × 10 <sup>3</sup></p>
<blockquote>
<p>6.45</p>
</blockquote>
<p>1 . 08 × 10 −<sup>1</sup></p>
<p>3 . 50 × 10 −<sup>2</sup> 3 . 43 × 10 −<sup>2</sup></p></td>
<td style="text-align: left;"><p>8 . 83 × 10</p>
<ol start="3" type="1">
<li><p>. 79 × 10 −<sup>1</sup> 1 . 03 × 10 −<sup>2</sup> 7 . 56 × 10
−<sup>4</sup></p></li>
<li><p>. 13 × 10 −<sup>4</sup></p></li>
</ol></td>
</tr>
</tbody>
</table>

# 5. Conclusions 

Analytical series solutions have been obtained for geometrically exact
beams undergoing 3D large deflections, subject to distributed and tip
loads based on both follower and conservative loading scenarios in a
unified framework for the first time. For this purpose, the Homotopy
Analysis Method (HAM) has been directly applied to the governing
equations of ge- ometrically exact beam without discretising the unknown
variables that is commonly done in other numerical approaches. HAM
offers much freedom by introducing auxiliary parameters to control the
convergence region. However, this advantage may cause difficulties as
well, since determining appropriate auxiliary parameters for a system of
nonlinear equations is not straightforward and even sometimes
challenging. However, an iterative algorithm has been successfully used
to overcome the convergence issues. The accuracy and convergence of the
proposed approach is shown to be excellent for cantilever beams subject
to tip and distributed loads, based on both follower and conservative
loading scenarios. The obtained results are compared against those of
Chebyshev collocation and finite element methods and excellent agreement
is observed.

# Acknowledgements 

The authors would like to thank Science Foundation Ireland (SFI) for
funding Spatially and Temporally VARIable COM- Posite Structures
(VARICOMP) Grant No. (15/RP/2773) under its Research Professor
programme.

# Appendix A. Details of HAM implementation 

> Choosing *H* *<sub>i</sub>* (*x* <sub>1</sub> ) = 1 we write the
> solution of *m* -th order deformation (3.12) as
>
> *F*<img src="media/image79.png" style="width:3.13667in;height:0.26667in" />
> ,*m* ,
>
> <img src="media/image80.png" style="width:3.14333in;height:0.26667in" /><img src="media/image81.png" style="width:3.14667in;height:0.26667in" />
>
> *F* ,*m* ,
>
> *F* ,*m* ,
>
> *M*<img src="media/image82.png" style="width:3.32in;height:0.26667in" />
> ,*m* ,
>
> <img src="media/image83.png" style="width:3.32667in;height:0.26667in" />
>
> *M* ,*m* ,
>
> *M*<img src="media/image84.png" style="width:3.32667in;height:0.26667in" />
> ,*m* ,
>
> <img src="media/image85.png" style="width:3.14333in;height:0.26667in" />
>
> *g* ,*m* ,
>
> <img src="media/image86.png" style="width:3.15333in;height:0.26667in" />
>
> *g* ,*m* ,

*g*<img src="media/image87.png" style="width:3.15333in;height:0.26667in" />
,*<sub>m</sub>* , (A.1)

where constants *C* <sub>*i*,*m*</sub> , *i* = *F* <sub>1</sub> , *F*
<sub>2</sub> , *F* <sub>3</sub> , *M* <sub>1</sub> , *M* <sub>2</sub> ,
*M* <sub>3</sub> , *g* <sub>1</sub> , *g* <sub>2</sub> , *g*
<sub>3</sub> are obtained from boundary conditions and

<img src="media/image88.png" style="width:1.35333in;height:0.17in" /> 1
*m* 1 *m*

*R*
*F*<img src="media/image89.png" style="width:0.68333in;height:0.14in" /><sub>1</sub>
1 ,*m* −1 *EI* 2 *n* =1 − − − <sub>*EI* 3 *n*</sub> =<sub>1</sub> *M* 3
,*m* −*n* *F* 2 ,*n* −1 + η*m* *f* 1 ,

> <img src="media/image90.png" style="width:1.74667in;height:0.25333in" />1
> *m*

*R* *F*<sub>2</sub> 2 ,*m* −1 *EI* 3 *n* =1 − − − *GJ*
<img src="media/image91.png" style="width:1.25in;height:0.17667in" />*n*
=1 − − ,

> *R* *F* ,

<img src="media/image92.png" style="width:3.37in;height:0.30667in" />
*n* =1 <sup>2</sup> *n* =1

<img src="media/image93.png" style="width:1.77333in;height:0.12333in" /><img src="media/image94.png" style="width:3.08667in;height:0.2in" />
*m* *m*

> 1
>
> *R* *M* <sub>1</sub> ,*m*

<sup>2</sup> *n* =1 <sup>3</sup> *n* =1

<img src="media/image95.png" style="width:0.76333in;height:0.17in" /><img src="media/image96.png" style="width:0.25333in;height:0.22in" />
1 *m* 1 *m*

*F* 3 ,*m* −*n* *F* 2 ,*n* −1 η*m* *m*1 ,

*GA* <sub>2</sub> *n* =1 − − − *GA n* =1 +

<img src="media/image97.png" style="width:0.28in;height:0.22667in" /><img src="media/image98.png" style="width:1.5in;height:0.16667in" />
1 *m* *m*

<img src="media/image99.png" style="width:2.89333in;height:0.42333in" />
*R* *M* 2 ,*m* = *<sup>M</sup>*2 ,*m* −1 *EI* <sub>3 *n*</sub>
=<sub>1</sub> − − − <sub>*GJ*</sub> *n* =1 *M* 1 ,*m* −*n* *M* 3 ,*n* −1
+

> 1

*GA* ,

<img src="media/image100.png" style="width:1.73in;height:0.12333in" /><img src="media/image101.png" style="width:3.23in;height:0.26333in" />
*m* *m*

> 1
>
> *R* *M*
>
> <img src="media/image102.png" style="width:1.8in;height:0.42667in" />
>
> 1

*<sub>EA</sub> F* 2 ,*m* −*n* *F* 1 ,*n* −1 + η*m* *m*3 ,

<img src="media/image103.png"
style="width:2.17333in;height:0.26333in" />
<img src="media/image104.png"
style="width:1.73333in;height:0.12333in" />*m* *m*

> *R* *g* <sub>1</sub> ,*m* *M* 3 ,*m* −*n* *g* 2 ,*n* −1 ,

<img src="media/image105.png"
style="width:0.52333in;height:0.12333in" />*m* *m*

<img src="media/image106.png"
style="width:0.28333in;height:0.22667in" /> *R*
*g*<img src="media/image107.png" style="width:1.77667in;height:0.17in" />2
2 ,*m* −1 *EI* <sub>3 *n*</sub> =<sub>1</sub> − − − *GJ* <sub>*n*</sub>
=<sub>1</sub> *M* 1 ,*m* −*n* *g* 3 ,*n* −1 ,

<img src="media/image108.png"
style="width:2.99333in;height:0.22333in" /> 1 *m* 1 *m*

*R* *<sub>g</sub>* , (A.2)

*n* =1 2 *n* =1

where

<img src="media/image109.png" style="width:0.44in;height:0.34333in" /> =
, *m* = 1 ,

*m* 0 , *m*<img src="media/image110.png"
style="width:0.21333in;height:0.11667in" /> (A.3)

> Introducing Eqs. (A.2) into Eqs. (A.1) and considering Eq. (3.8) , the
> general series solutions can be written as
>
> *F*
>
> <img src="media/image111.png"
> style="width:3.43333in;height:0.30333in" /> <sup>2</sup> =1 *n* =1

*m* =1 *m*

<img src="media/image112.png" style="width:0.7in;height:0.25333in" /><img src="media/image113.png"
style="width:1.85667in;height:0.30333in" /> ∞

− *f* ,*m*

> *EI*

*m* =1 *n* =1 *m* =1

> <img src="media/image114.png"
> style="width:2.17333in;height:0.30333in" /><img src="media/image115.png"
> style="width:1.18667in;height:0.25667in" />*FF*
>
> <sup>3</sup> *m* =1 *n* =1 *m* =1
>
> <img src="media/image116.png" style="width:2.35667in;height:0.3in" />1

− *C* *F* <sub>2</sub> ,*m* ,

# *<sub>GJ</sub>*

*m* =1 *n* =1 *m* =1

> *F*<img src="media/image117.png" style="width:3.40333in;height:0.31in" />

*m* =1 *m* =1 *n* =1

<img src="media/image118.png"
style="width:0.70667in;height:0.25333in" /><img src="media/image119.png"
style="width:1.85667in;height:0.30667in" /> ∞

− *f* ,*m* ,

> *EI*

*m* =1 *n* =1 *m* =1

> <img src="media/image120.png"
> style="width:0.96667in;height:0.25333in" /><img src="media/image121.png" style="width:2.23in;height:0.30333in" />*M*
> <sub>1</sub> = *MM*
>
> <sup>2</sup> =1 *n* =1

*m* =1 *m*

# <img src="media/image122.png"
style="width:3.51667in;height:0.30667in" />1 − *<sub>EI</sub>*

*m* =1 *n* =1 *m* =1 *n* =1

> <img src="media/image123.png"
> style="width:2.62333in;height:0.30667in" />1
>
> − *GA* ,*m* , *m* =1 *n* =1 *m* =1
>
> <img src="media/image124.png"
> style="width:2.23333in;height:0.30333in" /><img src="media/image125.png"
> style="width:1.28667in;height:0.25333in" />*MM*
>
> <img src="media/image126.png"
> style="width:3.41333in;height:0.30333in" /> <sup>3</sup> *m* =1 *n* =1
> *m* =1 1

# − *<sub>GJ</sub>*

*m* = 1 *n* =1 *m* =1 *n* =1

> <img src="media/image127.png"
> style="width:2.99333in;height:0.42667in" /><img src="media/image128.png" style="width:3.62in;height:0.31in" />1

− *EA* ,*m* ,

> *M*
>
> <img src="media/image129.png" style="width:3.91in;height:0.42667in" />*m*
> =1 *m* =1 *n* =1 1 − *<sub>EI</sub>*
>
> <img src="media/image130.png"
> style="width:2.62667in;height:0.30667in" />1
>
> − *GA* ,*m* , *m* =1 *n* =1 *m* =1
>
> *g*

2.  <img src="media/image131.png" style="width:3.49in;height:0.30333in" />=1
    *n* =1

*m* =1 *m*

> <img src="media/image132.png"
> style="width:2.05333in;height:0.30667in" />1
>
> − *EI* ,*m* , *m* =1 *n* =1 *m* =1
>
> <img src="media/image133.png" style="width:2.19in;height:0.30333in" /><img src="media/image134.png"
> style="width:1.21333in;height:0.25667in" />*gg*

3.  *m* =1 *n* =1 *m* =1

> <img src="media/image135.png" style="width:1.78667in;height:0.3in" />1

− *C* *g* <sub>2</sub> ,*m* ,

# *<sub>GJ</sub>*

*m* =1 *n* =1 *m* =1

> <img src="media/image136.png"
> style="width:3.45333in;height:0.30667in" />*g*

*m* =1 *m* =1 *n* =1

> <img src="media/image137.png" style="width:2.19in;height:0.30667in" />1

− (A.4)

# *<sub>EI</sub>*

*m* =1 *n* =1 *m* =1

Starting with an initial guess, Eqs. (A.4) are employed to retrieve the
series solution up to a desired order. The linear solution is a good
initial guess. The solution of the linear problem can be written as
\[41\]

> ***F*** <sup>*L*</sup> = −*x* <sub>1</sub> ***f*** + ***c***
> <sub>1</sub> ,

***M*** <sup>*L* 1 2</sup> ***c*** <sub>1</sub> + ***m*** ) + ***c***
<sub>2</sub> . (A.5)

in which

> <img src="media/image138.png"
> style="width:1.00333in;height:0.42333in" />

, (A.6)

and vectors ***c*** **<sub>1</sub>** and ***c*** **<sub>2</sub>** can be
obtained applying boundary conditions (2.2) . Choosing the linear
solutions ***F*** <sup>*L*</sup> and ***M*** <sup>*L*</sup> as the
initial guess, we have

<img src="media/image139.png"
style="width:6.47333in;height:1.61333in" /> *L* = + *tip* ,

*L* = + *tip* ,

*L* *tip* ,

> *L* + *tip* ,
>
> *L*

## **References** 

1.  [D.H. Hodges , Nonlinear composite beam theory, AIAA, Reston, VA,
    2006 .](http://refhub.elsevier.com/S0307-904X(21)00515-1/sbref0001)

2.  [C. Howcroft , R. Cook , S. Neild , M. Lowenberg , J. Cooper , E.
    Coetzee , On the geometrically exact low-order modelling of a
    flexible beam: formulation and numerical tests, Proc. Math. Phys.
    Eng. Sci. 474 (2216) (2018) 20180423
    .](http://refhub.elsevier.com/S0307-904X(21)00515-1/sbref0002)

3.  [C. Meier , A. Popp , W.A. Wall , Geometrically exact finite element
    formulations for slender beams: Kirchhoff–Love theory versus
    Simo–Reissner theory, Arch. Comput. Methods Eng. 26 (1) (2019)
    163–243
    .](http://refhub.elsevier.com/S0307-904X(21)00515-1/sbref0003)

4.  [S. Han , O.A. Bauchau , Spectral formulation for geometrically
    exact beams: a motion-interpolation-based approach, AIAA Journal
    57 (10) (2019) 4278–4290
    .](http://refhub.elsevier.com/S0307-904X(21)00515-1/sbref0004)

5.  [A. Tasora , S. Benatti , D. Mangoni , R. Garziera , A geometrically
    exact isogeometric beam for large displacements and contacts, Comput
    Methods Appl Mech Eng 358 (2020) 112635
    .](http://refhub.elsevier.com/S0307-904X(21)00515-1/sbref0005)

6.  [I. Romero , The interpolation of rotations and its application to
    finite element models of geometrically exact rods, Comput Mech
    34 (2) (2004) 121–133
    .](http://refhub.elsevier.com/S0307-904X(21)00515-1/sbref0006)

7.  [M.A. Crisfield , G. Jeleni c´ , Objectivity of strain measures in
    the geometrically exact three-dimensional beam theory and its
    finite-element implementa- tion, Proc. Math. Phys. Eng. Sci.
    455 (1983) (1999) 1125–1147
    .](http://refhub.elsevier.com/S0307-904X(21)00515-1/sbref0007)

8.  [D.H. Hodges , Geometrically exact, intrinsic theory for dynamics of
    curved and twisted anisotropic beams, AIAA journal 41 (6) (2003)
    1131–1137
    .](http://refhub.elsevier.com/S0307-904X(21)00515-1/sbref0008)

9.  [Z. Sotoudeh , D.H. Hodges , Modeling beams with various boundary
    conditions using fully intrinsic equations, J Appl Mech
    78 (3) (2011) 031010
    .](http://refhub.elsevier.com/S0307-904X(21)00515-1/sbref0009)

10. [M.J. Patil , M. Althoff, Energy-consistent, Galerkin approach for
    the nonlinear dynamics of beams using intrinsic equations, J. Vib.
    Control 17 (11) (2011) 1748–1758
    .](http://refhub.elsevier.com/S0307-904X(21)00515-1/sbref0010)

11. [M.J. Patil , D.H. Hodges , Variable-order finite elements for
    nonlinear, fully intrinsic beam equations, J Mech Mater Struct
    6 (1) (2011) 479–493
    .](http://refhub.elsevier.com/S0307-904X(21)00515-1/sbref0011)

12. [P.K. Masjedi , H.R. Ovesy , Chebyshev collocation method for static
    intrinsic equations of geometrically exact beams, Int J Solids
    Struct 54 (2015) 183–191
    .](http://refhub.elsevier.com/S0307-904X(21)00515-1/sbref0012)

13. [P.K. Masjedi , H.R. Ovesy , Large deflection analysis of
    geometrically exact spatial beams under conservative and
    nonconservative loads using intrinsic equations, Acta Mech
    226 (6) (2015) 1689–1706
    .](http://refhub.elsevier.com/S0307-904X(21)00515-1/sbref0013)

14. [P.K. Masjedi , A. Maheri , P.M. Weaver , Large deflection of
    functionally graded porous beams based on a geometrically exact
    theory with a fully intrinsic formulation, Appl Math Model 76 (2019)
    938–957
    .](http://refhub.elsevier.com/S0307-904X(21)00515-1/sbref0014)

15. [M.R. Amoozgar , H. Shahverdi , Analysis of nonlinear fully
    intrinsic equations of geometrically exact beams using generalized
    differential quadrature method, Acta Mech 227 (5) (2016) 1265–1277
    .](http://refhub.elsevier.com/S0307-904X(21)00515-1/sbref0015)

16. [K.E. Bisshopp , D.C. Drucker , Large deflection of cantilever
    beams, Q. Appl. Math. 3 (3) (1945) 272–275
    .](http://refhub.elsevier.com/S0307-904X(21)00515-1/sbref0016)

17. [B.N. Rao , G.V. Rao , On the large deflection of cantilever beams
    with end rotational load, Z. Angew. Math. Mech. 66 (10) (1986)
    507–509
    .](http://refhub.elsevier.com/S0307-904X(21)00515-1/sbref0017)

18. [Y.V. Zakharov , K.G. Okhotkin , A.D. Skorobogatov , Bending of bars
    under a follower load, J. Appl. Mech. Tech. Phys. 45 (5) (2004)
    756–763
    .](http://refhub.elsevier.com/S0307-904X(21)00515-1/sbref0018)

19. [A . Mohyeddin , A . Fereidoon , An analytical solution for the
    large deflection problem of Timoshenko beams under three-point
    bending, Int. J. Mech. Sci. 78 (2014) 135–139
    .](http://refhub.elsevier.com/S0307-904X(21)00515-1/sbref0019)

20. [M. Batista , Analytical treatment of equilibrium configurations of
    cantilever under terminal loads using Jacobi elliptical functions,
    Int J Solids Struct
    51](http://refhub.elsevier.com/S0307-904X(21)00515-1/sbref0020)

> [(13) (2014) 2308–2326
> .](http://refhub.elsevier.com/S0307-904X(21)00515-1/sbref0020)

21. [M. Batista , A closed-form solution for Reissner planar
    finite-strain beam using Jacobi elliptic functions, Int J Solids
    Struct 87 (2016) 153–166
    .](http://refhub.elsevier.com/S0307-904X(21)00515-1/sbref0021)

22. [E. Barbieri , Analytical solution of the cantilevered elastica
    subjected to a normal, uniformly distributed follower load, Int J
    Solids Struct 202 (2020) 4 86–4 94
    .](http://refhub.elsevier.com/S0307-904X(21)00515-1/sbref0022)

23. [L.T. Watson , Globally convergent homotopy methods: a tutorial,
    Appl Math Comput 31 (1989) 369–396
    .](http://refhub.elsevier.com/S0307-904X(21)00515-1/sbref0023)

24. [C.M. Roithmayr , D.H. Hodges , Dynamics: theory and application of
    Kane’s method, American Society of Mechanical Engineers Digital
    Collection, 2016
    .](http://refhub.elsevier.com/S0307-904X(21)00515-1/sbref0024)

25. [S.J. Liao , The proposed homotopy analysis technique for the
    solution of nonlinear problems, Shanghai Jiao Tong University,
    Shanghai, 1992 Ph.D. Thesis
    .](http://refhub.elsevier.com/S0307-904X(21)00515-1/sbref0025)
    \[26\] [S.J. Liao , Beyond perturbation: introduction to the
    homotopy analysis method, CRC press, 2003
    .](http://refhub.elsevier.com/S0307-904X(21)00515-1/sbref0026)

<!-- -->

27. [R.A. Van Gorder , Analytical method for the construction of
    solutions to the Föppl–von Kármán equations governing deflections of
    a thin flat plate, Int J Non Linear Mech 47 (3) (2012) 1–6
    .](http://refhub.elsevier.com/S0307-904X(21)00515-1/sbref0027)

28. [R.A. Van Gorder , Asymptotic solutions for the Föppl–von Kármán
    equations governing deflections of thin axisymmetric annular plates,
    Int J Non Linear Mech 91 (2017) 8–21
    .](http://refhub.elsevier.com/S0307-904X(21)00515-1/sbref0028)

29. [X. Zhong , S.J. Liao , Analytic solutions of von Kármán plate under
    arbitrary uniform pressure equations in differential form, Stud.
    Appl. Math. 138 (4) (2017) 371–400
    .](http://refhub.elsevier.com/S0307-904X(21)00515-1/sbref0029)

30. [Q. Yu , H. Xu , S.J. Liao , Coiflets solutions for Föppl-von Kármán
    equations governing large deflection of a thin flat plate by a novel
    wavelet-homotopy approach, Numer Algorithms 79 (4) (2018) 993–1020
    .](http://refhub.elsevier.com/S0307-904X(21)00515-1/sbref0030)

31. [Q. Yu , H. Xu , S.J. Liao , Nonlinear analysis for extreme large
    bending deflection of a rectangular plate on non-uniform elastic
    foundations, Appl Math Model 61 (2018) 316–340
    .](http://refhub.elsevier.com/S0307-904X(21)00515-1/sbref0031)

32. [Y. Zhang , Y. Li , Nonlinear dynamic analysis of a double curvature
    honeycomb sandwich shell with simply supported boundaries by the
    homotopy analysis method, Compos Struct 221 (2019) 110884
    .](http://refhub.elsevier.com/S0307-904X(21)00515-1/sbref0032)

33. [Y. Li , M. Zhou , T. Wang , Y. Zhang , Nonlinear primary resonance
    with internal resonances of the symmetric rectangular honeycomb
    sandwich panels with simply supported along all four edges,
    Thin-Walled Struct. 147 (2020) 106480
    .](http://refhub.elsevier.com/S0307-904X(21)00515-1/sbref0033)

34. [J. Wang , J.-K. Chen , S.J. Liao , An explicit solution of the
    large deformation of a cantilever beam under point load at the free
    tip, J Comput Appl Math 212 (2) (2008) 320–330
    .](http://refhub.elsevier.com/S0307-904X(21)00515-1/sbref0034)

35. [A. Kimiaeifar , G. Domairry , S.R. Mohebpour , A.R. Sohouli , A.G.
    Davodi , Analytical solution for large deflections of a cantilever
    beam under nonconser- vative load based on homotopy analysis method,
    Numer Methods Partial Differ Equ 27 (3) (2011) 541–553
    .](http://refhub.elsevier.com/S0307-904X(21)00515-1/sbref0035)

36. [M. Maleki , S.A.M. Tonekaboni , S. Abbasbandy , A homotopy analysis
    solution to large deformation of beams under static arbitrary
    distributed load, Appl Math Model 38 (1) (2014) 355–368
    .](http://refhub.elsevier.com/S0307-904X(21)00515-1/sbref0036)

37. [A. Kimiaeifar , E. Lund , O.T. Thomsen , Series solution for large
    deflections of a cantilever beam with variable flexural rigidity,
    Meccanica 47 (7) (2012) 1787–1796
    .](http://refhub.elsevier.com/S0307-904X(21)00515-1/sbref0037)

38. [X. Lin , Y. Huang , Y. Zhao , T. Wang , Large deformation analysis
    of a cantilever beam made of axially functionally graded material by
    homotopy analysis method, Appl. Math. Mech. 40 (10) (2019) 1375–1386
    .](http://refhub.elsevier.com/S0307-904X(21)00515-1/sbref0038)

39. [S.J. Liao , Homotopy analysis method in nonlinear differential
    equations, Springer, 2012
    .](http://refhub.elsevier.com/S0307-904X(21)00515-1/sbref0039)

40. [K. Kondoh , S.N. Atluri , Large-deformation, elasto-plastic
    analysis of frames under nonconservative loading, using explicitly
    derived tangent stiffnesses based on assumed stresses, Comput Mech
    2 (1) (1987) 1–25
    .](http://refhub.elsevier.com/S0307-904X(21)00515-1/sbref0040)

41. [O. Doeva , P.K. Masjedi , P.M. Weaver , Static deflection of fully
    coupled composite Timoshenko beams: an exact analytical solution,
    European Journal of Mechanics-A/Solids 81 (2020) 103975
    .](http://refhub.elsevier.com/S0307-904X(21)00515-1/sbref0041)

[^1]:
    > Present address: Department of Aerospace, Mechanical & Electronic
    > Engineering, Institute of Technology Carlow, Carlow, Ireland

    <https://doi.org/10.1016/j.apm.2021.10.037> 0307-904X/© 2021
    Elsevier Inc. All rights reserved.
