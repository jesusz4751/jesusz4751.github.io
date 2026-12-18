---
layout: post
title: Cisco Packet Tracer - Set up DHCP on Wireless Router
description: Configure DHCP on a router and set up local computers to receive IP address dynamically (This is part of Calbright's Network+ course and corresponds with Lab 17)
image: assets/images/posts/image_1797451386280.png
---

# Lab Objectives

Our goal with this lab is to configure DHCP on our network to a specific subnet and then configure each device to obtain an IP address from the router.

## Step 1: Observe Current DHCP Configuration

The first step is to add 3 devices to the network and connect each of them to the DHCP-enabled router with copper straight-through cables. This creates our general network topology.

<img src="/assets/images/posts/image_1797451386280.png" width="auto" alt="image_1797451386280.png">

Opening up any PC and observing the IP Configuration, we notice that they do not have an IP address. Selecting the DHCP option, we see that the device obtains an IPv4 address, a subnet mask, and a default gateway. From these, we notice that the DHCP router is handing out IP addresses in the 192.168.0.0/24 subnet.

<img src="/assets/images/posts/image_1797451493101.png" width="auto" alt="image_1797451493101.png">

Now log on to the router by opening a web browser and going to the default gateway address of 192.168.0.1 and entering the credentials to log in (in this case, username and password are admin). Looking at the router settings, we see that DHCP is enabled and the router is handing out addresses from 192.168.0.100 to 192.168.0.149 automatically.

<img src="/assets/images/posts/image_1797451729115.png" width="auto" alt="image_1797451729115.png">

## Step 2: Adjust DHCP Settings

Now change the IP address of the router to 192.168.5.1 and save the configuration. Going back to IP configuration, if we get a new address from DHCP, we notice that the default gateway and IPv4 address have been changed in response to the adjustment.

<img src="/assets/images/posts/image_1797452339595.png" width="auto" alt="image_1797452339595.png">

Now log back in to the router using the new default gateway and change the start address to 192.168.5.126 and the maximum number of users to 75. We can see that the IP address range that is being assigned has changed accordingly.

<img src="/assets/images/posts/image_1797452527862.png" width="auto" alt="image_1797452527862.png">

If we renew the IP address on our computer, we can see that our IP address has been updated to be within the new range assigned.

<img src="/assets/images/posts/image_1797452620282.png" width="auto" alt="image_1797452620282.png">

## Step 3: Apply to All Devices and Verify Connectivity

Go to PC 1 and PC 2 and follow the same steps of going to IP configuration and selecting DHCP. If set up correctly, each of the devices should get an IP address automatically that's within the new range assigned.

<img src="/assets/images/posts/image_1797452818137.png" width="auto" alt="image_1797452818137.png">

To verify connectivity, ping the default gateway and another device on the network. If both devices respond, that means the network was set up correctly.

<img src="/assets/images/posts/image_1797452911701.png" width="auto" alt="image_1797452911701.png">

Congratulations! You set up DHCP on a router and configured it to meet the needs of the network.
