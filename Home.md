# The simplified Reachy project.
The main goal of this project is to build a simplified version of the Reachy robot from https://www.pollen-robotics.com/reachy/ using only two motor for the plain and tilt movements of the neck and building only the head.

## The hardware part of things

The first step to make this project is to know how to make and edit 3D pieces in order to be able to modify the Reachy pieces provided by the Pollen community to fit our version of Reachy. The first part to make is a support to check if the chosen mottors fit in the head.


[[https://github.com/Alberto-D/Reachy-TFG/blob/master/Pieces/Motor_head_support.png|alt=octocat]]


<p align="center">
<img src="/Pieces/Motor_head_support.png" alt="Generic version"></a>
</p>

## The software part of things
A Raspberry Pi 3B+ running Ubuntu server 20.04 and using ROS 2 will be the brein of our Reachy, so the first step is to set up the Raspberry Pi with Ubuntu server and instaling ROS 2, which is fairly simple.