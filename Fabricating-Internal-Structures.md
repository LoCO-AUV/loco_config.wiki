The list of internal structure parts needed for LoCO is below. Using the tips from the [general fabrication instructions page](https://github.umn.edu/loco-auv/loco_config/wiki/Fabricating-Structures), fabricate these parts with a 3D printer and laser cutter, then have them prepared for assembly into the full robot (instructions for which follow later).

# 3D Printed Parts

### 1 x Reed Switch Holder
CAD - [Reed Switch Holder](../blob/main/models/SolidWorks/SwitchHolder.SLDPRT)  
STL - [Reed Switch Holder](../blob/main/models/STLs/SwitchHolder.STL)

<img src="../raw/main/models/images/SwitchHolder.PNG" alt=""/>

Holds the reed switch up against the side of the left tube.  Attaches to the MDF base with 8-32 x 3/4" machine screws and nylon locking nuts.  

### 1 x Magnet Holder Top
CAD - [Magnet Holder Top](../blob/main/models/SolidWorks/MagnetHolderTop.SLDPRT)  
STL - [Magnet Holder Top](../blob/main/models/STLs/MagnetHolderTop.STL)

<img src="../raw/main/models/images/MagnetHolderTop.PNG" alt=""/>

The top piece of the magnet holder.  Glued into the Magnet Holder Bottom piece.

### 1 x Magnet Holder Bottom
CAD - [Magnet Holder Bottom](../blob/main/models/SolidWorks/MagnetHolderBottom.SLDPRT)  
STL - [Magnet Holder Bottom](../blob/main/models/STLs/MagnetHolderBottom.STL)

<img src="../raw/main/models/images/MagnetHolderBottom.PNG" alt=""/>

The bottom piece of the magnet holder.  Holds a 11x11x11mm neodymium cube magnet.  Glued into the Magnet Holder Top piece.

### 1 x Raspberry Pi Pixhawk Holder
CAD - [Pixhawk Holder](../blob/main/models/SolidWorks/PIXHAWK-P-SHELF.SLDPRT)  
STL - [Pixhawk Holder](../blob/main/models/STLs/PIXHAWK-P-SHELF.STL)

<img src="../raw/main/models/images/PIXHAWK-P-SHELF.PNG" alt=""/>

Attaches to the Raspberry Pi with M2 self-tapping screw.  The Pixhawk is mounted on top with hook and loop tape.

### 1 x Orbitty Jetson Mount
CAD - [JetsonMount](../blob/main/models/SolidWorks/JetsonMount.SLDPRT)  
STL - [JetsonMount](../blob/main/models/STLs/JetsonMount.STL)

<img src="../raw/main/models/images/JetsonMount.PNG" alt=""/>

Holds the Orbitty and Jetson boards.  Attaches to the MDF base with M2 self-tapping screws.

### 8 x Battery Corner
CAD - [BatteryHolders](../blob/main/models/SolidWorks/BatteryHolders.SLDPRT)  
STL - [BatteryHolders](../blob/main/models/STLs/BatteryHolders.STL)

<img src="../raw/main/models/images/BatteryHolders.PNG" alt=""/>

4 of these pieces hold 2 batteries in place.  Attaches to the MDF base with 8-32 x 3/4" machine screws and nylon locking nuts.

### 1 x OLED Mount
CAD - [OLED Mount](../blob/main/models/SolidWorks/OLED_Mount.SLDPRT)  
STL - [OLED Mount](../blob/main/models/STLs/OLED_Mount.STL)

<img src="../raw/main/models/images/OLED_Mount.PNG" alt=""/>

Holds the OLED display in place above the cameras. Attaches to the base with M2 self-tapping screws.

### 1 x Plug Holder
CAD - [Plug Holder](../blob/main/models/SolidWorks/PlugHolder.SLDPRT)  
STL - [Plug Holder](../blob/main/models/STLs/PlugHolder.STL)

<img src="../raw/main/models/images/PlugHolder.PNG" alt=""/>

Connects the MDF base to the tube via the back plugs. Attaches to the MDF base via an 8-32 bolt, pressure fits onto the waterproofing plugs.


# Laser Cut Parts

<img src="../raw/main/models/images/MDFBaseLeft.PNG" alt=""/>

CAD Parts - [MDFBaseLeft](../blob/main/models/SolidWorks/MDFBaseLeft.SLDPRT) , [MDFBaseRight](../blob/main/models/SolidWorks/MDFBaseRight.SLDPRT)

CAD Drawings - [MDFBaseLeft](../blob/main/models/LaserCut/MDFBaseLeft.SLDDRW) , [MDFBaseRight](../blob/main/models/LaserCut/MDFBaseRight.SLDDRW)

Drawing PDFs - [MDFBaseLeft](../blob/main/models/LaserCut/MDFBaseLeft.PDF) , [MDFBaseRight](../blob/main/models/LaserCut/MDFBaseRight.PDF)

# Alternative Assembly Using 3D Printed Electronics Structure
The above works for those who have access to laser cutting or jigsaw equipment that can cut MDF material. However, our current recommended approach uses entirely 3D printed structures. This has the benefit of eliminating equipment requirements. However, the downside is this approach requires more hardware such as screws, spacers, and heatset inserts.

These are described below, along with corresponding hardware requirements

**Hardware requirements**
* M3 x 16 mm screws - McMaster-Carr (https://www.mcmaster.com/91292A115/)
* M3 x 12 mm screws - McMaster-Carr (https://www.mcmaster.com/91292A114/)
* M3 heatset inserts - McMaster-Carr (https://www.mcmaster.com/94459A130/)


A labeled view is shown below. There are four primary sections that need to be printed (Jetson, Battery, Teensy/HREye fore sections, and the HREye integrated camera mount.) These sections bolt together and form a concentric set of rings that protect the internal electronics from damage during sliding the electronics in and out of the tubes.


![](https://github.com/LoCO-AUV/loco_config/blob/main/img/LoCO_Side_View_Labeled.png)


### 2 x Jetson/Raspberry Pi Sections
CAD - [Jetson Section](https://github.umn.edu/loco-auv/loco_config/blob/master/models/SolidWorks/LoCO_Jetson_Section.SLDPRT)  
STL - [Jetson Section](https://github.umn.edu/loco-auv/loco_config/blob/master/models/STLs/LoCO_Jetson_Section.STL)

![](https://github.com/LoCO-AUV/loco_config/blob/master/img/LoCO_Jetson_Section.png)

This part houses the Jetson and Raspberry Pi in both the left and right tubes. It interfaces with the Blue Robotics 4" flange (old style). 

**Requirements for assembly:**
* x 4 M3 x 16 mm screws 

### 2 x Battery Sections
CAD - [Battery Section](https://github.umn.edu/loco-auv/loco_config/blob/master/models/SolidWorks/LoCO_Battery_Section.SLDPRT)  
STL - [Battery Section](https://github.umn.edu/loco-auv/loco_config/blob/master/models/STLs/LoCO_Battery_Section.STL)

![](https://github.com/LoCO-AUV/loco_config/blob/master/img/LoCO_Battery_Section.png)

This part houses the batteries in both the left and right tubes. It interfaces with the Jetson Section and the HREye Teensy Section. 

**Requirements for assembly:**
* x 3 M3 x 16 mm screws 
* x 4 M3 heatset inserts

### 2 x HREye Teensy Sections
CAD - [Teensy Fore Section](https://github.com/LoCO-AUV/loco_config/blob/master/models/SolidWorks/LoCO_Teensy_HREye_Fore_Section.SLDPRT)  
STL - [Teensy Fore Section](https://github.com/LoCO-AUV/loco_config/blob/master/models/STLs/LoCO_Teensy_HREye_Fore_Section.STL)

![](https://github.com/LoCO-AUV/loco_config/blob/master/img/LoCO_Teensy_HREye_Fore_Section.png)

This part contains the HREye Teensy and Trinkets for controlling the HREye systems. It is the front section that interfaces with the middle Battery Sections. 

**Requirements for assembly:**
* x 4 M3 x 12 mm screws 
* x 4 M3 heatset inserts

### 2 x HREye Mounts
CAD - [HREye Mounts](https://github.com/LoCO-AUV/loco_config/blob/master/models/SolidWorks/LoCO_HREye_Camera_Mount_New_Version_BlueRobotics_LowLight_Camera_Interface.SLDPRT)  
STL - [HREye Mounts](https://github.com/LoCO-AUV/blob/master/models/SolidWorks/LoCO_HREye_Camera_Mount_New_Version_BlueRobotics_LowLight_Camera_Interface.SLT)

![](https://github.com/LoCO-AUV/loco_config/blob/master/img/LoCO_HREye_Camera_Mount_New_Version_BlueRobotics_LowLight_Camera_Interface.png)

This part mounts the HREyes. It mounts to the Teensy HREye fore section.

**Requirements for assembly:**
* x 4 M3 heatset inserts

