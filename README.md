## **Project Overview**

This project implements a simulated Software-Defined Network (SDN) using Mininet and a Python-based SDN controller.The network consists of five segmented subnets connected through virtual switches. A centralized controller manages network traffic using OpenFlow rules, allowing for programmable traffic forwarding, access control, and network isolation.

## **Objectives**

Design and simulate a virtual network using Mininet.
Implement centralized network control through a Python-based SDN controller.
Configure multiple subnets to simulate network segmentation.
Implement traffic filtering and access control using OpenFlow rules.
Test network connectivity and verify traffic isolation between network segments.

## **Technologies Used**
Mininet: Network emulation and virtual topology creation.
Python: SDN controller implementation.
OpenFlow: Communication protocol between the controller and virtual switches.
Linux: Development and execution environment.

## **Network Architecture**

The simulated network consists of five subnets connected through virtual OpenFlow switches.
The SDN controller communicates with the switches to manage traffic forwarding and enforce network policies.
Key architectural components:
Controller: Centralized management of network behavior and traffic policies.
Virtual Switches: Forward packets according to installed flow rules.
Virtual Hosts: Represent end devices connected to the network.

## **Testing and Validation**

Network functionality was evaluated through connectivity and traffic-filtering tests.
Testing included:
Verifying connectivity between hosts using ping.
Testing communication between different subnets.
Validating traffic filtering and firewall rules.
Confirming that restricted traffic was blocked according to configured policies.
