## Arcitechture
The core architecture is based on a behavior tree operating on a robot interface object. This object is bit open ended so the tasks can use it to communicate (by storing values that other tasks read). 
The robot interface object acts as a hardware abstraction layer. High level tasks store data that the low-level tasks interpret to the robot. Similarly low-level tasks read the sensors an place values to the robot interface object thus hiding the conrete robot from high-level behavior. 
Instead of concrete robot the low level can be implemented by a simulation or a remote control channel. This makes it possible to test robot in simulation or control actual robot without deploying the high-level code. 
The robot-simulator channel is the same as remote-robot channel. Thus the robot in remote control doesn't know whether the controller is human. 

