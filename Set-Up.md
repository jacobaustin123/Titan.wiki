## Windows Installation:

* Install Microsoft Visual Studio 2015 _(Visual Studio 2017 does not work with CUDA, currently)_
* Install the NVIDIA CUDA Toolkit
* (Optional) Install graphics dependencies using vcpkg
* Build the library
 
## Step-by-Step installation process

### Install Microsoft Visual Studio 2015 
* Download Microsoft Visual Studio 2015 from the provided [link](https://msdn.microsoft.com/en-us/library/e2h7fzkw.aspx). Note: do not download VS 2017, there are several incompatibilities with CUDA and only VS 2015 is guaranteed to work. You may need a free Microsoft Developer account to download VS 2015. 

* Install VS 2015 by following the installer instructions. 

* Note: VS 2015 is only needed for the v140 Visual C++ compiler. You do not need to use the Visual Studio IDE.

### Installing CUDA 
* Download Nvidia CUDA Toolkit from the provided [link](https://developer.nvidia.com/cuda-downloads).

* Follow quick installation procedure.

* Note: If the installation fails, try again using the advanced installation tab and unchecking Visual Studio Integration. This is a known CUDA big caused by incompatibilities with some Visual Studio versions.

### (Optional) Installing graphics dependencies

**Note: the remaining steps can be skipped if the user only intends to use the nographics version. Simply skip to the Downloading and Setting Up Loch section. **

The library optionally supports graphics rendering of the mass spring simulation using OpenGL, with utilities provided by the GLM, GLEW, and GLFW libraries. These can be installed in any fashion, but the Microsoft vcpkg package manager provides a convenient method. To use vcpkg,

* Go to the vcpkg [GitHub](https://github.com/Microsoft/vcpkg) and clone the repository into your user account (ideally in C:/vcpkg) using the following:

``` 
cd C:/
git clone https://github.com/Microsoft/vcpkg.git
```

* Then follow the installation/setup instructions provided in the GitHub (reproduced here) and install the dependencies:

```
cd vcpkg
./bootstrap-vcpkg.bat
./vcpkg integrate install
./vcpkg --triplet x64-windows install glfw3 GLEW glm
```

This will download and install all the necessary dependecies into the vcpkg install folder.

### Building the library

The library does not provided any binaries in the repository, and they must be built and installed using CMake. To do so,

* Navigate to a directory on your computer where you want the library to be stored. Then run the git clone command to download the repository to a "Loch" folder using:

```
git clone https://github.com/ja3067/Loch.git
```

Then build the library using the following. This may require administrative privileges. The CMake step can also be performed using the CMake GUI version by specifying the CMAKE_TOOLCHAIN_FILE explicitly as below.

```
mkdir build
cd build
cmake .. -DCMAKE_TOOLCHAIN_FILE=C:/vcpkg/scripts/buildsystems/vcpkg.cmake # this should be the path to your vcpkg installation
make install
```

**If graphics are not needed, the vcpkg dependencies step can be skipped and the library can be built using the following instead:**

```
mkdir build
cd build
cmake .. -DNOGRAPHICS
make install
```

This may take a few minutes. This will build the library and copy the relevant files to a central directory on your computer (on Windows, this is C:/Program Files/Loch, on Mac and Linux /usr/local/include/Loch). Now you can include it in other projects.

### Testing

The library comes with several tests which demonstrate basic aspects of the program. To run the tests, navigate to Loch/tests/test1 and run 

```
mkdir build
cd build
cmake ..
make
./test1
```

This should display a bouncing ball which should close after 10 seconds. Test1 and test2 are designed to test the CUDA integration and the integrity of the installation. Now you are ready to include the library in your own project. To do this, see the Tutorials section.

### Clion (recommended IDE) 

To build and run with CLion, several settings changes need to be made. 

* First, in Settings/Build, Execution, Deployment/CMake, make sure CMake Options is set to "-DCMAKE_TOOLCHAIN_FILE=C:/vcpkg/scripts/buildsystems/vcpkg.cmake" (no quotes). Note: If you have vcpkg installed in a directory other than the one recommended in this guide make the DCMAKE_TOOLCHAIN address reflects this.

* Make sure the compiler in Settings/Build, Execution, Deployment/Toolchains is set to Visual Studio 2015 or 2017 (14.0).

* Note that there is a bug in CLion with CUDA support that causes it to run the wrong executable - if CLion is unable to run the executable, manually run the executables in your project.

* Sometimes the make install stage is unable to work, and will require administrative privileges. To make this work, run CLion as an administrator. 

## Linux Installation:

Linux installation is much simpler. Simply run

```
sudo apt-get install glfw3 glm GLEW
git clone https://github.com/ja3067/Loch.git
cd Loch
mkdir build
cmake ..
make install
```
