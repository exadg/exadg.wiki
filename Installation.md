# Installation

This page provides detailed descriptions on how to install **ExaDG** as well as the **third party libraries** this project depends on. Configuration scripts are provided by the **ExaDG** project, so that you only need to adjust directory settings and switch off/on different modules according to your needs.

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

Before finalizing the installation of **ExaDG**, you first need to install third party libraries as described [below](https://github.com/exadg/exadg/wiki/Installation/_edit#third-party-libraries).

### Linking deal.II code and building ExaDG code

```bash
cd /working_directory/
mkdir exadg-build
cd exadg-build/
```

Copy the script *config_exadg.sh* from the *exadg/scripts/* directory to the *exadg-build/* directory,

```bash
cp /working_directory/exadg/scripts/config_exadg.sh .
```

Adjust the *config_exadg.sh* script, e.g., deactivate **deal-spectrum** (required for the evaluation of the kinetic energy spectrum) if not needed via

```bash
...
-D USE_DEAL_SPECTRUM=OFF \
...
```
Note that the use of the **deal-spectrum** module requires **fftw** to be installed (as described below).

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

To run your first simulations, select a solver, e.g., *incompressible_navier_stokes*, and of the flow examples for this solver in the *exadg/solvers/incompressible_navier_stokes/applications/* directory, where you can set and modify the parameters of the considered flow problem.

```bash
cd solvers/incompressible_navier_stokes/
mpirun -np <N> ./solver /working_directory/exadg/solvers/incompressible_navier_stokes/applications/my_application/input.json
```

## Third party libraries

**ExaDG** makes use of third party libraries. Many of these libraries are not mandatory and are required only for certain special functionalities within **ExaDG**. The minimal requirement is to install **deal.II**, which itself requires **p4est**.

To keep your working directory clean, it makes sense to use a separate folder for all third party libraries. Here, this directory is called *sw* (software)

```bash
cd /working_directory/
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
./configure --enable-mpi --prefix=/working_directory/sw/fftw-3.3.7-install
make
make install
cd ../fftw-3.3.7-install/lib/
```
Copy the script *combine_fftw.sh* from the directory *exadg/scripts/* to the current directory, e.g.,

```bash
cp /working_directory/exadg/scripts/combine_fftw.sh .
```

Run the script in order to combine the two libraries *libfftw3.a* and *libfftw3_mpi.a*

```bash
bash ./combine_fftw.sh
```
Add the following variable to your environment (in case you want to make the setting permanent, insert the following lines into your *bashrc*-file)

```bash
export FFTW_INC="$WORKING_DIRECTORY/sw/fftw-3.3.7-install/include"
export FFTW_LIB="$WORKING_DIRECTORY/sw/fftw-3.3.7-install/lib/combined"

```

### Metis (optional)

The graph partitioning library **metis** is required for some functionalities in the **ExaDG** code. Installing this package is optional and the default setting is to not install **metis**.

Download **metis** and run the following commands

```bash
git clone https://github.com/scibuilder/metis.git
cd metis
cmake .
make
```

### Trilinos (optional)

**Trilinos** (or more specifically its algrebraic multigrid solver) is currently used within the **ExaDG** project as multigrid coarse grid solver. Installing this package is optional and the default setting is to not install **trilinos**.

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
cp /working_directory/exadg/scripts/config_trilinos.sh .
```

Next, adapt the installation directory as well as MPIDIR in the *config_trilinos.sh* script. 

Hint: To find out the MPI directory on compute clusters (loaded via ``module load <mpi>``), use the command ``module show <mpi>``.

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

Clone the **deal.II** code

```bash
git clone https://github.com/dealii/dealii.git
```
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
cp /working_directory/exadg/scripts/config_dealii.sh .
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
To finalize the installation of **ExaDG**, continue [here](https://github.com/exadg/exadg/wiki/Installation/_edit#linking-dealii-code-and-building-exadg-code).