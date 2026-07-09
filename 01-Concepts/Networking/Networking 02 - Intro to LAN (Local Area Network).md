# LAN Topology

There are several topologies in a LAN:

## Star Topology
Devices are connected individually via a central networking device such as a switch or a hub. It is most commonly used because of its scalability and reliability. All the information which is being sent to a device is sent via this central networking device to which it is connected.

* **Advantages:** Easy to scale; you can add more central network devices if the demand increases.
* **Disadvantages:** Very expensive; due to the increased amount of central network devices, maintenance increases and troubleshooting an issue can be very hard.

## Bus Topology
Devices are connected on a single cable known as a backbone cable. It is like devices are the leaves on a stem, and the stem is the cable. The network can quickly become slow and bottlenecked if devices within the topology simultaneously request data. This bottleneck is hard to troubleshoot since all devices are connected on a single cable and pass/request data on the same line.

* **Advantages:** Easy to set up, cheap, and cost-efficient.
* **Disadvantages:** Single point of failure and troubleshooting is hard. If the backbone cable fails, none of the devices can transmit or receive data.

## Ring Topology
Also known as a token topology, devices are connected directly to each other forming a loop. There is very little dependency on dedicated hardware such as a hub or a switch. It works by sending data across the loop until it reaches the destined device (i.e., using other devices along the loop to pass the signal).

* **Advantages:** Easy to troubleshoot, cost-efficient, easy to set up, and less prone to bottlenecks.
* **Disadvantages:** A fault like a cable cut or a broken device can shut down the whole network.

---

# Networking Devices

## What is a Switch?
Switches are dedicated devices that are designed to aggregate multiple other networking devices such as printers, computers, and any other networking device using Ethernet. Devices plug into switch ports. Switches can connect a very large number of devices by having various port counts (e.g., 4, 8, 16, 24, 32, or 64 ports) for devices to plug into.

Switches are more efficient than hubs or repeaters. They keep track of which device is plugged into which port, which helps to send a packet directly to the target rather than repeating that packet to every port like a hub does. This significantly reduces network traffic.

## What is a Router?
A router's job is to connect networks and pass data between them, and this is done by routing. 

Routing is a label given to the process of data traveling across a network. Routing creates a path between networks so that data can be delivered.

* **Note:** Both switches and routers can be connected to one another. This increases the reliability of a network by adding multiple paths for the data to take. 
* **Advantage:** If one path goes down, another can be used (often at the cost of performance).


## Subnetting
Subnetting is a term given to splitting up a network into smaller, miniature networks within itself
subnetting is achieved by splitting up the number of hosts that can fit within the network, represented by a number called **subnet mask**.

Subnets uses IP address in three different ways:
1. Identify the network address
2. Identify the host address
3. Identify the default gateway

### Network Address 
This address identifies the start of the actual network and is used to identify a network's existence.
eg - a device with IP address of 192.168.1.100 will be on the network identified by 192.168.1.0

### Host Address
An IP address here is used to identify a device on the subnet.
eg - a device will have the network address of 192.168.1.1

### Default Gateway 
It's an special address assigned to a device on the network that is capable of sending information to another network.
eg - Any data that needs to go to a device that isn't on the same network will be sent to this device. These devices can use any host address but usually use either the first or last host address in a network.

#### Benefits of Subnetting 

1. Efficiency
2. Security
3. Full Control

## ARP (Address Resolution Protocol)

The technology which is responsible for devices to identify themselves on the network is called ARP.
ARP allows devices to associate their MAC address with their IP Address on the network. Each device in the network keep a log of MAC addresses associated with other devices.
When a device wants to communicate with another device, they send a broadcast to the entire network searching for the specific device, devices use ARP to find the MAC addresses of a device they want to communicate.

### How ARP works ? 
Each device within the network has a ledger to store information on *cache*, In context  of ARP, cache stores the identifiers of other devices on the network, the identifiers are IP address and MAC address,

To map these identifiers ARP sends to two messages - 
***ARP Request***
***ARP Reply***

When an ARP Request is sent, a message is broadcasted on the network asking other devices, what's the MAC address that owns this IP Address, when other device receive this message, they will only respond back if they own that IP Address and will send an ARP Reply with it's MAC address.
The requesting device now stores this mapping in the ARP cache for future use.


## DHCP (Dynamic Host Configuration Protocol)

DHCP servers are used to assign IP address for a newly configured device in the network.
It follows the following procedure to do the same - 
1. New Device which doesn't have a manually entered IP address, it send outs a search request named ***DHCP Discover*** to see if any DHCP server is present in the network.
2. If any DHCP server exist then it will reply back an new IP address named ***DHCP Offer*** to the new device.
3. The new device can confirm if it wants that new IP Address by sending out a response called ***DHCP Request*** 
4. On receiving this response from the device the DHCP server sends a confirm reply ***DHCP ACK*** to the device that it can start using that IP Address.

---
