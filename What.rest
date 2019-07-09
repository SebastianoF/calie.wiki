**What** is a static documentation explaining the concepts behind the
code.

Every possible state of a system, the *phase space*, provides a formal
definition of the domain and image of a set of bijective functions
transitioning the system from one state to another. The nature of the
transition functions imposes also a constraints on the possible
transitions of the phase space.

If the phase space is the position of a fluid in a rectangular region on
the 3d space, then the transition functions modelling the position of
the particles can be given by group of diffeomorphisms (or
volumorphisms, for volume preserving diffeomorphisms).

The nature of a diffeomorphisms can be better explored with a dual
structure, its tangent vector field. The relationship between a
diffeomorphism and its vector field is defined by an Ordinary
Differential Equation:

![img](http://latex.codecogs.com/svg.latex?\frac{\text{d}\varphi^t(x)}{\text{d}t}\bigg\rvert_{t=\tau} =
\mathbf{v}(\varphi^{\tau}(x))) 


![img](https://latex.codecogs.com/gif.latex?%5Cmathcal%7BW%7D%28A%2Cf%29%20%3D%20%28T%2C%5Cbar%7Bf%7D%29)

Where ![img](http://latex.codecogs.com/svg.latex?\varphi^t(x)) is the flow of diffeomorphisms of a particle at the
position x (the place where the particle has to be found after t
seconds), ![img](http://latex.codecogs.com/svg.latex?mathbf{v}) is the tangent vector field, and markdown does not support LaTeX.

Thanks to Cauchy (or Picard-Lindeloff) theorem, ensuring the existence
and uniqueness of a solution of the above equation, there is a bijective
correspondence between a diffeomorphism and its tangent vector field.

In the code:

- A **vector field** (VF) is here defined as a 5-dimensional numpy
  array (x, y, z, t, d) providing a discrete representation of a
  mapping from R^d x \[0,T\] -\> R^d, sampled on a regular grid
  (omega). If t=0 then the vector field is stationary (SVF) otherwise
  is time varying (TVVF).
- A VF can have specific meaning according to how it is employed. The
  implementation reflects the generalisability of the mathematical
  concept. In the code a VF is implemented as a **numpy array**
  passing a sanity test that checks its dimension.
- A vector field represents an **tangent vector field** (or SVF)
  *properly*, and its **integral curves** (or Flow) *improperly*. In
  this second case in fact provides only the staring and ending point
  of the flow, regardless its integral curve or path.
- Any VF can be expressed in two coordinate system:
    - **Eulerian** coordinates (whose identity has the coordinates of
      the pixel at each pixel)
    - **Lagrangian** coordinates (whose identity is represented by a
      matrix everywhere zero)
- The **deformation** (vector field in Eulerian coordinates and/or
  Flow) and **displacement** (vector field in Lagrangian coordinates
  and/or svf) nomenclatures from medical imaging are **NOT** employed
  here. This helps keeping the proposed naming convention closer to
  the original hydrodynamics papers.
- In the code, SVF and Flows are always represented in Lagrangian
  coordinates, to reduce numerical errors.
- VF can be **composed** within each others:
    - An SVF can be compose