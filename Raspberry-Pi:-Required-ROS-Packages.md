The following ROS packages are required to be built on the Raspberry Pi.  You shouldn't have to do anything besides putting them in a catkin workspace, building them, and making sure that they're sourced. 

### Required Packages
* [mavros](https://github.com/mavlink/mavros), the MAVLink bridge for ROS.
* [robot_localization](https://github.com/cra-ros-pkg/robot_localization), a variety of robot localization nodes.
* [libuvc_camera](http://wiki.ros.org/libuvc_camera), ROS driver for libUVC cameras.
* [loco_description](https://github.com/loco-auv/loco_description), the URDF modeling and visualization of LoCO.
* [loco_config](https://github.com/loco-auv/loco_config), configuration files for LoCO computers.
* [loco_teleop](https://github.com/loco-auv/loco_teleop), the teleoperation controller.
* [loco_pilot](https://github.com/loco-auv/loco_pilot), the basic motion controller/autopilot.
* [loco_launch](https://github.com/loco-auv/loco_launch), Top level launch files.

