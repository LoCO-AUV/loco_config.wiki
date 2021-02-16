# Guidelines for bench operation

When running on the bench, LoCO individual systems can be tested or worked with. As the robot is modular, it is not difficult to remove the computing pieces or use alternate power sources(i.e. wall plug rather than battery). 
# Using thruster system out of water
Use BlueRobotics recommendations when running thrusters outside of water. See [here](https://bluerobotics.com/learn/t100-thruster-usage/) for details. 

## Working with individual components
* Individual systems, such as the RPi and Jetson, can be removed from the MDF to make it easier to use with a mouse/keyboard or monitor. They can also be attached to power sources alternative to the LoCO batteries. 
* Cameras can also be removed from the MDF and used with alternative computing sources for testing purposes.   

## Working on Robot system as a whole
When running LoCO on the bench, the MDF's can be removed from the tubes for ease of access to internal systems. 
System set-up will then be the same as in-water deployment: 
1. Check cable connections within and between tube systems.
2. Connect the batteries, using battery beaks to watch voltage levels. 
3. [Power](Computing-System-Preparations##powering-up-and-expected-boot-up-sequence) LoCO.
4. Tether or SSH can be used to connect to the individual computing systems.\
**Follow recommendations if testing thruster system.** 
