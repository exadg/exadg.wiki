# Publications

This page provides a list of publications containing the main building blocks of **ExaDG**. When using **ExaDG** in your own publication, please consider citation of the relevant building blocks.

## ExaDG software project

Please consider citation of the following paper for acknowledging this software project as a whole:
```
@InProceedings{ExaDG2020,
title     = {{ExaDG}: High-Order Discontinuous {G}alerkin for the Exa-Scale},
author    = {Arndt, Daniel and Fehn, Niklas and Kanschat, Guido and Kormann, Katharina 
             and Kronbichler, Martin and Munch, Peter and Wall, Wolfgang A. and Witte, Julius},
editor    = {Bungartz, Hans-Joachim and Reiz, Severin and Uekermann, Benjamin 
             and Neumann, Philipp and Nagel, Wolfgang E.},
booktitle = {Software for Exascale Computing - SPPEXA 2016-2019},
year      = {2020},
publisher = {Springer International Publishing},
address   = {Cham},
pages     = {189--224}
}
```

Please consider the following publications for citation in order to refer to certain aspects/modules of **ExaDG**:

## incompressible Navier-Stokes solver

* stability of projection methods, inf-sup stability, laminar flows
```
@article{Fehn2017stability,
title   = {On the stability of projection methods for the incompressible {N}avier--{S}tokes 
           equations based on high-order discontinuous {G}alerkin discretizations},
author  = {Fehn, Niklas and Wall, Wolfgang A. and Kronbichler, Martin},
journal = {Journal of Computational Physics},
volume  = {351},
pages   = {392--421},
year    = {2017},
doi     = {10.1016/j.jcp.2017.09.031}
}
```

* robust DG discretization for under-resolved turbulent flows, implicit LES
```
@article{Fehn2018robust,
title   = {Robust and efficient discontinuous {G}alerkin methods for 
           under-resolved turbulent incompressible flows},
author  = {Fehn, Niklas and Wall, Wolfgang A. and Kronbichler, Martin},
journal = {Journal of Computational Physics},
volume  = {372},
year    = {2018},
pages   = {667--693},
doi     = {10.1016/j.jcp.2018.06.037}
}
```

* L2 versus Hdiv-conforming discretizations, implicit LES
```
@article{Fehn2019Hdiv,
title   = {High-order {DG} solvers for under-resolved turbulent incompressible flows: 
           {A} comparison of ${L}^{2}$ and ${H}$(div) methods},
author  = {Fehn, Niklas and Kronbichler, Martin and Lehrenfeld, Christoph 
           and Lube, Gert and Schroeder, Philipp W.},
journal = {Int. J. Numer. Meth. Fluids},
volume  = {91},
number  = {11},
pages   = {533-556},
doi     = {10.1002/fld.4763},
year    = {2019}
}
```

* incompressible Euler flows, anomalous energy dissipation and turbulence theory
```
@article{Fehn2022anomalous, 
title     = {Numerical evidence of anomalous energy dissipation in incompressible {E}uler flows: 
             towards grid-converged results for the inviscid {T}aylor--{G}reen problem}, 
author    = {Fehn, Niklas and Kronbichler, Martin and Munch, Peter and Wall, Wolfgang A.}, 
journal   = {Journal of Fluid Mechanics}, 
publisher = {Cambridge University Press}, 
volume    = {932}, 
DOI       = {10.1017/jfm.2021.1003}, 
year      = {2022}, 
pages     = {A40}
}
```

* computational efficiency and node-level performance
```
@article{Fehn2018efficiency,
title   = {Efficiency of high-performance discontinuous {G}alerkin spectral 
           element methods for under-resolved turbulent incompressible flows},
author  = {Fehn, Niklas and Wall, Wolfgang A. and Kronbichler, Martin},
journal = {Int. J. Numer. Meth. Fluids},
volume  = {88},
number  = {1},
pages   = {32--54},
year    = 2018,
doi     = {10.1002/fld.4511}
}
```

* computational efficiency and parallel scalability
```
@inproceedings{Kronbichler2021sc,
author    = {Kronbichler, Martin and Fehn, Niklas and Munch, Peter and Bergbauer, Maximilian and 
             Wichmann, Karl-Robert and Geitner, Carolin and Allalen, Momme and Schulz, Martin and 
             Wall, Wolfgang A.},
title     = {A Next-Generation Discontinuous {G}alerkin Fluid Dynamics Solver 
             with Application to High-Resolution Lung Airflow Simulations},
year      = {2021},
isbn      = {9781450384421},
publisher = {Association for Computing Machinery},
address   = {New York, NY, USA},
url       = {https://doi.org/10.1145/3458817.3476171},
doi       = {10.1145/3458817.3476171},
booktitle = {Proceedings of the International Conference for High Performance Computing, Networking, 
             Storage and Analysis},
articleno = {21},
numpages  = {15},
location  = {St. Louis, Missouri},
series    = {SC '21}
}
```

and

```
@article{Krank2017,
title   = {A high-order semi-explicit discontinuous {G}alerkin solver for 3{D} incompressible 
           flow with application to {DNS} and {LES} of turbulent channel flow},
author  = {Krank, Benjamin and Fehn, Niklas and Wall, Wolfgang A. and Kronbichler, Martin},
journal = {Journal of Computational Physics},
year    = {2017},
volume  = {348},
pages   = {634--659},
doi     = {10.1016/j.jcp.2017.07.039}
}
```

* Arbitrary Lagrangian-Eulerian (ALE) techniques
```
@article{Fehn2021ale,
title   = {High-order arbitrary {L}agrangian--{E}ulerian discontinuous {G}alerkin methods 
           for the incompressible {N}avier--{S}tokes equations},
author  = {Niklas Fehn and Johannes Heinz and Wolfgang A. Wall and Martin Kronbichler},
journal = {Journal of Computational Physics},
volume  = {430},
pages   = {110040},
year    = {2021},
issn    = {0021-9991},
doi     = {10.1016/j.jcp.2020.110040}
}
```

* comprehensive overview of incompressible Navier-Stokes module
```
@phdthesis{Fehn2021phd,
title  = {Robust and Efficient Discontinuous {G}alerkin Methods for Incompressible Flows},
author = {Fehn, Niklas},
year   = {2021},
school = {Technische Universit{\"a}t M{\"u}nchen},
url    = {https://mediatum.ub.tum.de/1601025}
}
```

## compressible Navier-Stokes solver with explicit time stepping (Runge-Kutta methods)

* DG method for compressible flows, explicit Runge-Kutta methods
```
@article{Fehn2019compressible,
author  = {Fehn, Niklas and Wall, Wolfgang A. and Kronbichler, Martin},
title   = {A matrix-free high-order discontinuous {G}alerkin compressible 
           {N}avier--{S}tokes solver: {A} performance comparison of compressible 
           and incompressible formulations for turbulent incompressible flows},
journal = {Int. J. Numer. Meth. Fluids},
volume  = {89},
number  = {3},
pages   = {71-102},
doi     = {10.1002/fld.4683},
year    = {2019}
}
```

## Hybrid multigrid methods

```
@article{Fehn2020hybrid,
title   = {Hybrid multigrid methods for high-order discontinuous {G}alerkin discretizations},
author  = {Niklas Fehn and Peter Munch and Wolfgang A. Wall and Martin Kronbichler},
journal = {Journal of Computational Physics},
volume  = {415},
pages   = {109538},
year    = {2020},
issn    = {0021-9991},
doi     = {10.1016/j.jcp.2020.109538}
}
```

## Matrix-free implementation

```
@article{Kronbichler2019fast,
title     = {Fast matrix-free evaluation of discontinuous {G}alerkin finite element operators},
author    = {Kronbichler, Martin and Kormann, Katharina},
journal   = {ACM Transactions on Mathematical Software (TOMS)},
volume    = {45},
number    = {3},
pages     = {1--40},
year      = {2019},
publisher = {ACM New York, NY, USA},
doi       = {10.1145/3325864}
}
```

## deal.II

```
@article{dealII2020,
title   = {The deal.{II} finite element library: {D}esign, features, and insights},
author  = {Daniel Arndt and Wolfgang Bangerth and Denis Davydov 
           and Timo Heister and Luca Heltai and Martin Kronbichler and Matthias Maier 
           and Jean-Paul Pelteret and Bruno Turcksin and David Wells},
journal = {Computers {\&} Mathematics with Applications},
doi     = {10.1016/j.camwa.2020.02.022},
year    = {2021},
volume  = {81},
pages   = {407-422}
}
```

