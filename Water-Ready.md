[Home](Home) | [Hardware Specifications](Hardware-Spec) | [Software Packages](Software-Packages) | [Api-DOCS](Api-DOCS) 

# Getting MeCO Water Ready

<p align="center">
<table align="center">
<tr>
<td>
<p align="center">
<img src="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/meco_glamor_enhanced.png" alt="MeCO glamour" width="740" height="400" style="border:5px solid black;">
</p>
<p align="center">
<em>MeCO Underwater</em>
</p>
</td>
</tr>
</table>
</p>

## Step by Step Guide

This guide will detail the step-by-step procedure for getting MeCO water ready. These steps are essential for MeCO to operate efficiently and safely underwater without encountering leaks or incorrect ballasting. Since MeCO is a large robot, it may need to be reassembled on-site. TODO: Refer to the *Travel-guide* for those instructions. 

- [Step 1: Ballast & Battery](#step-1-ballast--battery)
- [Step 2: Center Tube](#step-2-center-tube)
- [Step 3: Side-Tubes](#step-3-side-tubes)
- [Step 4: Thruster Configuration](#step-4-thruster-configuration)
- [Step 5: Proteus and Vacuum Seal](#step-5-proteus-and-vacuum-seal)
- [Step 6: Miscellaneous](#step-6-miscellaneous)

## Step 1: Ballast & Battery

The first step is to ensure the weights are in place, and the side-tube batteries are installed:

> Make sure to place the weights evenly.

<table> <tr> <td> <p align="center"> <a href="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/battery-2.png"> <img src="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/battery-2.png" width="55%"/> </a> </p> <p align="center"> <em>Side-tube Ballast</em> </p> </td> <td> <p align="center"> <a href="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/battery-1.png"> <img src="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/battery-1.png" width="55%"/> </a> </p> <p align="center"> <em>Battery Orientation</em> </p> </td> </tr> <tr> <td> <p align="center"> <a href="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/battery-ballast.png"> <img src="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/battery-ballast.png" width="50%"/> </a> </p> <p align="center"> <em>Complete Battery Modules</em> </p> </td> <td> <p align="center"> <a href="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/battery-comparison.png"> <img src="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/battery-comparison.png" width="50%"/> </a> </p> <p align="center"> <em>Fresh Water vs Salt Water</em> </p> </td> </tr> </table>

> For fresh water we have 2 weights on both sides of the holder. For salt water, we have an extra weight on one side of the battery holder.

This is what the center tube weights should look like:


<table> <tr> <td> <p align="center"> <a href="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/ballast-center.png"> <img src="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/ballast-center.png" width="55%"/> </a> </p> <p align="center"> <em>Center-Tube Weights</em> </p> </td> <td> <p align="center"> <a href="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/ballast-center-2.png"> <img src="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/ballast-center-2.png" width="55%"/> </a> </p> <p align="center"> <em>Weight Placement</em> </p> </td> </tr>  </table>


## Step 2: Center tube

We will start with the center tube installation before we install the side tube internals. This works better for our configuration, if you have MeCO set up differently, you can change the order of installation.

<table> <tr> <td> <p align="center"> <a href="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/center-install.png"> <img src="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/center-install.png" width="70%"/> </a> </p> <p align="center"> <em>Install the MDF</em> </p> </td> <td> <p align="center"> <a href="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/center-install-3.png"> <img src="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/center-install-3.png" width="70%"/> </a> </p> <p align="center"> <em>Seal the Rear</em> </p> </td> </tr>  </table>

> Make sure to align the main MDF board so that it is parallel to the floor. You can check the cameras in the front to make sure it is aligned correctly. 

We also want to ensure that a 9-volt battery is attached to the magnetic switch system. Lastly, after installation, you can add the pressure seal cap. The cap will allow you to vacuum seal the tube. 

<table> <tr> <td> <p align="center"> <a href="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/9volt-battery.png"> <img src="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/9volt-battery.png" width="50%"/> </a> </p> <p align="center"> <em>9V Battery</em> </p> </td> <td> <p align="center"> <a href="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/pressure-seal.png"> <img src="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/pressure-seal.png" width="55%"/> </a> </p> <p align="center"> <em>Pressure Seal Cap</em> </p> </td> </tr>  </table>

## Step 3: Side-Tubes

Now we can move on to the side-tubes. The side-tube installation is a little more complex as there are HREye modules in the front of each of the tubes. They need to be connected to the teensy located on the MDF board. We also need to connect the battery to the main MDF board. 

<table> <tr> <td> <p align="center"> <a href="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/HRI-wires.png"> <img src="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/HRI-wires.png" width="55%"/> </a> </p> <p align="center"> <em>HREye Wires</em> </p> </td> <td> <p align="center"> <a href="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/HRI-teensy.png"> <img src="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/HRI-teensy.png" width="60%"/> </a> </p> <p align="center"> <em>HREye Teensy Connection</em> </p> </td> <td> <p align="center"> <a href="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/side-battery-connection.png"> <img src="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/side-battery-connection.png" width="80%"/> </a> </p> <p align="center"> <em>Battery Connection</em> </p> </td></tr>  </table>

> The batteries go in first. There is a slot at the bottom of the battery holders that allows the HREye wires to pass through to the MDF. Make sure to direct the wires through that slot and onto the Teensy on the MDF. 

Now we can go ahead with the rest of the installation. We can slide the main MDF into the tube, and seal the tube. 

<table> <tr> <td> <p align="center"> <a href="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/side-install.png"> <img src="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/side-install.png" width="75%"/> </a> </p> <p align="center"> <em>Side-Tube Installation</em> </p> </td> <td> <p align="center"> <a href="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/O-ring.png"> <img src="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/O-ring.png" width="80%"/> </a> </p> <p align="center"> <em> O Ring Seal</em> </p> </td> <td> <p align="center"> <a href="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/side-pressure-seal.png"> <img src="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/side-pressure-seal.png" width="60%"/> </a> </p> <p align="center"> <em>Pressure Seal Cap</em> </p> </td></tr>  </table>

> The yellow line on the first image shows the battery position, and the maroon line shows where the MDF goes. Once they are securely in place, attach the rear cap. Then you can add the O-ring to complete the seal. After that add the pressure seal cap.

## Step 4: Thruster Configuration

The next step would be to attach the thrusters. MeCO uses 5 thrusters: three are attached to a U-shaped bracket in the rear. We can attach this rear bracket to Picatinny rails on the frame. The other two thrusters can be attached similarly on the sides. 

<table> <tr> <td> <p align="center"> <a href="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/rear-thruster.png"> <img src="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/rear-thruster.png" width="55%"/> </a> </p> <p align="center"> <em>U Bracket Thruster Configuration</em> </p> </td> <td> <p align="center"> <a href="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/side-thruster-left.png"> <img src="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/side-thruster-left.png" width="60%"/> </a> </p> <p align="center"> <em> Left Thruster</em> </p> </td> <td> <p align="center"> <a href="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/side-thruster-right.png"> <img src="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/side-thruster-right.png" width="60%"/> </a> </p> <p align="center"> <em>Right Thruster</em> </p> </td></tr>  </table>

> The rear U-bracket should be attached at the 6th rung on the Picatinny rail. This ensures optimal thruster placement for unbiased motion. You can adjust the positioning based on how your MeCO responds to it.

## Step 5: Proteus and Vacuum Seal

The penultimate step would be to attach the Proteus Siren module to the underside of the robot. Siren needs to be placed on the exterior. After that, we can vacuum seal the tubes to ensure that the tubes cannot leak or come undone underwater. 

<table> <tr> <td> <p align="center"> <a href="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/proteus.png"> <img src="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/proteus.png" width="55%"/> </a> </p> <p align="center"> <em>Proteus Unit</em> </p> </td> <td> <p align="center"> <a href="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/vacuum-seal.png"> <img src="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/vacuum-seal.png" width="55%"/> </a> </p> <p align="center"> <em>Vacuum Seal</em> </p> </td> </tr>  </table>

> Proteus should be securely fastened underneath the robot. Remember to disconnect it prior to disassembling the center tube. The value pressure seal caps allow the attachment of the vacuum seal module. Refer to the image on the right.

## Step 6: Miscellaneous

The last step is to attach ballast weights wherever necessary. Due to MeCO's bulky design, there is no fixed ballasting configuration. 

<table> <tr> <td> <p align="center"> <a href="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/ballast-weight.png"> <img src="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/ballast-weight.png" width="75%"/> </a> </p> <p align="center"> <em>Ballast Weights</em> </p> </td> <td> <p align="center"> <a href="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/top-ballast.png"> <img src="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/top-ballast.png" width="75%"/> </a> </p> <p align="center"> <em> Top Ballast</em> </p> </td> <td> <p align="center"> <a href="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/bottom-ballast.png"> <img src="https://github.com/MeCO-AUV/MeCO-Documentation/blob/main/images/bottom-ballast.png" width="75%"/> </a> </p> <p align="center"> <em>Bottom Ballast</em> </p> </td></tr>  </table>

> Ballasting an AUV the size of MeCO is tricky. You will require some trial and error to get it right, and it is not necessary that our configuration will work for you. We have attached Picatinny rails in relevant places that allow you to adjust the position of the weights accordingly. We recommend dropping the robot in the water first or in a ballast tank to determine the optimal location of the weights. 