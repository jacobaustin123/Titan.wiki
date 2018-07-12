## Software Requirements 

### Windows
* [Microsoft Visual Studio 2015](https://msdn.microsoft.com/en-us/library/e2h7fzkw.aspx)
* [Nvidia CUDA Toolkit](https://developer.nvidia.com/cuda-downloads)  
* [Git](https://git-scm.com/downloads)
* OpenGL, glm, and glfw3 packages (can be installed using [vcpkg](https://github.com/Microsoft/vcpkg))

### Mac OS

* Xcode Developer Tools
* [Nvidia CUDA Toolkit](https://developer.nvidia.com/cuda-downloads)  
* [Git](https://git-scm.com/downloads)
* OpenGL, glm, and SDL2 packages (can be installed using homebrew)

### Linux

* gcc compiler (included)
* [Nvidia CUDA Toolkit](https://developer.nvidia.com/cuda-downloads)  
* [Git](https://git-scm.com/downloads)
* OpenGL, glm, and glfw3 packages (can be installed using apt-get, or your distribution's package manager).

## Windows Installation:

* Download and install Microsoft Visual Studio 2015 _(Visual Studio 2017 does not work with CUDA, currently)_
* Download and install Nvidia's CUDA Toolkit
* Download and install git
* Download and set up vcpkg using git 
* Download and install dependencies using vcpkg
* Set up Loch
 
## Step-by-Step installation process

### Download and install Microsoft Visual Studio 2015 
* Download Microsoft Visual Studio 2015 from the provided [link](https://msdn.microsoft.com/en-us/library/e2h7fzkw.aspx). Note: do not download MVS 2017, there are several incompatibilities with CUDA and only VS 2015 is guaranteed to work. You may need a Microsoft Developer tool to download VS 2015. 

* Install VS 2015 by following the installer instructions. 

* Note: VS 2015 is only needed for the v140 Visual Studio compiler. You do not need to use the Visual Studio IDE.

### Downloading and installing CUDA 
* Download Nvidia CUDA Toolkit from the provided [link](https://developer.nvidia.com/cuda-downloads).

* Follow quick installation procedure.

* Note: If the installation fails, try again using the advanced installation tab and unchecking Visual Studio Integration. This is a known CUDA big caused by incompatibilities with some Visual Studio versions.

### Downloading and installing Git 
* Download Git at the provided [link](https://git-scm.com/downloads).
* Follow the quick installation procedure.   

### Downloading and setting up vcpkg 

**Note: the remaining steps can be skipped if the user only intends to use the nographics version. Simply skip to the Downloading and Setting Up Loch section. **

* Go to the provided [link](https://github.com/Microsoft/vcpkg).
* Clone the vcpkg repository into your device by using git. In order to do this, open Microsoft PowerShell and run the following commands. 

``` 
cd C:/
git clone https://github.com/Microsoft/vcpkg.git
```
This set of commands will create a folder named vcpkg in your C directory and download vcpkg to it. 

* Next, to set up vcpkg type the following commands:

```
cd vcpkg
.\bootstrap-vcpkg.bat
```

* Next, set up user-wide integration by running the following (note: requires admin on first use):

``` info-string  
.\vcpkg integrate install
```

* Reset PowerShell. 
Now vcpkg is installed and ready to handle dependencies.

### Dowloading and installing dependencies

* From the vcpkg directory run:

```
./vcpkg --triplet x64-windows install glfw3 GLEW glm
```

This will download and install all the necessary dependecies into the vcpkg install folder.

### Downloading and setting up Loch 

* Navigate to a directory on your computer where you want the library to be stored. Then run the git clone command to download the repository to a "Loch" folder using:

```
git clone https://github.com/ja3067/Loch.git
```

The library provides two versions in separate git branches. The main master branch provides basic OpenGL graphics to help visualize the simulations. This branch will be active by default. To disable graphics (which also removes the need for most of the dependencies), git checkout the nographics branch using

```
git checkout nographics
```

from the Loch folder.

* In order to use the library with other C++ applications, you need to build and install the library. The library is designed to be built and installed with CMake. To do so, from the Loch folder, run:

```
mkdir build
cd build
cmake .. -DCMAKE_TOOLCHAIN_FILE=C:/vcpkg/scripts/buildsystems/vcpkg.cmake # this should be the path to your vcpkg installation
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
