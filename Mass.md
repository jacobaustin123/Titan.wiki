## Description 

The simplest discrete unit in a simulation. Point masses are described by a set of material and kinematic properties and can be connected to each other by springs. They are affected by external forces. Masses also contain discrete simulation properties - a local time and time resolution - that ensure proper scheduling of events through redundancy and can change the simulation settings mid run for optimal performance and accuracy. 
  
## Properties

``` c++
double m; // mass in kg
double delta_t; // update interval
double T; // local time
Vec pos; // position in m
Vec vel; // velocity in m/s
Vec acc; // acceleration in m/s^2
Vec force; // force in kg m / s^2
Vec color; // color of mass, only included if graphics are included.
```
## Methods

``` C++
void addConstraint(CONSTRAINT_TYPE type, const Vec & v, double num);

void setDrag(double C);
void fix();
void unfix();

void clearConstraints(CONSTRAINT_TYPE type);
void clearAllConstraints();
```

The CONSTRAINT_TYPE is an enum which specifies the types of constraints which are allowed to be used. In particular, those include

* CONSTRAINT_PLANE: a constraint which forces the mass to stay in a certain plane specified by a normal vector. The double here functions as a coefficient of friction.
* CONTACT_PLANE: a contact constraint which forces the mass to stay in a half space specified by a normal vector and offset (same as the global Plane, ax + by + cz = d). 
* BALL: a contact constraint which forces the mass to stay in the outside of a ball with specified center vector and radius. 
* DIRECTION: a constraint which forces the mass to stay in a given line specified by a tangent vector. The double here functions as a coefficient of friction.