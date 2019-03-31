One might wonder: Why create a quad-rotor with wheels? A wheeled robot that can fly is perhaps a different perspective than a quad-rotor with wheels. When this wheeled robot encounters an insurmountable obstacle, such as a fence, it flies over it.  

There are many good reasons to mix flight and ground modes.

* Low power consumption, therefore longer mission times.
* Safe operation near people and animals
* Clandestine operation
* Weather avoidance
* Ground element interaction
* Legal restrictions

A quad-rotor of this size is limited to about 15 minutes of flight time. If the vehicle can land and operate using wheels, the mission time is greatly extended.  Loitering becomes a viable mission phase during which the vehicle can move about while consuming low power. 
![Quad Image](https://github.com/PhilippeDoucette/Flying-Robot/blob/master/images/IMGP1501.JPG)

The goal is to turn an Intel Ready-to-Fly Drone into a full robot.  The drone comes with advanced Intel RealSense cameras, but lacks an easy way to control servos, stepper motors, and the vast array of electronic sensors available.  By connecting an Arduino to the drone, many types of devices can then be controlled by the drone AI. An additional benefit is that a lot of the possessing needed to do pulse width modulation for servos and read loops for sensors are off-loaded from the drone's main computer.

The robot is interconnected via the internet to data-center servers that perform computationally intensive tasks, such as voice command recognition. A client/server network facilitates many robots interacting with shared servers at a distant location.



 


 
