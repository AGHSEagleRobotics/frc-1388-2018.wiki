This is a list of resources available to the controls team.  These resources come in many forms - software tools; sensors, actuators and controllers; etc.

## Software tools

* **Eclipse** - An [Integrated Development Environment](https://en.wikipedia.org/wiki/Integrated_development_environment) which includes most of what you'll need to write robot code in C++ or Java

* **RobotBuilder** - A tool which helps create the framework for your robot code, including commands and subsystems

# Robot Hardware
## Controller
The controller used for FRC robots in the 2018 season is the [RoboRIO](http://wpilib.screenstepslive.com/s/currentCS/m/getting_started/l/599672-frc-control-system-hardware-overview).
The RoboRIO is the computer that runs the robot code, receives input from robot sensors, the operators and the Field Management System, and controls the actuators that effect robot movement.

## Sensors, Actuators and Controllers
### Sensors
Sensors are devices which measure something, and provide input data to the [robot controller](#controller).

* **Limit switch** - A binary switch (open or closed) which is typically used to determine when an object (robot component or object being handled by the robot) has reached a fixed position.

* **Encoder** - Common name for a [rotary encoder](https://en.wikipedia.org/wiki/Rotary_encoder).  This is a device that measures rotation of a shaft or axle, and can provide position or speed information to the [robot controller](#controller).

### Actuators and Controllers
Actuators are any device on the robot that causes movement.  Examples include motors, servos, pneumatic cylinders, etc.  
Controllers are devices which the [robot controller](#controller) uses to control the actuators.  Examples include motor controllers, relays, etc.

* **Motor controller** - A device which accepts commands from a [controller](#controller), and converts those commands to a higher power output which powers a motor.