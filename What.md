What is this all about:

+ A vector field (vf) is here defined as a 5-dimensional numpy array (x, y, z, t, d) providing a discrete representation 
of a mapping from R^d x [0,T] -> R^d, sampled on a regular grid (omega). If t=0 then the vector field is stationary (SVF) otherwise is time varying (TVVF).  

+ A vf, can have specific meaning according to how it is employed. The implementation reflects the generalisability of the mathematical concept: a vf is implemented as a numpy array passing a sanity test that checks its dimension.

+ A vector field represents an SVF properly, and a Flow improperly. In this second case in fact provides only the staring and ending point of the flow, regardless its integral curve or path.
Each can be expressed in two coordinate system:
   + Eulerian coordinates (whose identity has the coordinates of the pixel at each pixel)
   + Lagrangian coordinates (whose identity is represented by a matrix everywhere zero)

+ The **deformation** (vector field in Eulerian coordinates and/or Flow) and **displacement** (vector field in Lagrangian coordinates and/or svf) nomenclatures from medical imaging are NOT employed here. 
+ The proposed naming convention is closer to original hydrodynamics papers.
+ An SVF can be composed with a flow, and this is the second member of the stationary ODE.
+ A flow can be composed with an image (or scalar field) and the result is the warped image.
+ In the code, SVF and Flows are always represented in Lagrangian coordinates, to reduce numerical errors. 
+ A conversion to Eulerian system is applied only when there is the need of applying a composition.
