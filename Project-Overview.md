# Overview

This project attempts to explore multiple aspects of systems/kernel programming on the Nvidia Jetson Nano. It uses Yocto to roll a custom linux distribution. We will use pre-trained models to explore computer vision on the board once we have a bootable linux image. This information will be communicated to the end user over the network and a graphical user interface. We will also develop a simple char device driver if time permits.

![](https://github.com/cu-ecen-aeld/final-project-almu6129/blob/main/final_embedded_linux_image.jpg)
# Target Build System

We will use Yocto to build the images for the Jetson Nano.
# Hardware Platform

Our project will use the Nvidia Jetson Nano 4Gb.

We are sourcing one Nvidia Jetson Nano and were hoping to source one additional from the ECEE department. 
# Open Source Projects Used

We intend to use OpenCV (https://opencv.org/).

We intend to use Yocto for rolling our custom distro(https://www.yoctoproject.org/)

We intend to use Gstreamer for sending the video feed back to a base station (https://gstreamer.freedesktop.org/)

GUI package https://doc.qt.io/qt-6/qtgui-index.html
# Previously Discussed Content

We plan on using code previously developed for aesdsocket to pass information back to a client on a host machine or cloud instance. The project will leverage previously discussed information on socket programming with C. There will be many novel topics explored in creating this server that were not covered in the socket programming assignments.
# New Content

We will explore HTTP, computer vision, and using Yocto with the Nvidia Jetson Nano as the target. We will also explores methods for creating GUIs and using different IPC methods between different areas of the project.
# Shared Material

We are looking into work from previous semesters in order to cut down on trivial mistakes. 

https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki/NVIDIA-Jetson-Nano-Deepstream---Docker-Example

https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki/Docker-on-Jetson-Nano

https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki/OpenCV-on-Yocto-Image
# Source Code Organization

Yocto Repository will be hosted at https://github.com/cu-ecen-aeld/final-project-almu6129.git

ApplicationX code will be hosted in a sub repository under the main final project repository. 

# Group Overview

Alex Mueller repo: https://github.com/cu-ecen-aeld/final-project-almu6129.git

Shared Project Page: https://github.com/users/almu6129/projects/1

Bharath Varma Repo: https://github.com/bharathvarmaCU18/aesd_final_project
# Team project members:

Alex Mueller (Software Developer)

Bharath Varma Gowribidanur Chinnappa (Software Developer)
# Schedule Page
Schedule is on this project: https://github.com/users/almu6129/projects/1

# Student Video Demos

Alexander Mueller: https://github.com/almu6129/final-project-assignment-almu6129-bharathvarmaCU18/wiki/Alexander-Mueller-Final-Project-Video

Bharath Varma: https://github.com/bharathvarmaCU18/aesd_final_project/wiki
