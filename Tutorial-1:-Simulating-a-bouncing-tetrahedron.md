## Learning Goals 
* Add PLoch to a project 

* Create masses and set up properties 
* Create springs
 and set up properties 
* Create a plane contact (ground plane)
* Set up a simulation runtime 
* Run a simulation 
 
# Tutorial 1: Simulating a bouncing tetrahedron

## Step-by-step procedure 
The user should start by creating a main.cpp file for our code. This file will include the main user code and call Loch to start set up and begin the simulation.

**1. Start a c++ project**

First we need to start by creating a main.cpp file for our code. This file will include the main user code and call Loch to start set up and begin the simulation.


**2. Include standard header files**

Next we will include some standard c++ header files that are needed to run the code and compute the coordinate of the tetrahedron's vertices. 

Do this by adding the following lines of code at the beggining of your main.cpp file:
```c++
#include <stdio.h>
#include <stdlib.h>
#include <cmath>
```
**3. Include Loch**  

Once the standard headers have been included it is time to include the actual Loch library. This will enable your code to recognise Loch functions and run the simulation. Include Loch by adding the folling line of code after the header files:

``` c++
#include "sim.h"
``` 


**4. Compute the tetrahedron properties**

At this point your ```main.cpp``` file should be prepared to run Loch code and start defining the simulation. Begin by computing the geometrical properties the tetrahedron you want to simulate:   

``` c++
//Compute Tetrahedron mass coordinates
double L = 7; //Predefined Sside length
double R = tan( (30 * PI/180 )) * L/2; // Base triangle y-coordinate
double D = sqrt(pow((L/2),2) + pow(R,2)); // Base triangle hypotenuse lenght
double H = sqrt(pow(L,2) - pow(D,2)); // Tetrahedron height
```

**5. Create masses for each of the trahedron's vertices**

Once you have found the properties of the tetrahedron you may begin to define the simulation environment and recreate it by creating a mass at the coordinate of each of its vertices. Note: In order to create an interesting simulation we will create the masses at a certain height above the ground (which we will later specify to be at z=0) and will slightly shift one of them (observe how m4's x-coordinate is not 0) to introduce asimmetry in the simulation and obtain an interesting motion. 

Creating the tetrahedron's masses will involve using Loch code for the first time, specifically the ```createMass()``` function. This function takes a Vector defining the mass' position as its input and defaults every other mass property (mass, velocity, accelertaion,...). Create the tetrahedron's 4 vertex masses by adding the following lines of code: 
``` c++
// Create Masses 
Mass * m1 = sim.createMass(Vec(L /2 , -R , 10));
Mass * m2 = sim.createMass(Vec(-L/2, -R, 10));
Mass * m3 = sim.createMass(Vec(0, D, 10));
Mass * m4 = sim.createMass(Vec(0.1, 0, 10 - H));
```

**6. Create springs between the masses** 

Once the masses have been created it is necessary to create springs between them. This can be done by using the Loch ```createSpring()``` function and inputing each of the spring's side masses. Note that a tetrahedron with 4 masses requires 6 springs to connect all them. Create the springs by adding the following code:

```c++
// Create Springs 
Spring * s1 = sim.createSpring(m1, m2);
Spring * s2 = sim.createSpring(m2, m3);
Spring * s3 = sim.createSpring(m3, m1);
Spring * s4 = sim.createSpring(m1, m4);
Spring * s5 = sim.createSpring(m2, m4);
Spring * s6 = sim.createSpring(m3, m4);
```

**7.** Set Mass and Spring Properties

After creating the masses and springs it is possible to set custom properties for each of them. This tutorial achieves a visually accurate bouncing tetrahedron motion by modifying the properties of the springs and leaving the masses default properties unmodified. Specifically, the user will employ the ```default RestLenght()``` and ```setSpringConstant()``` functions. 

Loch uses the minimun ```DeltaT``` (mass property) found in the simulation to determine the simulation's time resolution. In this tutorial the minimun DeltaT is set by using the ```sim.setMassDeltaT``` function, which sets all of the masses' ```DeltaT```.  

Note: the user may choose to modify the mass properties instead or use a combination of mass and spring custom properties to achieve a similar motion to the one resulting from this tutorial.

The spring properties and simulation time resolution can be changed by adding the following lines of code:
```c++
//Set Properties
sim.defaultRestLength(); //Set the springs' rest length to the initial distance between masses
sim.setSpringConstant(10000); // Spring constant [N/m]
sim.setMassDeltaT(0.0001); //Simulation Time resolution [s]
```

**8. Create a ground contact to simulate the ground plane**

After fully defining the simulation object, that is, the tetrahedron, the user may choose to define contact or constraint conditions. In this tutorial, a plane contact defined at z=0 will be used to simulate a gorund plane. 

Said ground plane can be defined by adding the following line of code: 
```c++
//Create a ground contact
Plane * p = sim.createPlane(Vec(0, 0, 1);
```

Note: Unline constraint elements, which need to be defined and associated to masses, Contacts only need to be defined in order to work.

**9. Set up the simulation runtime** 
Having finished setting all of the simulation elements, the user may choose to set a duration and start the simulation. A simulation runtime (how long the simulation will run for in virtual time) can be set by creating a runtime double variable. 

The simulation may be scheduled and first run by adding the following lines of code:

```c++
//Run Simulation
double runtime = 20; // Simulation will stop afer 20s
sim.run;
```

**10. Compile and run**  
Once the code is finished, the user may choose to compile the graphics or non graphics branch of the project and run the output executable manually. 

## Result 

