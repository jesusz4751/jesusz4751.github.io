---
layout: post
title: Cisco Packet Tracer - Observe Client Interaction
description: Observe the process that a device takes when communicating with a server (This is part of Calbright's Network+ course and corresponds with Lab 44)
image: assets/images/posts/image_1798136587162.png
---

# Lab Objectives

The purpose of this lab is to observe how a device interacts with a server by viewing how a DNS and HTTP request works in real time.

## Step 1: Set Up Devices for Observation

Packet Tracer allows you to view a simulation of packet traversal via the simulation tab on the bottom right. Enter simulation mode, and change the event list filters to show only DNS and HTTP by using the Edit Filters button. We will be observing both of these protocols when we analyze how the computer communicates with the server for the first time.

<img src="/assets/images/posts/image_1798136092886.png" width="auto" alt="image_1798136092886.png">

Now log on to the PC, open the web browser, and type the URL www.example.com into the browser. This should create a packet, which you can see as a brown envelope on the PC. Now we are ready to observe how the computer talks to the server in real time.

<img src="/assets/images/posts/image_1798136194445.png" width="auto" alt="image_1798136194445.png">

## Step 2: Observe Traffic Behavior

Because the PC does not have an IP address for www.example.com, it sends out a DNS request to the server. If we observe the packet details, we can see that it only goes up to layer 2. This is because it does not know what IP address to send to, so it first sends a request to the MAC address of the server to obtain IP address details.

<img src="/assets/images/posts/image_1798136427965.png" width="auto" alt="image_1798136427965.png">

Once the server receives the DNS request, it acknowledges that the PC is sending a DNS request to find the IP of a domain, and it sends back the IP address that the PC was requesting for.

<img src="/assets/images/posts/image_1798136503425.png" width="auto" alt="image_1798136503425.png">

Now that the PC has received the correct IP address, it creates an HTTP request with the appropriate information and sends it out to the server.

<img src="/assets/images/posts/image_1798136636015.png" width="auto" alt="image_1798136636015.png">

The server now sees that the device is attempting to obtain the HTML file for the domain www.example.com, and sends back the web page to the PC. The PC gets the packet, sees that it is an HTTP packet, and uses it to display the web page.

<img src="/assets/images/posts/image_1798136697396.png" width="auto" alt="image_1798136697396.png">

Although simple, this lab has demonstrated exactly how a device can communicate with and request a file from a completely new device in real time. This can be applied on larger or real world networks, with the only difference being more devices in between the server and the PC.
