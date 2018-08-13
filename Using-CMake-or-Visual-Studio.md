## CMake

This library was designed using the CMake build system, and there are a number of dependency issues which arise when using other build systems for your own project. In particular, aspects of the library depend on the OpenGL, GLFW, GLM, GLEW, and CUDA libraries. The project installs a LochConfig.cmake file which handles these dependencies when the 

```cmake
find_package(Loch CONFIG REQUIRED)
target_link_libraries(my_target PRIVATE Loch)
```

command is included. If you are building instead using Visual Studio or some other build system, you must make sure to add OpenGL, GLEW, GLM, GLFW, and CUDA headers and libraries to your compiler's include and library paths. In particular, the include paths on Windows should include (these will differ on your system depending on installation versions):

```
C:\Users\CreativeMachines\Documents\vcpkg\installed\x64-windows\include # vcpkg installation path, including all dependency headers
C:/Program Files/NVIDIA GPU Computing Toolkit/CUDA/v9.2/include # CUDA headers path
```

and the following headers should be linked (or moved into the project library in the case of dlls)
```
C:\Users\CreativeMachines\Documents\vcpkg\installed\x64-windows\lib\Loch.lib
C:\Users\CreativeMachines\Documents\vcpkg\installed\x64-windows\bin\Loch.dll
C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v9.2\lib\x64\cudart_static.lib # cuda runtime static library
opengl32 # opengl
glu32optimized # GLU (opengl)
...\vcpkg\installed\x64-windows\lib\glfw3dll.lib # glfw
...\vcpkg\installed\x64-windows\libglew32d.lib # glew regular
C:\Users\CreativeMachines\Documents\vcpkg\installed\x64-windows\bin\glfw3.dll
C:\Users\CreativeMachines\Documents\vcpkg\installed\x64-windows\bin\glew32.dll
```
**Note again that these depend strongly on your installation. It is strongly recommended to either use CMake or to understand where these dependencies are stored on your computer.**
