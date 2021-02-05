# Debugging with gdb

To build the debug-version of the code, run the following commands

```bash
cd $WORKING_DIRECTORY/exadg/build/
make debug
make -j<N>
```
Debug code with [**gdb**](https://www.gnu.org/software/gdb/) (by the example of the incompressible Navier-Stokes solver)
```bash
cd solvers/incompressible_navier_stokes/
gdb --args ./solver path_to_application/input.json
```

See also the [gdb-wiki](http://sourceware.org/gdb/wiki/) for further information. For help, use

```bash
gdb --help
```

Reactivate release-version after debugging via

```bash
cd $WORKING_DIRECTORY/exadg/build/
make release
make -j<N>
```