**NOTE** As of January 2025, we recommend the skeletonized parts shown at the bottom of this page.

The list of external structure parts needed for LoCO is below. Using the tips from the [general fabrication instructions page](Fabricating-Structures), fabricate these parts with a 3D printer and laser cutter, then have them prepared for assembly into the full robot (instructions for which follow later).

# 3D Printed Parts

### 1 x Back Thruster Support
CAD - [Back Thruster Support](../blob/main/models/SolidWorks/BackThrusterSupport.SLDPRT)  
STL - [Back Thruster Support](../blob/main/models/STLs/BackThrusterSupport.STL)

<img src="../raw/main/models/images/BackThrusterSupport.PNG" alt=""/>

Holds the two rear thrusters and attaches to one of the center braces. 1/4-20 bolts are used to connect it to the center braces and the thruster mounts. 

### 2 x Center Braces
CAD - [Center Braces](../blob/main/models/SolidWorks/ClampConnectionLarge.SLDPRT)  
STL - [Center Braces](../blob/main/models/STLs/ClampConnectionLarge.STL)

<img src="../raw/main/models/images/ClampConnectionLarge.PNG" alt=""/>

Connects the two tubes together with M4 bolts to the aluminum tube clamps, and 1/4-20 bolts to the external structure and thruster mounts.

### 3 x Thruster Mount
CAD - [Thruster Mount](../blob/main/models/SolidWorks/ThrusterMount.SLDPRT)  
STL - [Thruster Mount](../blob/main/models/STLs/ThrusterMount.STL)

<img src="../raw/main/models/images/ThrusterMount.PNG" alt=""/>

Attaches to the T100 thrusters with M3 screws and attaches to the frame of the robot with 1/4-20 bolts.

# Alternative Using Skeletonized Parts and Heatset Inserts
The reasons for these parts are
1. They are more robust. The curvature reduces strain on the T-Bar when lifting from the aft-section.
2. The T-Bar provides a 1/4-20 heatset slot for using an eye bolt, which can be configured to clip the tether to the T-Bar, reducing strain on the penetrator connection.
3. M6 heatset inserts are easier to deploy in the field.
4. The honeycomb structure is very strong and permits water passthrough, which minimizes the amount of water absorbed by the 3D material.

### x 1 Honeycomb T-Bar
Part - [LoCO_TBar](https://github.com/LoCO-AUV/loco_config/tree/main/models/SolidWorks/LoCO_TBar.SLDPRT)

STL - [LoCO_TBar](https://github.com/LoCO-AUV/loco_config/blob/main/models/STLs/LoCO_TBar.STL)

![](https://github.com/LoCO-AUV/loco_config/blob/main/img/LoCO_TBar.png)

### x 2 Central Supports
Part - [LoCO_CentralSupport](https://github.com/LoCO-AUV/loco_config/blob/main/models/SolidWorks/LoCO_CentralSupport.SLDPRT)

STL - [LoCO_CentralSupport](https://github.com/LoCO-AUV/loco_config/blob/main/models/STLs/LoCO_CentralSupport.STL)

![](https://github.com/LoCO-AUV/loco_config/blob/main/img/LoCO_CentralSupport.png)

### x 3 Thruster Mounts
Part - [LoCO_ThrusterMount](https://github.com/LoCO-AUV/loco_config/blob/main/models/SolidWorks/LoCO_ThrusterMount.SLDPRT)

STL - [LoCO_ThrusterMount](https://github.com/LoCO-AUV/loco_config/blob/main/models/STLs/LoCO_ThrusterMount.STL)

![](https://github.com/LoCO-AUV/loco_config/blob/main/img/LoCO_ThrusterMount.png)