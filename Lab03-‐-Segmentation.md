**Table of Contents**
* Intro
  * [IP Assignments](#ip-assignments)
  * [Network Diagram](#network-diagram)
* Technical Content
  * [Configure wks01](#configuring-wks01)
  * [NAT from MGMT to WAN](#nat-from-mgmt-to-wan)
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
  * Windows 10
  * 172.16.150.50
  * Gateway: 172.16.150.2/24 (LAN gateway)
***
#### Network Diagram
* a 
***
#### Configure wks01
* LAN device!
  * <img width="459" height="30" alt="image" src="https://github.com/user-attachments/assets/55c3defb-8d6a-4cbe-bfa6-2f0dc1e4f15e" />
* Set system hostname:
  * File Explorer > This PC > Properties > Change Settings (Computer name) > "To rename this computer..." > wks01-rune
* New local admin
  * search "lusrmgr.msc"
    * Username: rune, Desc: local admin account, Password never expires
    * double click new account > Member of: Administrators
  * Restart to apply changes
* Change Default Admin Password
* Configure IP
  * Network & Internet settings > Change Adapter Options > IPv4 > Properties: 172.16.150.50
    * <img width="314" height="361" alt="image" src="https://github.com/user-attachments/assets/602e4551-68cb-4c1d-9996-8d3f65062572" />
* Testing
  * Ping to default gateway worked
    * <img width="331" height="81" alt="image" src="https://github.com/user-attachments/assets/7def25d5-28f5-403e-891b-5731d8026a44" />
  * DNS resolution worked
    * <img width="379" height="75" alt="image" src="https://github.com/user-attachments/assets/ff22e50a-0d6d-451a-af0c-9e4c8557b5ac" />
***
#### NAT from MGMT to WAN
```
configure
set nat source rule 30 description "NAT FROM MGMT to WAN"
set nat source rule 30 outbound-interface name eth0
set nat source rule 30 source address 172.16.200.0/28
set nat source rule 30 translation address masquerade
commit 
save 
```
***
#### Troubleshooting
* a
***
#### Reflection
* a