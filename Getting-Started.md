# Getting Started

## **Basic Concepts** 

### **Environment** 
PLoch runs simualtions in  virtual, closed spaces with floating point coordinate resolution and size. Coordinate spaces are not explicitly defined in memory. Instead, coordinate points relevant to the simulation are stored in memory associated to the objects occupying them.  

### **Masses** 
The simplest discrete simulation elements. Point masses have individual physical properties (mass, position, velocity, acceleration) and can be affected by forces exerted by different sources. 

Once one or more masses have been created and the simulation environment has been defined, the user may run the simulation to obtain physical information about the configuration's response to the environment. 

### **Springs** 
Springs connect pairs of masses together and apply Hooke forces. 

### **Lattices** 
Masses connected by springs may belong to continuous groups of connected elements, or “lattices”. Modifications applied to lattices affect all masses and springs belonging to it, enabling intuitive control of complex simulations. Users may create a lattice by first initializing the lattice object and then associating associating masses and springs to it.
 
### **Forces** 

Forces in Ploch are defined by 3D vectors and affect masses during the simulation. Forces can be a result of several interactions:
* Mass-Spring Hooke’s forces due to Springs connecting masses
* Mass interactions with contact elements  
* Global accelerations (i.e. gravity) set up by the user

### **Contacts** 
Contacts are predefined simulation elements that apply forces to masses when certain positional requirements are met. Contact elements only need to be initialized to start working.

Contacts included in PLoch:

* **Plane:** Applies a normal force based on the masse’s displacement after breaching one face of the plane. 

* **Sphere:** Applies a normal force based on the masses’ displacement after breaching the sphere’s surface. 

### **Constraints** 

Constraints are positional limitations imposed on masses. Constraints need to be initialized and then associated to masses in order to work.

Constraints included in PLoch:

* **Anchor :** Fixes the mass to one position.
* **Direction :** Constraints the movement of masses to one direction only. 

* **Plane:** Constraints the movement of masses to a plane. The plane is defined by a normal vector and and the masse’s position at the time of its application. 

### **Time**

## Dynamic Simulations 

PLoch enables dynamic simulations through modifications of the simulation data mid-run. These changes can either be spontaneous or scheduled to take place at specific points in the simulation timeline. Additionally, the user retains control of the CPU  after the simulation has started. PLoch runs simulations on the GPU in parallel to the user thread on the CPU, enabling retrieval, analysis and modification of the simulation data at any point in time. 

Users may engage in the following actions during a hot run:

* Retrieval of simulation data (getters)
* Modification of simulation data (setters)
* Independent CPU activity from PLoch (data analysis)



