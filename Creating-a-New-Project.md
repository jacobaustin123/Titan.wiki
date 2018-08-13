## Creating a new project using the Loch library

The Loch library is built using CMake and is intended to be included in a CMake project. In a new project, to import the Loch library, simply include the lines after creating your target (in this example, your target is called my_target).

```cmake
find_package(Loch CONFIG REQUIRED)
target_link_libraries(my_target PRIVATE Loch)
```

where my_target is the name of your target. Note that, when using the master (package) branch, any project you compile with Windows using the graphics version (default) will have to reference the vcpkg directory, i.e. it will need to be built using

```
cmake -DCMAKE_TOOLCHAIN_FILE=C:/vcpkg/scripts/buildsystems/vcpkg.cmake
```

Once you have your CMakeLists.txt file, create a main.cpp file which will contain your code. See the tutorials for examples using the Loch library.