# Bouncing Tetrahedron 

## Description 
Bouncing tetrahedron on a plane. 


## Code Example 
``` c++   
//Compute Tetrahedron mass coordinates
double L = 7; //Side length
double R = tan( (30 * PI/180 )) * L/2; // Base triangle y coordinate
double D = sqrt(pow((L/2),2) + pow(R,2)); // Base triangle hypotenuse 
double H = sqrt(pow(L,2) - pow(D,2)); // Tetrahedron Height
    
// Create Masses 
Mass * m1 = sim.createMass(Vec(L /2 , -R , 10));
Mass * m2 = sim.createMass(Vec(-L/2, -R, 10));
Mass * m3 = sim.createMass(Vec(0, D, 10));
Mass * m4 = sim.createMass(Vec(0.1, 0, 10 - H));

// Create Springs 
Spring * s1 = sim.createSpring(m1, m2);
Spring * s2 = sim.createSpring(m2, m3);
Spring * s3 = sim.createSpring(m3, m1);
Spring * s4 = sim.createSpring(m1, m4);
Spring * s5 = sim.createSpring(m2, m4);
Spring * s6 = sim.createSpring(m3, m4);

//Set Properties
sim.defaultRestLength(); //Set the springs' rest length to the initial distance between masses
sim.setSpringConstant(10000); // Spring constant [N/m]
sim.setMassDeltaT(0.0001); //Simulation Time resolution [s]

//Create Plane and ground constraint
Plane * p = sim.createPlane(Vec(0, 0, 1);

//Run Simualtion
double runtime = 20; // Simulation will stop afer 20s
sim.run;
```

# Cantilever Beam

## Description 

Cantilever beam with fixed side bending due to gravity.

## Code example 

``` c++
// Create Cantilever beam object 
Beam * b1 = sim.createBeam(Vec(0, 0, 15), Vec(30, 10, 5), 30, 10, 5);

// Set Spring Properties 
sim.setSpringConstant(10000);
sim.setMassDeltaT(0.0001);

//Create Plane Contact 
Plane * p = sim.createPlane(Vec(0, 0, 1), 0); // add a constraint (can't go below plane z = 0)

//Run Simulation
double runtime = 20; //Simulation will stop afer 20s
sim.run;
```