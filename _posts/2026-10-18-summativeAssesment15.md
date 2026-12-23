---
layout: post
title: Cisco Packet Tracer - Securing a Network
description: Secure a network by following standard security protocols and setting up SSH (This is part of Calbright's Network+ course and corresponds with Lab 21)
image: assets/images/posts/image_1797616589051.png
---

# Lab Objectives

The purpose of this lab is to secure a network and its devices by following standard security procedures. We will set up strong password protection, disable unused switch ports, and enable SSH for an administrative user.

## Step 1: Configure Router with Appropriate Settings

First, log on to the router and enter global configuration mode. We're going to start by making some basic adjustments to our router's configuration, such as preventing the devices from attempting to resolve mistyped commands, giving the router an appropriate hostname, adding a strong password, closing console and VTY sessions after 7 minutes, adding a banner upon login, enabling password encryption, and blocking too many login attempts. The appropriate commands have been shown below.

<img src="/assets/images/posts/image_1797617250408.png" width="auto" alt="image_1797617250408.png">

Now we will enable ssh and set up access for an administrative user. Set up a user with username NETadmin secret LogAdmin!9 and enter the domain name as security.com for ssh. Use crypto key generate rsa to generate a key with 1024 bits in the modulus. Then, enter line vty 0, enable ssh using transport input ssh, and use login local to ensure that the users set up locally can access ssh.

<img src="/assets/images/posts/image_1797617519961.png" width="auto" alt="image_1797617519961.png">

Now that we have finished configuring the router, we can move on to configure the switch.

## Step 2: Configure Switch with Appropriate Settings

Now log on to the switch and enable exec mode. Before entering global configuration mode, view the interfaces using show ip interface brief. As we can see, there are 3 interfaces that are actively being used. We want to make sure to shut down all the other ones that aren't in use and enable the VLAN so that our devices can connect via the VLAN.

<img src="/assets/images/posts/image_1797617750266.png" width="auto" alt="image_1797617750266.png">

The good news is that there is a quick shortcut that allows us to shut down all of the unused ports in a single line. The command has been shown below.

<img src="/assets/images/posts/image_1797617895462.png" width="auto" alt="image_1797617895462.png">

Now that all unused ports have been administratively disabled, let's set up the switch with basic configuration commands. Set the hostname, default gateway for the active interface, and password.

<img src="/assets/images/posts/image_1797618077060.png" width="auto" alt="image_1797618077060.png">

Now enable SSH in the same way that was done before. Set up the local username, set the domain to security.com, generate an rsa key, and enable ssh for line vty 0 that accepts local logins.

<img src="/assets/images/posts/image_1797618210851.png" width="auto" alt="image_1797618210851.png">

Congratulations! You have now secured all devices in a network and enabled SSH for administrative users.
