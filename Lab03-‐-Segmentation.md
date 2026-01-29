**Table of Contents**
* Intro
  * [IP Assignments](#ip-assignments)
  * [Network Diagram](#network-diagram)
* Technical Content
  * [Configure wks01]
* Conclusion
  * [Troubleshooting](#troubleshooting)
  * [Reflection](#reflection)
***
#### IP Assignments
* rw01-rune
  * "Road Warrior" - sits in the WAN
  * Ubuntu Linux
  * 10.0.17.27/24
  * Gateway: 10.0.17.2/24 (upstream to internet)
* fw01-rune
  * "Firewall" - 3 interfaces for WAN, DMZ, LAN
  * vyos
  * WAN (eth0): 10.0.17.127/24
  * DMZ (eth1): 172.16.50.2/29
  * LAN (eth2): 172.16.150.2/24
* web01-rune
  * Web Server
  * Rocky Linux
  * 172.16.50.3/29
  * Gateway: 172.16.50.2/29 (DMZ gateway)
* log01-rune
  * Log system for web server
  * Rocky Linux
  * 172.16.50.5/29
  * Gateway: 172.16.50.2/29
* mgmt01-rune
  * Management system
  * Ubuntu Linux
  * 172.16.150.10/24
  * Gateway: 172.16.150.2/24 (LAN gateway)
* wks01-rune
  * Windows typical client VM 
  * Windows
  * 
***
#### Network Diagram
* a 
***
#### Configure wks01
* LAN device!
  * <img width="459" height="30" alt="image" src="https://github.com/user-attachments/assets/55c3defb-8d6a-4cbe-bfa6-2f0dc1e4f15e" />

***
#### Troubleshooting
* a
***
#### Reflection
* a