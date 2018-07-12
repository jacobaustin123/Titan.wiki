## Printing Data

### ```void printPositions()``` and ```void printForces()```

Print the positions and forces of masses. If the simulation is running, it will print data currently on the GPU. If the simulation is not running, it will print CPU data.

## Retrieving Object Pointers

### ```Spring * getSpringByIndex(int i)``` and ```Mass * getMassByIndex(int i)``` and ```Container * getContainerByIndex(int i)```

Pointers to created objects are stored in vectors, and can be accessed by indices which are assigned implicitly in the order of creation. Will throw an error if the index is out of bounds.
