# Coding conventions

The **ExaDG** project uses a set of coding conventions. This page describes the main conventions we want to adhere to when contributing to **ExaDG**:

### Naming conventions:

* Names of classes, structs, namespaces follow the convention: `TimeIntegrator`, `ConvectiveOperator`, `SolverGMRES`, etc.
* Names of variables and functions follow the convention: `time_step_size`, `evaluate_convective_term()`, `solve()`, etc.
* Names of global variables defined outside a function or class, macros: `DEAL_II_WITH_MPI`, `MY_GLOBAL_VARIABLE`, etc.

### Software design and object-oriented design principles:

* The [SOLID](https://en.wikipedia.org/wiki/SOLID) principles serve as guiding principles of the **ExaDG** project, see also the [DRY](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself) principle
* We want to follow the principles of [agile software development](https://en.wikipedia.org/wiki/Agile_software_development)

### Code formatting:

* We use **clang-format** to get a uniform coding style. Make sure to run clang-format for all files that have changed or added before comitting. Just run the following script in the exadg-directory
```bash
./contrib/utilities/indent-all 
```
The script will try to use a pre-installed version of `clang-format`. Be sure it has version 11.1.0. If you don't have `clang-format` or you have a different version installed, you can simply run `./contrib/utilities/download_clang_format`. This step downloads the right version of `clang-format` into a temporal folder within `exadg`, which is per default checked by `./contrib/utilities/indent-all`.
* In case of `if`-clauses or `for`-loops with just a single command, use brackets ``{}`` whenever this command lasts over more than one line in order to ease reading the code. 
* Write `and`, `or`, `not` for all logical operations. Do not use `&&`, `||`, `!`.
* `const` is a trailing keyword, i.e., write `double const value;`. This is just consistent since `double const * ptr;`, `double * const ptr;`, and `double const * const ptr;` have a different meaning.

### Namespaces and external libraries:

To highlight dependencies on external libraries in the code, we do not write `using namespace third_party_library;` for namespaces not belonging to **ExaDG**

<del>``` using namespace std;```</del>

<del>``` using namespace dealii;```</del>