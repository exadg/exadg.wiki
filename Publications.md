# Publications

## ExaDG software project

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

**ExaDG** is an interdisciplinary effort with contributions from various fields. Please consider the following publications for citation in order to refer to certain aspects of **ExaDG**:

## incompressible Navier-Stokes solver

* first publication on high-order matrix-free DG solver, parallel scalability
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
@article{Fehn2020anomalous,
title={Numerical evidence of anomalous energy dissipation in incompressible {E}uler flows: 
       {T}owards grid-converged results for the inviscid {T}aylor--{G}reen problem},
author={Fehn, Niklas and Kronbichler, Martin and Munch, Peter and Wall, Wolfgang A},
journal={arXiv preprint arXiv:2007.01656},
year={2020}
}
```

* computational efficiency and node-level performance
```
@article{Fehn2018efficiency,
Author  = {Fehn, Niklas and Wall, Wolfgang A. and Kronbichler, Martin},
Title   = {Efficiency of high-performance discontinuous {G}alerkin spectral 
           element methods for under-resolved turbulent incompressible flows},
Journal = {Int. J. Numer. Meth. Fluids},
volume  = {88},
number  = {1},
pages   = {32--54},
year    = 2018,
doi     = {10.1002/fld.4511}
}
```

## compressible Navier-Stokes solver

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

## Arbitrary Lagrangian-Eulerian (ALE) techniques

```
@article{Fehn2020ALE,
title   = {High-order arbitrary {L}agrangian--{E}ulerian discontinuous {G}alerkin methods 
           for the incompressible {N}avier--{S}tokes equations},
author  = {Fehn, Niklas and Heinz, Johannes and Wall, Wolfgang A and Kronbichler, Martin},
journal = {arXiv preprint arXiv:2003.07166},
year    = {2020}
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
year    = {2020},
volume  = {in press},
pages   = {n/a}
}
```

