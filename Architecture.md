Skip to content
 
Search or jump to…

Pull requests
Issues
Marketplace
Explore
 
@pcaston 
6
0 0 AgileVentures/OPP_tracker
 Code  Issues 44  Pull requests 0  Projects 0  Wiki  Insights  Settings
Editing Architecture
 
Architecture
 
    
Edit mode:  

# Prototype System Architecture
## Over View
See the [System Glossary](https://github.com/AgileVentures/OPP_tracker/wiki/System-Glossary) for definitions of terms and acronyms. 
The OPP-smartgrid is composed of complementary sub-systems operating at different levels of scale.  The lowest level (nano-grid) can stand-alone or form the basic building block of a distributed network.

The OPP-nanogrid is comprised of interconnected devices, electronics, sensors, actuators, etc. and network connectivity that supports the data collection and exchange and ultimately control of those devices to meet user specified outcomes in energy generation, consumption and storage.

The communication and control of connected diverse devices from  different manufacturers is achieved through application of the Open Connectivity Foundation (OCF) and the OCF based IoTivity framework.
 
The next level of scale is the micro-grid.  This is supported by cloud based software enabled aggregation and control of nano-grids within the rules and parameters set at the nano-grid level. At this level the focus is on energy storage and trading.![Smarthome](https://github.com/AgileVentures/OPP_tracker/blob/master/SmartHomeArch.png)
## OPP_ng
This corresponds to a single residence or enterprise operating 'behind the meter'.
It runs headless on a microprocessor/arduino device running a linux derivative such as zephyr with the capability of communicating with the IoT devices over WiFi ,  ethernet, bluetooth, serial cable or any other communication protocol supported by the IoTivity framework.  It communicates via a rest api with the OPP_portal.  
### Technology Stack 
**Programming Interface**
Node.JS provides the programming interface to run the web applications. Ostro OS provides the Node.JS runtime and selected JavaScript APIs (as Node.JS modules) to build IoT applications. The set of APIs includes a Javascript API for the Open Connectivity Foundation (OCF) specifications.

**Framework**
Ostro OS pre-integrates with the IoTivity framework that the full OCF specification by Open Connectivity Foundation.

**Services**
The system services bring the system up, manage connectivity and set up inter-process communication (IPC). Ostro OS comes with Software Update Mechanism for Ostro™ OS technology tailored for IoT products.

**Base Libraries**
Ostro OS uses standard Linux base libraries.

**Linux Kernel**
Ostro OS runs on a microprocessor. The kernel provides the necessary drivers and hardware adaptation.

**Processor**
The hardware processor.

**IoT**
Various IoT generators, sensors, actuators and storage devices provide the input from and control of the energy nano-grid environment.

![OPP-NG-Stack](https://github.com/AgileVentures/OPP_tracker/blob/master/OPP-NG-Stack%20v0.2.png)

## OPP_gateway
This application has a web based user interface and implements the use cases for device and energy management at the Nano-grid level.  It can run on a variety of platforms windows, mac, android, ios and microprocessor device running some linux derivative.  It can operate stand alone or it can communicate via a rest api with the OPP_portal. 
### Technology Stack 
TBD
## OPP_portal
The OPP_portal is a cloud based application that allows remote access to the gateway over the internet and provides the other services such weather reports, appliance energy usage analysis and peer to peer energy trading.  It is possible that the both OPP_ng and OPP-gateway could be deployed on the microprocessor/arduino with the UI provided through OPP_portal.
### Technology Stack 
TBD
## OPP_mobile
There is also a separate mobile app that provides limited functionality to authorized users of the nano-grid over WiFi only.
### Technology Stack 
TBD
Edit message

Write a small message here explaining this change. (Optional)
© 2019 GitHub, Inc.
Terms
Privacy
Security
Status
Help
Contact GitHub
Pricing
API
Training
Blog
About
