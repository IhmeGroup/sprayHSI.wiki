These installation instructions are for Linux systems assuming no sudo privileges. They have also been used without modification on OSX. If sudo privileges are available, users should first see if they can `apt get` or `brew install` the specified dependency versions. For Windows users, a Linux virtual machine or sublayer such as the Windows Subsystem for Linux (WSL2) should be used for compilation and installation.

# Dependencies
These are listed in the order in which they should be installed.

## `C++-11` compiler
This can be either Intel or GNU, but make sure to use the exact same compiler for installation of all dependencies and the source code. Otherwise, compile-time and run-time errors may occur.

## `openMP`
This code uses vectorized operations. Newer versions of Clang and GCC have openMP capabilities by default.

## `CMake` v3.9 or higher
This can be found [here](https://cmake.org/files/v3.15/cmake-3.15.4-Linux-x86_64.tar.gz). Installation instructions are contained in the compressed directory.

## `Sundials` v2.7.0
This can be found [here](https://github.com/LLNL/sundials/releases/tag/v2.7.0). Installation instructions are contained in the compressed directory.

## `Eigen` v3.2.9
This is a header-only library requiring no compilation/installation. Download the library [here](https://gitlab.com/libeigen/eigen/-/releases/3.2.9). 

## `Boost` v1.55.0
This library can be downloaded as a binary [here](https://sourceforge.net/projects/boost/files/boost-binaries/1.55.0-build2/) or, if necessary, as sources [here](https://sourceforge.net/projects/boost/files/boost/1.55.0/). Note that compiling this library from sources can be quite cumbersome.

## `Cantera` v2.4.0
The solver links against the static library `libcantera.a`. To take advantage of full code capabilities, including QSS species in reduced mechanisms, use the [IhmeGroup version of Cantera](https://github.com/IhmeGroup/cantera).

## `TOML` v3.7.0
This is a header-only library requiring no compilation/installation. Download the library [here](https://github.com/ToruNiina/toml11/releases/tag/v3.7.0).

# Source code
1. Create a file structure for the source code
````
mkdir -p sprayHSI/build
mkdir -p sprayHSI/source
````

2. Get the code, put it into `source`
````
cd HSI_solver/source
git clone https://github.com/IhmeGroup/sprayHSI.git .
````
3. Modify `CMakeLists.txt` to reflect paths to dependencies
````
vi CMakeLists.txt
````
* See the file for the specific modifications to make.

4. Generate a MakeFile using CMake
````
cd ../build
ccmake ../source
````
* Press `t` to see full options. 
* Ensure that `CMAKE_BUILD_TYPE` is `RELEASE`, unless you are debugging the code, in which case use `DEBUG`. Ensure that the `CMAKE_CXX_COMPILER` has the full path to the `C++-11` compiler, and that `CMAKE_C_COMPILER` has the full path to the associated `C` compiler.
* Press `c` (possibly twice if you changed the compiler path) to configure, then press `g` to generate the make file.
5. Build solver
````
make -j4
````

6. Add the solver to the `PATH` variable for convenience
```
export PATH=/path/to/HSI_solver/build:$PATH
```

7. For OSX, add Sundials to the DYLD environment variable
```
export DYLD_LIBRARY_PATH=/path/to/sundials-2.7.0/build/lib 
```