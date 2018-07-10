## ```start(double t)```
### **Description** 
Starts the simulation setiing the global time of the simulation ```T``` to 0 . Also initiates the graphics kernels needed for graphics branch (optional). Optional argument: duration of the simulation ```t``` (can be specified separately later by manually creating a breakpoint using ```setBreakpoint```). 

## ```stop()```
### **Description** 
Stops the simulation indefinitely.

## ```pause(double t)```
### **Description** 
Pauses the user thread until time ```t```. 

## ```resume()```
### **Description** 
Resumes the GPU thread. 
### **Sample Code**

## ```time()```
### **Description** 
Returns the simulation global time. 
### **Sample Code**
```c++
sim.start();
while (time() < 5.0){
    ...
}
t = time();
t: 5.0
```
## ```wait(double t)```
### **Description** 
Pauses the user thread for ```t``` seconds.  
### **Sample Code**
```c++
sim.start(); //start simulation
sim.wait(5.0); //pause user thread for 5 seconds
t = time();
t: 5.0
```
## ```waitUntil(double t)```
### **Description** 
Pauses the user thread until time ```t```.  
### **Sample Code**
```c++
sim.start(); //start simulation
sim.wait(2.0) //pause the user thread 2 seconds 
sim.waitUntil(5.0); //pause the user thread until t = 5 seconds
t = time();
t: 5.0
```
## ```waitForEvent(double t)```
### **Description** 
Pauses the user thread until the next breakpoint.  
### **Sample Code**
```c++
sim.start(); //start simulation
sim.setBreakpoint(10.0);
sim.waitForEvent(); //pause user thread until next breakpoint;
t = time();
t: 10.0
```
## ```running()```
### **Description** 
Returns the simulation's running status.
### **Sample Code**
```c++
bool a;

sim.start(); //Simulations starts 
a = sim.running(); 
a: true

sim.stop(); //Simulation stops
a = sim.running();
a: false
```
