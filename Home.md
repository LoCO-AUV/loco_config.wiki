# LoCO AUV 1.0 Documentation

![](../blob/main/img/PerspectiveViewMiniBot.png?raw=true)
Welcome to the LoCO-AUV Wiki! Here, you'll find some basic information about LoCO's capabilities and licensing, assembly instructions, configuration instructions, and an operations manual.  We recommend reading in order first, then coming back to specifics you need later.

Please note that, as you can find in the [License information](License-Information), this is an open-source project. As such, we plan to release our updates and improvements to LoCO over time, we would like to see people submitting their own improvements and additions, and we hope to be helpful to people looking for help. However, we will **not provide commercial-level support for LoCO.** Due to the nature of the project, we cannot guarantee help or support for anyone who chooses to build their own LoCO, though we hope to create a mutually helpful and productive community around the robot. Thank you for your understanding.

### Basic Info
* [LoCO 1.0 Capabilities and Limitations](LoCO-1.0-Capabilities-and-Limitations)
* [Read Before Building](Read-Before-Building)
* [License information](License-Information)
* [A Note On Names](A-Note-On-Names)

### Assembly Instructions
The construction of the physical components of LoCO is somewhat non-ordered. You can do things in whatever order you want for the most part, though some things will depend on others. 

* [Design Improvements](Design-Improvements)
* [Parts List](https://docs.google.com/spreadsheets/d/11RAL1izb-2vowIL02kaq4gF_TOTkj6Aj5-3dBDbLE1U/edit?usp=sharing)
* [Fabricating Mounting Structures (General Instructions)](Fabricating-Structures)
  * [Internal Structures](Fabricating-Internal-Structures)
  * [External Structures](Fabricating-External-Structures)
* [Power System Assembly](Power-System-Assembly)
* [Thruster System Assembly](Thruster-System-Assembly)
* [Computing System Assembly](Computing-System-Assembly)
* [Networking Assembly and Tether](Networking-Assembly-and-Tether)
* [Sensor Assembly](Sensor-Assembly)
* [OLED Assembly](OLED-Assembly)
* [Enclosure Assembly (Left)](Left-Enclosure-Assembly-Instructions)
* [Enclosure Assembly (Right)](Right-Enclosure-Assembly-Instructions)
* [Final Assembly](Final-LoCO-Assembly)

### Configuration Instructions
Install the OS and configure all computing devices before placing the devices in the robot. We recommend installing software and configuring OS's, then testing each connected device individually, configuring the network and software, then placing the RPI and TX2 in the robot and performing in-situ tests.

* [Configuring the PixHawk](Configuring-the-PixHawk)
* [OS Installation and Configuration (RPI)](OS-Installation-and-Configuration-(RPI))
* [Software Installation (RPI)](Software-Installation-(RPI))
* [OS Installation and Configuration (TX2)](Configuring-The-NVIDIA-Jetson-TX2)
* [Software Installation (TX2)](Software-Installation-TX2)
* [Network Configuration](Network-Configuration)
* [Package-Specific Documentation Index](Package-Documentation-Index)

### Operations Manual
This portion of the documentation contains directions for use of a completed LoCO. 

* [Regular Maintenance](Regular-Maintenance)
  * [Batteries](Batteries-and-Charging)
  * [Data Offloading](Data-Offloading)
* [Bench Operation](Bench-Operation)
* [Transporting LoCO](Transporting-LoCO)
* [Sample Packing Lists](Sample-Packing-Lists)
* [Preparing for Deployment](Preparing-for-Deployment)
  * [General Deployment Concerns](General-Deployment-Concerns)
* [Field Operation Guide](Field-Operation-Guide)
* [Post-Deployment Operations](Post-Deployment-Operations)


