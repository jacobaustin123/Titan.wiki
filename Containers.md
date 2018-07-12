## Containers

Containers the basis for a large number of performance optimizations in the library. Like getAll/setAll, they support get and set operations which are much more performant than individual get/set(Mass *) calls.

### ```Container * sim.createContainer()```

Creates an empty container object.

### ```void sim.deleteContainer(Container *)```

Deletes a container, deleting all the masses and springs it contains. Can be relatively slow for large objects, but is still faster than deleting individually.

### ```container.add(Mass *)```

Add a given mass to the container. Does not modify the mass in any way.

### ```container.add(Spring *)```

Add a given spring to the container. Does not modify the spring in any way.

### ```void sim.set(Container *)```

Pushes all masses and springs in the container to the GPU, overwriting the corresponding objects in memory. Orders of magnitude faster than setting them all individually. Similar to sim.setAll, but only for the specified masses.

### ```void sim.get(Container *)```

Pulls all masses and springs in the container from the GPU to the CPU, overwriting the corresponding objects in CPU memory. Orders of magnitude faster than getting them all individually. Similar to sim.getAll, but only for the specified masses