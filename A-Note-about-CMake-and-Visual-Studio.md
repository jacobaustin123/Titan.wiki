## CMake

This library was designed using the CMake build system, and there are a number of dependency issues which arise when using other build systems for your own project. In particular, aspects of the library depend on the OpenGL, GLFW, GLM, GLEW, and CUDA libraries. The project installs a LochConfig.cmake file which handles these dependencies when the 

```cmake
find_package(Loch CONFIG REQUIRED)
if (Loch_FOUND)
    message(STATUS "Loch FOUND")
    include_directories(${Loch_INCLUDE_DIRS})
    link_libraries(${Loch_LIBRARIES})
else()
    message(STATUS "LOCH NOT FOUND")
endif()
```

command is included. If you are building instead using Visual Studio or some other build system, you must make sure to add OpenGL, GLEW, GLM, GLFW, and CUDA headers and libraries to your compiler's include and library paths. In particular, the include paths on Windows should include (these will differ on your system depending on installation versions):

```
C:/Program Files/Loch/include/Loch # Loch installation path
C:/Program Files/NVIDIA GPU Computing Toolkit/CUDA/v9.2/include # CUDA headers path
C:/Users/.../Desktop/vcpkg/installed/x64-windows/include # vcpkg headers path, or path to GLM, GLEW, and GLFW libraries
```

and the following headers should be linked:
```
C:/Program Files/Loch/lib/Loch.lib # Loch library
C:/Program Files/NVIDIA GPU Computing Toolkit/CUDA/v9.2/lib/x64/cudart_static.lib # cuda runtime static library
opengl32 # opengl
glu32optimized # GLU (opengl)
C:/Users/CreativeMachines/Desktop/vcpkg/installed/x64-windows/lib/glew32.libdebug # GLEW debug
C:/Users/CreativeMachines/Desktop/vcpkg/installed/x64-windows/debug/lib/glew32d.lib # glew regular
glfw # glfw
```
**Note again that these depend strongly on your installation. It is strongly recommended to either use CMake or to understand where these dependencies are stored on your computer.**

