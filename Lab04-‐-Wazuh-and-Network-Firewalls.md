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
* Conclusion
  * [Troubleshooting](#troubleshooting)
  * [Reflection](#reflection)
***
#### Overview
a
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
* a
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