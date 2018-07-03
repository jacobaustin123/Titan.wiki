## Learning Goals 
* Add PLoch to a project 

* Create masses and set up properties 
* Create springs
 and set up properties 
* Create a plane contact (ground plane)
* Set up a simulation runtime 
* Run a simulation 
 
## Procedure 

1. Start a c++ project
2. Include some standard headers 
```c++
#include <stdio.h>
#include <stdlib.h>
#include <cmath> // needed to compute tetrahedron's vertex coordinates  
```
3. Include the PLoch header  
``` c++
#include "sim.h" // includes PLoch 
``` 

4. Compute the tetrahedron dimensions

``` c++
//Compute Tetrahedron lengths
double L = 7; //Side length
double R = tan( (30 * PI/180 )) * L/2; // Base triangle y coordinate
double D = sqrt(pow((L/2),2) + pow(R,2)); // Base triangle hypotenuse 
double H = sqrt(pow(L,2) - pow(D,2)); // Tetrahedron Height
```

5. Create masses for each of the trahedron's vertices
``` c++
// Create Masses 
Mass * m1 = sim.createMass(Vec(L /2 , -R , 10));
Mass * m2 = sim.createMass(Vec(-L/2, -R, 10));
Mass * m3 = sim.createMass(Vec(0, D, 10));
Mass * m4 = sim.createMass(Vec(0.1, 0, 10 - H)); // x coord = 0.1 to add asymmetry and produce a more interesting motion 
```

6. Create springs between the masses 
```c++
// Create Springs 
Spring * s1 = sim.createSpring(m1, m2);
Spring * s2 = sim.createSpring(m2, m3);
Spring * s3 = sim.createSpring(m3, m1);
Spring * s4 = sim.createSpring(m1, m4);
Spring * s5 = sim.createSpring(m2, m4);
Spring * s6 = sim.createSpring(m3, m4);
```

7. Set the Spring Properties
```c++
//Set Properties
sim.defaultRestLength(); //Set the springs' rest length to the initial distance between masses
sim.setSpringConstant(10000); // Spring constant [N/m]
sim.setMassDeltaT(0.0001); //Simulation Time resolution [s]
```

8. Create a ground contact to simulate the ground plane
```c++
//Create a ground contact
Plane * p = sim.createPlane(Vec(0, 0, 1);
```

9. Set up the simulation runtime 
```c++
//Run Simulation
double runtime = 20; // Simulation will stop afer 20s
sim.run;
```

10. Compile graphics or non-graphics branch depending on needs 
11. Run by manually clicking on the compiled executable found on your directory

## Result 