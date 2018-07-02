## Description 

The simplest discrete unit in a simulation. Point masses are described by a set of material and kinematic properties and can be connected to each other by springs. They are affected by external forces. Masses also contain discrete simulation properties - a local time and time resolution - that ensure proper scheduling of events through redundancy and can change the simulation settings mid run for optimal performance and accuracy. 
  
## Properties

``` c++
double m; // mass in kg

double delta_t; // update interval

double t; // local time

double c; //drag coefficient

Vec pos; // position in m

Vec vel; // velocity in m/s

Vec acc; // acceleration in m/s^2

Vec force; // force in kg m / s^2

Vec color; // color of mass

std::vector<Constraint *> constraints; // vector of associated constraints 

int fixed; // is the mass position fixed?
```
## Methods

### Set
``` c++
setMass(m) // Sets mass to m in [kg] 

setPos(pos) // Sets mass’s position, where poss is an std:vec in [m].

setVel(vel) // Sets mass’s velocity, where vel is an std:vec in [m/s].

setAcc(acc) // Sets mass’s acceleration, where acc is an std:vec in [m/s^2]

setDelta(dt) // Sets mass’s local time step size, where dt is a double in [s]
```
### Get
``` c++
getMass() // Returns all Mass properties

time() // Returns local mass time

deltat() // Returns time resolution    

getPosition() // Returns mass position

getVelocity() // Returns mass velocity  

getAcceleration() // Returns mass acceleration 

getForce() // Returns force exerted on mass  

getDrag() //Returns drag coefficient 

isFixed() // Returns fixed condition
```