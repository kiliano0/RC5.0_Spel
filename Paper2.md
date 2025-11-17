![](media/image3.jpeg)

Chebyshev collocation method for static intrinsic equations
![](media/image3.png)of geometrically exact beams

> P. Khaneh Masjedi ⇑, H.R. Ovesy
>
> Department of Aerospace Engineering and Center of Excellence in
> Computational Aerospace Engineering, Amirkabir University of
> Technology, Tehran, Iran

# a r t i c l e i n f o a b s t r a c t

<table style="width:98%;">
<colgroup>
<col style="width: 31%" />
<col style="width: 67%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"><p>Article history:</p>
<p>Received 2 April 2014</p>
<p>Received in revised form 10 October 2014</p>
<p>Available online 31 October 2014</p>
<p>Keywords:</p>
<p>Geometrically exact beam</p>
<p>Intrinsic formulation</p>
<p>Chebyshev collocation method</p></th>
<th><p>A Chebyshev collocation method is presented for the static
analysis of the geometrically exact beams undergoing arbitrary large
deflections using intrinsic formulation. In the intrinsic formulation of
the governing equations of the spatial beams, neither displacement nor
rotation variables appear. The proposed collocation technique is based
on the Chebyshev points as the collocation points and the orthogonal
Chebyshev polynomials as the trial functions. This method is
successfully applied to the static solution of the strong form of the
intrinsic governing equations of the nonlinear spatial beam and in order
to show the applicability, accuracy and computational efficiency of the
proposed method the numerical results are compared to the experimental,
analytical and other numerical results for a number of test cases.</p>
<p>2014 Elsevier Ltd. All rights reserved.</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

## 1. Introduction

> Beam-like structures have found a vast number of applications in
> various areas of engineering and science. As a result there has been a
> great interest in the mathematical modeling and numerical analysis of
> these kinds of structures so far. In the context of mathematical
> modeling the so called geometrically exact beams have attracted the
> attentions of many scholars. In the geometrically exact beam theories
> no specific assumptions are made with regards to the displacement
> field of the beam and the finite rotations are employed for the
> kinematical description of the beam deformations which make these
> kinds of beam theories well suited for applications that involve large
> deflections.

<table style="width:47%;">
<colgroup>
<col style="width: 47%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"><blockquote>
<p>Corresponding author. Tel.: +98 2164543244.</p>
</blockquote>
<p>E-mail addresses: p_masjedi@aut.ac.ir (P. Khaneh Masjedi),
ovesy@aut.ac.ir (H.R. Ovesy).</p>
<p><a
href="http://dx.doi.org/10.1016/j.ijsolstr.2014.10.016">http://dx.doi.org/10.1016/j.ijsolstr.2014.10.016</a></p>
<p>0020-7683/ 2014 Elsevier Ltd. All rights reserved.</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

> The work by Reissner (1973) may be considered as the pioneering one in
> the context of mathematical modeling of geometrically exact beams.
> Reissner (1973) has presented a set of equations for static analysis
> of space beams by introducing the generalized strain measures of the
> reference line of the beam. In the static equations of equilibrium
> represented in Reissner (1973), namely; the force and the moment
> equilibrium neither displacement nor finite rotation variables are
> appeared, so they are called ‘‘intrinsic’’. Reissner’s approach in the
> modeling of the space curved beams has been a source of many future
> extensions and generalizations e.g. see works by Simo (1985), Simo and
> Vu-Quoc (1986), Simo and Vu-Quoc (1991), Cardona and Géradin (1988),
> Iura and Atluri (1988), Hodges (1990), Jelenic´ and Saje (1995),
> Petrov and Géradin (1998), Gruttmann et al. (1998), Jelenic´ and
> Crisfield (1999), Betsch and Steinmann (2002), Kapania and Li (2003),
> Wackerfuß and Gruttmann (2009), Wackerfuß and Gruttmann (2011) and Pai
> (2011) and many others. However a full bibliography in this context is
> out of the scope of the current work.

A vast majority of efforts for the numerical solution of the
geometrically exact beam models have been devoted to the finite element
discretization of the governing equations which are mostly based on the
interpolation of finite rotations e.g. see Cardona and Géradin (1988),
Jelenic´ and Saje (1995), Ibrahimbegovic´ (1995), Petrov and Géradin
(1998), Gruttmann et al. (1998), Betsch and Steinmann (2002), Mäkinen
(2007), Wackerfuß and Gruttmann (2009), and Wackerfuß and Gruttmann
(2011). In all these works except for Mäkinen (2007), the interpolation
of finite rotations is introduced as a part of numerical discretization.
The critical issue of the parametrization and interpolation of finite
rotations generally involves important considerations such as
objectivity of the strain field, singularities and orthogonality of the
finite rotations field. The readers are referred to Romero (2004) and
Bauchau et al. (2008) for the investigation of the difficulties arise in
various approaches in the interpolation of finite rotations.

Due to the difficulties associated with the interpolation of finite
rotations and the high order of nonlinearity introduced by such
approaches, the formulations with no rotational degrees of freedom have
been emerged. One approach in which the finite rotations are bypassed is
the absolute nodal coordinate formulation e.g. see Shabana (1996) and
Shabana and Yakoub (2001). In this approach the absolute displacements
and slopes are considered as nodal coordinates and consequently the
finite rotations are eliminated.

The strain-based beam formulation is another approach in which the
strains and curvatures of the beam reference line are considered as the
primary variables and no direct interpolation and integration of the
finite rotations are required. One can find this type of formulation in
Zupan and Saje (2003), Gams et al. (2007), Su and Cesnik (2011) and
Cˇešarek et al. (2012) as representative examples.

Another rotation free approach is to consider the intrinsic governing
equations of motion. In the intrinsic equations of motion which are in
general the linear momentum and angular momentum balances, as long as
the applied loads are independent of the rotations (such as follower
forces) the formulation remains fully independent of the rotations. It
is noted that one of the most attractive characteristics of the
intrinsic formulation is the low order of nonlinearity exhibited by this
kind of formulation which is quadratic at most and makes it desirable
for numerical analysis. Hegemier and Nair (1977) have presented an
intrinsic formulation for the dynamics of anisotropic pre-twisted beams
but no numerical results have been presented for their formulation.
Hodges (2003) has derived a set of intrinsic equations for the dynamics
of initially curved and twisted anisotropic beams and has shown the
advantages of fully intrinsic formulation for a beam under
non-conservative transverse follower force. The formulation and the
energy conserving numerical discretization which is based on a finite
difference scheme presented by Hodges (2003) are used for flight
mechanics and aeroelastic analysis by Chang et al. (2008) and Sotoudeh
et al. (2010) and also the stability and vibration analysis of curved
beams by Chang and Hodges (2009a) and Chang and Hodges (2009b). The
finite difference scheme presented by Hodges (2003) has been extended
further by Sotoudeh and Hodges (2011) for the analysis of statically
indeterminate beams. Khouli et al. (2009) and Ghorashi and Nitzsche
(2009) also have used finite difference schemes for the spatial
discretization of the intrinsic formulation presented by Hodges (2003)
for the dynamic analysis of helicopter rotor blades. Patil and Althoff
(2011) have proposed a Galerkin method in which the Legendre polynomials
are used as trial functions for the dynamic analysis of fully intrinsic
beam formulation. Later this approach has been extended further through
the implementation of a variable order finite element by Patil and
Hodges (2011).

The collocation methods are well-known for their computational
efficiency, ease of implementation and good convergence characteristics
compared to the other numerical schemes such as finite difference
method, Galerkin’s method and finite element method e.g. see Schillinger
et al. (2013) for a thorough comparison of the collocation method vs
Galerkin’s and finite element methods.

The main contributions of the current work are to introduce the
Chebyshev collocation method for the first time to the numerical
solution of the static intrinsic formulation of the spatial
geometrically exact beams undergoing large deflections and to show the
applicability of this scheme in the proper treatment of various
well-known problems in this context available in the literature.

The content of the current paper is outlined as follows. In Section 1 a
description of the static intrinsic formulation of the spatial beams is
given. In Section 2 the Chebyshev points and Chebyshev polynomials which
are employed in the collocation method are presented and the application
of the proposed method to the numerical solution of the static intrinsic
formulation of the beam is portrayed. In Section 3 the numerical results
obtained based on the Chebyshev collocation scheme are validated against
experimental measurements and also compared against analytical and
numerical results for a number of well-known test cases in the
literature. It is shown that the proposed numerical scheme considering
its ease of implementation and its computational efficiency, in
conjunction with the use of the intrinsic formulation results in
comparable accuracy as distinct from the other numerical schemes such as
finite element method. Finally in Section 4 some concluding remarks are
drawn.

## 2. Geometrically exact beam governing equations

2.1. Beam kinematics

The geometry of an initially curved and twisted beam is depicted for the
deformed and undeformed configurations in Fig. 1. The base vectors
I<sub>1</sub>; I<sub>2</sub> and I<sub>3</sub> are considered as the
inertial reference frame, the base vectors e<sub>1</sub>; e<sub>2</sub>
and e<sub>3</sub> are attached to the reference line in the undeformed
state such that e<sub>1</sub> is always tangent to the beam reference
line (beam longitudinal axis). At each position on the reference line
the base vectors e<sub>2</sub> and e<sub>3</sub> comprise the
cross-sectional plane of the beam. The base vectors e<sub>1</sub>;
e<sub>2</sub> and e<sub>3</sub> which constitute an orthonormal set are
expressed in the deformed state of the beam and are considered as the
deformed frame. The base vectors e<sub>2</sub>; e<sub>3</sub> could be
considered as the rotated and translated base vectors e<sub>2</sub> and
e<sub>3</sub> related to the cross-sectional plane in the undeformed
state and they are in the plane of the cross-section in the deformed
state. It is assumed that the crosssection of the beam can undergo shear
deformations so generally speaking the base vector e<sub>1</sub> is not
necessarily tangent to the longitudinal axis of the deformed beam. A
linear transformation can be used in order to relate the orthonormal
base vectors e<sub>i</sub> and I<sub>i</sub>;

e<sub>i</sub> ¼ K<sub>0</sub> I<sub>i</sub> ð1Þ

Similarly one can write for the relations of the orthonormal base
vectors e<sub>i</sub>; e<sub>i</sub> and I<sub>i</sub> as;

e<sub>i</sub> ¼ K e<sub>i</sub> ð2Þ

e<sub>i</sub> ¼ K ðK<sub>0</sub> I<sub>i</sub>Þ ¼ K I<sub>i</sub> ð3Þ

It is noted that K<sub>0</sub> and K are only functions of the beam
reference line (i.e. x<sub>1</sub>). The 1D generalized strain measures
for an initially curved and twisted beam can be expressed as (Hodges,
1990):

c ¼ KT R0;1 r0;1 ð4Þ

j ¼ K<sup>T</sup> K k ð5Þ

in which; R<sub>0;1</sub> ¼ @R<sub>0</sub>=@x<sub>1</sub> and
r<sub>0;1</sub> ¼ @r<sub>0</sub>=@x<sub>1</sub>. r<sub>0</sub> and
R<sub>0</sub> are the position vectors of the beam reference line in the
undeformed and deformed configurations respectively and we have;
R<sub>0</sub> ¼ r<sub>0</sub> þ u<sub>0</sub>, where u<sub>0</sub> is
the displacement vector of the beam reference line.

The above strain measures are called force and moment strain (Reissner,
1973; Hodges, 1990) since they are conjugate to the cross-sectional
forces and moments. These generalized strain measures can be expressed
in the matrix form as; c ¼ ½c<sub>11</sub>; 2c<sub>12</sub>;
2c<sub>13</sub><sup>T</sup> and j ¼
½j<sub>1</sub>;j<sub>2</sub>;j<sub>3</sub><sup>T</sup>. Based on the
Frenet–Serret formula the derivative of the base vectors e<sub>i</sub>
and e<sub>i</sub> with respect to the beam reference line (i.e.
x<sub>1</sub>) can be obtained as:

@ei e

ðeiÞ;1 ¼ x1 ¼ k ei ð6Þ

> @
>
> @e

ðei Þ;1 ¼ @x1i ¼ K~ ei ð7Þ

<table style="width:98%;">
<colgroup>
<col style="width: 98%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"><p><img src="media/image6.png"
style="width:4.33333in;height:2.82667in" /></p>
<blockquote>
<p>Fig. 1. Initially curved and twisted beam in the undeformed and
deformed configurations.</p>
</blockquote></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

In which the vectors k and K are the curvature vectors of the beam in
the undeformed and deformed state of the beam respectively. In the
matrix form we have; k ¼ ½k<sub>1</sub>; k<sub>2</sub>;
k<sub>3</sub><sup>T</sup> and K ¼ ½K<sub>1</sub>; K<sub>2</sub>;
K<sub>3</sub><sup>T</sup>. When k is expressed in the undeformed frame
(i.e. e<sub>i</sub>) and K is expressed in the deformed frame (i.e.
e<sub>i</sub> ), k<sub>1</sub> is regarded as the initial twist and
k<sub>2</sub> and k<sub>3</sub> are regarded as the initial curvatures
of the beam and K<sub>1</sub> is the twist and K<sub>2</sub> and
K<sub>3</sub> are the curvatures of the beam in the deformed state. It
is noted that the () operator or the cross-product operator is defined
such that if a and b are vectors we have the following relations;

> 2 <sub>a</sub>1 3 a ¼ 64 a<sub>2</sub> 75
>
> a<sub>3</sub>

2.  0 a3 a2 3

a~ ¼ 64 a<sub>3</sub> 0 a<sub>1</sub> 75 <sub>ð8Þ</sub>

a<sub>2</sub> a<sub>1</sub> 0

> a~<sup>T</sup> ¼ a~ ab~ ¼ ba<sup>~</sup>
>
> a~b<sup>~</sup> b<sup>~</sup>a~ ¼ ab<sup>~</sup>f

from Eqs. (1)–(3), (6) and (7) the following relations can be obtained:

ke ¼ K0;1 KT0 ð9Þ

Ke ¼ K<sub>;1</sub> K<sup>T</sup> ð10Þ

> 2.2. Virtual work equation
>
> Using the principle of virtual work the static intrinsic equations of
> equilibrium can be derived. The virtual work principle is expressed
> as:

Z L

½dU dW<sub>ext</sub>dx<sub>1</sub> ¼ 0 ð11Þ

> 0

where dU is the virtual internal work or strain energy and
dW<sub>ext</sub> is the virtual work of external applied loads, per unit
length of the beam. The virtual strain energy per unit length of the
beam can be expressed as (Reissner, 1973; Hodges, 1990):

dU ¼ F dC þ M dK ð12Þ

> in which F and M are internal force and moment and are defined as:

@U @U

F ¼ ; M ¼ ð13Þ

@C @K

where F ¼ K f; M ¼ K m; ›C ¼ K dc and ›K ¼ K dj. Herein K acts as a
push-forward operator and as a result if f; m; dc and @j are expressed
in the undeformed frame, F; M; @C and @K are expressed in the deformed
frame. In order to present the expressions of dc and ›j, first the
definition of virtual rotation is introduced as (Bauchau, 2010):

df/ ¼ dK K<sup>T</sup> ð14Þ

It is mentioned that there exists no such a vector like / for which the
variation d/ exists (Bauchau, 2010). So the term df/ is used instead of
using d/e. The following relation for dK is obtained directly from Eq.
(14):

dK ¼ df/ K ð15Þ

Taking variation from Eqs. (4) and (5) and considering the identities in
Eq. (8) one can write:

> dc ¼ dKT R0;1 þ KT dR0;1

T ~ d/ ð16Þ

> ¼ K dR0;1 þ R0;1 dj ¼ dK<sup>T</sup> K þ K<sup>T</sup> dK

¼ K<sup>T</sup> df/<sup>T</sup> K þ K<sup>T</sup> ðd/<sub>;1</sub> þ df/
KÞ ð17Þ

> ¼ KT d/;1

Taking variation from Eq. (10) and considering the identities introduced
in Eq. (8) the dK term in Eq. (17) is obtained as follow; dK~ ¼ dK;1 KT
¼ dK;1 KT þ K;1 dKT

<sup>T T</sup>

¼ df/<sub>;1</sub> K þ df/ K<sub>;1</sub> K þ K<sub>;1</sub> dK

¼ df/<sub>;1</sub> þ df/ K<sub>;1</sub> K<sup>T</sup>
K<sub>;1</sub>:K<sup>T</sup> df/ ð18Þ

> ¼ df/<sub>;1</sub> þ df/ K~ K~ df/
>
> ¼ df/<sub>;1</sub> þ df/g K

Subsequently one can write:

dK ¼ d/<sub>;1</sub> þ df/ K ð19Þ

From Eqs. (12), (16) and (17) the strain energy of the beam can be
expressed as:

Z L dUdx<sub>1</sub> ¼ Z L hðKfÞdR<sub>0;1</sub> þR~ d/þðK:mÞd/;1idx1

> 0;1

0 0

> ¼Z <sub>L</sub> hðKfÞ<sub>;1</sub> dR<sub>0</sub>
> þR<sup>~</sup><sub>0;1</sub>
> ðKfÞþðKmÞ<sub>;1</sub>d<sub>/</sub>idx<sub>1</sub>
>
> 0
>
> þðKfÞdR<sub>0</sub>j<sup>L</sup><sub>0</sub>
> þðKmÞd/j<sup>L</sup><sub>0</sub> ð20Þ

further expanding ðK fÞ<sub>;1</sub> and ðK mÞ<sub>;1</sub>;

> ðK fÞ<sub>;1</sub> ¼ K<sub>;1</sub> f þ K f<sub>;1</sub>

¼ K<sub>;1</sub> K<sup>T</sup> K f þ K f<sub>;1</sub> ð21Þ

> ¼ K<sup>~</sup> ðK fÞ þ K f<sub>;1</sub>

similarly;

ðK mÞ<sub>;1</sub> ¼ K<sup>~</sup> ðK mÞ þ K m<sub>;1</sub> ð22Þ

It is noted that in Eqs. (21) and (22), K acts as a push-forward
operator and as a result if f; m; f<sub>;1</sub> and m<sub>;1</sub> are
expressed in the undeformed frame one can write;

> F ¼ K f
>
> ¼ K ðF<sub>i</sub>e<sub>i</sub>Þ ¼ F<sub>i</sub>ðK e<sub>i</sub>Þ ¼
> F<sub>i</sub>e<sub>i</sub>

## M ¼ K m

> ¼ K ðM<sub>i</sub>e<sub>i</sub>Þ ¼ M<sub>i</sub>ðK e<sub>i</sub>Þ ¼
> M<sub>i</sub>e<sub>i</sub> ð23Þ
>
> F;1 ¼ K:f;1
>
> ¼ K Fi;1ei ¼ Fi;1ðK eiÞ ¼ Fi;1ei
>
> M;1 ¼ K:m;1
>
> ¼ K Mi;1ei ¼ Mi;1ðK eiÞ ¼ Mi;1ei

Introducing Eqs. (22) and (23) into Eq. (20) will lead to:

> Z L dUdx<sub>1</sub> ¼Z L hF<sub>;1</sub> þK~ F:dR0 þR~0;1 FþM;1 þK~
> Md/idx1

0 0

> þFdR<sub>0</sub>j<sup>L</sup><sub>0</sub>
> þMd/j<sup>L</sup><sub>0</sub> ð24Þ

The virtual work of the external applied forces i.e. f and applied
moments i.e. m are given by;

Z L Z L h i

dW<sub>ext</sub>dx<sub>1</sub> ¼ f dR<sub>0</sub> þ m d/ dx<sub>1</sub>
ð25Þ

0 0

From Eqs. (11), (24) and (25), the static intrinsic equations of
equilibrium of a spatial beam are derived as follow;

## F<sub>;1</sub> þ K<sup>~</sup> F þ f ¼ 0 M;1 þ K~ M þ R~0;1 F þ m ¼ 0

ð26Þ

From boundary terms in Eq. (24) one can express the boundary conditions
of F and M of the beam on its two ends. It is noted that the force and
moment balance presented in Eq. (26) are identical to those of Reissner
(1973) and special static case of Hodges (1990) and Hodges (2003).

Given that r<sub>0;1</sub> ¼ e<sub>1</sub> the following expressions
from Eqs. (4) and

\(5\) can be obtained: R0;1 ¼ K c þ K r0;1

<table style="width:47%;">
<colgroup>
<col style="width: 42%" />
<col style="width: 5%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"><blockquote>
<p>¼ K ðc<sub>i</sub>e<sub>i</sub>Þ þ K e<sub>1</sub> ¼ c<sub>i</sub>ðK
e<sub>i</sub>Þ þ K e<sub>1</sub></p>
<p>¼ ciei þ e1 ¼ ð1 þ c11Þe1 þ 2c1aea</p>
<p>K ðj<sub>i</sub>e<sub>i</sub>Þ ¼ K<sub>i</sub>e<sub>i</sub> K
ðk<sub>i</sub>e<sub>i</sub>Þ</p>
</blockquote></th>
<th style="text-align: right;">ð27Þ</th>
</tr>
</thead>
<tbody>
<tr>
<td><blockquote>
<p>j<sub>i</sub>ðK e<sub>i</sub>Þ ¼ K<sub>i</sub>e<sub>i</sub>
k<sub>i</sub>ðK e<sub>i</sub>Þ jiei ¼ ðKi kiÞei</p>
</blockquote></td>
<td style="text-align: right;">ð28Þ</td>
</tr>
<tr>
<td colspan="2">in which, i ¼ 1; 2; 3 and a ¼ 2; 3. With the help of
Eqs. (27) and (28)</td>
</tr>
</tbody>
</table>

the component form of the Eq. (26) is obtained as:

> F1;1 þ K2F3 K3F2 þf1 ¼ 0
>
> F2;1 þ K3F1 K1F3 þf2 ¼ 0

F3;1 þ K1F2 K2F1 þ f3 ¼ 0 ð29Þ

> M1;1 þ K2M3 K3M2 þ 2c12F3 2c13F2 þ m1 ¼ 0 M2;1 þ K3M1 K1M3 þ 2c13F1 ð1
> þ c11ÞF3 þ m2 ¼ 0
>
> M3;1 þ K1M2 K2M1 þ ð1 þ c11ÞF2 2c12F1 þ m3 ¼ 0

It is noted that the components of matrices; F ¼ ½F<sub>1</sub>;
F<sub>2</sub>; F<sub>3</sub><sup>T</sup>; M ¼ ½M<sub>1</sub>;
M<sub>2</sub>; M<sub>3</sub><sup>T</sup> and K ¼ ½K<sub>1</sub>;
K<sub>2</sub>; K<sub>3</sub><sup>T</sup> presented in Eq. (29) are
expressed in e<sub>i</sub> .

> Introducing the structural constitutive equations as;

c R S F

> ¼ <sup>T</sup> ð30Þ j S T M

c and j are eliminated from Eq. (29) and only F and M are the remaining
unknown variables in the static intrinsic equations. The constitutive
Eq. (30) for the case of isotropic beams is expressed as follow;

<table style="width:48%;">
<colgroup>
<col style="width: 12%" />
<col style="width: 2%" />
<col style="width: 2%" />
<col style="width: 2%" />
<col style="width: 1%" />
<col style="width: 1%" />
<col style="width: 21%" />
<col style="width: 3%" />
</colgroup>
<thead>
<tr>
<th
style="text-align: left;"><p>8&gt;<sup>&gt;&gt;</sup>&gt;&gt;&gt;&gt;&gt;&lt;
2<sub>2</sub><sup>c</sup><sub>jjc</sub><sup>c11</sup>3121213
<sup>&gt;&gt;</sup>&gt;&gt;=&gt;&gt;&gt;&gt;&gt;;&gt;&gt;9&gt;
<sub>¼</sub> 66666666<sup>6</sup>462</p>
<p>&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;: j &gt;&gt;&gt;&gt;</p></th>
<th style="text-align: left;"><p><u>1</u> EA</p>
<blockquote>
<p>0 0 0</p>
<p>0</p>
<p>0</p>
</blockquote></th>
<th style="text-align: left;"><blockquote>
<p>0</p>
</blockquote>
<p><u>1</u> GA<sub>2</sub></p>
<blockquote>
<p>0 0</p>
<p>0</p>
<p>0</p>
</blockquote></th>
<th style="text-align: left;"><blockquote>
<p>0</p>
<p>0</p>
</blockquote>
<p><u>1</u> GA<sub>3</sub></p>
<blockquote>
<p>0</p>
<p>0</p>
<p>0</p>
</blockquote></th>
<th style="text-align: left;"><blockquote>
<p>0</p>
<p>0</p>
<p>0</p>
</blockquote>
<p><u>1</u> GJ</p>
<blockquote>
<p>0</p>
<p>0</p>
</blockquote></th>
<th style="text-align: left;"><blockquote>
<p>0</p>
<p>0 0</p>
<p>0</p>
<p><u>1</u></p>
</blockquote>
<p>EI<sub>2</sub></p>
<blockquote>
<p>0</p>
</blockquote></th>
<th style="text-align: left;"><blockquote>
<p><sup>0 3</sup>8&gt;&gt;&lt; F<sub>F1</sub>23
9&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;=</p>
<p>0 0</p>
<p><sup>0</sup><sub>0</sub><u>1</u>
<sup>7</sup>7777757777<sup>&gt;</sup>&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt;:<sup>&gt;</sup>
<sub>MM</sub>MF 123 &gt;&gt;&gt;&gt;&gt;&gt;;&gt;&gt;</p>
</blockquote>
<p>EI</p></th>
<th>ð31Þ</th>
</tr>
</thead>
<tbody>
</tbody>
</table>

> 3

where; E is the elastic modulus, G is the shear modulus defined as G ¼
E=2ð1 þ mÞ where m is the Poisson’s ratio, A is the cross-sectional
area, A<sub>2</sub> ¼ c<sub>2</sub>A and A<sub>3</sub> ¼ c<sub>3</sub>A
in which c<sub>2</sub> and c<sub>3</sub> are the shear correction
factors, I<sub>2</sub> and I<sub>3</sub> are the cross-sectional moments
of Inertia. It is noted that Hodges (2006) has presented analytical
formulations for c<sub>2</sub> and c<sub>3</sub> for rectangular
cross-sections that is used throughout this work whenever needed.

The order of nonlinearity in Eq. (29) is quadratic at most and in
comparison to the finite rotation based formulations it is more
desirable for numerical analysis.

### 3. Numerical solution scheme

For the purpose of solving the static intrinsic governing equations of
the spatial beam the Chebyshev collocation method is adopted. The
Chebyshev polynomials are employed as the trial functions for the
discretization of the unknown variables namely beam forces (i.e. F) and
moments (i.e. M). In the subsequent sections a brief description of the
fundamentals of the Chebyshev collocation method and the Chebyshev
polynomials is presented and the complementary post processing step
which is required to cast the numerical results into the displacement
field is introduced.

3.1. Chebyshev polynomials

The Chebyshev polynomials are a sequence of orthogonal polynomials. The
Chebyshev polynomial T<sub>n</sub>ðxÞ of the first kind is a polynomial
in x of degree n and is defined as (Mason and Handscomb, 2003);

T<sub>n</sub>ðxÞ ¼ cosðnhÞ when x ¼ cosh; 1 6 x 6 þ1 ð32Þ

Combining the trigonometric identity;

cosðnhÞ þ cosððn 2ÞhÞ ¼ 2coshcosðn 1Þh ð33Þ

with Eq. (32), the recurrence relation can be obtained as;

T<sub>n</sub>ðxÞ ¼ 2xT<sub>n1</sub>ðxÞ T<sub>n2</sub>ðxÞ; n ¼ 2;3;...;

where ð34Þ

T<sub>0</sub>ðxÞ ¼ 1; T<sub>1</sub>ðxÞ ¼ x

> The first few Chebyshev polynomials of the first kind are;
>
> T<sub>2</sub>ðxÞ ¼ 2x<sup>2</sup> 1
>
> T<sub>3</sub>ðxÞ ¼ 4x<sup>3</sup> 3x

T<sub>4</sub>ðxÞ ¼ 8x<sup>4</sup> 8x<sup>2</sup> þ 1 ð35Þ

> T<sub>5</sub>ðxÞ ¼ 16x<sup>5</sup> 20x<sup>3</sup> þ 5x
>
> ...

Using the weight function w ¼ 1
x<sup>2</sup><img src="media/image7.png" style="height:0.1in" /> one can
find that the Chebyshev polynomials of the first kind satisfy the
orthogonality condition;

8 0<sup>;</sup> i <sup>–</sup> j

> Z <sup>1</sup>
> T~~p~~<sub>i</sub>ð1~~ffiffiffiffiffiffiffiffiffiffiffiffi~~xÞT<sub>j</sub>ðxx2~~ffi~~Þ
> ¼ <sup>\>\<</sup>\>: <sub><u>p</u></sub>p2 <sub>;</sub>; ii ¼¼ jj
> <sub>–</sub>¼ 00 ð36Þ 1

It is noted that for any arbitrary range a 6 x 6 b the Chebyshev
polynomials can be shifted by replacing the independent variable x in
Eq. (35) by;

2 b þ a

10. ¼ x ð37Þ b a b a

> 3.2. Chebyshev collocation method
>
> In order to solve the static intrinsic equations of beam which are
> represented as a system of differential equations in Eq. (29) the
> Chebyshev polynomials described in the previous section are adopted as
> the trial functions and the Chebyshev points are employed as the
> collocation points at which the residuals are minimized. The Chebyshev
> points are the roots of the Chebyshev polynomials of the first kind
> and in the interval þ1 6 x 6 1 are;

<img src="media/image8.png" style="width:0.29in" />

11. ¼ cos p ; i ¼ 1;2;...;N ð38Þ

> 2N

in which N is the highest degree of the Chebyshev polynomials used as
the trial functions. For an arbitrary interval a 6 x 6 b the transformed
Chebyshev points are;

1 1 <img src="media/image9.png" style="width:0.29in" />

x<sub>i</sub> ¼ ða þ bÞ ðb aÞcos p ; i ¼ 1;2;...;N ð39Þ

2 2 2N

Using the Chebyshev polynomials the variables F and M are discretized
as;

<table style="width:47%;">
<colgroup>
<col style="width: 15%" />
<col style="width: 3%" />
<col style="width: 3%" />
<col style="width: 17%" />
<col style="width: 8%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"><p>2 F1 3 2 <u>1</u>2 a10</p>
<p>F ¼ 64 F2 75 ¼ 64 <u>1</u>2 a20</p>
<p>F3 <u>1</u>2 a30</p>
<p>2 M1 3 2 <u>1</u>2 b10 M ¼ 64 M2 75 ¼ 64 <u>1</u>2 b20</p>
<p>M3 <u>1</u>2 b30</p></th>
<th style="text-align: left;"><p>a11 a21 a31</p>
<blockquote>
<p>b11 b21 b31</p>
</blockquote></th>
<th style="text-align: left;"><p>...</p>
<p>...</p>
<p>...</p>
<p>...</p>
<p>...</p>
<p>...</p></th>
<th style="text-align: left;"><blockquote>
<p>32 T<sub>0</sub>ðxÞ 3</p>
<p>7</p>
</blockquote>
<p>aa123NNN 566664 T1...ðxÞ 77775</p>
<p>a</p>
<blockquote>
<p>T<sub>N</sub>ðxÞ</p>
<p>2</p>
<p>b123NNN 366664 TT10...ððxxÞÞ 377775 b 75</p>
<p>b</p>
</blockquote>
<p>T<sub>N</sub>ðxÞ</p></th>
<th style="text-align: right;">ð40Þ</th>
</tr>
</thead>
<tbody>
</tbody>
</table>

The total 6 boundary conditions of a cantilevered spatial beam (which is
the main focus of the current paper) at the free end of the beam are
denoted as;

Fjat free end ¼ Ftip; Mjat free end ¼ Mtip ð41Þ where F<sup>tip</sup>
and M<sup>tip</sup> are applied concentrated tip force and moment
respectively. Introducing Eq. (40) into Eq. (29) and setting the

Table 1

L<sub>2</sub> Norm convergence of the Chebyshev collocation method.

<table style="width:48%;">
<colgroup>
<col style="width: 10%" />
<col style="width: 10%" />
<col style="width: 10%" />
<col style="width: 10%" />
<col style="width: 6%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"></th>
<th style="text-align: left;">2</th>
<th style="text-align: left;">4</th>
<th style="text-align: left;">6</th>
<th style="text-align: left;">8</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><blockquote>
<p>kFk<sub>2</sub></p>
</blockquote></td>
<td style="text-align: left;">17.6292</td>
<td style="text-align: left;">17.7919</td>
<td style="text-align: left;">17.7929</td>
<td style="text-align: left;">17.7929</td>
</tr>
<tr>
<td style="text-align: left;"><blockquote>
<p>kMk<sub>2</sub></p>
</blockquote></td>
<td style="text-align: left;">8.6310</td>
<td style="text-align: left;">8.7777</td>
<td style="text-align: left;">8.7788</td>
<td style="text-align: left;">8.7788</td>
</tr>
</tbody>
</table>

> <img src="media/image10.png" style="width:3.35333in;height:3.54333in" />

Fig. 2. Numerical and experimental results of lagwise tip displacement
vs loading angle.

> <img src="media/image11.png" style="width:3.35333in;height:3.73in" />

Fig. 3. Numerical and experimental results of flapwise tip displacement
vs loading angle.

3.3. Post processing

Since the intrinsic formulation is free of displacement and rotational
variables a set of equations is needed in order to relate the strains
and curvatures, and displacements and rotations. These equations are as
follow (Sotoudeh et al., 2010);

¼ je þ ekK

> K<sub>;1</sub> ð42Þ R0;1 ¼ KTðc þ e1Þ

where; R<sub>0</sub> ¼ ½R<sub>1</sub>; R<sub>2</sub>;
R<sub>3</sub><sup>T</sup> and e<sub>1</sub> ¼ ½1; 0; 0<sup>T</sup>. By
integration of Eq. (42) the desired displacements can be retrieved.

Remarks on the choice of trial functions. In the current work as stated
earlier the Chebyshev polynomials are utilized as the trial functions.
Other orthogonal polynomials such as Jacobi or Legendre polynomials may
also be considered as appropriate choices in this regard. However at the
first look it seems that in the collocation methods the choice of the
collocation points are of more importance than the choice of trial
functions specially when various forms of orthogonal polynomials are
considered. It seems that

Table 2

<table style="width:99%;">
<colgroup>
<col style="width: 15%" />
<col style="width: 15%" />
<col style="width: 14%" />
<col style="width: 15%" />
<col style="width: 14%" />
<col style="width: 15%" />
<col style="width: 6%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"></th>
<th style="text-align: left;">R<sub>1</sub>=L</th>
<th style="text-align: left;">R<sub>3</sub>=L</th>
<th style="text-align: left;">R<sub>1</sub>=L</th>
<th style="text-align: left;">R<sub>3</sub>=L</th>
<th style="text-align: left;">R<sub>1</sub>=L</th>
<th style="text-align: left;">R<sub>3</sub>=L</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><blockquote>
<p>Analytic</p>
</blockquote></td>
<td style="text-align: left;">0.000004</td>
<td style="text-align: left;">0.636618</td>
<td style="text-align: left;">0.212206</td>
<td style="text-align: left;">0.212204</td>
<td style="text-align: left;">0</td>
<td style="text-align: left;">0</td>
</tr>
<tr>
<td style="text-align: left;"><blockquote>
<p>Numeric</p>
</blockquote></td>
<td style="text-align: left;">0.000002</td>
<td style="text-align: left;">0.636618</td>
<td style="text-align: left;">0.212206</td>
<td style="text-align: left;">0.212250</td>
<td style="text-align: left;">0.000080</td>
<td style="text-align: left;">210<sup>8</sup></td>
</tr>
</tbody>
</table>

<img src="media/image12.png" style="width:7.23in;height:5.19in" />Free
end position of the cantilever subjected to an end moment, M<sub>2</sub>
¼ n <sup>2<u>p</u></sup><sub>L</sub><sup>EI<u>2</u></sup>. measures.

the orthogonality itself would be a determining factor here not the
mathematical form of the polynomials. However this subject may be
considered as a future investigation.

Remarks on the numerical algorithm. As it is stated earlier the
governing equations will remain intrinsic as long as the loads are
independent of rotations. For example in the case of the follower
(non-conservative) type loadings the equations are fully intrinsic.
However in the case of conservative loads such as dead weight loads the
applied loads are dependent on the rotations. In this work in order to
retain the intrinsic nature of the governing equations in the case of
conservative loads, the direct integration of the rotations are avoided
in the collocation discretization step and the integration of rotations
is only implemented in the post processing step. Thus a simple iterative
scheme in which the rotations are updated in each iteration, is used
until the converged results are obtained. In the case of the follower
loads there is no need for the iteration scheme since the equations are
fully intrinsic.

> <img src="media/image13.png" style="width:3.35in;height:4.00333in" />
>
> Fig. 7. Tip position of the cantilevered beam under follower and
> conservative concentrated tip load.

### 4. Numerical results

> In this section in order to show the validity, accuracy and
> applicability of the proposed collocation scheme for the solution of
> the static intrinsic formulation of the beams undergoing large
> deflections, a number of test cases are presented and the results
> obtained based on the proposed method are compared against
> experimental as well as numerical results available in the literature.
>
> 4.1. Princeton beam experiment
>
> The Princeton beam experiment (Dowell and Traybar, 1975a; Dowell and
> Traybar, 1975b) is an investigation of the large deflections and
> rotations of a straight cantilevered beam under the dead weight of a
> tip mass. An aluminum (T 7075) beam of length L ¼ 20 in: with a
> rectangular cross-section of 0:5 in: 0:125 in: is cantilevered at its
> root which is allowed to rotate about its reference axis by an angle
> of h called the ‘‘Loading Angle‘‘. The loading angle varies from 0 to
> 90 and causes a coupling between torsion and bending of the beam. The
> experiment consists of the measuring of the beam’s tip deflection
> under the action of different tip weights P = 1 lb, 2 lb, 3 lb and 4
> lb.
>
> In order to show the convergence of the Chebyshev collocation method,
> the case of P ¼ 4 lb and h ¼ 30 is considered. The following beam
> parameters are used in the calculations;

E ¼ 10:576 10<sup>6</sup> ; G ¼ 4:0383 10<sup>6 lb</sup><sub>2</sub> ; m
¼ 0:31;

> in
>
> lb q ¼ 0:1014 <sub>3</sub>
>
> in

Table 1 shows the L<sub>2</sub> norm convergence of the obtained results
for F and M at the beam clamped root using Chebyshev polynomials with

> <img src="media/image14.png" style="width:2.76333in;height:5.08667in" />

Fig. 8. Deformed configuration of the cantilevered beam under follower
and conservative concentrated tip load. (a) Conservative load case. (b)
Follower load case.

Table 3

Free end displacement of the p=2 pretwisted cantilever.

<table style="width:47%;">
<colgroup>
<col style="width: 28%" />
<col style="width: 11%" />
<col style="width: 8%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"></th>
<th style="text-align: left;">Load case 1</th>
<th style="text-align: left;">Load case 2</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;">u<sub>2</sub></td>
<td style="text-align: left;">u<sub>3</sub></td>
</tr>
<tr>
<td style="text-align: left;"><blockquote>
<p>MacNeal and Harder (1985) (analytic)</p>
</blockquote></td>
<td style="text-align: left;">0.001754</td>
<td style="text-align: left;">0.005424</td>
</tr>
<tr>
<td style="text-align: left;"><blockquote>
<p>Dutta and White (1992)</p>
</blockquote></td>
<td style="text-align: left;">0.001741</td>
<td style="text-align: left;">0.005402</td>
</tr>
<tr>
<td style="text-align: left;"><blockquote>
<p>Zupan and Saje (2003)</p>
</blockquote></td>
<td style="text-align: left;">0.001750</td>
<td style="text-align: left;">0.005429</td>
</tr>
<tr>
<td style="text-align: left;"><blockquote>
<p>Cˇešarek et al. (2012)</p>
</blockquote></td>
<td style="text-align: left;">0.001750</td>
<td style="text-align: left;">0.005429</td>
</tr>
<tr>
<td style="text-align: left;"><blockquote>
<p>Present</p>
</blockquote></td>
<td style="text-align: left;">0.001749</td>
<td style="text-align: left;">0.005428</td>
</tr>
</tbody>
</table>

the highest degree of N. It is seen that at fairly low degrees of
polynomials a fast rate of convergence is obtained.

In Figs. 2–4 the numerical results are compared against experimental
results, for the tip lagwise displacement, tip flapwise displacement and
tip twist, respectively. It is seen a good agreement between
experimental and numerical results for various load conditions.

4.2. Cantilever subjected to an end moment

In order to show the geometrical exactness of the current approach, the
well known problem of an isotropic cantilever subjected to an end moment
which has an analytical solution is considered. In pure bending of a
beam the reference line deforms into a part of a circle of radius r. For
an element dx<sub>1</sub> on the reference line of the beam defined by
an infinitesimal angle dh one can write;

> dx<sub>1</sub> ¼ rdh ! dh ¼ 1 ¼ j<sub>2</sub> ! j<sub>2</sub> ¼
> M<sup>2</sup> ¼ <sup>dh</sup> dx<sub>1</sub> r EI<sub>2</sub>
> dx<sub>1</sub>

and as a result;

Z L Z L M2 M2L

h ¼ dh ¼ dx<sub>1</sub> ¼ ð43Þ

0 0 EI2 EI2

where L is the length of the beam. It can be shown that the end position
of the cantilever subjected to an end moment to be;

<table style="width:47%;">
<colgroup>
<col style="width: 44%" />
<col style="width: 3%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"><blockquote>
<p>1</p>
<p>R<sub>3</sub> ¼ r rcosh</p>
</blockquote>
<p>Introducing; r ¼ <sub>h</sub><sup><u>L</u></sup> into Eq. (44);</p>
<p>sinh</p>
<p>R L 1</p></th>
<th>ð44Þ</th>
</tr>
</thead>
<tbody>
</tbody>
</table>

> R ¼ L rsinh

<sub>1</sub> ¼

> h

1 cosh ð45Þ

> R<sub>3</sub> ¼ L
>
> h

Eq. (45) in conjunction with Eq. (43) are used to obtain the analytical
solution of the problem. Table 2 shows the analytical and numerical
results for the end position of the cantilever. The beam properties are
as follow;

EA ¼ 10<sup>4</sup>; GA<sub>2</sub> ¼ GA<sub>3</sub> ¼ 0:5
10<sup>4</sup>; GJ ¼ 10<sup>2</sup>; EI<sub>2</sub> ¼ EI<sub>3</sub> ¼
10<sup>2</sup>;

> L ¼ 10

A very close agreement is observed between numerical results based on
the Chebyshev collocation method and the analytical results. In Fig. 5
the deformed configuration of the cantilever under various magnitudes of
the end moment is depicted. As it is expected theoretically the
curvature j<sub>2</sub> linearly varies with the end moment
M<sub>2</sub> (see Fig. 6).

4.3. Cantilever subjected to conservative and non-conservative
concentrated loads

A cantilevered straight beam under conservative and nonconservative
(follower) concentrated tip load is considered. In the conservative load
case the orientation of the load with respect to the inertial frame
(i.e. I<sub>i</sub>) is fixed in space. In contrary, in the
non-conservative load case the orientation of the load is varying with
respect to an inertial frame but it is fixed with respect to the moving
frame (i.e. e<sub>i</sub> ). This problem has been considered by Kondoh
and Atluri (1987) using a nonlinear finite element scheme. Fig. 7 shows
the tip displacement of the cantilever beam under follower and
conservative tip concentrated loads for various load levels.
Comparatively the current numerical results are very close to those
represented by Kondoh and Atluri (1987) for both load cases. Fig. 8(a)
and (b) shows the deformed configuration of the cantilevered beam under
follower and conservative loads for various load levels.

Table 4

<table style="width:99%;">
<colgroup>
<col style="width: 23%" />
<col style="width: 8%" />
<col style="width: 8%" />
<col style="width: 8%" />
<col style="width: 8%" />
<col style="width: 8%" />
<col style="width: 8%" />
<col style="width: 8%" />
<col style="width: 8%" />
<col style="width: 4%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"></th>
<th style="text-align: left;">R<sub>1</sub></th>
<th style="text-align: left;">R<sub>2</sub></th>
<th style="text-align: left;">R<sub>3</sub></th>
<th style="text-align: left;">R<sub>1</sub></th>
<th style="text-align: left;">R<sub>2</sub></th>
<th style="text-align: left;">R<sub>3</sub></th>
<th style="text-align: left;">R<sub>1</sub></th>
<th style="text-align: left;">R<sub>2</sub></th>
<th style="text-align: left;">R<sub>3</sub></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><blockquote>
<p>Bathe and Bolourchi (1979)</p>
</blockquote></td>
<td style="text-align: left;">59.2</td>
<td style="text-align: left;">22.5</td>
<td style="text-align: left;">39.5</td>
<td style="text-align: left;">–</td>
<td style="text-align: left;">–</td>
<td style="text-align: left;">–</td>
<td style="text-align: left;">47.2</td>
<td style="text-align: left;">15.9</td>
<td style="text-align: left;">53.4</td>
</tr>
<tr>
<td style="text-align: left;"><blockquote>
<p>Simo and Vu-Quoc (1986)</p>
</blockquote></td>
<td style="text-align: left;">58.84</td>
<td style="text-align: left;">22.33</td>
<td style="text-align: left;">40.08</td>
<td style="text-align: left;">52.32</td>
<td style="text-align: left;">18.62</td>
<td style="text-align: left;">48.39</td>
<td style="text-align: left;">47.23</td>
<td style="text-align: left;">15.79</td>
<td style="text-align: left;">53.37</td>
</tr>
<tr>
<td style="text-align: left;"><blockquote>
<p>Cardona and Géradin (1988)</p>
</blockquote></td>
<td style="text-align: left;">58.64</td>
<td style="text-align: left;">22.14</td>
<td style="text-align: left;">40.35</td>
<td style="text-align: left;">52.11</td>
<td style="text-align: left;">18.38</td>
<td style="text-align: left;">48.59</td>
<td style="text-align: left;">47.04</td>
<td style="text-align: left;">15.55</td>
<td style="text-align: left;">53.5</td>
</tr>
<tr>
<td style="text-align: left;"><blockquote>
<p>Zupan and Saje (2003)</p>
</blockquote></td>
<td style="text-align: left;">58.78</td>
<td style="text-align: left;">22.28</td>
<td style="text-align: left;">40.16</td>
<td style="text-align: left;">–</td>
<td style="text-align: left;">–</td>
<td style="text-align: left;">–</td>
<td style="text-align: left;">47.15</td>
<td style="text-align: left;">15.74</td>
<td style="text-align: left;">53.43</td>
</tr>
<tr>
<td style="text-align: left;"><blockquote>
<p>Cˇešarek et al. (2012)</p>
</blockquote></td>
<td style="text-align: left;">58.83</td>
<td style="text-align: left;">22.32</td>
<td style="text-align: left;">40.03</td>
<td style="text-align: left;">–</td>
<td style="text-align: left;">–</td>
<td style="text-align: left;">–</td>
<td style="text-align: left;">47.23</td>
<td style="text-align: left;">15.81</td>
<td style="text-align: left;">53.27</td>
</tr>
<tr>
<td style="text-align: left;"><blockquote>
<p>Present</p>
</blockquote></td>
<td style="text-align: left;">58.78</td>
<td style="text-align: left;">22.24</td>
<td style="text-align: left;">40.19</td>
<td style="text-align: left;">52.25</td>
<td style="text-align: left;">18.47</td>
<td style="text-align: left;">48.51</td>
<td style="text-align: left;">47.14</td>
<td style="text-align: left;">15.69</td>
<td style="text-align: left;">53.47</td>
</tr>
</tbody>
</table>

Free end position of the 45 bend cantilever subjected to an end load.

4.4. Twisted cantilever under end load

An analytical solution of a p=2 pretwisted cantilever is introduced by
MacNeal and Harder (1985) for the finite element accuracy tests. The
cross-section at the clamped end with initial twist of 0 and the
cross-section with p=2 twist at the tip is considered. The twisted beam
properties with a cross-section of 0:32 1:1 are as;

E ¼ 29 10<sup>6</sup>; m ¼ 0:22; L ¼ 12

Two conservative load cases are considered; F<sup>tip</sup><sub>2</sub>
¼ 1 and F<sup>tip</sup><sub>3</sub> ¼ 1 applied at the beam tip, denoted
as load case 1 and load case 2, respectively. The results of the tip
displacement based on the analytical solution of MacNeal and Harder
(1985) and a number of numerical solutions in the literature which are
based on the finite element scheme are compared to the present approach
(see Table 3). A very close agreement is observed between present
results and the analytical as well as other numerical results.

4.5. Cantilever 45 bend

The large deflection problem of a cantilever 45 curved beam under
transverse tip load is firstly introduced by Bathe and Bolourchi (1979).
Under the action of a conservative tip load the beam undergoes a 3D
deflection which makes it a desirable test case for the capability of
the current approach. The initial configuration of the beam reference
line is a 45 arc which is a part of a circle of radius R ¼ 100 in. The
cantilever beam is with a rectangular cross-section of 1 in: 1 in: and
with properties as; E ¼ 10<sup>7</sup> psi; m ¼ 0.

> <img src="media/image15.png" style="width:3.35in;height:2.60333in" />

Fig. 9. Deformed configuration of the cantilevered 45 bend beam under
end load.

> The numerical results are obtained for three magnitudes of end load
> namely; P = 300 lb, 450 lb, 600 lb and are compared to a number of
> results which are obtained based on the finite element scheme in Table
> 4. A very good agreement is observed between current results and other
> numerical results. Fig. 9 shows the deformed configuration of the 45
> bend cantilever under various load levels.

### 5. Conclusions

> The Chebyshev collocation method solution of the static intrinsic
> formulation of the geometrically exact spatial beams undergoing large
> deflections has been presented. The intrinsic formulation is generally
> free from displacement and rotation variables and the highest order of
> nonlinearity exhibited is quadratic. Thus the intrinsic formulation is
> desirable for numerical analysis in comparison to the other finite
> rotation based formulations. The proposed collocation method which is
> based on the Chebyshev points as collocation points and Chebyshev
> polynomials of the first kind as the trial functions, is very simple
> to implement and in the current work it has shown a good rate of
> convergence in a relatively low order of polynomials. The proposed
> numerical treatment avoids direct integration of the finite rotations
> when the applied loads are dependent on the rotations in order to
> maintain the intrinsic nature of the formulation. The applicability
> and accuracy of the proposed method is shown for a number of test
> cases and the obtained results have been compared to the experimental
> and other numerical results. The applicability, simplicity, accuracy
> and computational efficiency of the proposed scheme compared to the
> other numerical schemes such as finite element method make this scheme
> quite favorable for the large deflection analysis of geometrically
> exact spatial beams.

### References

> [Bathe, K.J., Bolourchi, S., 1979. Large displacement analysis of
> three-dimensional beam structures. Int. J. Numer. Methods Eng. 14,
> 961–986](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0005).
>
> [Bauchau, O.A., 2010. Flexible Multibody Dynamics. Springer,
> Dordrecht](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0010).
>
> [Bauchau, O.A., Epple, A., Heo, S., 2008. Interpolation of finite
> rotations in flexible multi-body dynamics simulations. Proc. Inst.
> Mech. Eng., Part K: J. Multi-body Dyn. 222,
> 353–366.](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0015)
>
> [Betsch, P., Steinmann, P., 2002. Frame-indifferent beam finite
> elements based upon the geometrically exact beam theory. Int. J.
> Numer. Methods Eng. 54, 1775–
> 1788](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0020).
>
> [Cardona, A., Géradin, M., 1988. A beam finite element non-linear
> theory with finite rotations. Int. J. Numer. Methods Eng. 26,
> 2403–2438](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0025).
>
> [Cˇešarek, P., Saje, M., Zupan, D., 2012. Kinematically exact curved
> and twisted strainbased beam. Int. J. Solids Struct. 49,
> 1802–1817.](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0030)
>
> [Chang, C.S., Hodges, D.H., 2009a. Vibration characteristics of curved
> beams. J. Mech. Mater. Struct. 4,
> 675–692](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0035).
>
> [Chang, C.S., Hodges, D.H., 2009b. Stability studies for curved beams.
> J. Mech. Mater. Struct. 4,
> 1257–1270.](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0040)
>
> [Chang, C.S., Hodges, D.H., Patil, M.J., 2008. Flight dynamics of
> highly flexible aircraft. J. Aircraft 45,
> 538–545](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0045).
>
> Dowell, E.H., Traybar, J.J., 1975a. An addendum to ams report no 1194
> entitled an experimental study of the nonlinear stiffness of a rotor
> blade undergoing flap, lag, and twist deformations. AMS Report No.
> 1257.
>
> Dowell, E.H., Traybar, J.J., 1975b. An experimental study of the
> nonlinear stiffness of a rotor blade undergoing flap, lag and twist
> deformations. AMS Report No. 1194.
>
> [Dutta, A., White, D., 1992. Large displacement formulation of a
> three-dimensional beam element with cross-sectional warping. Comput.
> Struct. 45,
> 9–24.](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0060)
>
> [Gams, M., Saje, M., Srpcˇicˇ, S., Planinc, I., 2007. Finite element
> dynamic analysis of geometrically exact planar beams. Comput. Struct.
> 85,
> 1409–1419](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0065).
>
> [Ghorashi, M., Nitzsche, F., 2009. Nonlinear dynamic response of an
> accelerating composite rotor blade using perturbations. J. Mech.
> Mater. Struct. 4,
> 693–718](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0070).
>
> [Gruttmann, F., Sauer, R., Wagner, W., 1998. A geometrical nonlinear
> eccentric 3dbeam element with arbitrary cross-sections. Comput.
> Methods Appl. Mech.
> Eng.](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0075)
>
> [160,
> 383–400](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0075).

[Hegemier, G., Nair, S., 1977. A nonlinear dynamical theory for
heterogeneous, anisotropic, elasticrods. AIAA J. 15,
8–15](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0080).

[Hodges, D.H., 1990. A mixed variational formulation based on exact
intrinsic equations for dynamics of moving beams. Int. J. Solids Struct.
26, 1253–1273](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0085).

[Hodges, D.H., 2003. Geometrically exact, intrinsic theory for dynamics
of curved and twisted anisotropic beams. AIAA J. 41,
1131–1137.](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0090)

[Hodges, D.H., 2006. Nonlinear Composite Beam Theory. AIAA, Reston,
VA](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0095).

[Ibrahimbegovic´, A., 1995. On finite element implementation of
geometrically nonlinear reissner’s beam theory: three-dimensional curved
beam elements. Comput. Methods Appl. Mech. Eng. 122,
11–26](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0100).

[Iura, M., Atluri, S.N., 1988. On a consistent theory, and variational
formulation of finitely stretched and rotated 3-d space-curved beams.
Comput. Mech. 4, 73–
88.](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0105)

[Jelenic´](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0110), G.,
Crisfield, M.A., 1999. Geometrically exact 3d beam theory[:
implementation of a strain-invariant finite element for statics and
dynamics. Comput. Methods Appl. Mech. Eng. 171,
141–171.](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0110)

[Jelenic´, G., Saje, M., 1995. A kinematically exact space finite strain
beam modelfinite element formulation by generalized virtual work
principle. Comput. Methods Appl. Mech. Eng. 120,
131–161](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0115).

[Kapania, R.K., Li, J., 2003. On a geometrically exact curved/twisted
beam theory under rigid cross-section assumption. Comput. Mech. 30,
428–443.](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0120)

[Khouli, F., Afagh, F.F., Langlois, R.G., 2009. Application of the first
order
generalizeda](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0125)
[method to the solution of an intrinsic geometrically exact model of
rotor blade systems. J. Comput. Nonlinear Dyn. 4,
011006.](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0125)

[Kondoh, K., Atluri, S.N., 1987. Large-deformation, elasto-plastic
analysis of frames under nonconservative loading, using explicitly
derived tangent stiffnesses based on assumed stresses. Comput. Mech. 2,
1–25.](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0130)

[MacNeal, R.H., Harder, R.L., 1985. A proposed standard set of problems
to test finite element accuracy. Finite Elem. Anal. Des. 1,
3–20.](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0135)

[Mäkinen, J., 2007. Total lagrangian reissner’s geometrically exact beam
element without singularities. Int. J. Numer. Methods Eng. 70,
1009–1048](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0140).

[Mason, J.C., Handscomb, D.C., 2003. Chebyshev Polynomials. CRC Press
LLC](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0145).

[Pai, P.F., 2011. Three kinematic representations for modeling of highly
flexible beams and their applications. Int. J. Solids Struct. 48,
2764–2777](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0150).

[Patil, M.J., Althoff, M., 2011. Energy-consistent, Galerkin approach
for the nonlinear dynamics of beams using intrinsic equations. J. Vib.
Control 17,
1748–1758.](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0155)

[Patil, M.J., Hodges, D.H., 2011. Variable-order finite elements for
nonlinear, fully intrinsic beam equations. J. Mech. Mater. Struct. 6,
479–493](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0160).

[Petrov, E., Géradin, M., 1998. Finite element theory for curved and
twisted beams based on exact solutions for three-dimensional solids.
Part 1: Beam concept and geometrically exact nonlinear formulation.
Comput. Methods Appl. Mech. Eng. 165,
43–92.](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0165)

[Reissner, E., 1973. On one-dimensional large-displacement finite-strain
beam theory. Stud. Appl. Math. 52,
87–95.](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0170)

[Romero, I., 2004. The interpolation of rotations and its application to
finite element models of geometrically exact rods. Comput. Mech. 34,
121–133](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0175).

[Schillinger, D., Evans, J.A., Reali, A., Scott, M.A., Hughes, T.J.,
2013. Isogeometric collocation: cost comparison with Galerkin methods
and extension to adaptive hierarchical NURBS discretizations. Comput.
Methods Appl. Mech. Eng. 267,
170–232](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0180).

[Shabana, A.A., 1996. Finite element incremental approach and exact
rigid body inertia. J. Mech. Des. 118,
171–178.](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0185)

[Shabana, A.A., Yakoub, R.Y., 2001. Three dimensional absolute nodal
coordinate formulation for beam elements: theory. J. Mech. Des. 123,
606–613.](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0190)

[Simo, J.C., 1985. A finite strain beam formulation. the
three-dimensional dynamic problem. part i. Comput. Methods Appl. Mech.
Eng. 49, 55–70.](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0195)

[Simo, J.C., Vu-Quoc, L., 1986. A three-dimensional finite-strain rod
model. Part II: Computational aspects. Comput. Methods Appl. Mech. Eng.
58, 79–116.](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0200)

[Simo, J.C., Vu-Quoc, L., 1991. A geometrically-exact rod model
incorporating shear and torsion-warping deformation. Int. J. Solids
Struct. 27,
371–393](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0205).

Sotoudeh, Z., Hodges, D.H., 2011. Modeling beams with various boundar[y
conditions using fully intrinsic equations. J. Appl. Mech. 78,
031010](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0210).

[Sotoudeh, Z., Hodges, D.H., Chang, C.S., 2010. Validation studies for
aeroelastic trim and stability of highly flexible aircraft. J. Aircraft
47, 1240–1247.](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0215)

[Su, W., Cesnik, C.E.S., 2011. Strain-based geometrically nonlinear beam
formulation for modeling very flexible aircraft. Int. J. Solids Struct.
48, 2349–2360](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0220).

[Wackerfuß, J., Gruttmann, F., 2009. A mixed hybrid finite beam element
with an interface to arbitrary three-dimensional material models.
Comput. Methods Appl. Mech. Eng. 198,
2053–2066](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0225).

Wackerfuß, J., Gruttmann, F., 2011. A nonlinear Hu–Washizu
variationa[l](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0230)
formulation and related finite-element implementation for spatial beam[s
with arbitrary moderate thick cross-sections. Comput. Methods Appl.
Mech. Eng. 200,
1671–1690.](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0230)

[Zupan, D., Saje, M., 2003. Finite-element formulation of geometrically
exact threedimensional beam theories based on interpolation of strain
measures.
Comput.](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0235)

> [Methods Appl. Mech. Eng. 192,
> 5209–5248.](http://refhub.elsevier.com/S0020-7683(14)00395-3/h0235)
