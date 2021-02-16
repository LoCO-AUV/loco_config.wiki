The following ROS packages are required to be built on the Nvidia TX2.  You shouldn't have to do anything besides putting them in a catkin workspace, building them, and making sure that they're sourced. 

### Required Packages
* [libuvc_camera](http://wiki.ros.org/libuvc_camera), ROS driver for libUVC cameras.
* [loco_description](https://github.com/loco-auv/loco_description), the URDF modeling and visualization of LoCO.
* [loco_config](https://github.com/loco-auv/loco_config), configuration files for LoCO computers.
* [loco_launch](https://github.com/loco-auv/loco_launch), Top level launch files.
* [loco_menu](https://github.com/loco-auv/loco_menu), A menu used to communicate with the robot.
* [diver_following](https://github.com/loco-auv/diver_following), A diver detector CNN.
* [target_detection](https://github.com/loco-auv/target_detection), A target following package.
* [ar_recog](https://github.com/loco-auv/ar_recog), A package which does recognition of ARToolkit Tags.
