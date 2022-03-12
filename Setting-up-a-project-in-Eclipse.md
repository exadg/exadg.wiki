# Setting up a project in Eclipse

Start [**eclipse**](https://www.eclipse.org/) and choose your *working_directory/* (see [installation](../Installation)) as "workspace"

1. File > New > Project > C/C++ > Makefile Project with Existing Code
  * fill in Project Name = exadg
  * Existing Code Location = /path/to/exadg/
  * disable C, enable C++
  * choose Cross GCC
2. Project > Properties > C/C++ Build
  * use default build command or user specified build command, e.g., make -j<N>
  * fill in build directory (choose *exadg/build/* directory)
3. Project > Properties > C/C++ General > Code Analysis: disable 'syntax and semantic errors'
4. Project > Properties > C/C++ General > Paths and Symbols: use /path/to/dealii/include (for Assembly, GNU C, GNU C++)
5. Window > Preferences > General > Editors > Text Editors > Annotations > C/C++ Indexer Markers > uncheck all checkboxes > Apply > OK
6. Via Eclipse Marketplace, install plug-ins such as "Eclipse Web Developer Tools" or "Wild Web Developer" to open .json files and "CMake Editor" to open .cmake files.