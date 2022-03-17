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