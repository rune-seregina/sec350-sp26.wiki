**Table of Contents**
* Intro
  * [Overview](#overview)
  * [IP Assignments](#ip-assignments-for-machines-staying)
  * [Network Diagram](#network-diagram)
* Technical Content
  * [Installing Active Directory Domain Services](#installing-active-directory-domain-services)
  * [Wazuh on wks01 and mgmt02](#wazuh-on-wks01-and-mgmt02)
  * [Wazuh Tests](#wazuh-tests)
* Conclusion
  * [Troubleshooting](#troubleshooting)
  * [Reflection](#reflection)
***
#### Overview
I've worked with Wazuh all semester.  In this lab, I am going to install the wazuh agent on my LAN and MGMT based windows system. 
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
  * Guide: https://infohub.essingtonits.co.uk/knowledge-base/firewall-ports-for-active-directory-domain-join/
    * I wasn't sure about specific inbound and outbound ports, so I allowed the ports on LAN-to-MGMT and MGMT-to-LAN as ~~both source and~~ destination ports.
  * [Port Groups](https://docs.vyos.io/en/latest/configuration/firewall/groups.html)
```
set firewall group port-group TCP-FOR-ADJOIN description "tcp ports for mgmt AD join"
set firewall group port-group TCP-FOR-ADJOIN port (# or range)
```
  * <img width="734" height="247" alt="{AB41F188-AB1B-405A-BE8A-16B93BDABE41}" src="https://github.com/user-attachments/assets/e00b98cf-9b87-4d4f-926a-867ab44029d1" />
```
set firewall group port-group UDP-FOR-ADJOIN description "udp ports for mgmt AD join"
set firewall group port-group UDP-FOR-ADJOIN port (# or range)
```
  * <img width="736" height="167" alt="{D20EBE55-BBBC-4080-961C-2093DA83F59D}" src="https://github.com/user-attachments/assets/7b1fdda4-1c1a-4969-b680-54732d339be4" />

  * LAN-to-MGMT
```
set firewall ipv4 name LAN-to-MGMT rule 50 description "Allow AD joins for mgmt (TCP)"
set firewall ipv4 name LAN-to-MGMT rule 50 action accept
set firewall ipv4 name LAN-to-MGMT rule 50 protocol tcp
set firewall ipv4 name LAN-to-MGMT rule 50 destination group port-group TCP-FOR-ADJOIN

set firewall ipv4 name LAN-to-MGMT rule 51 description "Allow AD joins for mgmt (UDP)"
set firewall ipv4 name LAN-to-MGMT rule 51 action accept
set firewall ipv4 name LAN-to-MGMT rule 51 protocol udp
set firewall ipv4 name LAN-to-MGMT rule 51 destination group port-group UDP-FOR-ADJOIN
```
  * <img width="714" height="287" alt="{41041858-621D-4C91-9A24-8DEE6454C08C}" src="https://github.com/user-attachments/assets/773a6c60-ec76-4027-b0f2-0fbb63d86294" />
  * <img width="712" height="286" alt="{F07CBB80-D599-4CCD-B89B-4AF5DC2C342E}" src="https://github.com/user-attachments/assets/1b75c29d-5d29-4450-97df-912387a9e23b" />
  * MGMT-to-LAN
```
set firewall ipv4 name MGMT-to-LAN rule 30 description "Allow AD joins for mgmt (TCP)"
set firewall ipv4 name MGMT-to-LAN rule 30 action accept
set firewall ipv4 name MGMT-to-LAN rule 30 protocol tcp
set firewall ipv4 name MGMT-to-LAN rule 30 destination group port-group TCP-FOR-ADJOIN

set firewall ipv4 name MGMT-to-LAN rule 31 description "Allow AD joins for mgmt (UDP)"
set firewall ipv4 name MGMT-to-LAN rule 31 action accept
set firewall ipv4 name MGMT-to-LAN rule 31 protocol udp
set firewall ipv4 name MGMT-to-LAN rule 31 destination group port-group UDP-FOR-ADJOIN
```
  * <img width="715" height="286" alt="{D8A1EDD6-45D5-43C2-AFE5-356E8674D01C}" src="https://github.com/user-attachments/assets/2da80114-7cf8-4c03-a542-db697d272079" />
  *<img width="714" height="283" alt="{80036619-DC08-4F61-A845-1B7965489C87}" src="https://github.com/user-attachments/assets/ee530536-c6e9-41b8-8eeb-326b54ae266b" />
* Add wks01-rune to domain
  * 1. Change DNS to mgmt02
    * Network Connections (bottom right) > Ethernet > Properties > IPv4
      * <img width="343" height="387" alt="{CA95518C-1E7B-4BC5-8B85-E4A5B692D1DF}" src="https://github.com/user-attachments/assets/93b422db-0aa1-4350-9e5c-6c92ee1dc957" />
  * Control Panel > System & Security > System > Change settings under Computer name, domain, and workgroup settings
    * <img width="277" height="339" alt="{9D117350-0479-4FC8-8B83-333491C084D5}" src="https://github.com/user-attachments/assets/6cae3cc4-9fcf-43bb-b5ec-aa49dbef931b" />
    * type in the domain admin credentials
    * <img width="237" height="129" alt="{89E2C495-EB55-4544-96C5-B20DF460A961}" src="https://github.com/user-attachments/assets/65fc900d-2c46-4267-82a7-b7147d2fdaf2" />
***
#### Wazuh on wks01 and mgmt02
* LAN and MGMT have no internet (WAN connection... let's set a temp rule for this wazuh add
```
set firewall ipv4 name LAN-to-MGMT rule 999 description "temp rule for wazuh add"
set firewall ipv4 name LAN-to-MGMT rule 999 action accept
set firewall ipv4 name MGMT-to-LAN rule 999 description "temp rule for wazuh add"
set firewall ipv4 name MGMT-to-LAN rule 999 action accept
```
* [New Wazuh Group](https://github.com/rune-seregina/sec350-sp26/wiki/Lab04-%E2%80%90-Wazuh-and-Network-Firewalls#wazuh-ossec-agent-on-web01)
  * Wazuh dropdown > Management > Groups > Add a new group > name "windows"
* Deploying new agents
  * Wazuh drop down > Agents > deploy a new agent
    * <img width="644" height="712" alt="{E0A3A336-553D-4DC8-9226-A2EB348A92AE}" src="https://github.com/user-attachments/assets/0ed846c2-0d7b-4091-a1ac-a126cefe608e" />
  * mgmt02 (run PowerShell as admin and paste commands)
    * <img width="730" height="208" alt="{A81DB294-82D5-4E4B-AE60-A092CCDF534B}" src="https://github.com/user-attachments/assets/7dee3907-6542-4388-bcaf-f465d94de3c7" />
    * <img width="270" height="44" alt="{7C035C5E-0D6B-4A02-ABE7-8318D57AA297}" src="https://github.com/user-attachments/assets/bcd5092b-3456-43b6-b9ca-41e576ea7e4d" />
  * wks01
    * <img width="727" height="86" alt="{CD6B9244-B79C-49E1-9942-BBA4FE7DDE23}" src="https://github.com/user-attachments/assets/cfab2f36-79a1-4a6f-a0a0-5c3c81687447" />
* Delete those firewall rules!
***
#### Wazuh Tests
* 1. Login to a regular domain user account yourname@yourdomain on wks1.
  * <img width="829" height="579" alt="{5102D105-9B6B-4C07-84CB-B41AEA6832AE}" src="https://github.com/user-attachments/assets/00d0dbb6-c5de-4c40-b891-713022271640" />
* 2. Login to a junk account ‘eviluser@yourdomain’ on wks1.
  * <img width="1283" height="747" alt="{E3CC687A-0F68-4141-8A5E-5828A6FD0178}" src="https://github.com/user-attachments/assets/150e4824-f0e0-4758-b98a-611afba2bc3e" />
* 3. RDP from wks1 to mgmt02 using your valid domain user-adm credentials
  * <img width="2341" height="719" alt="{DB27A483-DE0E-4D5E-8B50-9F02C285682B}" src="https://github.com/user-attachments/assets/ff1d02a5-5a35-4bf8-b0f3-27565aaa3f67" />
    * could not get it to show RDP specific information
* 4. Do the RDP test again, but use incorrect credentials.  Make sure to show that this was a remote login. Include the source address or hostname.
  * <img width="324" height="94" alt="{A4AC4CB8-4773-4615-B792-9BF86D1F4011}" src="https://github.com/user-attachments/assets/cd132b8e-59f5-4f89-9c28-01ba8045af33" />
***
#### Troubleshooting
* I originally set destination AND source ports for each of my firewall rules (as visible in my screenshots), however vyos interprets this as the source and destination port having to match up in order for the packet to pass through, which was not my intention. I went back and deleted the "source" category of my four rules for it to work.
***
#### Reflection
Wasn't too bad! Usually not the biggest fan of Windows but this was less painful than a lot of other Windows config. Not sure why RDP was being weird with Wazuh.