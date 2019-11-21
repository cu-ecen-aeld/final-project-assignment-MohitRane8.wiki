# Smart Street Light Overview
Our project, Smart street light system, aims at building autonomous street lights which will help the vehicles navigate their way out in the dark at night. These lights will dim and eventually turn off as the sun rises in the morning and will slowly turn on as the sun sets in the evening. We can also control the intensity of the street light manually in case the autonomous system, driving the street light, fails. Additionally, the system will have a low power implementation and the street light will gradually turn off in the night if there is no vehicle/person nearby. If there is any motion detected near the street light the lights will turn on indicating the presence of a vehicle or a person and will turn off after the vehicle/person departs, thus saving energy.

# Motivation
The course ECEN 5013 - AESD started off with shell scripting and gradually about socket communication, linked list, daemons, signals and finally character drivers. Having learned these important concepts, our motivation is to learn other important concepts like inter-process communication, inter-board communication, and FreeRTOS.

The basic idea of doing an inter-board communication between 2 boards (where control mechanism lies on one board and sensor data acquisition and actuation on other board) has been taken from previous semester AESD Project 2 to come up with an application where it can be implemented.

Other than this idea, all the details given in the Project Implementation section are our own.

# Project Implementation
![image](https://github.com/cu-ecen-5013/final-project-assignment-MohitRane8/blob/master/Initial%20Block%20Diagram.png)
As seen in the block diagram, we are going to make use of two development boards, the first being the Beagle Bone Green running Linux and the second being Tiva board running FreeRTOS. All of our sensors used in the project, i.e. the capacitive touch sensor, Lux senor and ultrasonic sensor and all the actuators like 2 LEDs and a buzzer will
be interfaced with the BBG development board whereas all the processing and decision making pertaining to the sensors and actuators will be carried out on the Tiva board.

Use of sensors:
* Capacitive touch sensor: This sensor will be used to manually control the intensity of the street lights in case the autonomous street light system fails.
* Lux sensor: This sensor will be used to control the intensity of the street light, based on the environment light intensity.
* Ultrasonic sensor: To detect the presence of a vehicle/person on the road/near the street light. 

Use of actuators:
* LED: Indicating the street light
* Buzzer: To indicate non-functional Lux sensor

We will be using multi-tasking on both the development boards to carry out various tasks as seen in the block diagram above. We also plan on using message queues and shared memory (not yet been decided as final method of IPC) for inter-process communication between different tasks. We plan on using socket programming to establish communication between the BBG and a remote PC. We plan on sending the sensor status to remote PC using socket programming. We plan on storing last 10 LED intensity values in the device file. The remote PC can fetch the last 10 values stored in the device file by sending the IOCTL command using socket programming.

**(More details will be added as the project shapes up during the Sprint 1)**
 
# Target Build System
Buildroot would be setup on BeagleBone Green.

# Hardware Platform
Two hardware platforms would be used for this project:
* 1 BeagleBone Green running Linux
* 1 Tiva C-Series LaunchPad running FreeRTOS

The above-mentioned boards will be borrowed from the department for the project.

Along with these, the following sensors will also be used for the project:
* Capacitive Touch Sensor
* Ultrasonic Sensor
* Lux Sensor

The above mentioned sensors will be borrowed from the department if available, else will be bought.

# Open Source Projects Used
None as of yet.

# Previous Assignment Content
* The aesdsocket application developed in the previous assignments will be referred to make a similar socket application which can handle client requests. This application will also be interacting with the device file.
* The aesdchar device driver developed in the previous assignments will also be referred to develop a similar character driver with ioctl command support.
   * _GradingComment: Please detail how this driver will be used, it's not clear to me from the overview above or block diagram_

# New Content
## Content not yet discussed in course:
* Inter-process Communication:
IPC such as message queue will be implemented on Tiva board. And shared memory is planned to be used on BBG.
Also, we plan to establish the IPC between processes rather than threads on the side of BBG.
* Inter-board UART Communication
* I2C Sensor interfacing
* FreeRTOS (task creation, message queue)

# Source Code Organization
* This repository (owned by Mohit Rane) will contain the buildroot implementation for BBG.
* Another repository (owned by Mohit Rane) will be created to hold the implementation scripts for BBG.
* The final project repository (owned by Amogh Shrikhande) will contain scripts for Tiva (FreeRTOS).

_Grading Comment: Please include links to each, and let me know if you need me to create any of them._

# Group Overview
## Team project members:

* Mohit Rane
* Amogh Shrikhande

## Work Distribution
For now, it is planned that the FreeRTOS setup on Tiva along with Code Composer Studio IDE will be done by Amogh Shrikhande for Sprint 1. He will also be responsible for the setup of message queue (IPC) on Tiva.

Buildroot setup for BBG will be handled by Mohit Rane for Sprint 1. He will be responsible for setting up shared memory (or other form of IPC which will be finalized later) on BBG.

It is also planned that the codes developed by a group member would be tested by the other group member.

More details will be added in this section during Sprint 1.

# Schedule Page
[Link to schedule](https://github.com/cu-ecen-5013/final-project-assignment-MohitRane8/wiki/Final-Project-Schedule-Page).