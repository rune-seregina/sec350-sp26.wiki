**Table of Contents**
* Intro
  * [Overview](#overview)
  * [IP Assignments](#ip-assignments)
  * [Network Diagram](#network-diagram)
* Technical Content
  * [Checking Firewall Rules for web01 Software Add](#checking-firewall-rules-for-web01-software-add)
  * [Add mod_security to web01-rune](#add-mod_security-to-web01-rune)
  * [Download a PHP Webshell](#download-a-php-webshell)
  * [Try to Access /etc/passwd](#try-to-access-etcpasswd)
* Conclusion
  * [Troubleshooting](#troubleshooting)
  * [Reflection](#reflection)
***
#### Overview
This lab aims to augment web01 by adding a Web Application Firewall (WAF). I will then test how the WAF performs by running malicious HTTP requests against web01.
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
  * Gateway: 172.16.50.2/29 (fw01 DMZ gateway)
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
***
#### Network Diagram
* <img width="1070" height="780" alt="image" src="https://github.com/user-attachments/assets/018bd6f3-f237-4ad0-b073-d767e012ba18" />
***
#### Checking Firewall Rules for web01 Software Add
* Allow established connections from DMZ-to-WAN (fw01)
```
set firewall ipv4 name WAN-to-DMZ rule 1 description "Allow traffic back from DMZ to WAN"
set firewall ipv4 name WAN-to-DMZ rule 1 action accept
set firewall ipv4 name WAN-to-DMZ rule 1 state established
```
* Temporary rule for software updates
```
set firewall ipv4 name DMZ-to-WAN rule 999 description "Temp rule for software updates"
set firewall ipv4 name DMZ-to-WAN rule 999 action accept
set firewall ipv4 name DMZ-to-WAN rule 999 source address 172.16.50.3
```
***
#### Add mod_security to web01-rune
* web01-rune (ssh from mgmt01-rune)
  * `sudo dnf install mod_security mod_security_crs php php-common php-opcache php-cli php-gd php-curl php-mysqlnd -y`
* fw01-rune
  * `delete firewall ipv4 name DMZ-to-WAN rule 999` (commit and save)
  * `show firewall ipv4 name DMZ-to-WAN`
* web01-rune
  * `sudo systemctl restart httpd`
  * `sudo httpd -M | grep security2`
    * <img width="804" height="97" alt="{1BF79ADE-361C-45AD-9592-2320D4EE3C40}" src="https://github.com/user-attachments/assets/b56611da-7586-4377-99bd-8a3444d18913" />
***
### Download a PHP Webshell
* Install ifconfig
  * `sudo dnf install net-tools` (put rule 999 back to do this, check [troubleshooting](#troubleshooting)
* `cd /var/www/html`
  * `sudo vi shell.php`
* I found [this](https://gist.github.com/joswr1ght/22f40787de19d80d110b37fb79ac3985) simple php webshell and pasted it in.
* Access from rw01-rune
  * http://172.16.50.3/shell.php
  * <img width="868" height="353" alt="{2E6D0C5B-FD33-4FF7-BA22-16F25CC5E683}" src="https://github.com/user-attachments/assets/07e6d4dc-dcc5-4228-a3b2-d87f60242008" />
* Check error logs on web01
  * <img width="1369" height="484" alt="{931722E6-5824-43C4-A656-7C7058C2A9CD}" src="https://github.com/user-attachments/assets/e4635b05-ad18-4b3e-ac3d-387db3e66917" />
***
#### Try to Access /etc/passwd
* Try to access on rw01
  * <img width="583" height="194" alt="image" src="https://github.com/user-attachments/assets/d0eb104a-07ba-49c5-9b49-e86ece0808d2" />
* View web01 logs
  * <img width="933" height="332" alt="image" src="https://github.com/user-attachments/assets/d3360762-47a8-48fd-abde-50ea1af25e36" />
* View wazuh logs
  * <img width="946" height="379" alt="image" src="https://github.com/user-attachments/assets/fa60aafd-c05c-401e-ab1b-e0b0d01888c9" />
  * <img width="955" height="415" alt="image" src="https://github.com/user-attachments/assets/9d863c8b-ff74-47da-afb3-bbc10deb1f66" />
***
#### Troubleshooting
* Likely because I shutdown my PC to snapshot, rw01 did not retain a static route to web01 and was giving me errors. Luckily it was a quick fix and I found the command to restate the static route and restart network manager in [Lab 01](https://github.com/rune-seregina/sec350-sp26/wiki/Lab01-%E2%80%90-Routing-and-DMZ#testing-httpd-on-web01-from-rw01)
* The lab instructions were MEAN and didn't say that I needed to download ifconfig on web01 before removing rule 999. Easy fix though, just remade rule 999 to install ifconfig and then removed it again.
***
#### Reflection
* Nice easy lab break after the massive firewall config from last week :)