**Table of Contents**
* Intro
  * [Overview](#overview)
  * [IP Assignments](#ip-assignments-for-machines-staying)
  * [Network Diagram](#network-diagram)
* Technical Content
* Conclusion
  * [Troubleshooting](#troubleshooting)
  * [Reflection](#reflection)
***
#### Overview
Several systems from my environment have been retired. These include:
* rw01
* fw01
* web01

New issued machines to configure:

* traveler (same IP as rw01)
* edge01 (same config as fw01)
* web01 (replaced with nginx server)
* dhcp (DHCP server in the LAN)

Tasks for the assessment include:

* x
***
#### IP Assignments
* mgmt01-rune
  * Management system
  * Ubuntu Linux
  * 172.16.150.10/24
  * Gateway: 172.16.150.2/24 (fw01 LAN gateway)
* wks01-rune
  * Windows typical client VM 
  * Windows 10
  * 172.16.150.50
  * Gateway: 172.16.150.2/24 (fw01 LAN gateway)
* fw-mgmt-rune
  * Firewall between LAN and MGMT
  * vyos
  * LAN (eth0): 172.16.150.3/24
  * MGMT (eth1): 172.16.200.2/28
* mgmt02-rune
  * LAN Management System
  * Windows Server 2019
  * 172.16.200.11/28
  * Gateway: 172.16.200.2/28 (fw-mgmt MGMT gateway)
* wazuh-rune
  * Ubuntu server, taking over log01
  * Ubuntu Linux
  * 172.16.200.10/28
  * Gateway: 172.16.200.2/28 (fw-mgmt MGMT gateway)
* jump-rune
  * Jump box - initial access point for remote administration
  * Ubuntu Linux
  * 172.16.50.4/29 
  * Gateway: 172.16.50.2/29 (edge01 DMZ gateway)
* edge01-rune
  * main firewall (LAN-WAN-DMZ)
  * VyOS
  * 10.0.17.127/24 (WAN), 172.16.50.2/29 (DMZ), 172.16.150.2/24 (LAN)
* nginx-rune
  * nginx web server
  * Ubuntu Linux
  * 172.16.50.3/29
  * Gateway: 172.16.50.2 (edge01 DMZ gateway)
* traveler-rune
  * Windows that sits in the WAN
  * Windows
  * 10.0.17.27/24
  * Gateway: 10.0.17.2 (upstream)
***
#### Network Diagram
* <img width="615" height="511" alt="{85160407-74BA-4E71-AE56-CF7E0B6E2CFE}" src="https://github.com/user-attachments/assets/04da45ed-cd61-4b6e-a1cc-e08d48b876b4" />
***