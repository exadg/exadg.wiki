
This page provides detailed descriptions on how to install **ExaDG** as well as the **third party libraries** this project depends on. Configuration scripts are provided by the **ExaDG** project, so that you only need to adjust directory settings and switch off/on different modules according to your needs.

Most **ExaDG** developers use a native Linux system based on Debian, RedHat, etc. If you want to use other operating systems, please have a look at the support provided by the **deal.II** community and its [wiki](https://github.com/dealii/dealii/wiki).

## Prerequisites - basic functionality

Most of the software described here might be already installed on your system. Hence, you only need to install the software listed in the section "Prerequisites - basic functionality" if you encounter problems during the installation process.

### git
See the documentation/support of your linux distribution how to install **git** (e.g. ```sudo apt-get install git``` on Ubuntu).

### cmake (minimum cmake version required by ExaDG and deal.II is currently 3.1.0)

Install manually if your current **cmake** version is older, e.g.
```bash
wget https://github.com/Kitware/CMake/releases/download/v3.19.3/cmake-3.19.3-Linux-x86_64.sh -O cmake.sh
sudo sh cmake.sh --prefix=/usr/local/ --exclude-subdir
```

### gcc (minimum gcc version required by ExaDG is version 9)
See the documentation/support of your linux distribution how to install **gcc** (e.g. ```sudo apt-get install gcc``` and ```sudo apt-get install g++``` on Ubuntu).

### numdiff
To run tests in **ExaDG**, the software **numdiff** is required. See the documentation/support of your linux distribution how to install **numdiff** (e.g. ```sudo apt-get -y install numdiff```on Ubuntu).

### Python
You might need to install **python** in order to install **PETSc**. Since **PETSc** is optional, installation of **python** is optional as well, and **python** might already be pre-installed on your system. See the documentation/support of your linux distribution how to install **phyton** (e.g. ```sudo apt install python``` on Ubuntu).

### BLAS, LAPACK, BOOST
You might need to install these packages in order to install **Trilinos**/**PETSc**. Since these libraries are optional, installation of these packages is optional as well, and they might already be pre-installed on your system. See the documentation/support of your linux distribution how to install them (e.g. ```sudo apt-get install libblas-dev liblapack-dev libboost-all-dev``` on Ubuntu).

### Doxygen 
See the documentation/support of your linux distribution how to install Doxygen (e.g. `sudo apt-get install doxygen` for Ubuntu).

## Working directory

Navigate to your working directory

```bash
cd /working_directory/
```

Add the following variable to your environment (in case you want to make the setting permanent, insert the following line into your *~/.bashrc*-file)
```bash
export WORKING_DIRECTORY=/working_directory
```
Most configuration scripts provided by **ExaDG** make use of `WORKING_DIRECTORY` for ease of use. It is further assumed that you install all libraries (ExaDG, deal.II, and other TPLs) in the same working directory. In case you want to introduce additional directories (e.g. a separate directory for all TPLs), please make sure to adjust paths in configuration scripts according to your structure of directories.

## Downloading ExaDG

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
In case git asks you for your name or email address and you would like to know more about this, see [here](https://github.com/exadg/exadg/wiki/Working-with-git#git-ask-me-for-my-name-and-email-address).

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

Before finalizing the installation of **ExaDG**, you may first want to install (optional) third party libraries as described in detail in the following.


## deal.II

The **ExaDG** project uses  **deal.II** (**D**ifferential **E**quations **A**nalysis **L**ibrary, https://www.dealii.org/), which is an open source finite element library written in C++.

**deal.II** itself makes use of several third party libraries. Many of these libraries are not mandatory and are required only for certain special functionalities within **ExaDG**. The minimal requirement is to install **deal.II**, which itself requires **p4est**.

For mesh partitioning, **metis** can be used in **ExaDG**. In terms of linear solvers and multigrid methods, **ExaDG** mainly uses geometric multigrid methods implemented in **deal.II**. However, complex application might benefit from the use of algebraic multigrid methods applied as coarse-grid solvers within the geometric multigrid algorithm. For this purpose, either **BoomerAMG** (via **PETSc** as optional TPL of **deal.II**) or **ML** (via **Trilinos** as optional TPL of **deal.II**) can be used.

### Metis (optional)

The graph partitioning library **metis** is required for some functionalities in **ExaDG**. Installing this package is optional and the default setting is to not install **metis**.

To install **metis**, run the following commands

```bash
cd $WORKING_DIRECTORY
git clone https://github.com/scibuilder/metis.git
cd metis
cmake .
make
```

### PETSc (optional)

```bash
cd $WORKING_DIRECTORY
mkdir petsc
cd petsc
wget https://ftp.mcs.anl.gov/pub/petsc/release-snapshots/petsc-lite-3.14.5.tar.gz
wget https://github.com/hypre-space/hypre/archive/refs/tags/v2.20.0.tar.gz -O hypre-v2.20.0.tar.gz 
tar -xf petsc-lite-3.14.5.tar.gz
cd petsc-3.14.5/
```
Copy the script *config_petsc.sh* from the directory *exadg/scripts/* to the current directory, e.g.,
```bash
cp $WORKING_DIRECTORY/exadg/scripts/config_petsc.sh .
```

It might be necessary to add `--with-blas-lapack-lib=[COMMA_SEPARATED_BLAS_LIBRARIES]` (or the option `--download-fblaslapack=1` to have it automatically downloaded and installed) and make the `--with-64-bit-indices` setting consistent with 64 bit integers in **deal.II** (`--with-64-bit-indices=1` and `-D DEAL_II_WITH_64BIT_INDICES="ON"`). Next, run the configuration script
```bash
bash config_petsc.sh
```
The output produced by the configuration script explains exactly how to build **PETSc**. Note that the output also lists the variable `PETSC_ARCH` (you might need to insert its value into the *config_dealii.sh* script for the installation of **deal.II** if this variable differs from *arch-linux-c-opt*).

### Trilinos (optional)

**Trilinos** (or more specifically its algebraic multigrid solver) is currently used within the **ExaDG** project as multigrid coarse grid solver. Installing this package is optional and the default setting is to not install **trilinos**.

Download **trilinos** and run the following commands

```bash
cd $WORKING_DIRECTORY
mkdir trilinos
cd trilinos
wget https://github.com/trilinos/Trilinos/archive/trilinos-release-16-1-0.tar.gz
tar -xf trilinos-release-16-1-0.tar.gz 
cd Trilinos-trilinos-release-16-1-0/

mkdir build
cd build/
```
Copy the script *config_trilinos.sh* from the directory *exadg/scripts/* to the current directory, e.g.,

```bash
cp $WORKING_DIRECTORY/exadg/scripts/config_trilinos.sh .
```

Next, adapt the installation directory as well as `MPIDIR` in the *config_trilinos.sh* script. 

Hint: To find out the MPI directory on compute clusters (loaded via ``module load <mpi>``), use the command ``module show <mpi>``. On your linux workstation, use e.g. `whereis mpicc` (e.g. resulting in `MPIDIR=/usr`).

The option `Trilinos_ENABLE_SEACASExodus:BOOL=ON` allows us to read Exodus meshes. To activate this, you also need to set `TPL_ENABLE_Netcdf:BOOL=ON`.

Run the configure script and build the **trilinos** code

```bash
bash ./config_trilinos.sh
make -j<N>
make install
```

### HDF5 (optional)
**HDF5** is an optional dependency used for some postprocessing routines in **ExaDG**. See the documentation/support of your linux distribution how to install **HDF5** (e.g. ```sudo apt install libhdf5-dev``` on Ubuntu). 

If you want to install HDF5 from sources, go to your working directory and create a directory called ``hdf5``
```bash
cd $WORKING_DIRECTORY
mkdir hdf5
cd hdf5/
```
Then, download **HDF5**
```bash
wget https://github.com/HDFGroup/hdf5/archive/refs/tags/hdf5-1_12_2.tar.gz
tar -xzf  hdf5-1_12_2.tar.gz
cd hdf5-hdf5-1_12_2/
```
Next, copy the configure script to the current directory and run
```bash
cp $WORKING_DIRECTORY/exadg/scripts/config_hdf5.sh .
bash ./config_hdf5.sh
make -j<N>
make check
make install
make install check
```


### deal.II (mandatory)

Clone the **deal.II** code (current master branch of **deal.II**'s github project)

```bash
git clone https://github.com/dealii/dealii.git
```
or if you have your own fork of **deal.II**
```bash
git clone git@github.com:github_username/dealii.git
```

***

Alternatively, if you want to work with a release version of deal (here dealii-9.3.3), use
```bash
wget https://github.com/dealii/dealii/releases/download/v9.3.3/dealii-9.3.3.tar.gz
tar -xf dealii-9.3.3.tar.gz
```
Note that you have to adjust paths in configuration files from _dealii_ to _dealii-9.3.3_ in this case.

***

Download and install **p4est** (mandatory, dealii requires p4est_2.2 or newer)

```bash
cd $WORKING_DIRECTORY
mkdir p4est
cd p4est
wget http://p4est.github.io/release/p4est-2.8.6.tar.gz
cp $WORKING_DIRECTORY/exadg/scripts/config_p4est.sh .
# set directories in configure script
vi config_p4est.sh
# running the configure script also installs p4est
bash config_p4est.sh
```
Create a *build* directory

```bash
cd $WORKING_DIRECTORY/dealii
mkdir build
cd build/
```
Copy the script *config_dealii.sh* from the directory *exadg/scripts/* to the current directory, e.g.,

```bash
cp $WORKING_DIRECTORY/exadg/scripts/config_dealii.sh .
```

Next, adapt the directory settings at the top of the script and switch on/off **metis**, **petsc**, **trilinos**, e.g. `DEAL_II_WITH_METIS:BOOL="ON"`, and adjust the directories (if switched on). Use `DEAL_II_COMPONENT_EXAMPLES="ON"` to build the tutorial programs, and `DEAL_II_COMPONENT_DOCUMENTATION="ON"` to configure the documentation.

Run the configure script and build the **deal.II** code

```bash
bash ./config_dealii.sh
make -j<N>
# optional
make install
```
Use `make doxygen` to build the documentation. The output informs you where the doxygen files are written. It is described [here](https://github.com/exadg/exadg/wiki/Building-doxygen-documentation) how to open the doxygen documentation using your browser (just replace ExaDG's directories by deal.II's directories).

## Installing ExaDG

In addition to the third-party libraries installed in combination with deal.II, **ExaDG** itself has some optional third-party libraries:

### fftw (optional)

Installation of the **fftw** library (Fast Fourier transformation) is required for the evaluation of kinetic energy spectra. Its use is optional in **ExaDG**.

Download **fftw** from the website *http://www.fftw.org/download.html*

```bash
cd $WORKING_DIRECTORY
mkdir fftw
cd fftw
wget http://fftw.org/fftw-3.3.7.tar.gz
tar -xf fftw-3.3.7.tar.gz
cd fftw-3.3.7
cp $WORKING_DIRECTORY/exadg/scripts/config_fftw.sh .
bash config_fftw.sh
make
make install
```
Note: In the figure script, vectorization (AVX) can be enabled, e.g. by `--enable-avx512`. Please make adjustments according to your system.

### Likwid (optional)

Likwid is used for performance measurements. Installation of likwid is optional for **ExaDG**.

```bash
cd $WORKING_DIRECTORY
mkdir likwid
cd likwid
```

The following steps are required to install **likwid**, see also [github - likwid download-build-and-install](https://github.com/RRZE-HPC/likwid#download-build-and-install):

```bash
VERSION=stable
wget http://ftp.fau.de/pub/likwid/likwid-$VERSION.tar.gz
tar -xaf likwid-$VERSION.tar.gz
cd likwid-<version>
# configure build, change installation prefix (and architecture flags), 
# e.g. use PREFIX = /usr/local/likwid-install
vi config.mk
make
sudo make install # sudo required to install the access daemon with proper permissions
```
For the previous version 4.3.3 of **likwid** (used successfully with **ExaDG**), follow these steps
```bash
wget https://github.com/RRZE-HPC/likwid/archive/likwid-4.3.3.tar.gz
tar -xf likwid-4.3.3.tar.gz
cd likwid-likwid-4.3.3
```
and then continue with the *config.mk* script as described above.

For ease of use, you might want to add an alias for `likwid-mpirun` to your ~/.bashrc file
```bash
alias likwid-mpirun='/path/to/likwid-install/bin/likwid-mpirun'
```
Note that e.g. on Ubuntu, likwid might also be available by ```sudo apt install likwid```.

When running ExaDG applications with likwid, we mainly use the `MEM_DP` option. To run applications, use
```bash
likwid-mpirun -n <N> -g MEM_DP -m <EXE> <INPUT_FILE>
```

### ExaDG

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

Adjust the *config_exadg.sh* script, e.g., deactivate **fftw** (required for the evaluation of the kinetic energy spectrum) if not needed via ```-D USE_FFTW=OFF \```

Next, run the config-script 
```bash
bash ./config_exadg.sh
```

and build the code

```bash
make release
make -j<N>
```

To run simulations with ExaDG, see [Running simulations](https://github.com/exadg/exadg/wiki/Running-simulations).

To run tests with ExaDG, see [Running tests](https://github.com/exadg/exadg/wiki/Running-tests).

### clang-format
We use the tool **clang-format** to achieve a uniform formatting of the repository's source files. To download clang-format, proceed as follows
```bash
# navigate to ExaDG directory
cd contrib/utilities/
bash ./download_clang_format
```

To format the code
```bash
# navigate to ExaDG directory and run
./contrib/utilities/indent-all
```