
[Home](Home) | [Hardware Specifications](Hardware-Spec) | [Software Packages](Software-Packages) | [Api-DOCS](Api-DOCS) 

Get started with programming your MeCO Robot. The MeCO robot is a field-capable, open-source autonomous underwater vehicle designed for companion robotics and research applications. The system currently uses an NVIDIA Jetson Orin NX devkit as its main computing platform. Ubuntu 22.04 is the latest available release on this class of Jetson devices. On the MeCO robot, the Jetson runs all of the high-level computing tasks, from vision processing and navigation to decision-making and system coordination. The Teensy 4.1 microcontroller interfaces with low-level electronics, including the OLED screens, sensors, and thrusters. The Jetson uses ROS 2 Humble and MicroROS to communicate with the Teensys, creating a distributed system that combines computational power with real-time reliability.


### Quick Links:

1.  [Installation Guide](Installing-Ubuntu-on-the-Jetson)
2.  [Setting Up Cameras](Setting-Up-the-Cameras)
3.  [Setting Up MeCO ROS 2 Workspace](ROS2-Guide)

<br>

## Understanding the MeCO Architecture

The MeCO system uses a distributed computing model that separates high-level intelligence from low-level control. The Jetson Orin NX handles computationally intensive tasks like computer vision and path planning, while the Teensy microcontrollers handle time-critical sensor readings and thruster commands with deterministic timing. Communication between these layers happens through micro-ROS, which extends the ROS 2 ecosystem to microcontroller-class devices.

At the heart of the system sits the Jetson Orin NX, running Ubuntu 22.04 and ROS 2 Humble. The Jetson directly interfaces with two USB devices: a Zed Mini stereo camera for vision and depth perception, and a SIREN transducer for acoustic communication. These sensors connect directly because they require high bandwidth and benefit from the Jetson's processing power.

<p align="center">
  <img src="https://github.com/MeCO-AUV/.github/blob/main/profile/images/architecture.png" alt="Communication Pipeline" width="1200">
  <br>
  <em>Figure 1: Communication pipeline architecture.</em>
</p>

<br>

The diagram above illustrates how data flows through the MeCO system. The Jetson Orin NX serves as the central hub, running the micro-ROS agent that bridges standard ROS 2 and the micro-ROS nodes on the Teensys. The Ethernet switch provides a star topology, allowing each Teensy to communicate independently with the Jetson.

Sensor data from the IMU, pressure sensors, and echosounder travels from the Teensys through the Ethernet switch to the Jetson for processing. Commands flow in the opposite direction: the Jetson's control nodes publish thruster commands and display updates, which the appropriate Teensy microcontrollers receive and execute. On the Jetson, standard ROS 2 nodes handle complex tasks, while micro-ROS nodes on the Teensys provide a minimal interface optimized for microcontrollers.


## Key Components

The Zed Mini camera provides stereo vision for depth perception and object detection. The IMU tracks orientation and motion for state estimation. Pressure sensors monitor depth, while the echosounder detects obstacles and maps the seafloor. The SIREN transducer enables acoustic communication underwater, where radio is ineffective. Multiple thrusters provide six degrees of freedom non-holonomic control, allowing for complex underwater maneuvers. OLED displays provide a user interface without requiring external connections.

## The Software Stack

The software runs on ROS 2 Humble, built from source for optimal Jetson performance. The micro-ROS agent bridges standard ROS 2 DDS communication with micro-ROS nodes on the Teensys. Custom packages organize functionality into logical components: core packages for initialization, hardware packages for sensor and thruster interfaces, control packages for algorithms, navigation packages for path planning, and perception packages for camera and sonar processing.

## Setting Up Your Development Environment

Setting up your development environment involves two main steps: installing Ubuntu 22.04 on the Jetson Orin NX, then configuring the ROS 2 workspace. The installation prepares your Jetson with the operating system and tools. The workspace setup builds ROS 2 from source, configures micro-ROS for Teensy communication, and integrates all MeCO software packages.

## Prerequisites

You'll need the Jetson Orin NX devkit, a host computer running Ubuntu for flashing, an NVME SSD, four Teensy 4.1 microcontrollers, an Ethernet switch, a Zed Mini camera, and a SIREN transducer. Basic Linux command line familiarity and robotics concepts are helpful. The guides walk you through each tool as needed. 

After setup, you can write ROS 2 nodes that interact with all sensors and thrusters, develop navigation algorithms, implement computer vision, create autonomous behaviors, or add new capabilities. The modular architecture allows independent development of system components. Systemd services ensure automatic startup for field deployment, supporting both research and operational missions.

---

**Ready to begin?** Start with the [Installation Guide](Installing-Ubuntu-on-the-Jetson) to set up Ubuntu 22.04 on your Jetson Orin NX. 