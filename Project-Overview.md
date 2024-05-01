# Project Overview

The project aims to simulate a comprehensive driving assistance system designed to enhance safety and convenience on the road. It integrates functionalities for lane-keeping assistance and parking assistance using an ultrasonic sensor.

The system comprises two primary components:
- Server (Data Capture and Processing)
- Client (Notification and Data Handling)

The server component is designed to capture image frames from a V4L2 (Video for Linux 2) image capture device and transmit them over a TCP/IP network using socket communication.

On the client side, received data packets are processed to extract lane information and monitor lane markers using Opencv. Depending on the detected scenario, such as lane departure from server during forward movement and obstacle proximity from ultrasonic sensor configured during reverse movement in the client side, the client triggers alerts using indicators (LED) to prompt the driver to take immediate action. Backward or forward movement can be detected based on the input from CLI in the client side.

Overall, this integrated system aims to provide real-time assistance to drivers, improve road safety in both the forward and the backward direction.

## Motivation

The motivation behind this project stems from the growing need for advanced driver assistance systems (ADAS) in modern vehicles. With an increasing number of vehicles on the road and a rise in road accidents, there is a pressing need for technologies that can enhance driver safety and convenience. By developing a comprehensive driving assistance system, we aim to contribute to reducing accidents and making roads safer for everyone.

## Goal

The primary goal of this project is to develop a robust and reliable driving assistance system that provides real-time alerts and assistance to drivers. Specifically, our goals include:
1. Implementing lane-keeping assistance to prevent lane departure and reduce the risk of accidents caused by driver distraction or drowsiness.
2. Developing parking assistance using an ultrasonic sensor to assist drivers in maneuvering into parking spaces safely and accurately during backward movement.
3. Integrating client-side notification mechanisms to alert drivers of potential hazards or deviations from safe driving practices.

By achieving these goals, we aim to create a driving assistance system that enhances driver safety, reduces accidents, and improves overall road traffic management.

## Block Diagram

![Block Diagram](https://github.com/cu-ecen-aeld/final-project-JayashCUB/blob/master/imgs/AESD_block_diagram.png)

## Target Build System

The project will leverage the Buildroot build system for its development. 

## Hardware Platform

**Hardware Platform:**  

The project involves utilizing two Raspberry Pi 3b+ boards for distinct purposes.

**Hardware Components:**
- Camera: Logitech C270
- Ultrasonic Sensor: RCWL 1601
- Buzzer

The Server side Raspberry Pi , equipped with camera interface slots, enables integration with the Logitech C270 camera for image capture and processing. Additionally, client side Raspberry Pi interfaces with the RCWL 1601 ultrasonic sensor to facilitate proximity detection and parking assistance functionalities in reverse direction. Client side Raspberry Pi also integrates buzzer for client-side notification mechanisms to alert drivers of potential hazards or deviations from safe driving practices in both forward and backward directions.


## Open Source Projects Used

**Open Source Projects:**  
- [OpenCV](https://github.com/opencv/opencv)
- V4L2
- Buildroot

Will update as per usage.

## Previously Discussed Content
 
- Sockets 
- [Buildroot](https://github.com/cu-ecen-aeld/buildroot-assignments-base)

This section will be updated as we start making progress in the project.

## New Content

- Customizing Buildroot images for Raspberry Pi.
- Camera drivers
- Image processing
- I2C driver
- Integrating Buzzer alarm

## Shared Material
Leveraging insights, materials and my own code base from the Real-Time Embedded Systems (RTES) course to enhance capabilities in image processing and camera interfacing : [REFERENCE/CREDITS](https://sites.google.com/colorado.edu/ecen5623-summer)

## Source Code Organization
 
TBD: Modify the content below:

- Buildroot Repository will be hosted at https://github.com/cu-ecen-aeld/final-project-JayashCUB
- Final Application code will be hosted in a repository at https://github.com/cu-ecen-aeld/final-project-charan1811
- Socket development code will be hosted in a repository at https://github.com/cu-ecen-aeld/final-project-aneesh1298

# Group Overview

The project is done in a group of 3:

**Team project members:**
- Sai Charan Mandadi  
  - Email: sama7963@colorado.edu  
  - Role: Embedded Firmware Engineer  
  - Tasks: V4L2 camera driver, OpenCV algorithm and over all Application layer logic development

- Aneesh Gurram  
  - Email: angu1298@colorado.edu  
  - Role: Embedded Firmware Engineer  
  - Tasks: Socket communication using TCP/IP for client and server

- Jayash Arun Raulkar  
  - Email: jara6793@colorado.edu  
  - Role: Embedded Firmware Engineer  
  - Tasks: Buildroot, I2C (Ultrasonic) and Buzzer interfaces.

## Schedule Page

Project Schedule [Link](https://github.com/users/JayashCUB/projects/1/views/1)

## Student Video Demos
* Sai Charan Mandadi Final Project Video [Link](https://github.com/cu-ecen-aeld/final-project-JayashCUB/wiki/Sai-Charan-Final-Project-Video)
* Jayash Arun Raulkar Final Project Video [Link](https://github.com/cu-ecen-aeld/final-project-JayashCUB/wiki/Jayash-Arun-Raulkar's-Final-Project-Demo-Video)
* Aneesh Gurram Final Project Video [Link](https://github.com/cu-ecen-aeld/final-project-JayashCUB/wiki/Aneesh-Final-Project-Demo)

