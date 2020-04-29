# Overview
This page provide's an overview of Sharan Arumugam's contribution to the AESD Final Project.

# Video Outline
[Video](https://drive.google.com/a/colorado.edu/file/d/1-05_9aQe0wbU1EFE_phLwfT5XHSbjDzU/view?usp=drivesdk)

The video demonstrates:

+ Buildroot setup

+ UDP broadcast of server address

+ Connection of server and client applications using address received from Broadcast message through a TCP Socket

+ Synchronising Lcd_Draw process and Server process using named mutex and message queues. 

# Challenges 
+ Identifying a mechanism to let the client get the IP address of the server device. This took a lot of trial and error as I kept learning about deficiencies in my proposed solution as I tried implementing them. They are detailed [here](https://github.com/cu-ecen-5013/final-project-sharanaru/issues/1)
+ Learnt more about IPC communication mechanisms. Experimented with both shared memory and message queue implementations. Finally chose to go with Message queues as they tend to block while there is no entry in the queue to be written/read. 
+ Enabling WiFi support on the Raspberry PI was surprisingly difficult even with multiple guides available, finally resorted to the older generic Wext WLan Linux driver which solved my issues. 
 
# Lessons Learned
+ IPC communication: The different scenarios in which Message queues and Shared memory can be used and details on how they are to be used in applications.
+ UDP broadcast and receive services and in general how host discovery is done for devices either through C code or through using linux utilities like nmap. 
+ Buildroot: While most of the work required for the project was done in class, we had to dig a bit more on how device tree overlay support was to be implemented on Buildroot for the Pi and then used the post-image script to copy in the pre-generated to the existing overlays folder.  