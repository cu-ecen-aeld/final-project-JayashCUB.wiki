# Project Overview
The project aims to simulate a comprehensive driving assistance system designed to enhance safety and convenience on the road. It integrates functionalities for lane-keeping assistance and parking assistance using an ultrasonic sensor.

The system comprises two primary components:

    Server (Data Capture and Processing)
    Client (Notification and Data Handling)

The server component is designed to capture image frames from a V4L2 (Video for Linux 2) image capture device and transmit them over a TCP/IP network using socket communication.

On the client side, received data packets are processed to extract lane information and monitor lane markers using Opencv. Depending on the detected scenario, such as lane departure from server during forward movement and obstacle proximity from ultrasonic sensor configured during reverse movement in the client side, the client triggers alerts using indicators like led to prompt the driver to take immediate action. Backward or forward movement can be detected based on the input from CLI in the client side.

Overall, this integrated system aims to provide real-time assistance to drivers, improve road safety in both the forward and the backward direction.

## Contribution
* Implemented server, client based Socket based communication to transfer image frames with reliability .
* Demonstrated reliability of image transfer using TCP/IP implementation over UDP implementation which usually works with low overhead.
* Implemented multi-threading on the server side for simultaneous capture of frames and transferring them.
* Developed an I2C interface based algorithm to initiate communication between Ultrasonic sensor(RCWL1601) and the client raspberry pi.

## Video Outline
The demo video could be found in this [link](https://drive.google.com/file/d/1fn-kQZlTJ7xBYQu4jh64q6KUSFZE4zt9/view?usp=sharing).

- The demo video demonstrates:
  - Socket implementation to communicate between server and the client raspberry pi.
  - OpenCV library displaying the image frames on the client side.
  - Application showing work with GPIO for LED with I2C Ultrasonic sensor configured.

## Challenges
* Using UDP communication initially images are properly sent from one linux to other linux machine, But with the increase in count of images client side images got corrupted due to lack of ACK implementation and the best effort algorithm which UDP follows.
* Initially, with a low buffer size of 1024 bytes usage to transfer the image caused a huge delay for a single frame transfer. 
* Encountered issue of connection refused and connection timeout while trying to communicate between client and server. While trying to initiate a communication between server and client using campus WIFI these blockers are happening may be due to firewall settings/ dynamic ip.
* Faced issue of one way communication happening during certain period of time i.e. wasn't able to communicate with A(server) from B(client) if I changed and configured A,B in reverse way i.e. A as client and B as Server. 

## Lessons Learnt
* Better understanding of using UDP, TCP based socket testing. Also learned to use specific one of both based on the specifications needed for a particular application.
* Also understood differences between using different system calls like sendto, send, write for socket communication.
* Got some thorough knowledge on threads, mutex implementation for efficient transfer of frames simultaneously.
