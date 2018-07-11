## Creating a new project using the Loch library

The Loch library is built using CMake and is intended to be included in a CMake project. In a new project, to import the Loch library, simply include the lines

```cmake
set(Loch_DIR PATH_TO_LOCH_LIBRARY) # include the path to the Loch Library installation.
find_package(Loch)
if (Loch_FOUND)
    message(STATUS "Loch FOUND")
    include_directories(${Loch_INCLUDE_DIRS})
    link_libraries(${Loch_LIBRARIES})
else()
    message(STATUS "LOCH NOT FOUND")
endif()
```

and after creating an executable, link the Loch library using

```cmake
target_link_libraries(EXECUTABLE_NAME Loch) # include your executable name here
```

When the project is built the first time, it will build the Loch library and import all necessary dependencies. After the first use, the library will not need to be rebuilt. Note that, when using the master branch, any project you compile with Windows will have to reference the vcpkg directory, i.e. it will need to be built using

```
cmake -DCMAKE_TOOLCHAIN_FILE=C:/vcpkg/scripts/buildsystems/vcpkg.cmake
```