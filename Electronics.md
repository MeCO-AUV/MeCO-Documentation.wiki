[Home](Home) | [Hardware Specifications](Hardware-Spec) | [Software Packages](Software-Packages) | [Api-DOCS](Api-DOCS) 

# Electronics in MeCO

MeCO has 4 main components when it comes to its electronics package. We have the main Power System, Sensing Suite, Motion Suite, and Onboard Computing Suite. All of these components work together to build MeCO's functional capabilities. We designed these components in a modular fashion, with the idea of being able to upgrade components without having to redesign a large chunk of the system. ROS2 is our framework of choice as it facilitates seamless communication between multiple nodes (*or components in our case*). 

- [Component Schematic & Wiring Diagrams](#component-schematic-diagram)
- [Power Distribution System](#power-distribution)
- [Onboard Computing & Microcontrollers](#onboard-computing--microcontrollers)
- [Vision System](#vision-system)

# Component Schematic Diagram

<p align="center">
  <img src="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/SystemDiagramLabeled.png" width="100%"]>
  <br>
  <em>Electronic Connections Architecture</em>
</p>

> This is the general guide for the connections in MeCO. This is not the wiring setup we used in our version of MeCO, but the connections are the same.

## MeCO Wiring Diagram
<p align="center">
  <img src="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/SystemDiagramWide.png" width="100%"]>
  <br>
  <em>Electronic Connections Implementation on MeCO</em>
</p>

> The above diagram is a guide to how we wired MeCO. Since there are connections across tubes, we used high-bandwidth ethernet cables. These are the purple lines in the diagram. These cables are then sent from the center tube to the side tubes to facilitate communication between the microcontrollers and the OCU (*onboard computing unit*).

# Power Distribution

MeCO's electronics are powered by two voltage distribution systems: a 16V system from 4s LiPo batteries for high-power components like motors, and a 5V system using step-down converters for low-power electronics and sensors. Each side tube contains two 4s LiPo batteries, providing 385 Wh of total power capacity. A custom magnetic switch in the center tube controls the side tube power relays, allowing power cycling while maintaining waterproofing. The center tube also houses a 5V buck converter for the microcontrollers and other low-voltage systems.

[<img src="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/battery.jpg" width="350"/>](https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/battery.jpg) | [<img src="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/fuse-block.jpg" width="350"/>](https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/fuse-block.jpg) | [<img src="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/relay.jpg" width="350"/>](https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/relay.jpg) | [<img src="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/buck-converter.jpg" width="350"/>](https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/buck-converter.jpg) | [<img src="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/5V-PDB.jpg" width="350"/>](https://github.com/MeCO-AUV/MeCO-Documentation/MeCo-Docs/blob/main/images/5V-PDB.jpg)
:--:|:--:|:--:|:--:|:--:
16V Batteries | Fuse Block | Relay | Buck Converter | 5V Power Distribution 

> We will be updating the Power System onboard MeCO, so refer back to this page if you would like to update your version of MeCO with an upgraded power system. 


# Onboard Computing & Microcontrollers

The main computing system in MeCO is an NVIDIA Jetson Orin NX1. Motor, display, and sensor communications are off-loaded to four Teensy 4.1 microcontrollers. Two Ethernet switches serve as the central communication hub in the network system, connecting the Jetson, Control Teensy, Display Teensy, external tether, and port/starboard tube microcontrollers.

[<img src="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/orin.jpeg" width="350"/>](https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/orin.jpeg) | [<img src="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/teensy-41.jpg" width="350"/>](https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/teensy-41.jpg) | [<img src="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/ethernet-switch.jpg" width="400"/>](https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/ethernet-swtich.jpg) 
:--:|:--:|:--:
Jetson Orin | Teensy 4.1  | Ethernet Switch 

# Vision System

MeCO's vision system consists of the ZEDMini (ZED-M) Stereo Camera, with a 65 mm stereo baseline and 8.5 mm 4MP CMOS sensor array. It's affixed to the main electronics board in the center tube and connected to the Nvidia Jetson Orin NX via USB-C for image transfer. Stereo vision enables distance estimation between MeCO and subjects, crucial for a safe diver approach and scene understanding. The tri-tube design allows expansion to wide-baseline stereo by inserting cameras in the side tubes.

<div align="center">

[<img src="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/meco-electronics-zed.png" width="600"/>](https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/meco-electronics-zed.png) | [<img src="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/zed-cam.png" width="350"/>](https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/zed-cam.png) 
:--:|:--:
Zed Mini Placement | Zed Mini

</div>

> MeCO was designed to host 2 pairs of stereo cameras. One of those cameras would have a narrow baseline (*the Zed Mini serves this purpose*), and the other pair would have a wide baseline. Currently, MeCO only runs a narrow-baseline camera, but we have plans to add a wide-baseline stereo camera setup in the future. 
