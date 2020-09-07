# Installation

## ExaDG project

### Working directory

Navigate to your working directory

```bash
cd /working_directory/
```

Add the following variable to your environment (in case you want to make the setting permanent, insert the following line into your *~/.bashrc*-file)
```bash
export WORKING_DIRECTORY=/working_directory
```

### Forking and cloning the ExaDG project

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

### Linking deal.II code and building the code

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

## Third party libraries

**ExaDG** makes use of third party libraries. Many of these libraries are not mandatory and are required only for certain special functionalities within **ExaDG**. The minimal requirements are installation of **deal.II**, which itself requires **p4est**.

To keep your working directory clean, it makes sense to use a separate folder for all third party libraries. Here, this folder is called *sw* (software)

```bash
cd /working_directory/
mkdir sw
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