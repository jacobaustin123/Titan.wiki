## Software Requirements 

### Windows
* [Microsoft Visaul Studio 2015](https://msdn.microsoft.com/en-us/library/e2h7fzkw.aspx)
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

* Download and install Microsoft Visaul Studio 2015
* Download and install Nvidia's CUDA Tookit
* Download and install git  
* Download and set up vcpkg using git 
* Dowload and install dependencies using vcpkg
* Set up Ploch 
 
## Step-by-Step installation process

### Download and install Microsoft Visual Studio 2015 
* Download Microsoft Visaul Studio 2015 from the provided [link](https://msdn.microsoft.com/en-us/library/e2h7fzkw.aspx). Note: do not donload MVS 2017, there are several incompatibilities with CUDA and only MVS 2015 is guaranteed to work. You may need a Microsoft Developer tool to download MVS 2015. 

* Install MVS 2015 by following the installer instructions. 

* Note: MVS 2015 is only downloaded for use of its MVS v140.0 compiller with CUDA. Its use as an IDE is not required.   

### Downloading and installing CUDA 
* Download Nvidia CUDA Toolkit from the provided [link](https://developer.nvidia.com/cuda-downloads).

* Follow quick installation procedure.

* Note: If the installation fails, try again this time clicking the advanced installation tab and unchecking Visual Studio Integration. This is a known CUDA big caused by incompatibilities with some visual studio versions that may be installed in your machine.

### Downloading and installing Git 
* Download Git at the provided [link](https://git-scm.com/downloads).
* Follow the quick installation procedure.   

### Downloading and setting up vcpkg 

* Go to the provided [link](https://github.com/Microsoft/vcpkg).
* Clone the vcpkg repository into your device by using git. In order to do this, open Microsoft PowerShell and type the following commands. 

``` 
PS >cd C:/
PS >git clone https://github.com/Microsoft/vcpkg.git
```
This set of commands will create a folder named vcpkg in your C directory and download vcpkg to it. 

* Next, to set up vcpkg type the following commands:

```
PS> cd .vcpkg
PS> .\bootstrap-vcpkg.bat
```

* Upon completion of the process set up user-wide integration by running (note: requires admin on first use):

``` info-string  
PS> .\vcpkg integrate install
```

* Reset PowerShell. 
Done, vcpkg is installed and ready to isntall dependencies for you.

### Dowloading and installing dependencies

* From the vcpkg directory run:

```
PS> ./vcpkg --triplet x64-windows install glfw3 GLEW glm
```

This will downaload and install all the necessary dependecies into the vcpkg install folder.

### Downloading and setting up Loch 

* Navigate to a directory on your computer where you want the project to be stored. Then run the git clone command to download the repository to a "Loch" folder using:

```
git clone https://github.com/ja3067/Loch.git
```

* At the moment, we are finishing the process of packaging the library. As a temporary measure, cd into the Loch folder and checkout the CUDAasync branch in the project using

```
cd Loch
git checkout CUDAasync
```

* Then modify the main.cpp file and add any other files you need in your project. At this point, you should be able to build the project from the command line. From the Loch folder, create a directory called build, cd to it, and then use cmake and make to compile the program.

```
mkdir build
cd build
cmake .. -DCMAKE_TOOLCHAIN_FILE=C:/vcpkg/scripts/buildsystems/vcpkg.cmake # this should be the path to your vcpkg installation
make
./graphics
```

### Clion (recommended IDE) 

To build and run with CLion, several settings changes need to be made. 

* First, in Settings/Build, Execution, Deployment/CMake, make sure CMake Options is set to "-DCMAKE_TOOLCHAIN_FILE=C:/vcpkg/scripts/buildsystems/vcpkg.cmake" (no quotes). Note: If you have vcpkg installed in a directory other than the one recommended in this guide make the DCMAKE_TOOLCHAIN address reflects this.

* Make sure the compiler in Settings/Build, Execution, Deployment/Toolchains is set to Visual Studio 2015 or 2017 (14.0).

* Edit the configuration in Run/Edit Configurations by setting the working directory to the [Loch root]/src. Note that there is a bug in CLion with CUDA support that causes it to run the wrong executable - if CLion is unable to run the executable, manually run the graphics or nographics executables in .../Loch/cmake-build-debug. 

* If the program is unable to find the shaders, manually copy the Loch/src/shaders directory to cmake-build-debug.

## Linux Installation:

Linux installation is much simpler. Simply run

```
sudo apt-get install glfw3 glm GLEW
https://github.com/ja3067/Loch.git
```

then create a build directory, run cmake, make, and run the executable.

```
mkdir build
cd build
cmake ..
make
./graphics
```

