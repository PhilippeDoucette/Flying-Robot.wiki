The Intel® RTF Drone runs Ubuntu. The Ardino IDE is downloaded and installed directly on the drone. A mouse, keyboard, and an Arduino Uno or Mega are plugged into the drone's USB port via a multi-port hub. The drone can be used as a development workstation, and Arduino scripts can be uploaded and run. All the Arduino sample scripts will run, including those that control a servo. 

The Arduino example script controlling a servo wired to a Mega board:
![USB Connection to Arduino](https://github.com/PhilippeDoucette/Intel-RTF-Drone-with-servo-control/blob/master/images/20181116_184537.jpg)

This is not really meant to be the development environment. An Ubuntu laptop running Arduino IDE would be used to flash the Arduino board, which could then be plugged into the drone for final testing. The setup pictured is really meant to show that USB communication is feasible between the drone and the Arduino in a "Hello World" example.  

ROS Serial, running on the drone, would be programmed to use the same Linux serial port to communicate with the Arduino to control the servo.

During flight, the keyboard, mouse, and USB muti-port hub would be removed and the Arduino would be plugged directly into the drone. Two USB cables must be strung together to get from the drone to the Arduino. 

It may be possible to eliminate the two USB cables by connecting a 3.3v Arduino board to the serial port available in the [Telemetry Connector](https://github.com/PhilippeDoucette/Flying-Robot/wiki/Arduino-board-connection-to-RTF-Drone-Telemetry-port) on the drone. This will also be explored as a cleaner way to implement communication.