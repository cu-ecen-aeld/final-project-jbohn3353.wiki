# Overview

This page provides an overview of James' contribution to the AESD Final Project: the Always-on Workbench Remote Access Point

# Video Outline
[Video](https://drive.google.com/file/d/1a8mu-qC99brdP9mAbOmruWalTElswc82/view?usp=sharing)

The video demonstrates:
* Functioning EC2 instance
* Connection to target using port forwarding through the EC2 instance
* Demonstration of Wake on LAN packets, WoL packets are seen in Wireshark
* Demonstration of I2C capability w/ temp sensor
* Demonstration of GPIO capability w/ LED
* Breakdown of hardware setup

## Challenges
My most difficult challenge when implementing this project were:
* Lack of GPIO/PWM documentation for buildroot. A lot of it just doesn't exist or was hardware specific and looking for rpi specific docs just led to stuff that was talking about raspbian
* AWS tools were difficult to learn as someone completely new to them without having anyone to ask questions really
* Dealing with the SSH private keys was a pain since dropbear can't even convert the key format that AWS produces automatically

## Lessons Learned
The most important topics I learned from this project were:
* How to use AWS EC2 instances effectively, as well as how to manage users and use the AWS CLI
* Effective ways to find desired packages in buildroot
* Hands-on experience interacting with drivers using sysfs
* Brushed up on essential networking topics necessary for the SSH port forwarding as well as Wake on Lan


