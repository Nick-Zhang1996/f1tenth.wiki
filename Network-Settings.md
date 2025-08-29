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
* `192.168.10.2`:
