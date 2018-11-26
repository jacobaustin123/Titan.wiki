## Containers

Containers are the basis for a large number of performance optimizations in the library. Like getAll/setAll, they support get and set operations which are much more performant than individual get/set(Mass *) calls. Internally, containers copy their data to and from the GPU in a single unit, avoiding overhead involved in CPU to GPU communication.

### Container * sim.createContainer()

Creates an empty container object.

### void sim.deleteContainer(Container *)

Deletes a container, deleting all the masses and springs it contains. Can be relatively slow for large objects, but is still faster than deleting individually.

### container.add(Mass *)

Add a given mass to the container. Does not modify the mass in any way.

### container.add(Spring *)

Add a given spring to the container. Does not modify the spring in any way.

### void sim.set(Container *)

Pushes all masses and springs in the container to the GPU, overwriting the corresponding objects in memory. Orders of magnitude faster than setting them all individually. Similar to sim.setAll, but only for the specified masses.

### void sim.get(Container *)

Pulls all masses and springs in the container from the GPU to the CPU, overwriting the corresponding objects in CPU memory. Orders of magnitude faster than getting them all individually. Similar to sim.getAll, but only for the specified masses

## Utility Functions

Containers also provide many utility functions for setting parameters in bulk. These include:

```C++
void translate(const Vec & disp); // displace all masses by a fixed displacement vector
void rotate(const Vec & axis, double angle); // rotate all masses by a fixed angle (in radians) around an axis with respect to the center of mass.
void setSpringConstants(double k); // set all springs to have spring constant k
void setMasses(double m); // set all masses to have mass m
void setDeltaT(double dt); // set all masses to have delta-t value dt
void makeFixed(); // sets all springs to have rest lengths equal to their current lengths, eliminating all spring potential
```

Other utility functions will continue to be added. The container also exposes its underlying storage of masses and springs (an std::vector), so modifications can be made by accessing ```c1 -> masses``` and ```c1 -> springs```, as seen below.

## Examples:

```C++
Container * c1 = sim.createContainer();

c1.add(sim.createMass(Vec(0, 0, 1)));
c1.add(sim.createSpring(Vec(0, 0, -1)));
c1.add(sim.createSpring(c1.masses[0], c1.masses[1]));

sim.get(c1);
c1 -> setSpringConstants(1000); // set spring constants to 1000
sim.set(c1); // update these masses on the GPU.
```