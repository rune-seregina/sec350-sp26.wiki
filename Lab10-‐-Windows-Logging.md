**Table of Contents**
* Intro
  * [Overview](#overview)
  * [IP Assignments](#ip-assignments-for-machines-staying)
  * [Network Diagram](#network-diagram)
* Technical Content
  * [Installing Active Directory Domain Services](#installing-active-directory-domain-services)
* Conclusion
  * [Troubleshooting](#troubleshooting)
  * [Reflection](#reflection)
***
#### Overview

***
#### IP Assignments
* mgmt01-rune
  * Management system
  * Ubuntu Linux
  * 172.16.150.10/24
  * Gateway: 172.16.150.2/24 (edge01 LAN gateway)
* wks01-rune
  * Windows typical client VM 
  * Windows 10
  * 172.16.150.50
  * Gateway: 172.16.150.2/24 (edge01 LAN gateway)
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
* dhcp-rune
  * DHCP for LAN workstations
  * Ubuntu CLI
  * 172.16.150.50/24
  * Gateway: 172.16.150.2 (edge01 LAN address)
***
#### Network Diagram
* <img width="615" height="511" alt="{85160407-74BA-4E71-AE56-CF7E0B6E2CFE}" src="https://github.com/user-attachments/assets/04da45ed-cd61-4b6e-a1cc-e08d48b876b4" />
***
#### Installing Active Directory Domain Services
* [ADDS Guide](https://github.com/rune-seregina/sys265-sp25/wiki/Lab00%E2%80%90-Routing-&-Windows#server-manager-on-mgmt01)
* Install on mgmt02-rune
  * Server Manager > Manage > Add Roles and Features > Server Roles > Active Directory Domain Services
    * <img width="627" height="447" alt="{F0A3853E-F373-4497-B399-ED358E6FF5B6}" src="https://github.com/user-attachments/assets/8f9d12ad-cd7e-4f6a-baf8-b71c6cfdc2a9" />
  * `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`
  * `Install-ADDSForest -DomainName rune.local`
    * <img width="746" height="185" alt="{6CDBAEEE-677D-49A1-AAA8-037191632B97}" src="https://github.com/user-attachments/assets/0c6bf124-006d-4ff6-bb41-9022b290de59" />
      * now wait for a restart
  * New admin user
    * Tools > Active Directory Users and Computers > Users > New > User
      * <img width="316" height="277" alt="{D42A491E-5724-4C45-A29B-C0BE70F77846}" src="https://github.com/user-attachments/assets/b94f9a24-cf87-4433-80e1-69c8bf39ce72" />
    * rune-adm > properties > member of > add 'Domain Admins'
      * <img width="303" height="395" alt="{C93829C5-FAE7-4579-9DBD-84BCE86CACE8}" src="https://github.com/user-attachments/assets/72470298-4dec-4a17-9baf-a0c348f29947" />
* Firewall Rules for Domain Joining
* Add wks01-rune to domain
  * Control Panel > System & Security > System > Change settings under Computer name, domain, and workgroup settings

