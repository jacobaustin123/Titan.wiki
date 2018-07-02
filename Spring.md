## Description
Springs connect masses together and exert forces on them according to Hooke's Law:

```
F = -k * (delta_x) ^ 2 
```
## Properties
``` c++
double _k;  // Spring constant [N/m]

double _rest; // Rest length [m] 

CUDA_MASS * _left; // Pointer to mass 1 

CUDA_MASS * _right; // Pointer to mass 2 
```
## Methods 

### Set 

``` c++
setForce() // Adds force to both masses attached to the spring 

setk(double k) // Sets k [N/ms]

setRestLength(double rest_leght) // Sets rest length 

setLeft (Mass * left) // Sets left mass 

setRight(Mass * right) // sets right mass

setMasses(Mass * left, Mass * right) // sets left and right masses 
```

### Get
``` c++
getForce() // returns Force  
```