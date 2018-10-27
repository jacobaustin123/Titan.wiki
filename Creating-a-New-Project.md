## Creating a new project using the Titan library

The Titan library is built using CMake and is intended to be included in a CMake project. In a new project, to import the Titan library, simply include the lines after creating your target (in this example, your target is called my_target).

```cmake
find_package(Titan CONFIG REQUIRED)
target_link_libraries(my_target PRIVATE Titan)
```

where my_target is the name of your target. Note that, when using the master (package) branch, any project you compile with Windows using the graphics version (default) will have to reference the vcpkg directory, i.e. it will need to be built using

```
cmake -DCMAKE_TOOLCHAIN_FILE=C:/vcpkg/scripts/buildsystems/vcpkg.cmake
```

Once you have your CMakeLists.txt file, create a main.cpp file which will contain your code. See the tutorials for examples using the Titan library.

## Note for Linux

On linux, it may be necessary to include a few more lines in your CMakeLists.txt. In particular, if it fails to compile due to an error in the CMAKE_CUDA toolchain variables, add

```cmake
set(CMAKE_CUDA_COMPILER /usr/local/cuda/bin/nvcc)
project(myproject LANGUAGES CXX CUDA)
```

where you would otherwise just have 

```cmake
project(myproject)
```