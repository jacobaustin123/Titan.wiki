## Description
Springs connect masses together and exert forces on them according to Hooke's Law:

```
F = -k * (delta_x) ^ 2 
```
## Properties
``` c++
double _k;  // Spring constant [N/m]
double _rest; // Rest length [m] 
```

## Methods 

``` C++

setLeft (Mass * left) // Sets left mass 
setRight(Mass * right) // sets right mass

setMasses(Mass * left, Mass * right) // sets left and right masses 
```

These methods set the left and right masses, respectively, and are required to handle reference counting.