# Linux Clusters
1. Create a file structure for the source code
````
mkdir -p HSI_solver/build
mkdir -p HSI_solver/source
````

2. Get the code, put it into `source`
````
cd HSI_solver/source
git clone https://github.com/danmohad/Hiemenz_solver.git .
````
3. Modify `CMakeLists.txt` to reflect paths to dependencies
````
vi CMakeLists.txt
````
> Specifics ...
4. Generate a MakeFile using CMake
````
cd ../build
ccmake ../source
````
> Specifics ...
5. Build solver
````
make -j4
````

# Mac OS