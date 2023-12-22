## Eclipse

Start [**eclipse**](https://www.eclipse.org/) and choose your *working_directory/* (see [installation](https://github.com/exadg/exadg/wiki/Installation)) as "workspace"

1. File > New > Project > C/C++ > Makefile Project with Existing Code
  * fill in Project Name = exadg
  * Existing Code Location = /path/to/exadg/
  * disable C, enable C++
  * choose Cross GCC
2. Project > Properties > C/C++ Build
  * use default build command or a user specified build command. For parallel builds, check "Enable parallel build" with a specified number of jobs under the tab "Behavior"
  * fill in build directory (choose *exadg/build/* directory)
3. Project > Properties > C/C++ General > Code Analysis: disable 'syntax and semantic errors'
4. Project > Properties > C/C++ General > Paths and Symbols: use /path/to/dealii/include (for Assembly, GNU C, GNU C++)
5. Window > Preferences > General > Editors > Text Editors > Annotations > C/C++ Indexer Markers > uncheck all checkboxes > Apply > OK
6. Via Help > Eclipse Marketplace, install plug-ins such as "**Eclipse Web Developer Tools**" or "**Wild Web Developer**" to open .json files and "**CMake Editor**" to open .cmake files.

## KDevelop

KDevelop is very intuitive to use. Just create a project and start coding, compiling, etc.

### Creating a project:

1. Project > Fetch Project > From File System > Select the directory on your machine and click "Next"
2. Leave "Name" empty and click "Next" 
3. Enter a "Name" and choose "CMakeLists.txt" (CMake Project Manager) as project manager > Finish 
4. Choose build directory ("using an already existing build directory") > OK

### Several projects, e.g. ExaDG and deal.II:

Do the same for deal.II in case you want to contribute to both projects or if you want to have a look at implementations in deal.II.

Under "Build Sequence", you can define which projects to build and in which sequence. This may be helpful in case you make changes primarily in one library or in case you mainly develop within one library.

### Change keyboard shortcuts

1. Settings > Configure Keyboard Shortcuts > Make changes (it is helpful to use the search bar at the top of the window).
2. Save your configuration: Manage Schemes > Click on "More Ations" > Export Scheme. 

### Number of cores used for compilation

By default, KDevelop uses all cores available for compilation (even using hyperthreading, e.g. twice the number of physical cores). To set the number of cores used for compilation manually, make the following adjustments:

* Project > Open configuration ... > Make > Check "override number of jobs" and choose "Number of simultaneous jobs".

## VSCode

1. See [VS code docu](https://code.visualstudio.com/docs/cpp/CMake-linux#_prerequisites) for required VS code extensions
2. `Ctrl + Shift + P`: "CMake: Select a Kit" -> Select e.g. gcc compiler
3. `Ctrl + Shift + P`: "Preferences: Open Settings (JSON)" -> Add entry to *settings.json* file
```json
    "cmake.configureArgs": [
        "-D DEGREE_MAX=15",
        "-D DEAL_II_DIR=/path/to/dealii/build",
        "-D EXADG_WITH_FFTW=ON",
        "-D FFTW_LIB=/path/to/fftw/install/lib",
        "-D FFTW_INCLUDE=/path/to/fftw/install/include",
        "-D EXADG_WITH_LIKWID=ON",
        "-D LIKWID_LIB=/path/to/likwid/install/lib",
        "-D LIKWID_INCLUDE=/path/to/likwid/install/include",
        "-D BUILD_SHARED_LIBS=ON",
        "-D PICKUP_TESTS=ON"
    ]
```
Set the number of cores for compilation e.g. to 8 (equivalent to `make -j 8`)
```json
"cmake.parallelJobs": 8
```
4. `Ctrl + Shift + P`: "CMake: Configure"
5. -> Build