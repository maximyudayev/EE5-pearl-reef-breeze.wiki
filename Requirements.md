## Problem Description

GroupT's Solar Team will participate in a 24 hour endurance race. To maximize the chance of winning, it is crucial to develop a vehicle monitoring system which would allow bidirectional communication with the monitoring setup of telemetry data and control commands over a private mesh network.

_**//Insert here screenshot of final GUI**_

The client will then use the system to adjust the racing strategy and wirelessly conduct technical service. The task calls for consistent, uninterrupted low-rate flow of data and longevity of devices over the period of the race, while allowing for further scalability in data rate, number of nodes in the network, as well as system expansion through software for added functionality by the client.

## Requirements

The requirements for such system:

*  Ultra low power consumption (especially the in-vehicle node)
*  No battery powered devices inside the vehicle
*  Communication with the vehicle's CAN (in-vehicle device only)
*  24 kbps RF data rate, with room for increase
*  Robust and reliable
*  Easy to setup and  work with for the client
*  Battery life exceeding duration of 24 hour race (non-vehicle devices)
*  Smallest possible form factor and weight (smaller than XBee proposed by the client)
*  High receiver sensitivity, high output power
*  RF transceiver operating in the ISM band and complying with hum radio regulations
*  Cheaper overall cost than the current XBee solution
*  Encrypted traffic

## Added Features

To accompany the basic requirement product, our team proposed following extra added features to further expand the functionality of the system:

*  Fully ground-up custom-made low power embedded devices
*  Custom implementation of IEEE 802.15.4 mesh network open protocol standard
*  Browser based GUI for data visualisation and interpretation
*  Local database for race data storage
*  Power saving modes and wake-on-radio features
*  Bidirectional wireless communication with the vehicle for vehicle systems adjustment and technical service
*  Vehicle position localization via piggy-backed message transmissions
*  Over The Air updates of firmware
*  PC serial programming toolchain or CLI
*  PC driver for wireless mesh network joining
*  Wired PC to node connection for mesh network joining via gateway
*  Spare fanned-out IO's for future use
*  Dual-variant device for cheap and easy manufacturing and replacement
*  ESD protection on "touchy" places
*  LED status indicators
