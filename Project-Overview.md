# Project Overview  
The main aim of the project is to implement a client server model used to read the values from a 9-axis IMU sensor, perform sensor fusion to estimate the orientation of the sensor in terms of 3-axis and display the result of the fusion on a  graphical LCD display. 
# Goals  
The goals of the project are  
- Interface IMU sensor with the client which is a Raspberry-Pi 3 B+ using the I2C protocol and perform sensor fusion using Madgwick algorithm to fuse the 9-axis values from the sensor into Euler angles (Roll, pitch, yaw) on the client side.   
- Establish communication between the client and a server, another Raspberry-Pi 3 B+ using web sockets.  
- Display the sensor fusion results on the e-ink LCD interfaced with the server using SPI protocol using a custom made Linux SPI driver.  
- Using the same boot image for both client and server nodes and determine their roles depending on the connected peripheral. Device connected with the E-Ink display ( SPI peripheral) is set to run as the server and device connected with the IMU sensor ( I2c sensor) is set to run as client. A Bash script is created to identify which device is connected using Linux utilities ( I2c-detect and Spi-detect) and run either the server or client application appropriately.   
# Motivation  
The main motivation behind this project is to enhance our knowledge on developing linux-based embedded systems by building upon the foundation laid by the Advanced Embedded Software development course and explore newer areas such as interfacing hardware components and implementing serial communication protocols.  
# Block Diagram
The block diagram attached below shows the connection between the various hardware components and the protocols used for communication between the different components.   

![Block diagram](https://i.ibb.co/ypYZRgg/block-diagram.png)

**Server IP address discovery by Client device**

Once the server application is run it immediately starts a thread which opens a UDP broadcast socket to broadcast its IP to all other devices in the subnet, this thread keeps broadcasting its message until it receives a signal from the main thread that a device has connected through a different TCP socket. The client application is setup in such a way that it once it runs, it tries to receive UDP message containing the IP address to which it should connect to. Once the broadcast message is received, it immediately tries to setup a TCP socket connection to the received IP address which in turn allows the server application on the other device to stop the broadcast thread as soon as it accepts the connection request from client device. This setup can be easily modified to allow for multiple client devices.  
# Target Build System
This project will use Buildroot, configured for the raspberry pi 3 B+.

# Hardware Platform
This project will use two raspberry pi 3 B+ as hardware platforms, along with an MPU9250 IMU, and a 1.54" e-paper display.  
[Waveshare paper link](https://www.waveshare.com/wiki/1.54inch_e-Paper_Module)  
[MPU9250 Link](https://invensense.tdk.com/products/motion-tracking/9-axis/mpu-9250/)  

We plan to source all the components required for this project ourselves.

# Open Source Projects & References Used
Along with Buildroot configured for the raspberry pi, we plan to use the SPIdev Linux implementation for the SPI communication part of the project.  
[SPI dev](https://linux-sunxi.org/SPIdev)  
As a fallback in case we were not able to use this library, we will use the SPI C library to communicate with the display.  
[SPI C Library](http://www.airspayce.com/mikem/bcm2835/)  
The link used to refer to the I2C driver  
[I2C driver example](https://github.com/raspberrypi/linux/blob/5eeff139ea9135db6e01a58ef613338f1d0899d8/drivers/i2c/i2c-dev.c)     
Magnetometer interface tutorial  
[Magnetometer interface reference](https://www.enib.fr/~kerhoas/rescapt_mpu9250.html)  
MadgwickAHRS sensor fusion algorithm  
[Sensor Fusion algorithm reference](https://x-io.co.uk/open-source-imu-and-ahrs-algorithms/)  
The program used to generate bitmaps for font display on the LCD  
[Bitmap generator - The Dot Factory](http://www.eran.io/the-dot-factory-an-lcd-font-and-image-generator/)  
A part of the following code was used to generate the device tree overlay in order to disable spidev0.0  
[spidev0.0 disable DTO](https://raspberrypi.stackexchange.com/questions/66718/how-to-use-bmp280-spi-kernel-module)  
Using message queues in Linux   
[POSIX Message Queue](https://www.softprayog.in/programming/interprocess-communication-using-posix-message-queues-in-linux)  
Arduino library for the Waveshare e-ink display used  
[Arduino library](https://github.com/waveshare/e-Paper/tree/master/Arduino/epd1in54)  
SPI in kernel space  
[SPI](https://linux-sunxi.org/SPIdev)  
GPIO in kernel space  
[GPIO](http://derekmolloy.ie/kernel-gpio-programming-buttons-and-leds/)  
Socket Broadcast message Setup
[Server](http://cs.ecs.baylor.edu/~donahoo/practical/CSockets/code/BroadcastSender.c)
[Client](http://cs.ecs.baylor.edu/~donahoo/practical/CSockets/code/BroadcastReceiver.c)
# Previously Discussed Content  
This project will use parts of the aesdsocket assignment in order to establish communication between the two Raspberry Pis.  
This project will use parts of the aesdchar assignment in orger to set up the display character driver.  

# New Content  
The project will use the following topic discussed in the class but not covered in assignments:  
* Inter-Process Communication.

The project will use the following new software and hardware components:
* i2c communication with IMU sensors, and sensor fusion.  
* SPI communication with the LCD & GPIO in the kernel space.  

# Shared material  
The project will use the following component implemented by Prayag Desai (teammate) for the epaper display:
A driver written for the waveshare epaper display.  
[LINK](https://github.com/prayag2010/GRE-TOEFL-e-paper-Countdown-Timer)  

Buildroot setup for Raspberry Pi : [Link](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki/Setting-up-Buildroot-for-Hardware-Builds)

Flashing generated image to SD card:[Link](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki/Flashing-Images-to-SDCard)

Support for I2C and SPI as described [here](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Support)

# Source Code Organization

Buildroot Repository will be hosted at:  
[Link to Repo](https://github.com/cu-ecen-5013/final-project-prayag2010)

Server and Script to Choose whether device is Client or Server Application Repository will be hosted at:  
[Link to Repo](https://github.com/cu-ecen-5013/final-project-sharanaru)

Client application, I2C Communication, IMU sensor fusion Repository will be hosted at:  
[Link to Repo](https://github.com/cu-ecen-5013/final-project-rahulramaprasad7)

SPI communication and LCD interfacing Repository will be hosted at:  
[Link to Repo](https://github.com/cu-ecen-5013/final-project-rahulramaprasad7/tree/lcd)  

# Group Overview
## Team project members:  
* Sharan Arumugam: Buildroot repository management, server,client application, IPC Communication  
* Rahul Ramaprasad: IMU Communication and sensor fusion.   
* Prayag Desai: Kernel display driver development, userspace display driver interfacing.

# Schedule Overview:  
Can be found here : https://github.com/cu-ecen-5013/final-project-prayag2010/wiki/Final-Project-Assignment-Schedule