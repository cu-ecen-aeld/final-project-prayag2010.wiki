# Project Overview  
--todo--

![alt text](https://app.diagrams.net?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Untitled%20Diagram.drawio#R3ZjfT9swEMf%2FmkrbAyixk1AeIeGXNKSyDtE9msRNLNw4clya7q%2FfuXFoEreUsTIYT7W%2Fts%2Fx5853Vgc4nFUXkhTZtUgoHyAnqQY4GiDkYt%2BHH60sa2XoBLWQSpaYSWthzH5RIzpGnbOElp2JSgiuWNEVY5HnNFYdjUgpFt1pU8G7uxYkpZYwjgm31TuWqMycwnfW%2BiVladbs7DpmZEaayUYoM5KIRUvCZwMcSiFU3ZpVIeUaXsOlXne%2BZfTpwyTN1UsWFPhkejOZRDGr6I13WUWzIDowVh4Jn5sDj6l8pHKAAg5WT%2B91K9WtL99JWdxTKZcHIwZL8FdzLLVsWEkxzxOqt3NgwSJjio4LEuvRBUQHaJmacei50LQ%2Fv%2FkWKhWtWpI5zgUVM6rkEqaYUW9o0JrYQoHpL9aechsta3np2GjEBEf6ZHrNDxoG4R%2FgRBbOkDN9wP8BJ3I%2BGk5s4by6vgVhTPNSbIrR69HtwTHyHRsm7AYpg%2B4GCW6p88gUviTZD1l3N9jjf8nVs7iusjeDtAfytzDSCZuVBSdLC%2BQ74DsK%2Bvx8i99wA7%2FhW%2FFr%2FNkCaHGCdF%2Fo5pTT6kQXImBB88Q0o5iTsmRxFx4gksuJufCrzk%2FdOfSbblS1B6Ol6W1lrIhMqdodCTTpVEHbEy3S%2FgbSjSYpJ4o9dmvnJvxmh5FgOjk2jg68rqOx4x36XSOlmMuYmnXtatczdbTbVA3HMrWKiKej%2F0WQ2LfsCoVWnMAdUN0oKJUUDzQUHFIcjnKR66w1ZZz3JMJZmutQAq9Dxcan%2BkbpO3xiBmYsSfi2lNetLvtIcqh3S4d2lvM2xA56s1saWA4Yj64%2BrwOC%2FnPo3R1wZDtAxA%2BQkND5j3D0eT3h9V9S7%2B0JZL%2BkXl%2BwSkic6tk6thXhB6kzrtMvDq%2BsMv0ns2XojWsMsmuM5deWD81tSUiZrcLd3c%2Fzg1ZMTRob0G6tgt56ke7sfLLU6J878wufNh8r5PDQ70YKfmXIebhrCA33FXLQXf8bUU9f%2F6eDz34D)  

# Target Build System
This project will use Buildroot, configured for the raspberry pi 3 B+.

# Hardware Platform
This project will use two raspberry pi 3 B+ as hardware platforms, along with an MPU6050 IMU, and a BOOSTXL-K350QVG-S1 320 x 240 RGB color LCD.  
[BOOSTXL-K350QVG-S1 LCD Link](http://www.ti.com/tool/BOOSTXL-K350QVG-S1)  
[MPU6050 Link](https://invensense.tdk.com/products/motion-tracking/6-axis/mpu-6050/)  

We plan to source all the components required for this project ourselves.

# Open Source Projects Used
Along with Buildroot configured for the raspberry pi, we plan to use the SPIdev Linux implementation for the SPI communication part of the project.  
[SPI dev](https://linux-sunxi.org/SPIdev)  
As a fallback in case we were not able to use this library, we will use the SPI C library to communicate with the LCD.  
[SPI C Library](http://www.airspayce.com/mikem/bcm2835/)  
--todo: Add i2c and socket stuff--  

# Previously Discussed Content  
This project will use parts of the aesdsocket assignment in order to establish communication between the two Raspberry Pis.  

# New Content  
The project will use the following topic discussed in the class but not covered in assignments:  
* Inter-Process Communication using message queues.

The project will use the following new software and hardware components:
* i2c communication with IMU sensors, and sensor fusion.  
* SPI communication with the LCD.  

# Shared material  
The project will use the following component implemented by Prayag Desai (teammate) in the ECEN 5613 Embedded System Design course:  
A driver written for the MSP432 for the BOOSTXL-K350QVG-S1 LCD.  
[LINK](https://github.com/rahulramaprasad7/ESD_FFT)  

# Source Code Organization

Buildroot Repository will be hosted at:  
[Link to Repo](https://github.com/cu-ecen-5013/final-project-prayag2010)

Server/Client Application Repository will be hosted at:  
[Link to Repo](https://github.com/cu-ecen-5013/final-project-sharanaru)

I2C Communication and IMU sensor fusion Repository will be hosted at:  
[Link to Repo](https://github.com/cu-ecen-5013/final-project-rahulramaprasad7)

SPI communication and LCD interfacing Repository will be hosted at:  
We request a repository for this.

# Group Overview
## Team project members:  
* Sharan Arumugam: Buildroot repository management, server-client application.  
* Rahul Ramaprasad: IMU Communication and sensor fusion.   
* Prayag Desai: LCD communication and IPC management.

# Schedule Overview:  
Can be found here : https://github.com/cu-ecen-5013/final-project-prayag2010/wiki/Final-Project-Assignment-Schedule