# clober_msgs
Clober Robot Hardware Standard Messages

*ROS Software Maintainer: [Clobot](http://wiki.ros.org/clobot)*

## Clober Github page

[Github for Clobot](http://github.com/CLOBOT-Co-Ltd/)

## Clobot e-Manual

- [Clobot e-Manual for Clober](https://app.gitbook.com/@clobot-git/s/clober-manual/)

## ROS Message Types

**Command.msg**\
Commanding message to control each motor via rpm.

**!ControllerState.msg**\
Controller status information for battery voltage, temperature, fault
conditions and emergency stop.

**Feedback.msg**\
Feedback message for controller and motor state

**!MotorState.msg**\
Motor status information for RPM motor encoder RPM value, actual
position by the encoder value, and current flowing through the motors.

## ROS Service Types

**Reset.srv**\
Service resetting each message
