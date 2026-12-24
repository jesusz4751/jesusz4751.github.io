---
layout: post
title: Cisco Packet Tracer - Troubleshoot a Network
description: Troubleshoot a network using ping and traceroute (This is part of Calbright's Network+ course and corresponds with Lab 37)
image: assets/images/posts/image_1798045876324.png
---

# Lab Objectives

The goal with this lab is to troubleshoot a network with connectivity issues. We have two devices using IPv4, and two using IPv6. We will need to be able to troubleshoot both and determine what is causing the problem. We will first diagnose the IPv4 network, and then diagnose the IPv6 network.

## Step 1: Determine Problem for IPv4 Network

The first thing we will need to do is determine the IP addresses of both computers on the network. To do this, simply run ipconfig from the command prompt. From this, we can see that PC1 has an IP of 10.10.1.98 and PC3 has an IP of 10.10.1.18 on the other network. This will be important to troubleshoot the network.

<img src="/assets/images/posts/image_1798043701114.png" width="auto" alt="image_1798043701114.png">

Now try and ping each computer's IP from the other. You will notice that they will both fail. If we do the same thing with tracert, we will notice that the connection seems to fail on the default gateway of the network. This gives us a hint as to what to investigate next.

<img src="/assets/images/posts/image_1798043863096.png" width="auto" alt="image_1798043863096.png">

Now log on to router 1 and use the command show ip route to view the routing table. You will notice that there are multiple connections via Serial0/0/1, which is the WAN connection, but there is no route for the network that we are trying to connect to, which is 10.10.1.16/28. The same is true if you check the routing table of router 3.

<img src="/assets/images/posts/image_1798043967405.png" width="auto" alt="image_1798043967405.png">

To fix this, enter global configuration mode and use the command ip route (ip address) (subnet mask) (next hop). This will allow you to add a new route to the routing table for the connection that needs to be made. Do this for router 1 and router 3 based on the needed route.

<img src="/assets/images/posts/image_1798044334826.png" width="auto" alt="image_1798044334826.png">

Now try and ping both computer again to see if it works. The connection will still fail. If we run tracert from computer 3, we will notice something interesting. There appears to be a loop! The packet is going back and forth from router 2 to router 3 in an infinite loop.

<img src="/assets/images/posts/image_1798044469378.png" width="auto" alt="image_1798044469378.png">

If we inspect the routing table of Router 2, we can see that both networks are connected to the routing table, but both appear to exit via the same interface. This is what's causing the loop. Since the router believes that our computer is on the other network, it will simply send the packet back where it came from.

<img src="/assets/images/posts/image_1798044557722.png" width="auto" alt="image_1798044557722.png">

To fix this, enter global configuration mode and add the corrected route that exits via serial 0/0/0 rather than s0/0/1.

<img src="/assets/images/posts/image_1798044712333.png" width="auto" alt="image_1798044712333.png">

Now try and ping both computers. If done correctly, the two computers should be able to talk to each other.

<img src="/assets/images/posts/image_1798044755769.png" width="auto" alt="image_1798044755769.png">

Congratulations, you have successfully troubleshooted the IPv4 network! Now we will repeat the same process for the IPv6 network.

## Step 2: Determine Problem for IPv6 Network

Start by running ipconfig on PC2 and PC4 to obtain the IPv6 address. From this, we know that PC2 has an IP address of 2001:DB8:1:1::2 and PC4 has an address of 2001:DB8:1:4::2.

<img src="/assets/images/posts/image_1798044904730.png" width="auto" alt="image_1798044904730.png">

If we try and ping both computer, the connection will fail. However, if we run tracert, we will notice that PC2 can reach all the way to R3. This suggests that the problem may lie with PC4.

<img src="/assets/images/posts/image_1798045161610.png" width="auto" alt="image_1798045161610.png">

If we run ipconfig on PC4, with further inspection we can see that the default gateway, FE80::2, does not align with the link-local address of the router, FE80::3. This is the likely culprit of the problem.

<img src="/assets/images/posts/image_1798045294818.png" width="auto" alt="image_1798045294818.png">

Go into the IP configuration tab and change the default gateway to FE80::3 so that it aligns with the correct default gateway. Now try and ping the computers again. If everything was done correctly, they should be able to communicate with each other once again.

<img src="/assets/images/posts/image_1798045424031.png" width="auto" alt="image_1798045424031.png">

Congratulations! You have now troubleshooted an IPv4 and IPv6 network, and now have more experience with troubleshooting network issues in the future.
