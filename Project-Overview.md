# Project Overview

**Overview:**  
The project aims to simulate a comprehensive driving assistance system designed to enhance safety and convenience on the road. It integrates functionalities for lane-keeping assistance, parking assistance using an ultrasonic sensor, and periodic data storage onto an SD card.

The system comprises two primary components:
- Server (Data Capture and Processing)
- Client (Notification and Data Handling)

The server component is responsible for capturing image frames and ultrasonic sensor data from the vehicle. It processes this information to monitor lane markers and detect relevant sensor data, such as proximity to obstacles during parking maneuvers. The server is programmed to send data packets at crucial intervals, such as when the vehicle deviates from the lane or when the ultrasonic sensor detects an obstacle.

On the client side, received data packets are processed to extract relevant information. Depending on the detected scenario, such as lane departure or obstacle proximity, the client triggers alerts using indicators like buzzers or LEDs to prompt the driver to take immediate action. Additionally, the client component facilitates the storage of received data onto an SD card for further analysis and logging.

Overall, this integrated system aims to provide real-time assistance to drivers, improve road safety, and enable post-drive analysis through data logging functionalities.

## Block Diagram

![Block Diagram](https://github.com/cu-ecen-aeld/final-project-JayashCUB/blob/master/imgs/AESD_final_proj_block_diagram_image.png)

## Target Build System

**Build System:**  
The project will leverage the Buildroot build system for its development. 

## Hardware Platform

**Hardware Platform:**  
TBD: Mention the hardware platform you plan to use. Include additional detail about how you plan to support it with your build platform, including links to relevant documentation if not in the list of currently Supported Hardware.

TBD: Mention the number and type of boards you would like to borrow from the department for your project or if you plan to source the hardware yourself.

## Open Source Projects Used

**Open Source Projects:**  
TBD: Mention any open source project content you intend to use with the project, beyond the base platform buildroot/yocto packages already used in assignments.

## Previously Discussed Content

**Previously Discussed Content:**  
TBD: Mention any content covered in previous assignments, lectures, or book sections you plan to use with the project as a basis. For instance, if you plan to use the aesdsocket or aesdchar components either partially or completely.

## New Content

**New Content:**  
TBD: Mention the new content you plan to cover with your assignment, separating between items we've discussed in class already but not included in previous assignments and items we have not yet discussed in class.

## Shared Material

**Shared Material:**  
TBD: Detail any portion of the project leveraged from other coursework or using components from previous semesters by yourself or others.

## Source Code Organization

**Source Code Organization:**  
TBD: Modify the content below:

- Buildroot or Yocto Repository will be hosted at [TBD]
- ApplicationX code will be hosted in a repository at [TBD]
- We request X additional repositories for application Y and Z.

# Group Overview

The project is done in a group of 3:

**Team project members:**
- Sai Charan Mandadi  
  - Email: sama7963@colorado.edu  
  - Role: Embedded Firmware Engineer  
  - Tasks: TBD

- Aneesh Gurram  
  - Email: angu1298@colorado.edu  
  - Role: Embedded Firmware Engineer  
  - Tasks: TBD

- Jayash Arun Raulkar  
  - Email: jara6793@colorado.edu  
  - Role: Embedded Firmware Engineer  
  - Tasks: TBD

## Schedule Page

**Schedule:**  
Project Schedule [Link](https://github.com/users/JayashCUB/projects/1/views/1)
