It is not possible to connect the serial ports of of the Intel® Aero Compute Board directly to the serial ports of most Arduinos.  The Aero Compute Board has 3.3v ports, while most Arduino ([Uno](https://store.arduino.cc/usa/arduino-uno-rev3) and [Mega](https://store.arduino.cc/usa/arduino-mega-2560-rev3)) have 5v ports. DO NOT CONNECT AERO SERIAL UART TO ARDUINO UNO THROUGH TX & RX PINS.  However, the  [Arduino Due](https://store.arduino.cc/usa/arduino-due) board has 3.3v ports and should be able to be connected directly to the Drone's telemetry port. Several other Arduino boards also have 3.3v inputs. A list of [Arduino boards](https://www.arduino.cc/en/Products/Compare) shows their voltages. Only the 3.3v boards can be connected to the drone's Telemetry port.

![Arduino Due](https://github.com/PhilippeDoucette/Intel-RTF-Drone-with-servo-control/blob/master/images/A000062_featured_2.jpg)

The pinout of the Telemetry port shows that a 3.3v serial port is available for use on pins 4 and 5.
![Telemetry Pinout](https://github.com/PhilippeDoucette/Flying-Robot/blob/master/images/Telemetry%20Port%20Pinout.png)


This step has not yet been completed.

