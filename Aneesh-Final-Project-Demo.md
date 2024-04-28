# Project Overview
The project aims to simulate a comprehensive driving assistance system designed to enhance safety and convenience on the road. It integrates functionalities for lane-keeping assistance and parking assistance using an ultrasonic sensor.

The system comprises two primary components:

    Server (Data Capture and Processing)
    Client (Notification and Data Handling)

The server component is designed to capture image frames from a V4L2 (Video for Linux 2) image capture device and transmit them over a TCP/IP network using socket communication.

On the client side, received data packets are processed to extract lane information and monitor lane markers using Opencv. Depending on the detected scenario, such as lane departure from server during forward movement and obstacle proximity from ultrasonic sensor configured during reverse movement in the client side, the client triggers alerts using indicators like buzzer to prompt the driver to take immediate action. Backward or forward movement can be detected based on the input from CLI in the client side.

Overall, this integrated system aims to provide real-time assistance to drivers, improve road safety in both the forward and the backward direction.

## Contribution

## Video Outline

## Challenges

## Lessons Learnt
