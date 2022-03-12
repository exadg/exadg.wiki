## Running simulations in **ExaDG**

Simulations are run as follows
```bash
mpirun -np <N> <EXE> <INPUT_FILE>
```
To give a concrete example, we select the incompressible Navier-Stokes module in the *applications/incompressible_navier_stokes/* directory and one of the flow examples located in this directory, where you can set and modify the parameters of the considered flow problem.

```bash
mpirun -np <N> build/applications/incompressible_navier_stokes/my_app/solver applications/incompressible_navier_stokes/my_app/input.json
```