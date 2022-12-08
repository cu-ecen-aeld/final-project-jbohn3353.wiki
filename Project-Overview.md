# Overview
Include at least one block diagram showing all hardware components and interactions.

The goal of this project is to provide an always-on IoT hardware platform that accompanies a home PC/lab setup and provides necessary remote access to devices that either shouldn't always be on or might not have easy remote access. The backbone of this system is a Raspberry Pi 3 which connects to an EC2 instance with a static IP, used at its gateway to the wider internet. The EC2 instance, hosted through AWS, will forward the SSH port of the Rasp Pi, allowing users to remote into it. In terms of local functionality, the platform supports various things that are useful to have access to remotely such as: generating WoL (wake on LAN) packets, GPIO, and environmental monitoring such as I2C temperature sensors.

[aesfinal.drawio.pdf](https://github.com/cu-ecen-aeld/final-project-jbohn3353/files/10151118/aesfinal.drawio.pdf)

I was personally motivated to create this as I want to move away from needing an expensive laptop on top of the nice desktop that I already have. However, being on aparement internet, I lack the control of the network/router that one might normally have and was interested in a personal project that could solve this problem for me.

# Target Build System
I plan to use buildroot for my build system.

# Hardware Platform
I plan on using a single Raspberry Pi 3 for my hardware platform which I will try to source from the department but eventually acquire myself for future use. Build support for the hardware will be from the [course HW wiki](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Support) as well as the general [buildroot documentation](https://buildroot.org/downloads/manual/manual.html).

# Open Source Projects Used
- [buildroot](https://github.com/buildroot/buildroot) (obviously)
- [busybox](https://git.busybox.net/busybox/) (specifically with the `ether-wake` command to generate WoL magic packets)
- [openssh](https://www.openssh.com/)

# Previously Discussed Content
- port forwarding - through the EC2 instance to connect the Rasp Pi and the client
- SSH - in order to access and interact with the Rasp Pi
- sysfs - used to interact with GPIO drivers
- external buildroot packages - for GPIO and SSH support
- device driver loading/interaction - used for I2C support

# New Content
- EC2/AWS - for static IP port forwarding
- GPIO - for physical activity in the remote workspace
- wake on LAN - to turn on devices in the remote workspace
- I2C sensing (temperature/humidity) - for sensing various parameters of the remote workspace

# Shared Material
I'm not planning to reuse work from other courses or from previous semesters of this course.

# Source Code Organization
Buildroot or Yocto Repository will be hosted at (https://github.com/cu-ecen-aeld/final-project-jbohn3353)

Application (host) code will be hosted in a repository at (https://github.com/cu-ecen-aeld/final-project-jbohn3353-1)

# Links
[Project Schedule](https://github.com/cu-ecen-aeld/final-project-jbohn3353/wiki/Project-Schedule)
[Project Video](https://github.com/cu-ecen-aeld/final-project-jbohn3353/wiki/Project-Video-and-Conclusions)