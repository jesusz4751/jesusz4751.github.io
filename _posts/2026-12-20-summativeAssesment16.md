---
layout: post
title: Cisco Packet Tracer - Implement VLSM Subnetting
description: Subnet a /24 network using VLSM based on required hosts (This is part of Calbright's Network+ course and corresponds with Lab 29)
image: assets/images/posts/image_1797789440798.png
---

# Lab Objectives

The purpose of this lab is to separate the network address 172.31.103.0/24 into different subnets based on the required users per subnet. We are given 4 subnets with required hosts:

1. **Room-114** LAN will require **14** host IP addresses
2. **Room-279** LAN will require **25** host IP addresses
3. **Room-312** LAN will require **8** host IP addresses
4. **Room-407** LAN will require **27** host IP addresses

There also needs to be an additional subnet specifically for the two routers connected in the WAN. With this knowledge, we can begin to plan out different subnets based on the requirements.

## Step 1: Create Subnets Based on Needs

The first thing we can do is organize the different subnets based on number of hosts required, and then create our subnets based on the requirements. The following table shows the room subnet along with how many required users there are per subnet.

| Room | Required connections |
| ---- | -------------------- |
| 407  | 27                   |
| 279  | 25                   |
| 114  | 14                   |
| 312  | 8                    |
| WAN  | 2                    |

With this knowledge, we can begin planning out the appropriate subnet size for each of the subnets. The /24 subnet has a total of 256 IP addresses, which means that we can easily divide it into different subnets. Every time we move up in CIDR notation, such as from /24 to /25, we half the total number of IP addresses and double the number of subnets. With this knowledge, we can create the following table on CIDR notation:

| CIDR Notation | Number of IP Addresses | Usable Host Addresses |
| ------------- | ---------------------- | --------------------- |
| /24           | 256                    | 254                   |
| /25           | 128                    | 126                   |
| /26           | 64                     | 62                    |
| /27           | 32                     | 30                    |
| /28           | 16                     | 14                    |
| /29           | 8                      | 6                     |
| /30           | 4                      | 2                     |

Based on the usable host addresses in the table above, we can finally create a table that gives each of the subnets the required number of addresses while still staying within the /24 subnet.

| Room | Subnet        | CIDR | # of hosts | Subnet mask     | First host    |
| ---- | ------------- | ---- | ---------- | --------------- | ------------- |
| 407  | 172.31.103.0  | /27  | 30         | 255.255.255.224 | 172.31.103.1  |
| 279  | 172.31.103.32 | /27  | 30         | 255.255.255.224 | 172.31.103.33 |
| 114  | 172.31.103.64 | /28  | 14         | 255.255.255.240 | 172.31.103.65 |
| 312  | 172.31.103.80 | /28  | 14         | 255.255.255.240 | 172.31.103.81 |
| WAN  | 172.31.103.96 | /30  | 2          | 255.255.255.252 | 172.31.103.97 |

## Step 2: Configure Devices with Appropriate Subnet

Now that we have planned every subnet on the network, we can begin to configure IP addressing on each of the network devices. Since the lab has already completed the majority of the devices, we will only need to configure Branch1 router, Room-312 switch, and PC-D.

First, select Branch 1 and enter global configuration using enable and configure terminal. There are 3 interfaces that we need to configure, and we are given the instruction to give the first usable IP to each interface of the router. An example of this is shown below, repeat these steps for g0/1 and s0/0/0.

<img src="/assets/images/posts/image_1797789771822.png" width="auto" alt="image_1797789771822.png">

Now we can do the same thing for Room-312 switch. Log on to the switch and follow the same steps as before to configure the IP address and subnet mask, this time for vlan1. We will also have to set a default gateway, which will simply be the address of the router's interface for the subnet.

<img src="/assets/images/posts/image_1797790111548.png" width="auto" alt="image_1797790111548.png">

Finally, we can configure the IP address of PC-D. Log on to the PC and set the appropriate IP addressing information. The instructions say to give the PC the last usable host address in the subnet.

<img src="/assets/images/posts/image_1797790306405.png" width="auto" alt="image_1797790306405.png">

Congratulations! You have now created a network using VLSM. We have configured each device appropriately and now have an efficient network.
