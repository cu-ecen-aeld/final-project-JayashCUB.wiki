# Overview
This page provides an overview of Jayash Arun Raulkar's contribution to the AESD Final Project.

The project aims to simulate a comprehensive driving assistance system designed to enhance safety and convenience on the road. It integrates functionalities for lane-keeping assistance and parking assistance using an ultrasonic sensor.

The system comprises two primary components:
- Server (Data Capture and Processing)
- Client (Notification and Data Handling)

The server component is designed to capture image frames from a V4L2 (Video for Linux 2) image capture device and transmit them over a TCP/IP network using socket communication. The server has a custom Buildroot image flashed in, while the client has a Raspbian image.

On the client side, received data packets are processed to extract lane information and monitor lane markers using OpenCV. Depending on the detected scenario, such as lane deviation by the server during forward movement and obstacle proximity from an ultrasonic sensor configured during reverse movement by the client side, the client triggers alerts using indicators like LED/buzzer to prompt the driver to take immediate action. Backward or forward movement can be detected based on the input from CLI in the client side. Overall, this integrated system aims to provide real-time assistance to drivers, improve road safety, and provide parking assistance.

# Contribution
- Buildroot Setup on RPi (Wifi + SSH Capability) for the server side.
- Installed OpenCV and I2C libraries on RPi for the server side.
- Raspbian Setup on RPi for the client side.
- Installed OpenCV libraries in the Raspbian image on the client side to run the image processing algorithm.
- Developed the GPIO application for LED, Buzzer, and Push button for client-side Raspberry Pi 3B+.
- Developed the I2C application for Ultrasonic Distance Sensor with I2C Interface - RCWL-1601 for client-side Raspberry Pi 3B+ having Raspbian image.

# Video Outline
The demo video could be found in this [link](https://drive.google.com/file/d/1_HL1qItzyq4-ni95M3a5pdbGRN65v0U7/view?usp=sharing).

- The demo video demonstrates:
  - WiFi capability and SSH login into the Buildroot image.
  - I2C module and OpenCV library.
  - Application showing work with GPIO for LED, buzzer, and push button along with I2C Ultrasonic sensor.

# Challenges
- Issue with WiFi not getting connected: Followed the troubleshooting page and restarted the S40network init script.
- Build error in libgtk3 regarding missing Wayland macros: Solved by adding extra dependencies in the Buildroot configuration.
- Unable to get sdcard.img file: Solved by fixing configuration and performing a clean build.
- Lack of datasheet for the Ultrasonic Distance Sensor with I2C Interface - RCWL-1601.

# Lessons Learned
- Better understanding of Buildroot.
- Interfacing GPIO and I2C with Raspberry Pi.

# References
- [Raspberry Pi Hardware Support Wiki Page](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Support)
- [Wi-Fi Configuration Wiki Page](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Wifi-Configuration)
- [OpenCV Configuration Wiki Page](https://github.com/cu-ecen-aeld/final-project-chwe3468/wiki/OpenCV-in-Buildroot)
- [I2C Configuration Wiki Page](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Hints#i2c)
- [I2C troubleshooting Wiki Page](https://github.com/cu-ecen-aeld/final-project-modi-disha/wiki/i2c-troubleshooting)
- [GPIO Input Output](https://roboticsbackend.com/introduction-to-wiringpi-for-raspberry-pi/)
- [Passive Buzzer with Raspberry Pi](https://www.14core.com/wiring-the-passive-active-buzzer-with-raspberry-pi/)
- [Ultrasonic Distance Sensor with I2C Interface - RCWL-1601](https://www.adafruit.com/product/4742#technical-details)
- [Closest Datasheet](https://www.sgbotic.com/index.php?dispatch=pages.view&page_id=54)
