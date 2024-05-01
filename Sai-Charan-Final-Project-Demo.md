# Project Overview
The project aims to simulate a comprehensive driving assistance system designed to enhance safety and convenience on the road. It integrates functionalities for lane-keeping assistance and parking assistance using an ultrasonic sensor.

The system comprises two primary components:

    Server (Video frame Capture and transfer using socket communication)
    Client (socket receiver, lane detection, peripheral data capturing and actuators)

The server component is designed to capture image frames from a V4L2 (Video for Linux 2) image capture device and transmit them over a TCP/IP network using socket communication.

On the client side, data packets received are processed to extract lane information and monitor lane markers using OpenCV. Depending on the detected scenario, such as lane departure during forward movement or obstacle proximity detected by an ultrasonic sensor configured for reverse movement, the client triggers alerts using indicators like LEDs to prompt the driver to take immediate action. Detection of backward or forward movement is determined based on input from the command-line interface (CLI) on the client side.

Overall, this integrated system aims to provide real-time assistance to drivers, improve road safety in both the forward and the backward direction.

## Contribution
* Developed V4L2 driver code to extract frames from the Logitech-C270 camera which is connected to the server.
* Developed Logic to integrate the V4L2 with the server code to extract frames and store it in a common folder path which is used by the server application.
* Implemented Image processing algorithm using OpenCV which is performed on the Image frame received by the Client.
* Developed algorithm of the client application.
* Performed integration testing of the client application and the OpenCV algorithm.


## Video Outline
* The demo video could be found in this link[[Here](https://o365coloradoedu-my.sharepoint.com/:v:/g/personal/sama7963_colorado_edu/EZFc6jJ2I8lPj8ZPJ_qOYOwBRUQ3PfylJMPuQWZlM7tzIA?e=dqJeL4)]).
* The video demonstrates frame capturing using V4L2.
* Opencv algorithm for lane detection
* Application development of the client.

## Challenges
* Initially, we attempted to send the image file over the socket without specifying the size of the file, instead using a constant value. This led to improper data reading at the client side. Realizing the importance of transmitting the file size beforehand, we adjusted our approach. Additionally, we introduced a delay on the client side to read frames periodically.
* Initially the client application was ran on a single thread which had to do file receiving, image processing and sensor data processing. This incorporated delay in updating the frames on the display screen.
* The client hardware capabilities limited the frame processing rate, although i have tried running the file receiving logic and sensor monitoring in two separate threads, assigned each thread to a different core, which did not improve the performance.

## Lessons Learnt
* V4L2 architecture implementation for continuous frame capturing.
* Implementation of Opencv algorithm to detect lanes.
* Providing multi threading capabilities and synchronization for real time applications (client and server applications).

## References
* V4L2 reference (https://www.kernel.org/doc/html/v4.9/media/kapi/v4l2-intro.html)
* Raspberry pi system monitoring for thread utilization (https://medium.com/runlet/monitoring-processes-on-raspberry-pi-remotely-with-runlet-and-htop-3a0dafb53c81)
