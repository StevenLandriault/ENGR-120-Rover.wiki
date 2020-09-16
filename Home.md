# Rover Overview
The rover was built using vex robotics and programmed in ROBOTC.
## Objectives
* Identify and Orient itself in the direction of the desired sensor in a 2.29 x 2.29-meter area
* Navigate to the sensor with minimal disturbance to surroundings
* Return to predetermined point without disturbing the surroundings and signaling job completion
* Complete the task of lowering a clearing object of 50g to 450 g onto the sensor
* Perform task accurately
*Perform task as quickly as possible

## The Frame
The frame to the rover was made up of 10” x 8” chassis rails. A 3” x 8” holed platform is screwed underneath the frame. The vex cortex rests on the holed platform.

## The Driving Mechanism
The driving mechanism of design 2 is a 4-wheel, 6 gear system. The wheels are located on the outer frame between the middle of the fame and the outer edge. The 4” vex wheels are riveted onto the 10” chassis rail. The 2 vex 393 motors connect to the wheels by three 60 tooth gears. Each motor is attached to the right and left set of wheels respectively.

## The Dropping Mechanism
The object dropping mechanism consists of a single-arm, 3d printed parts, and one vex 393 motor. The arm is made up of two 8” chassis bars, screwed onto the front 8” chassis bar of the frame. Between these chassis bars is a third 8” chassis that extends out parallel to the ground. The 3d printed parts screw onto the chassis bar that is parallel to the ground. The part consists of a hollow box with a motor holster on top, and a 3” axel connects the motor to a lower platform.

The lower platform rotates to allow for the object contained in the box to fall onto the target sensor.

## Sensors
The rover houses the following sensors:
* 1 Phototransistor - For detecting the location of the target sensor
* 2 Ultrasonic sensors - For frontal collision detection
* 2 limit switches - For side collision detection

## Electrical Systems
The electrical system of the rover consists of the main vex microcontroller that connects to the various motors, sensors, and switches via motor ports, analog ports, and digital ports.

## Software Systems
The robot operates on ROBOTC, the various code for the robot can be found in the Code section.