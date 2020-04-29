# Overview
This page provides an overview of Rahul's contribution to the AESD Final Project - Client/Server 9 axis IMU  

# Video Outline
[Click here to view the video](https://drive.google.com/open?id=1oHBn6ByaIvY6sabf9FopPj_tGpznLVCG)  

The video demonstrates:
* Sensor fusion of 9-axis IMU sensor  
* Reading the sensor values using I2C protocol
* Performing Madgwick AHRS sensor fusion algorithm
* Outputting the roll, pitch and Yaw angles after performing sensor fusion on the input values

# Challenges
Challenges faced while implementing the project are:
* Fetching the magnetometer values as the magnetometer is a separate I2C slave in the sensor and can't be accessed in the same way as gyroscope and accelerometer
* Figuring out how to enable the magnetometer in the sensor to read the values 
* Finding a way to represent the output in more intuitive way rather than using Quaternions.

# Lessons Learned
Most important concepts learned during the course of this project are:
* Understand the hardware requirements of the project carefully before starting the project as debugging a hardware issue can take a lot of time. 
* Learnt how to use I2C driver in user-space to communicate easily with the sensors and other I2C devices