# Smart Street Light Overview
Our project, Smart street light system, aims at building autonomous street lights which will help the vehicles navigate their way out in the dark at night. These lights will dim and eventually turn off as the sun rises in the morning and will slowly turn on as the sun sets in the evening. We can also control the intensity of the street light manually in case the autonomous system, driving the street light, fails. Additionally, the system will have a low power implementation and the street light will gradually turn off in the night if there is no vehicle/person nearby. If there is any motion detected near the street light the lights will turn on indicating the presence of a vehicle or a person and will turn off after the vehicle/person departs, thus saving energy.

# Motivation
The course ECEN 5013 - AESD started off with shell scripting and gradually covered socket communication, linked list, daemons, signals and finally character drivers. Having learned these important concepts, our motivation is to learn other important concepts like inter-process communication, inter-board communication, and FreeRTOS.

The basic idea of doing an inter-board communication between 2 boards (where control mechanism lies on one board and sensor data acquisition and actuation on other board) has been taken from previous semester AESD Project 2 to come up with an application where it can be implemented.

Other than this idea, all the details given in the Project Implementation section are our own.

# Project Implementation
![image](https://github.com/cu-ecen-5013/Mohit-Amogh-Final-ProjectSource/blob/master/Final%20Diagram.jpg)
As seen in the block diagram, we are going to make use of two development boards, the first being the BeagleBone Black running Linux and the second being Tiva board running FreeRTOS. All of our sensors (except ultrasonic sensor) used in the project, i.e. the capacitive touch sensor, Lux senor and all the actuators like 2 LEDs and a buzzer will
be interfaced with the BBB development board  whereas all the processing and decision making pertaining to the sensors and actuators will be carried out on the Tiva board. Ultrasonic sensor will be interfaced with Tiva board.

The following is the detailed block diagram of BeagleBone Black:
![image](https://github.com/cu-ecen-5013/Mohit-Amogh-Final-ProjectSource/blob/master/BBB-block-diagram.png)

Use of sensors:
* Capacitive touch sensor: This sensor will be used to manually control the intensity of the street lights. The main use case of the capacitive sensor is, it can be used when the LUX sensor goes out of order for some reason. 
* Lux sensor: This sensor will be used to control the intensity of the street light, based on the environment light intensity.
* Ultrasonic sensor: To detect the presence of a vehicle/person on the road/near the street light. 

Use of actuators:
* LED: Indicating the street light
* Buzzer: To indicate non-functional Lux sensor

We will be using multi-tasking on both the development boards to carry out various tasks as seen in the block diagram above. We are also using shared memory for inter-process communication between different tasks on beagle bone side and message queues for inter-process communication on TIVA.

(Update: the following portion of the project will not be developed because of time constraints.)
We plan on using socket programming to establish communication between the BBB and a remote PC. We plan on sending the sensor status to remote PC using socket programming. We plan on storing last 10 LED intensity values in the device file. The remote PC can fetch the last 10 values stored in the device file by sending the IOCTL command using socket programming.

# Target Build System
Buildroot would be setup on BeagleBone Black.

# Hardware Platform
Two hardware platforms would be used for this project:
* 1 BeagleBone Black running Linux
* 1 Tiva C-Series LaunchPad running FreeRTOS

The above-mentioned boards will be borrowed from the department for the project.

Along with these, the following sensors will also be used for the project:
* Capacitive Touch Sensor
* Ultrasonic Sensor
* Lux Sensor

# Open Source Projects Used
None as of yet.

# Previous Assignment Content
**Update: Due to time shortage, character device and socket implementation will not be done. The values received from sensors will only be logged into syslog.**

* The aesdsocket application developed in the previous assignments will be referred to make a similar socket application which can handle client requests. This application will also be interacting with the device file.
* The aesdchar device driver developed in the previous assignments will also be referred to develop a similar character driver with ioctl command support. (This part will not be developed due to time shortage.)

Usage of device file: Sensor/Actuator values will be stored in the device file along with timestamps. An admin using Remote PC can request last 10 values of any particular sensor/actuator. This request will be communicated using socket and will be processed on BBB. This request will be sent as an appropriate IOCTL command to the device file which will be handled by the developed device driver. The retrieved values/strings will be returned to the Remote PC admin. This will let the admin know, for example, the last time intensity of light changed with timestamp.

Proposed format of string:
[timestamp] [sensor/actuator] [value]

Example string:
"[Tue Feb 30 14:22:05] [LUX] [35]"

# New Content
## Content not yet discussed in course:
* Inter-process Communication:
IPC such as message queue will be implemented on Tiva board. And shared memory is used on BBB.
Also, we plan to establish the IPC between processes rather than threads on the side of BBB.
* Inter-board UART Communication
* I2C Sensor interfacing
* FreeRTOS (task creation, message queue, interrupts) 

# Source Code Organization
* This repository (owned by Mohit Rane) holds the [buildroot implementation for BBB](https://github.com/cu-ecen-5013/final-project-assignment-MohitRane8).

* Another repository contains the [implementation scripts for BBB](https://github.com/cu-ecen-5013/Mohit-Amogh-Final-ProjectSource).

* The final project repository (owned by Amogh Shrikhande) will contain [scripts for Tiva (FreeRTOS)](https://github.com/cu-ecen-5013/final-project-assignment-AmoghShrikhande).

# Group Overview
## Team project members:

* Mohit Rane
* Amogh Shrikhande

## Work Distribution
The FreeRTOS development was done by Amogh Shrikhande.

The BeagleBone Black development was done by Mohit Rane.

The code developed by one group member was tested by another group member.

# Schedule Page
[Link to schedule](https://github.com/cu-ecen-5013/final-project-assignment-MohitRane8/wiki/Final-Project-Schedule-Page).