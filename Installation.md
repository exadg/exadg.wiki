# Installation

This page provides detailed descriptions on how to install **ExaDG** as well as the **third party libraries** this project depends on. Configuration scripts are provided by the **ExaDG** project, so that you only need to adjust directory settings and switch off/on different modules according to your needs.

## Prerequisites

### git
See the documentation/support of your linux distribution how to install **git**.

### cmake (minimum cmake version required by ExaDG and deal.II is currently 3.1.0)

Install manually if your current **cmake** version is older, e.g.
```bash
wget https://github.com/Kitware/CMake/releases/download/v3.19.3/cmake-3.19.3-Linux-x86_64.sh -O cmake.sh
sudo sh cmake.sh --prefix=/usr/local/ --exclude-subdir
```

### gcc (minimum gcc version required by ExaDG is version 9)
See the documentation/support of your linux distribution how to install **gcc**.

### MPI
See the documentation/support of your linux distribution how to install **mpi** (e.g. ```sudo apt install mpich``` on Ubuntu).
### numdiff
To run tests in **ExaDG**, the software **numdiff** is required. See the documentation/support of your linux distribution how to install **numdiff**.

### Python
You might need to install **python** in order to install **PETSc**. Since **PETSc** is optional, installation of **python** is optional as well, and **python** might already be pre-installed on your system. See the documentation/support of your linux distribution how to install **phyton** (e.g. ```sudo apt install python``` on Ubuntu).

### BLAS, LAPACK, BOOST
You might need to install these packages in order to install **Trilinos**. Since **Trilinos** is optional, installation of these packages is optional as well, and they might already be pre-installed on your system. See the documentation/support of your linux distribution how to install them (e.g. ```sudo apt-get install libblas-dev liblapack-dev libboost-all-dev``` on Ubuntu).

### clang-format
We use the tool **clang-format** to achieve a uniform formatting of the repository's source files. The current version to be used is clang-format-6.0, see also issue https://github.com/exadg/exadg/issues/173.

## ExaDG code

### Working directory

Navigate to your working directory

```bash
cd /working_directory/
```

Add the following variable to your environment (in case you want to make the setting permanent, insert the following line into your *~/.bashrc*-file)
```bash
export WORKING_DIRECTORY=/working_directory
```

### Forking and cloning ExaDG

Generate ssh-key via
```bash
cd ~/.ssh
ssh-keygen
# enter name of ssh-key, e.g., github
# copy public <ssh-key>.pub to GitHub > Settings > SSH and GPG keys 

# make sure that ssh-agent is running
eval "$(ssh-agent)"
# add key to the ssh-agent
ssh-add <ssh-key>
```

Fork from the **ExaDG** project *git@github.com:exadg/exadg.git*, which has to be done on the *https://github.com* website. Then clone the project 

```bash
git clone git@github.com:github_username/exadg.git
cd exadg/
```

For ease of use, it makes sense to add a remote (see also [here](https://docs.github.com/en/github/using-git/adding-a-remote) for details)

```bash
git remote -v
git remote add exadg git@github.com:exadg/exadg.git
```

### Interlude: installing third party libraries

Before finalizing the installation of **ExaDG**, you first need to install third party libraries as described [below](https://github.com/exadg/exadg/wiki/Installation#third-party-libraries).

### Building ExaDG code

Create a *build* directory
```bash
cd $WORKING_DIRECTORY/exadg/
mkdir build
cd build/
```

Copy the script *config_exadg.sh* from the *exadg/scripts/* directory to the *exadg/build/* directory,

```bash
cp $WORKING_DIRECTORY/exadg/scripts/config_exadg.sh .
```

Adjust the *config_exadg.sh* script, e.g., deactivate **fftw** (required for the evaluation of the kinetic energy spectrum) if not needed via

```bash
...
-D USE_FFTW=OFF \
...
```

Next, run the config-script 
```bash
bash ./config_exadg.sh
```

and build the code

```bash
make release
make -j<N>
```

### Running simulations in **ExaDG**

Simulations are run as follows
```bash
mpirun -np <N> <EXE> <INPUT_FILE>
```
To give a concrete example, we select the incompressible Navier-Stokes module in the *applications/incompressible_navier_stokes/* directory and one of the flow examples located in this directory, where you can set and modify the parameters of the considered flow problem.

```bash
mpirun -np <N> build/applications/incompressible_navier_stokes/my_app/solver applications/incompressible_navier_stokes/my_app/input.json
```

## Third party libraries

**ExaDG** makes use of third party libraries. Many of these libraries are not mandatory and are required only for certain special functionalities within **ExaDG**. The minimal requirement is to install **deal.II**, which itself requires **p4est**.

To keep your working directory clean, it makes sense to use a separate folder for all third party libraries. Here, this directory is called *sw* (software)

```bash
cd $WORKING_DIRECTORY
mkdir sw
cd sw/
```

### fftw (optional)

Installation of the **fftw** library (Fast Fourier transformation) is required for the evaluation of kinetic energy spectra. Its use is optional in **ExaDG**.

Download **fftw** from the website *http://www.fftw.org/download.html* and copy to directory *sw*

```bash
wget http://fftw.org/fftw-3.3.7.tar.gz
tar -xf fftw-3.3.7.tar.gz
cd fftw-3.3.7
./configure --enable-mpi --enable-shared --enable-static --prefix=$WORKING_DIRECTORY/sw/fftw-3.3.7-install
make
make install
```
Note: During configuration, vectorization (AVX) can be enabled, e.g. by `--enable-avx512`.

### Metis (optional)

The graph partitioning library **metis** is required for some functionalities in the **ExaDG** code. Installing this package is optional and the default setting is to not install **metis**.

Download **metis** and run the following commands

```bash
git clone https://github.com/scibuilder/metis.git
cd metis
cmake .
make
```

### Likwid (optional)

Likwid is used for performance measurements. Installation of likwid is optional for **ExaDG**

Download likwid release 4.3.3 from github to folder *sw*

```bash
wget https://github.com/RRZE-HPC/likwid/archive/likwid-4.3.3.tar.gz
```

Unzip the file with tar

```bash
tar -xf likwid-4.3.3.tar.gz
```

Change into the likwid directory

```bash
cd likwid-likwid-4.3.3
```

Open the likwid config file

```bash
vi config.mk
```

Select the install directory, for example

```bash
PREFIX = $(WORKING_DIRECTORY)/sw/likwid-install
```

Build likwid and install it into the selected folder (*sudo* required to install the access daemon with proper
permissions)

```bash
make
sudo make install
```
The following steps are required to install **likwid**, see also [github - likwid download-build-and-install](https://github.com/RRZE-HPC/likwid#download-build-and-install):

```bash
VERSION=stable
wget http://ftp.fau.de/pub/likwid/likwid-$VERSION.tar.gz
tar -xaf likwid-$VERSION.tar.gz
cd likwid-*
vi config.mk # configure build, e.g. change installation prefix and architecture flags
make
sudo make install # sudo required to install the access daemon with proper permissions
```

### PETSc (optional)

```bash
wget https://ftp.mcs.anl.gov/pub/petsc/release-snapshots/petsc-lite-3.14.5.tar.gz
wget https://github.com/hypre-space/hypre/archive/refs/tags/v2.20.0.tar.gz -O hypre-v2.20.0.tar.gz 
tar xf petsc-lite-3.14.5.tar.gz
cd petsc-3.14.5/
```
Copy the script *config_petsc.sh* from the directory *exadg/scripts/* to the current directory, e.g.,
```bash
cp $WORKING_DIRECTORY/exadg/scripts/config_petsc.sh .
```

It might be necessary to add `--with-blas-lapack-lib=[COMMA_SEPARATED_BLAS_LIBRARIES]` (or the option `--download-fblaslapack=1` to have it automatically downloaded and installed) and make the `--with-64-bit-indices` setting consistent with 64 bit integers in **deal.II**. Next, run the configuration script
```bash
bash config_petsc.sh
```
Finally, build PETSc as described in the output produced by the configuration script.

### Trilinos (optional)

**Trilinos** (or more specifically its algebraic multigrid solver) is currently used within the **ExaDG** project as multigrid coarse grid solver. Installing this package is optional and the default setting is to not install **trilinos**.

Download **trilinos** and run the following commands

```bash
wget https://github.com/trilinos/Trilinos/archive/trilinos-release-12-12-1.tar.gz
tar xf trilinos-release-12-12-1.tar.gz 
cd Trilinos-trilinos-release-12-12-1/

mkdir build
cd build/
```
Copy the script *config_trilinos.sh* from the directory *exadg/scripts/* to the current directory, e.g.,

```bash
cp $WORKING_DIRECTORY/exadg/scripts/config_trilinos.sh .
```

Next, adapt the installation directory as well as MPIDIR in the *config_trilinos.sh* script. 

Hint: To find out the MPI directory on compute clusters (loaded via ``module load <mpi>``), use the command ``module show <mpi>``. On your linux workstation, use e.g. `whereis mpich`(if using `mpich`).

Then, run the script

```bash
bash ./config_trilinos.sh
```

Finally, build the code

```bash
make -j<N>
make install
```

### deal.II (mandatory)

The **ExaDG** project uses the **deal.II** library (https://www.dealii.org/), which is an open source finite element library written in C++.

Clone the **deal.II** code (current master branch of **deal.II**'s github project)

```bash
git clone https://github.com/dealii/dealii.git
```

***

Alternatively, if you want to work with a release version of deal (here dealii-9.3.3), use
```bash
wget https://github.com/dealii/dealii/releases/download/v9.3.3/dealii-9.3.3.tar.gz
tar -xf dealii-9.3.3.tar.gz
```
Note that you have to adjust paths in configuration files from _dealii_ to _dealii-9.3.3_ in this case.

***

Download **p4est**

```bash
wget http://p4est.github.io/release/p4est-2.0.tar.gz
```
and run the command

```bash
dealii/doc/external-libs/p4est-setup.sh p4est-2.0.tar.gz `pwd`
```
Create a *dealii-build* directory

```bash
mkdir dealii-build
cd dealii-build/
```
Copy the script *config_dealii.sh* from the directory *exadg/scripts/* to the current directory, e.g.,

```bash
cp $WORKING_DIRECTORY/exadg/scripts/config_dealii.sh .
```

Next, adapt the directory settings at the top of the script and switch on **trilinos** and **metis** if desired

```bash
...
-D DEAL_II_WITH_TRILINOS:BOOL="ON" \
-D DEAL_II_WITH_METIS:BOOL="ON" \
...
```
and adjust the directory if necessary.

Run the config-script

```bash
bash ./config_dealii.sh
```

Finally, build the **deal.II** code

```bash
make -j<N>
```
To finalize the installation of **ExaDG**, continue [above](https://github.com/exadg/exadg/wiki/Installation#building-exadg-code).