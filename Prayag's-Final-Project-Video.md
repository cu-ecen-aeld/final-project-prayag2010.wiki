# Overview
This page provides an overview of Prayag's contribution to the AESD Final Project - Client/Server 9 axis IMU  

# Video Outline
Click [here](https://drive.google.com/a/colorado.edu/file/d/1Jx4u8Ja8cGsdeKEqLSCQVE2RWVd-S3lt/view?usp=drivesdk) to view the video.

The video demonstrates:
* E-paper display initialization on Raspberry Pi boot  
* Displaying text on the display
* Displaying lines on the display
* Having a line and custom graphic change positions on the display depending on input values

# Challenges
Challenges faced while implementing the project are:
* Getting the display initialized by porting an Arduino library to user space
* Creating a device tree overlay in order to disable spidev0.0 so my kernel driver can use the bus
* Setting up SPI communication and GPIO control in kernel space
* Implementing a special IOCTL which only updates part of a display

# Lessons Learned
Most important concepts learned during the course of this project are:
* If writing a kernel driver for a device which uses hardware to communicate (e.g. SPI, I2C, UART, etc), it is advisable to test it out in user space first (e.g by using WiringPi for SPI, GPIO), and then port the same code to kernel space, as having a working prototype for the same hardware helps a lot.
* Instead of writing code specific to a peripheral (e.g. writing code that communicates with BCM23xx using fixed hardware register addresses), always write code that utilizes Linux provided facilities for that particular resource (e.g. spidev for kernel/user SPI, instead of writing directly to registers), as doing the same will make code portable to other devices which utilizes the same Linux provided facilities.