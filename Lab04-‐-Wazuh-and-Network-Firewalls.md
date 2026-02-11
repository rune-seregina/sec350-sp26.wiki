**Table of Contents**
* Intro
  * [Overview](#overview)
  * [IP Assignments](#ip-assignments)
  * [Network Diagram](#network-diagram)
* Technical Content
  * 4.1 - Wazuh
    * [Wazuh Installation](#wazuh-installation)
    * [Wazuh OSSEC Agent on web01](#wazuh-ossec-agent-on-web01)
    * [Testing Wazuh Logs](#testing-wazuh-logs)
  * 4.2 - Network Firewalls
    * [Prerequisites](#prerequisites)
    * [Configuring fw01](#configuring-fw01)
      * [Create firewalls for WAN to DMZ and DMZ to WAN](#create-firewalls-for-WAN-to-DMZ-and-DMZ-to-WAN)
      * [Assign Firewalls to Zones](#assign-firewalls-to-zones)
      * [Attempt Connection From rw01-rune to web01-rune (should fail now)](#attempt-connection-from-rw01-rune-to-web01-rune-should-fail-now)
      * [Allow HTTP inbound from WAN to web01 (DMZ) (append rule 10 to WAN-to-DMZ firewall)](#allow-http-inbound--from-wan-to-web01-dmz-append-rule-10-to-wan-to-dmz-firewall)
      * [Allowing Established Connections Back Out Again](#allowing-established-connections-back-out-again)
      * [Test wget Again (should be successful)](#test-wget-again-should-be-successful)
      * [DMZ and LAN Traffic Firewalls](#dmz-and-lan-traffic-firewalls)
      * [Examining Wazuh Logs](#examining-wazuh-logs)
      * [Allow Wazuh Agent Communications](#allowing-wazuh-agent-communications)
      * [Allowing Established Wazuh Traffic Back](#allowing-established-wazuh-traffic-back)
      * [Configure LAN-to-WAN Firewall](#configuring-lan-to-wan-firewall)
      * [Configure WAN-to-LAN Firewall](#configuring-wan-to-lan-firewall)
      * [New Rule on LAN to DMZ Firewall](#new-rule-on-lan-to-dmz-firewall)
      * [DMZ-to-LAN Allowing Traffic Back](#dmz-to-lan-allowing-traffic-back)
    * [Configure fw-mgmt-rune](#configure-fw-mgmt-rune)
      * [Configuring LAN-to-MGMT](#configuring-lan-to-mgmt)
      * [Configuring MGMT-to-LAN](#configuring-mgmt-to-lan)
    * [Final Firewall Testing](#final-firewall-testing)
* Conclusion
  * [Troubleshooting](#troubleshooting)
  * [Reflection](#reflection)
***
#### Overview
In this lab we are going to manage traffic between the LAN, DMZ, WAN and MGMT networks by implementing Firewall functionality.
***
#### IP Assignments
* rw01-rune
  * "Road Warrior" - sits in the WAN
  * Ubuntu Linux
  * 10.0.17.27/24
  * Gateway: 10.0.17.2/24 (upstream to internet)
* fw01-rune
  * Firewall - 3 interfaces for WAN, DMZ, LAN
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
* <img width="1070" height="780" alt="image" src="https://github.com/user-attachments/assets/a5417af0-3bdd-4548-8223-3b694c21a9a2" />
***
#### Wazuh Installation
* Single node installato
 * `curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i`
  * Keep note of password!
* I browsed to https://172.16.200.10 on mgmt01 and logged in with the credentials given
  * <img width="1042" height="773" alt="{5EAC6877-C68F-4D7E-AFA0-BDC1A4B124AA}" src="https://github.com/user-attachments/assets/24a5baef-ace7-4afa-b8e6-d442eb3f009d" />
***
#### Wazuh OSSEC Agent on web01
* Add a new group
  * Click the dropdown next to Wazuh
    * <img width="436" height="189" alt="{158FCC84-11B9-41DC-B2A6-2B1EB68E0028}" src="https://github.com/user-attachments/assets/6d04e351-0f11-439d-8e80-ddfa51c86d0d" />
  * Management > Groups > Add a new group > name "linux" 
    * <img width="854" height="58" alt="{67849C5E-6504-4613-91E0-C4C8954A6D62}" src="https://github.com/user-attachments/assets/4cb3d590-918e-423a-8bc1-3a95236d5d14" />
* Deploy a new agent
  * Wazuh drop down > Agents > deploy a new agent
  * <img width="752" height="504" alt="{8E1D04DD-5FCB-4F50-9FBC-7E49C9E1B935}" src="https://github.com/user-attachments/assets/8e0673d5-04be-48ed-becc-a5bde44be1d4" />
  * group: Linux
* Install chkconfig on web01 and run the provided commands
  * (from mgmt01): `ssh rune@172.16.50.3`
  * `sudo yum install chkconfig`
  * `sudo WAZUH_MANAGER='172.16.200.10' WAZUH_AGENT_GROUP='linux' yum install https://packages.wazuh.com/4.x/yum/wazuh-agent-4.3.11-1.x86_64.rpm`
  * `sudo systemctl daemon-reload`
  * `sudo systemctl enable wazuh-agent`
  * `sudo systemctl start wazuh-agent`
***
#### Testing Wazuh Logs
* From mgmt01-rune
  * `ssh fakeuser@172.16.50.3` (web01)
  * fail the login until prompted about it
* check wazuh security events
  * Wazuh dropdown > Agents > web01-rune > security events
    * <img width="1059" height="739" alt="{DEAF5114-ADA9-4817-829F-960772369D50}" src="https://github.com/user-attachments/assets/38e28245-64ca-4fd6-b737-e30f63abb772" />
***
#### Prerequisites
* rw01-rune can ping web01-rune
  * <img width="353" height="93" alt="{1502759A-AD33-4F22-A47A-5CFA4B1DC941}" src="https://github.com/user-attachments/assets/65ca2fb0-8ff0-4386-b5ee-cb2781dd03e7" />
* rw01-rune can browse to web01-rune
  * <img width="856" height="245" alt="{9FE6D407-6661-4629-B9A6-5DF1608396A9}" src="https://github.com/user-attachments/assets/8775e238-fb7e-499c-a702-57243c8635ec" />
* wks01-rune can browse web01-rune
  * <img width="839" height="268" alt="{A9BFC85A-A1FA-4E78-A3F3-D6C3059D438F}" src="https://github.com/user-attachments/assets/98c400d7-3149-4157-86de-f38e44288187" />
* wks01-rune can browse wazuh-rune
  * <img width="856" height="361" alt="{D7C513E1-488B-4E62-ACE9-5E151AD8A3A0}" src="https://github.com/user-attachments/assets/175bd17c-af0c-4add-80ca-c0cd8c37689b" />
* web01-rune can ping wazuh-rune
  * <img width="603" height="63" alt="{C5A1A912-33C6-4418-A4E9-CEFAB69D253B}" src="https://github.com/user-attachments/assets/14d626fe-b3a9-416e-a232-9f6fc994242c" />
***
#### Configuring fw01
* Create and link firewall zones to interfaces (eth0, eth1, eth2)
```
set firewall zone WAN
set firewall zone DMZ
set firewall zone LAN
set firewall zone WAN member interface eth0
set firewall zone DMZ member interface eth1
set firewall zone LAN member interface eth2
```
***
#### Create firewalls for WAN to DMZ and DMZ to WAN
* Lock down with default drop directive
* Log violations of firewall rules
```
set firewall ipv4 name WAN-to-DMZ default-action drop
set firewall ipv4 name DMZ-to-WAN default-action drop
set firewall ipv4 name WAN-to-DMZ default-log 
set firewall ipv4 name DMZ-to-WAN default-log
```
***
#### Assign Firewalls to Zones
```
set firewall zone WAN from DMZ firewall name DMZ-to-WAN 
set firewall zone DMZ from WAN firewall name WAN-to-DMZ 
```
***
#### Attempt Connection From rw01-rune to web01-rune (should fail now)
* <img width="356" height="70" alt="{EB18D876-10BB-4C40-971A-C946F32AA3B5}" src="https://github.com/user-attachments/assets/7593ae7e-90e9-4cbf-a4bc-9fde0bea493f" />
* View firewall logs
  * `tail -f /var/log/messages.1 | grep WAN`
  * <img width="627" height="59" alt="{A2581FD3-DA74-444A-9FB0-BF1240D27BC2}" src="https://github.com/user-attachments/assets/2fd626e5-a9eb-4921-8d45-e26db85e89c3" />
***
#### Allow HTTP inbound  from WAN to web01 (DMZ) (append rule 10 to WAN-to-DMZ firewall)
```
set firewall http ipv4 name WAN-to-DMZ rule 10 description "Allow HTTP from WAN to web01"
set firewall http ipv4 name WAN-to-DMZ rule 10 action accept
set firewall http ipv4 name WAN-to-DMZ rule 10 destination address 172.16.50.3
set firewall http ipv4 name WAN-to-DMZ rule 10 destination port 80
set firewall http ipv4 name WAN-to-DMZ rule 10 protocol tcp
```
  * `show firewall ipv4 name WAN-to-DMZ`
   * <img width="1151" height="325" alt="{4837D91C-F944-4F44-B91C-F654AFB533FC}" src="https://github.com/user-attachments/assets/82373e4c-15c5-45cb-b928-5a877ebcde1f" />
* Check that the new rule applied (drop from DMZ-to-WAN)
  * on rw01: `wget http://172.16.50.3`
  * <img width="796" height="75" alt="{3AED3C07-B45E-4254-A6B2-2EE878067660}" src="https://github.com/user-attachments/assets/cae22d42-7210-4c1a-9da9-09a7ddc64e77" />
  * `SPT=80` shows me that the source port 80 is accepting traffic inbound
  * but the `DMZ-to-WAN` firewall does not allow traffic back
***
#### Allowing Established Connections Back Out Again
```
set firewall ipv4 name DMZ-to-WAN rule 1 description "Allow packets coming back from DMZ to WAN"
set firewall ipv4 name DMZ-to-WAN rule 1 action accept
set firewall ipv4 name DMZ-to-WAN rule 1 state established
```
  * <img width="791" height="196" alt="{0E763A13-B7D5-4F68-B9EE-537508C4C362}" src="https://github.com/user-attachments/assets/8e2f0820-65b6-49c6-b1d6-23163b5312e1" />
***
#### Test wget Again (should be successful)
  * Make a new default web page on web01-rune
    * `cd /etc/httpd/conf.d/`
    * `sudo rm welcome.conf`
    * `cd /var/www/html`
    * `nano index.html`
      * <img width="105" height="129" alt="{B2F4BCA9-C5CC-4C96-8E67-6753AE70A0A0}" src="https://github.com/user-attachments/assets/513e561b-d480-4c45-b7ad-2fd539881f79" />
  * Access via rw01-rune
    * <img width="473" height="191" alt="{85AB23CE-9856-49A0-897F-2CB33566F253}" src="https://github.com/user-attachments/assets/055ef52d-4250-4b59-ac5d-a2d7713473df" />
***
#### DMZ and LAN Traffic Firewalls
* Set up LAN-to-DMZ
```
set firewall ipv4 name DMZ-to-LAN default-action drop
set firewall ipv4 name LAN-to-DMZ default-action drop
set firewall ipv4 name DMZ-to-LAN default-log 
set firewall ipv4 name LAN-to-DMZ default-log
```
* <img width="382" height="112" alt="{F32B5DC7-57E6-4155-A0A2-18C0C98588EC}" src="https://github.com/user-attachments/assets/ec17c67b-e57b-46fe-a489-cce99025d417" />

* Assign to zones
```
set firewall zone LAN from DMZ firewall name DMZ-to-LAN 
set firewall zone DMZ from LAN firewall name LAN-to-DMZ
```
* <img width="297" height="192" alt="{BEB307E3-09A1-41F5-BAA4-D70EE96833FF}" src="https://github.com/user-attachments/assets/df12bb59-6ffe-4124-a81b-2aa7a94f05ca" />
* <img width="299" height="136" alt="{EAEF8740-B623-470B-BF6F-2C319A30DEFA}" src="https://github.com/user-attachments/assets/09d7099e-c8e5-4404-b309-2be77f419e85" />
***
#### Examining Wazuh Logs
* <img width="521" height="118" alt="{CC3B148F-B14B-4CC1-8F68-A69A5D32D602}" src="https://github.com/user-attachments/assets/cdd4887e-ad05-43d5-bd6f-bc8c2dfeaafc" />
  * wazuh server expects clients to connect via tcp/1514 and tcp/1515
***
#### Allow Wazuh Agent Communications
* allow ports 1514, 1515 through DMZ-to-LAN firewall
```
set firewall ipv4 name DMZ-to-LAN rule 10 description "Allow Wazuh agent connections"
set firewall ipv4 name DMZ-to-LAN rule 10 action accept
set firewall ipv4 name DMZ-to-LAN rule 10 destination address 172.16.200.10
set firewall ipv4 name DMZ-to-LAN rule 10 destination port 1514-1515
set firewall ipv4 name DMZ-to-LAN rule 10 protocol tcp
```
* <img width="590" height="143" alt="{FADAB8CF-9E62-4A44-959F-69A4F31AD070}" src="https://github.com/user-attachments/assets/f2608b7f-cd3a-484a-9a5a-e732c0e7e110" />
***
#### Allowing Established Wazuh Traffic Back
* New LAN-to-DMZ rule allowing established connections back through
```
set firewall ipv4 name LAN-to-DMZ rule 1 description "Allow packets coming back from Wazuh to DMZ"
set firewall ipv4 name LAN-to-DMZ rule 1 action accept
set firewall ipv4 name LAN-to-DMZ rule 1 state established
```
* <img width="924" height="213" alt="{4E2273F7-F1BF-41B7-A74C-855538405B83}" src="https://github.com/user-attachments/assets/6ca25f5b-fa47-4ea1-baa2-21b426ed7156" />
***
#### Configure LAN-to-WAN Firewall
* Our LAN to WAN connection should have an "allow all" policy so that LAN clients can access internet resources
```
set firewall ipv4 name LAN-to-WAN default-action drop
set firewall ipv4 name LAN-to-WAN default-log 
set firewall zone WAN from LAN firewall name LAN-to-WAN
set firewall ipv4 name LAN-to-WAN rule 1 description "Allow LAN to WAN all connections"
set firewall ipv4 name LAN-to-WAN rule 1 action accept
```
* <img width="761" height="181" alt="{3E3397E6-C56D-4AF4-9590-4E5D221F0C57}" src="https://github.com/user-attachments/assets/661bd68c-28be-4350-a374-3aeae1566ab4" />
***
#### Configure WAN-to-LAN Firewall
```
set firewall ipv4 name WAN-to-LAN default-action drop
set firewall ipv4 name WAN-to-LAN default-log 
set firewall zone LAN from WAN firewall name LAN-to-WAN
set firewall ipv4 name WAN-to-LAN rule 1 description "Allow packets coming back from WAN to LAN"
set firewall ipv4 name LAN-to-WAN rule 1 action accept
set firewall ipv4 name LAN-to-WAN rule 1 state established
```
* <img width="887" height="209" alt="{879C1F7F-C2CA-401A-940E-B79E69F7A9A2}" src="https://github.com/user-attachments/assets/76061961-b97c-4b40-a73b-8f3e2be6ff6c" />
***
#### New Rule on LAN to DMZ Firewall
* Currently, no communication between LAN and DMZ. We want wks01 to be able to browse to web01 and we want mgmt01 to ssh into anything on the DMZ.
```
set firewall ipv4 name LAN-to-DMZ rule 20 description "Allow port 80 from LAN to web01-rune"
set firewall ipv4 name LAN-to-DMZ rule 20 action accept
set firewall ipv4 name LAN-to-DMZ rule 20 destination address 172.16.50.3
set firewall ipv4 name LAN-to-DMZ rule 20 destination port 80
set firewall ipv4 name LAN-to-DMZ rule 20 protocol tcp
```
* `show firewall ipv4 name LAN-to-DMZ`
  * <img width="818" height="237" alt="{F59CA8A2-CD51-4162-99DA-36110A94A9D2}" src="https://github.com/user-attachments/assets/f832b779-d638-471e-9377-65dfbfd0c721" />
```
set firewall ipv4 name LAN-to-DMZ rule 21 description "Allow port 22 from mgmt01-rune to DMZ"
set firewall ipv4 name LAN-to-DMZ rule 21 action accept
set firewall ipv4 name LAN-to-DMZ rule 21 source address 172.16.150.10
set firewall ipv4 name LAN-to-DMZ rule 21 destination port 22
set firewall ipv4 name LAN-to-DMZ rule 21 protocol tcp
```
* `show firewall ipv4 name LAN-to-DMZ`
  * <img width="822" height="216" alt="{0BA82C4A-2E22-4958-B1C5-5DED817C2EB2}" src="https://github.com/user-attachments/assets/1a0793c2-2741-4cc1-aa39-5f0a7d2bbfed" />
***
#### DMZ-to-LAN Allowing Traffic Back
```
set firewall ipv4 name DMZ-to-LAN rule 1 description "Allow traffic back from DMZ to LAN"
set firewall ipv4 name DMZ-to-LAN rule 1 action accept
set firewall ipv4 name DMZ-to-LAN rule 1 state established
```
* <img width="782" height="210" alt="{9D60F2FD-A8FB-49DA-9B43-05C257D88128}" src="https://github.com/user-attachments/assets/017f036d-d6fe-4394-befd-d1f9ba5e8e84" />
***
#### Configure fw-mgmt-rune
* Goals:
  * LAN-to-MGMT
    * Allows 1514,1515/tcp from LAN to wazuh
    * Allows 443/tcp from mgmt01 on LAN to wazuh
    * Allows 22/tcp from mgmt01 on LAN to wazuh
    * Allows established traffic back through the related firewall
 * MGMT-to-LAN
    * Allows MGMT to initiate any connection to the LAN
    * Allows MGMT to initiate any connection to the DMZ
    * Allows established traffic back again
* Testing:
  * Successful wget to web01
  * Successful ping to mgmt01
  * Failed ping outside because I didn't explicitly allow MGMT to go anywhere but LAN and DMZ.
***
#### Configuring LAN-to-MGMT
* Set zones and interfaces as members
```
set firewall zone LAN
set firewall zone MGMT
set firewall zone LAN member interface eth0
set firewall zone MGMT member interface eth1
set firewall ipv4 name LAN-to-MGMT default-action drop
set firewall ipv4 name LAN-to-MGMT default-log 
set firewall ipv4 name MGMT-to-LAN default-action drop
set firewall ipv4 name MGMT-to-LAN default-log 
set firewall zone MGMT from LAN firewall name LAN-to-MGMT
set firewall zone LAN from MGMT firewall name MGMT-to-LAN
```
* Allow 1514,1515 tcp from LAN to wazuh-rune
```
set firewall ipv4 name LAN-to-MGMT rule 10 description "Allow 1514,1515/tcp from LAN to wazuh-rune"
set firewall ipv4 name LAN-to-MGMT rule 10 action accept
set firewall ipv4 name LAN-to-WAN rule 10 destination address 172.16.200.10
set firewall ipv4 name LAN-to-WAN rule 10 destination port 1514-1515
set firewall ipv4 name LAN-to-WAN rule 10 protocol tcp
```
* <img width="911" height="319" alt="{A1F5FE6D-69B2-4A5D-A627-A4BB61160150}" src="https://github.com/user-attachments/assets/37f74792-5cd0-47a8-882b-0821405d6d2b" />
* Allow 443/tcp from mgmt01-rune to wazuh-rune
```
set firewall ipv4 name LAN-to-MGMT rule 20 description "Allow 443/tcp from mgmt01-rune to wazuh-rune"
set firewall ipv4 name LAN-to-MGMT rule 20 action accept
set firewall ipv4 name LAN-to-MGMT rule 20 destination address 172.16.200.10
set firewall ipv4 name LAN-to-MGMT rule 20 source address 172.16.150.10
set firewall ipv4 name LAN-to-MGMT rule 20 destination port 443
set firewall ipv4 name LAN-to-MGMT rule 20 protocol tcp
```
* <img width="669" height="224" alt="image" src="https://github.com/user-attachments/assets/a562be6e-4f45-42df-ae39-c417df15b92b" />
* Allow 22/tcp from mgmt01-rune on LAN to wazuh-rune
```
set firewall ipv4 name LAN-to-MGMT rule 30 description "Allow 22/tcp from mgmt01-rune to wazuh-rune"
set firewall ipv4 name LAN-to-MGMT rule 30 action accept
set firewall ipv4 name LAN-to-MGMT rule 30 destination address 172.16.200.10
set firewall ipv4 name LAN-to-MGMT rule 20 source address 172.16.150.10
set firewall ipv4 name LAN-to-MGMT rule 30 destination port 22
set firewall ipv4 name LAN-to-MGMT rule 30 protocol tcp
```
* <img width="660" height="224" alt="image" src="https://github.com/user-attachments/assets/fefd33e8-900f-4645-9597-84782bc08d36" />
* Allows established traffic back through the related firewall
```
set firewall ipv4 name LAN-to-MGMT rule 1 description "Allow any established traffic ack through from LAN to MGMT"
set firewall ipv4 name LAN-to-MGMT rule 1 action accept
set firewall ipv4 name LAN-to-MGMT rule 1 state established
```
* <img width="825" height="83" alt="image" src="https://github.com/user-attachments/assets/561c6881-6e5a-4aa3-bfda-c686ce0c46de" />
#### Configuring MGMT-to-LAN
* Default options
* Allows MGMT to initiate any connection to the LAN
```
set firewall ipv4 name MGMT-to-LAN rule 10 description "Allow MGMT to LAN all connections"
set firewall ipv4 name  MGMT-to-LAN rule 10 action accept
```
* <img width="550" height="80" alt="image" src="https://github.com/user-attachments/assets/f8491ef8-ecbd-41a8-be5e-18b8171baee6" />
* Allows MGMT to initiate any connection to the DMZ
```
set firewall ipv4 name MGMT-to-LAN rule 20 description "Allow MGMT to DMZ all connections"
set firewall ipv4 name  MGMT-to-LAN rule 20 action accept
set firewall name MGMT-to-LAN rule 20 destination address '172.16.50.0/29'
```
* <img width="545" height="129" alt="image" src="https://github.com/user-attachments/assets/2b0a4087-11e2-48b1-97b9-c8b5ed99bfd9" />
* Allows established traffic back through the related firewall
```
set firewall ipv4 name MGMT-to-LAN rule 1 description "Allow any established traffic back through from MGMT to LAN"
set firewall ipv4 name MGMT-to-LAN rule 1 action accept
set firewall ipv4 name MGMT-to-LAN rule 1 state established
```
* <img width="815" height="82" alt="image" src="https://github.com/user-attachments/assets/f6ff9bb0-d79e-4f24-b3b0-0b240ec32951" />
***
#### Final Firewall Testing
* `Invoke-WebRequest`, ping to mgmt01-rune, and ping from champlain.edu from mgmt02-rune (champlain.edu should fail)
  * <img width="622" height="509" alt="image" src="https://github.com/user-attachments/assets/ef4ff863-2202-40b4-98df-01e1765f0b31" />
* Access wazuh-rune from mgmt01-rune
  * <img width="1264" height="597" alt="image" src="https://github.com/user-attachments/assets/c32f1e4e-7c9a-4283-91e8-a41d8b0b836f" />
***
#### Troubleshooting
* Chrome Remote Desktop DIED!!!!! I couldn't get it back up. I think I killed it by snapshotting my mgmt01 VM while it was on (lesson learned). I deleted CRD from my box and had to wait to reinstall it as I was in the middle of my firewall config
  * <img width="462" height="190" alt="{910232B4-0323-48EB-A2C5-0C597AE011DF}" src="https://github.com/user-attachments/assets/d11e3f3e-10b2-4aba-9430-ac31aabac545" />
  * Once I got my LAN firewall rules configured I followed my [documentation from Lab 2](https://github.com/rune-seregina/sec350-sp26/wiki/Lab02-%E2%80%90-Timezones-&-Logging#install-chrome-remote-desktop) and got it back up :)
  * <img width="1515" height="1033" alt="{15D85F5F-DFE7-4BB8-9FAD-6969ABBA6586}" src="https://github.com/user-attachments/assets/cf6f18b3-45fa-40d9-b259-bcff4e90b661" />
***
#### Reflection
Holy cow!!! So much vyos config that I was so sick of it by the end. Luckily, I have my config files if I ever need to do this again wink wink