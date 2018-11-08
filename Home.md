## Goals
* Provide a rapid prototyping platfrom for quickly making simple robots: Tools and library
* Support ev3 but not be tied into the platform
* Clean code
* Usable as a library (or git submodule) within other projects

## Arcitechture
The core architecture is based on a behavior tree operating on a robot interface object. This object is bit open ended so the tasks can use it to communicate (by storing values that other tasks read). 
The robot interface object acts as a hardware abstraction layer. High level tasks store data that the low-level tasks interpret to the robot. Similarly low-level tasks read the sensors an place values to the robot interface object thus hiding the conrete robot from high-level behavior. 
Instead of concrete robot the low level can be implemented by a simulation or a remote control channel. This makes it possible to test robot in simulation or control actual robot without deploying the high-level code. 
The robot-simulator channel is the same as remote-robot channel. Thus the robot in remote control doesn't know whether the controller is human. 

## Roadmap
1. Feature parity with Hackathon code
   * Teleoperation
   * Line follower (Maze solution)
   * Pillars
   * Discs (Waiting for gyro angle)
   * Companion cube
   * EV3 hal with motors, bumpers, gyro and light
2. Improved simulation
   * Support for lines and walls
   * hal with motors, bumpers, gyro, light and ultrasound
3. New algorithms
   * Maze solver (wall follower)
   * Scan environment (pivot and record a measurement, find minimum/maximum)
   * Align to wall using ultrasound
   * Align to an edge with light sensor
4. Improved teleoperation
   * Visualise sensor readings
   * Log taking from GUI
   * Beacon to autodiscover robot IP
5. The future?
   * Complete ev3 hal with matching simulation hal
   * Simulator support for dynamics, sensor non-idealities
   * Remote debugger for behavior trees
   * hal for other robots, kinematic structures (ackermann, omnidrive)

