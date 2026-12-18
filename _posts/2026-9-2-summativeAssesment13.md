---
layout: post
title: Cisco Packet Tracer - Subnet an IPv4 Network
description: Subnet an IPv4 network based on number of users (This is part of Calbright's Network+ course and corresponds with Lab 15)
image: assets/images/posts/image_1797263417981.png
---

# Lab Objectives

Our goal with this lab is to create two subnets within a network based on the number of IP addresses needed per subnet. We are given the network 192.168.0.0/24. There are three requirements for the network:

1. The first subnet, LAN-A, needs a minimum of 50 host IP addresses
2. The second subnet, LAN-B, needs a minimum of 40 host IP addresses
3. There should also be at least two unused subnets for future network expansion

## Step 1: Determine size of subnets

To understand how to find the subnet size, we first need to understand how subnets are created. CIDR notation is a shorthand way of writing how many bits in the subnet mask are 1s, which corresponds with how many IP addresses are available per subnet. A /24 subnet has 256 addresses, with 254 of them being host addresses because the first and last address are reserved IP addresses. When we go up in CIDR notation, we create double the number of subnets and divide the number of IP addresses by 2. A /25 subnet would have 128 addresses and 2 subnets, /26 would have 64 addresses and 4 subnets, and /27 would have 32 addresses with 8 subnets. With this knowledge, we can determine what would be the appropriate subnet mask to use for the network.
Based on the objectives, we know that we will need at least 4 subnets, and 2 of them have a minimum requirement of addresses needed. If we look at our list of subnet sizes, we see that /26 has the minimum of 4 subnets along with enough addresses for each of the subnets. /27 has enough subnets but too few IP addresses per subnet, which means that we need to use the /26 subnet for our network. Now that we know this, we can create a table with the 4 different subnets that will result from our CIDR notation of /26.

| Subnet Address | Prefix | Subnet Mask     |
| -------------- | ------ | --------------- |
| 192.168.0.0    | /26    | 255.255.255.192 |
| 192.168.0.64   | /26    | 255.255.255.192 |
| 192.168.0.128  | /26    | 255.255.255.192 |
| 192.168.0.192  | /26    | 255.255.255.192 |

With this knowledge, we can start assigning appropriate addresses to each of the network devices.

## Step 2: Configure network devices

The first thing we are going to do is configure the central router named Customer Router. First, log on to the router and enter configuration mode by typing enable followed by configure terminal. Use hostname to configure the name of the device to CustomerRouter, and use enable secret Class123 to set the secret password to that. Use "line con 0", "password Cisco123", and "login" to set the console login password to Cisco123.

<img src="/assets/images/posts/image_1797265722947.png" width="auto" alt="image_1797265722947.png">

Now that we have set up the basic configuration for the router, we now need to configure each of the interfaces that correspond with the subnets. Interface G0/0 corresponds with LAN-A, and G0/1 with LAN-B. The instructions tell us to use the first host address for the router interface, the second for the switch, and the last host address for each PC on the end. With this knowledge, we can create an IP table for each of the devices based on the subnets defined above.

| Device         | Interface | IP Address    | Subnet Mask     | Default Gateway |
| -------------- | --------- | ------------- | --------------- | --------------- |
| CustomerRouter | G0/0      | 192.168.0.1   | 255.255.255.192 | N/A             |
| CustomerRouter | G0/1      | 192.168.0.65  | 255.255.255.192 | N/A             |
| LAN-A Switch   | VLAN1     | 192.168.0.2   | 255.255.255.192 | 192.168.0.1     |
| LAN-B Switch   | VLAN1     | 192.168.0.66  | 255.255.255.192 | 192.168.0.65    |
| PC-A           | NIC       | 192.168.0.62  | 255.255.255.192 | 192.168.0.1     |
| PC-B           | NIC       | 192.168.0.126 | 255.255.255.192 | 192.168.0.65    |

Going back to the router, we can configure each of the interfaces with appropriate IP addresses and subnet masks. Since it's the router, we do not need to assign a default gateway.

<img src="/assets/images/posts/image_1797266552323.png" width="auto" alt="image_1797266552323.png">

We can then go through this same process, now to set up each of the separate switches and devices on each subnet.

<img src="/assets/images/posts/image_1797266763595.png" width="auto" alt="image_1797266763595.png">

## Step 3: Confirm connectivity

Next, log on to any PC's command prompt and attempt to ping the default gateway for the subnet it's in. If the network was set up correctly, you should receive a reply from the router.

<img src="/assets/images/posts/image_1797266906597.png" width="auto" alt="image_1797266906597.png">

Congratulations! You have now finished subnetting a network from the beginning based on the number of IP addresses needed and now have functioning subnets based on the needs of the network.
