+ A vector field (vf) is here defined as a 5-dimensional numpy array (x, y, z, t, d) providing a discrete representation 
of a mapping from R^d x [0,T] -> R^d, sampled on a regular grid (omega). If t=0 then the vector field is stationary (svf) otherwise is time varying (tvvf).  

+ A vf, can have specific meaning according to how it is employed. The implementation reflects the generalisability of the mathematical concept: a vf is implemented as a numpy array passing a sanity test that checks its dimension.

+ This tool offers a range of functions to manipulate vector fields.