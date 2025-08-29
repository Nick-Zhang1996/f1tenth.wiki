There're three networks you will interact with:

* The MK425 Lab WiFi
* The Indoor Flight Lab (IFL) MK101 Lab WiFi
* The GTother / eduroam Wifi, or wired network

We will explain the use case scenario, how each is set up, and how to interact with it.

### MK425 Lab WiFi:

This network is intended for you to work on the car while you're in MK425 or on the 4th floor of MK building. 
A common use scenario is to connect your computer and the car to this network so you can SSH into the car, and also allow ROS to communicate between your laptop and the car. 
Your car should automatically connect to this network when it's in range during power-up.
We have assigned static IP address for this network, which is posted on the car.

You would power up your car, connect your laptop to this network, then start your work. 

It is a local network (LAN), which means you will not get internet access.

This network supplied by a white TP Link router on the middle desk. SSID: TP-LINK_F4D4, Password is posted on a sticker at the bottom of the router. 
This network is used by other projects in MK425, so please do not adjust any settings as it may cause problems elsewhere.

The subnet is `192.168.10.0` with a subnet mask of `255.255.255.0`, which means any IP address that's `192.168.10.x` will be in this subnet. 
 IP addresses used are
* `192.168.10.1`: Gateway, the router
* `192.168.10.2`: Optitrack computer
* `192.168.10.3`: Nick's lab desktop
* `192.168.10.4`: Nick's lab laptop
* `192.168.10.10-19`: BuzzRacer car platforms
* `192.168.10.20-29`: F1tenth car platforms.

### IFL Lab Network

The IFL lab network is for when you're in IFL.
We can treat it identically as MK425's network, we've configured the subnet to be the same.
The subnet is also `192.168.10.x`.

If Vicon is turned on, visual tracking updates will be broadcasted on this network. 
The network is provided by the black/red router. There's another slim black router that's sometimes used. As IFL is shared by many labs, 
we cannot ensure the network setting is the same every time, please make sure to check before you use it. 
Generally it should be acting as a router (no an AP), and has address `192.168.10.x`. 
You may run into issues with multicast, which ROS uses for packet delivery. In that case, you need to manually set the routing table. 
We will update the wiki as we get close to that. 


### Car's Network setting

Onboard the car there are two network interfaces. 
The one with address `192.168.0.x` is for the Lidar only. The Lidar acts as an access point and the car treats it as a gateway. 
The lidar itself is on `192.168.0.1` or `192.168.0.2`, and it assigns a random address in the subnet for the onboard Jetson. 

The other wireless interface with address `192.168.10.x` is for interacting with lab wifi. Should you need to connect to eduroam / GTother, please make sure you set the network settings (IP address, subnet mask, gateway etc.) back to its original settings. 
We are buying some wifi dongles so we can have a separate, dedicated interface for WAN (internet) only, but that hasn't gone through yet.

