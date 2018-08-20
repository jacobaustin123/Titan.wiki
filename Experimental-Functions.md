The library also has an experimental branch with STL support, rotations, and many other features. This will cover some of them. To install the experimental branch, follow the uninstallation instructions [here](https://github.com/ja3067/Loch/wiki/Set-Up#uninstalling). Then in a directory on your computer, do:

```
git clone https://github.com/ja3067/Loch.git
cd Loch
git checkout experimental
```

then follow the original installation instructions (zip the directory, copy it to the vcpkg folder, etc.)

## STL Files

The library now experimentally supports importing STL files and converting them into mass-spring lattices under certain conditions. First of all, the parser can only support binary STL files, and they must contain only the surface mesh, not a full solid lattice. This is due to how the algorithm calculates inside and outside regions.

To use an STL file, run the command

### Container * importFromSTL(const std::string & path, double density = 10.0, int num_rays = 5);

This command takes a path to a valid STL file, parses it, and returns a container object containing a mass spring lattice inside the STL object passed. The .stl file must describe a closed surface. The density specifies the number of masses per unit volume, and is set to 10 by default. For finer structures, densities as high as 100 may be needed. The num_rays parameter determines how many rays the algorithm uses to determine if a mass lies inside or outside the STL file. 5 is usually sufficient for reasonable geometries.

## Quality of Life Improvements

### void Container::rotate(const Vec & axis, double angle)

This member function of the Container class functions like the translate method, rotating a given container around its center of mass. The function first computes the centroid of the container and then rotates it by "angle" radians counterclockwise. This is an extrinsic rotation, so be careful about consecutive non-commutative rotations.

### void setGlobalForce(const Vec & global)

In the experimental version, gravity can be changed. The default is still a downwards 9.8 m/s^2 acceleration, but this can be configured by setting the force to some new global parameter. For no gravity, set global to Vec(0, 0, 0);

### void setViewport(const Vec & camera_position, const Vec & target_location, const Vec & up_vector)

The camera can also now be moved in the experimental version. You can move the camera to an absolute location in 3D space by setting the camera_position vector, change what it points to using the target_location vector, and change the up vector with up (generally Vec(0, 0, 1)) by default.

### void moveViewport(const Vec & displacement)

A counterpart to the previous method, this merely displaces the camera by a fixed amount, leaving its target and up_vector unchanged.

## Examples:

```c++
#include <Loch/sim.h>

int main() {
    Simulation sim;

    Lattice * l2 = sim.createLattice(Vec(0, 0, 10), Vec(5, 5, 5), 10, 10, 10);
    
//  Container * l2 = sim.importFromSTL("test.STL", 50, 5); // replace the path with a binary STL file and uncomment the line

    sim.setAllSpringConstantValues(1E4);
    l2 -> rotate(Vec(0, 0, 1), -0.78);

    sim.createPlane(Vec(0, 0, 1), 0);

    sim.setGlobalForce(Vec(0, 0, -4.5));
    sim.start(); // 10 second runtime.

    while (true) {
        sim.pause(sim.time() + 1);
        sim.get(l2);
        l2 -> rotate(Vec(0, 0, 1), 0.5);
        sim.set(l2);
        sim.resume();
    }
}
```
