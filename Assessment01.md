**Table of Contents**
* Intro
  * [Overview](#overview)
  * [IP Assignments](#ip-assignments-for-machines-staying)
  * [Network Diagram](#network-diagram)
* Technical Content
  * [Configuring edge01](#configuring-edge01)
  * [Configuring nginx](#configuring-nginx)
  * [Configuring traveler](#configuring-traveler)
  * [Configuring dhcp](#configuring-dhcp)
  * [Configuring Wazuh Agents](#configuring-wazuh-agents)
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

* Configuring edge01, nginx, traveler, and dhcp networking
* Add nginx and dhcp to wazuh agents
* Add firewall zones and rules on edge01
* Configure wks01 to automatically obtain a DHCP address
* Configure passwordless SSH between traveler and jump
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
#### Configuring edge01
> [!NOTE]
> Firewall config is NOT necessarily in order, as in I did not complete all the firewall config before the other tasks. I just put all the config in once place. I did basic routing for all machines and checked which deliverables needed more open access and completed those first.
* [Guide](https://github.com/rune-seregina/sec350-sp26/wiki/Lab01-%E2%80%90-Routing-and-DMZ#configuring-basic-routing-on-fw01)
* Assign network adapters
  * net0 = WAN
  * net1 = DMZ
  * net3 = LAN
  * <img width="547" height="74" alt="{8D03569E-2E82-4DF6-8092-CF8CACA7457B}" src="https://github.com/user-attachments/assets/6be3bfeb-c18f-4f40-a939-17068939b47f" />
* set hostname and new user
  * `set system host-name edge01-rune`
  * `set system login user rune`
  * `set system login user rune authentication plaintext-password <password>`
  * `set system login user vyos authentication plaintext-password <password>`
    * <img width="198" height="23" alt="{2E67879D-0D0C-4B98-ADB3-E74C29F81EFB}" src="https://github.com/user-attachments/assets/228cf53f-a59e-47a4-88b8-1e7de000491e" />
* set interface descriptions
  * `set interfaces ethernet eth0 description SEC350-WAN`
  * `set interfaces ethernet eth1 description SEC350-DMZ`
  * `set interfaces ethernet eth2 description SEC350-LAN`
* set interface addresses
  * `set interfaces ethernet eth0 address 10.0.17.127/24`
  * `set interfaces ethernet eth1 address 172.16.50.2/29`
  * `set interfaces ethernet eth2 address 172.16.150.2/24`
* oh hmm..eth0 has a dhcp address... let me [delete it](https://github.com/rune-seregina/sec350-sp26/wiki/Lab01-%E2%80%90-Routing-and-DMZ#vyos-guide)
  * `delete interfaces ethernet eth0 address dhcp`
  * looks better
    * <img width="338" height="311" alt="{DCE57D22-70F2-4671-9567-F1BA68C70FB9}" src="https://github.com/user-attachments/assets/9cfbaf01-c0f6-401e-b9f5-1ce9e8047c8d" />
* gateway and DNS
  * `set protocols static route 0.0.0.0/0 next-hop 10.0.17.2`
  * `set system name-server 10.0.17.2`
* NAT from WAN to DMZ
```
set nat source rule 10 description "NAT FROM DMZ to WAN"
set nat source rule 10 outbound-interface name eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade
```
* DMZ DNS forwarding
```
set service dns forwarding listen-address 172.16.50.2
set service dns forwarding allow-from 172.16.50.0/29
set service dns forwarding system
```
* NAT source rule from LAN to WAN
```
set nat source rule 20 description "NAT FROM LAN TO WAN"
set nat source rule 20 outbound-interface name eth0
set nat source rule 20 source address 172.16.150.0/24
set nat source rule 20 translation address masquerade
```
* LAN DNS forwarding
```
set service dns forwarding listen-address 172.16.150.2
set service dns forwarding allow-from 172.16.150.0/24
```
* NAT for MGMT to WAN
```
set nat source rule 30 description 'NAT FROM MGMT TO WAN'
set nat source rule 30 outbound-interface name 'eth0'
set nat source rule 30 source address '172.16.200.0/28'
set nat source rule 30 translation address 'masquerade'
```
* phew!!! mgmt01 finally has internet access so every command from here on out can be copy-pasted through chrome remote desktop. let's add a rule for that
  * `set service ssh listen-address 172.16.150.2`
  * <img width="786" height="404" alt="image" src="https://github.com/user-attachments/assets/cc415561-a48f-47cb-8f1e-d9c41d2e849b" />
* Below are the commands for creating firewall zones and linking them, but see [troubleshooting](#troubleshooting) for an explanation of why I set all my rules to accept first.
```
set firewall ipv4 name DMZ-to-LAN default-action 'drop'
set firewall ipv4 name DMZ-to-LAN default-log
set firewall ipv4 name LAN-to-DMZ default-action 'drop'
set firewall ipv4 name LAN-to-DMZ default-log
set firewall ipv4 name LAN-to-WAN default-action 'drop'
set firewall ipv4 name LAN-to-WAN default-log
set firewall ipv4 name DMZ-to-WAN default-action 'drop'
set firewall ipv4 name DMZ-to-WAN default-log
set firewall ipv4 name WAN-to-DMZ default-action 'drop'
set firewall ipv4 name WAN-to-DMZ default-log
set firewall ipv4 name WAN-to-LAN default-action 'drop'
set firewall ipv4 name WAN-to-LAN default-log
set firewall zone WAN member interface 'eth0'
set firewall zone DMZ member interface 'eth1'
set firewall zone LAN member interface 'eth2'
set firewall zone WAN from LAN firewall name 'LAN-to-WAN'
set firewall zone WAN from DMZ firewall name 'DMZ-to-WAN'
set firewall zone LAN from DMZ firewall name 'DMZ-to-LAN'
set firewall zone LAN from WAN firewall name 'WAN-to-LAN'
set firewall zone DMZ from LAN firewall name 'LAN-to-DMZ'
set firewall zone DMZ from WAN firewall name 'WAN-to-DMZ'
```
* RIP
```
set protocols rip interface eth2
set protocols rip network 172.16.50.0/29
```
* ok... time for some real firewalls
  * <img width="618" height="442" alt="image" src="https://github.com/user-attachments/assets/52d4fff0-fa51-4b88-96ee-995d9ae386e4" />
* LAN-to-WAN
```
set firewall ipv4 name LAN-to-WAN rule 1 action 'accept'
set firewall ipv4 name LAN-to-WAN rule 1 description 'Allow LAN to WAN all connections'
```
* WAN-to-LAN
```
set firewall ipv4 name WAN-to-LAN rule 1 action 'accept'
set firewall ipv4 name WAN-to-LAN rule 1 description 'Allow established traffic back from WAN to LAN'
set firewall ipv4 name WAN-to-LAN rule 1 state 'established'
```
* LAN-to-DMZ
```
set firewall ipv4 name LAN-to-DMZ rule 1 action 'accept'
set firewall ipv4 name LAN-to-DMZ rule 1 description 'Allow established traffic back from LAN to DMZ'
set firewall ipv4 name LAN-to-DMZ rule 1 state 'established'
```
```
set firewall ipv4 name LAN-to-DMZ rule 20 action 'accept'
set firewall ipv4 name LAN-to-DMZ rule 20 description 'Allow port 80 from LAN to nginx'
set firewall ipv4 name LAN-to-DMZ rule 20 destination address '172.16.50.3'
set firewall ipv4 name LAN-to-DMZ rule 20 destination port '80'
set firewall ipv4 name LAN-to-DMZ rule 20 protocol 'tcp'
```
```
set firewall ipv4 name LAN-to-DMZ rule 30 action 'accept'
set firewall ipv4 name LAN-to-DMZ rule 30 description 'Allow port 22 from mgmt01-rune to DMZ'
set firewall ipv4 name LAN-to-DMZ rule 30 destination port '22'
set firewall ipv4 name LAN-to-DMZ rule 30 protocol 'tcp'
set firewall ipv4 name LAN-to-DMZ rule 30 source address '172.16.150.10'
```
* WAN-to-DMZ
```
set firewall ipv4 name WAN-to-DMZ rule 1 action 'accept'
set firewall ipv4 name WAN-to-DMZ rule 1 description 'Allow established traffic back from WAN to DMZ'
set firewall ipv4 name WAN-to-DMZ rule 1 state 'established'
```
```
set firewall ipv4 name WAN-to-DMZ rule 10 action 'accept'
set firewall ipv4 name WAN-to-DMZ rule 10 description 'Allow HTTP from WAN to nginx'
set firewall ipv4 name WAN-to-DMZ rule 10 destination address '172.16.50.3'
set firewall ipv4 name WAN-to-DMZ rule 10 destination port '80'
set firewall ipv4 name WAN-to-DMZ rule 10 protocol 'tcp'
```
```
set firewall ipv4 name WAN-to-DMZ rule 20 action 'accept'
set firewall ipv4 name WAN-to-DMZ rule 20 description 'Allow SSH from WAN to jump-rune'
set firewall ipv4 name WAN-to-DMZ rule 20 destination address '172.16.50.4'
set firewall ipv4 name WAN-to-DMZ rule 20 destination port '22'
set firewall ipv4 name WAN-to-DMZ rule 20 protocol 'tcp'
```
* DMZ-to-WAN
```
set firewall ipv4 name DMZ-to-WAN rule 1 action 'accept'
set firewall ipv4 name DMZ-to-WAN rule 1 description 'Allow established traffic back from DMZ to WAN'
set firewall ipv4 name DMZ-to-WAN rule 1 state 'established
```
```
set firewall ipv4  name DMZ-to-WAN rule 10 action 'accept'
set firewall ipv4 name DMZ-to-WAN rule 10 description 'Allow nginx to ping WAN'
set firewall ipv4 name DMZ-to-WAN rule 10 destination address '10.0.17.0/24'
set firewall ipv4 name DMZ-to-WAN rule 10 protocol 'icmp'
set firewall ipv4 name DMZ-to-WAN rule 10 source address '172.16.50.3'
```
* DMZ-to-LAN
```
set firewall ipv4 name DMZ-to-LAN rule 1 action 'accept'
set firewall ipv4 name DMZ-to-LAN rule 1 description 'Allow established traffic back from DMZ to LAN'
set firewall ipv4 name DMZ-to-LAN rule 1 state 'established'
```
```
set firewall ipv4 name DMZ-to-LAN rule 10 action accept
set firewall ipv4 name DMZ-to-LAN rule 10 description 'Allow Wazuh agent connections'
set firewall ipv4 name DMZ-to-LAN rule 10 destination address '172.16.200.10'
set firewall ipv4 name DMZ-to-LAN rule 10 destination port '1514-1515'
set firewall ipv4 name DMZ-to-LAN rule 10 protocol 'tcp'
```
* NAT destination rule for jump
```
set nat destination rule 20 description 'SSH -> JUMP NAT'
set nat destination rule 20 destination port '22'
set nat destination rule 20 inbound-interface name 'eth0'
set nat destination rule 20 protocol 'tcp'
set nat destination rule 20 translation address '172.16.50.4'
set nat destination rule 20 translation port '22'
```
Tests:
  * <img width="337" height="131" alt="image" src="https://github.com/user-attachments/assets/7381f738-1d04-445e-bed1-2060993ba9c2" />
  * <img width="714" height="451" alt="image" src="https://github.com/user-attachments/assets/eae637a0-c2fd-4360-9bc1-d3b866ca6dfc" />
  * <img width="613" height="135" alt="image" src="https://github.com/user-attachments/assets/df998860-2fe2-4318-9dc4-5952dc5c0604" />
  * <img width="1030" height="422" alt="image" src="https://github.com/user-attachments/assets/c8a0bbae-557c-4e70-a3ec-c37260f63ec5" />
  * <img width="680" height="510" alt="image" src="https://github.com/user-attachments/assets/30d27182-37af-4168-aa81-746bcb9c35dd" />
  * <img width="404" height="183" alt="image" src="https://github.com/user-attachments/assets/2cba26b2-3d22-4c30-b146-bd19cbbd8156" />
  * <img width="685" height="700" alt="image" src="https://github.com/user-attachments/assets/f88e586a-9be1-4f95-be67-1f59e26e71ce" />
  * <img width="657" height="644" alt="image" src="https://github.com/user-attachments/assets/9ad5cad5-a290-4c87-85b6-a94c7131b7e3" />
***
#### Configuring nginx
* DMZ
  * <img width="398" height="22" alt="{14B430FD-6318-4BE5-90F1-DDD245F0179D}" src="https://github.com/user-attachments/assets/10957be0-4ec7-4552-83f6-5b865858d82a" />
* [Basic setup](https://github.com/rune-seregina/sec350-sp26/wiki/Lab06-%E2%80%90-Port-Forwarding-&-Jump-Boxes#jump-box)
  * `sudo passwd` (change champuser default password)
  * `sudo adduser rune`
  * `sudo usermod -aG sudo rune`
  * `sudo hostnamectl set-hostname nginx-rune`
    * `sudo vi /etc/hosts` > 127.0.0.1 = nginx-rune
  * `sudo vi /etc/netplan/50-cloud-init.yaml`
    * <img width="484" height="222" alt="{D33C7C86-CC4B-4A6E-9A0F-DF66F9FA86C6}" src="https://github.com/user-attachments/assets/248b9006-9287-4cdc-b12f-e6912524b345" />
  * `sudo netplan apply`
* [Web Server](https://github.com/rune-seregina/sec350-sp26/wiki/Lab07-%E2%80%90-Assessment-Prep#nginx-on-jump)
```
sudo apt update
sudo apt install nginx
cd /var/www/html
sudo nano index.nginx-debian.html
```
* <img width="237" height="103" alt="image" src="https://github.com/user-attachments/assets/a572c1f1-f94b-4ba2-a200-f3ef4bf4a463" />
* Firewall Port Forwarding
```
set nat destination rule 10 description "HTTP -> nginx NAT"
set nat destination rule 10 destination port 80
set nat destination rule 10 inbound-interface name eth0
set nat destination rule 10 protocol tcp
set nat destination rule 10 translation address 172.16.50.3
set nat destination rule 10 translation port 80
```
***
#### Configuring traveler
* WAN
  * <img width="287" height="19" alt="{12A3C441-404B-4A2F-BEC5-0067D3D9A8DD}" src="https://github.com/user-attachments/assets/163b734d-12ba-4f46-a037-393731b09b0e" />
* IP assignment
  * <img width="314" height="358" alt="{4C1B3EA8-EFEB-45F4-902C-A3E9F27182D6}" src="https://github.com/user-attachments/assets/a6ecd92a-054e-4d94-9e25-56441a90381e" />
* New admin
  * <img width="300" height="105" alt="{66B3A1C8-98D8-4455-898D-7662A6FC207D}" src="https://github.com/user-attachments/assets/f5b51d56-fc54-44c4-a0de-e1fd00ae764c" />
***
#### Configure dhcp
* LAN
  * <img width="370" height="24" alt="{7F54CE9E-A6DE-4DC5-B04D-2A2B4DC02F33}" src="https://github.com/user-attachments/assets/3404bb38-22bf-47cf-94bc-69cdea2b81bc" />
* Accounts and hostname
  * `passwd` (change default pw for champuser)
  * `sudo adduser rune`
  * `sudo usermod -aG sudo rune`
  * `sudo hostnamectl set-hostname dhcp-rune`
  * `sudo vi /etc/hosts` > 127.0.0.1 = dhcp-rune
* IP address
  * `sudo vi /etc/netplan/50-cloud-init.yaml`
  * <img width="502" height="231" alt="{05CB68BE-EE36-4B16-BDD2-7466E6C7F63F}" src="https://github.com/user-attachments/assets/1f4e18ea-5b28-4e14-87f3-d7ec4fd292e1" />
  * `sudo netplan apply`
* [DHCP Server Guide](https://github.com/rune-seregina/sec350-sp26/wiki/Lab07-%E2%80%90-Assessment-Prep#ubuntu-dhcp-server-on-jump)
```
sudo apt install isc-dhcp-server
sudo systemctl status isc-dhcp-server
sudo mv /etc/dhcp/dhcpd.conf /etc/dhcp/dhcpd.conf.orig
sudo nano /etc/dhcp/dhcpd.conf
```
```
default-lease-time 43200;
max-lease-time 86400;
option subnet-mask 255.255.255.0;
option broadcast-address 172.16.150.0;
option domain-name "rune.lan";
authoritative;
subnet 172.16.150.0 netmask 255.255.255.0 {
  range 172.16.150.100 172.16.150.150;
  option routers 172.16.150.2;
  option domain-name-servers 172.16.150.2;
}
```
  * `/etc/default/isc-dhcp-server`
    * <img width="147" height="47" alt="image" src="https://github.com/user-attachments/assets/521fc8e8-db70-47e2-8a19-32ced8fa0943" />
  * `sudo systemctl start isc-dhcp-server && sudo systemctl status isc-dhcp-server && sudo systemctl enable isc-dhcp-server`
  * wks01
    * Network Internet Access (lower right corner) > Network & Internet Settings > Change Adapter Options > Ipv4 > Obtain an IP Address automatically
    * <img width="552" height="533" alt="image" src="https://github.com/user-attachments/assets/a7e5d860-ba6a-4956-8b74-c9528de5c679" />
***
#### Configuring Wazuh Agents
* deleting web01 agent
  * `/var/ossec/bin/manage_agents`
  * <img width="403" height="302" alt="image" src="https://github.com/user-attachments/assets/bdf7d255-0aeb-4be6-ac8b-548081931560" />
* adding nginx agent
  * Wazuh drop down > Agents > deploy a new agent
  * <img width="768" height="544" alt="image" src="https://github.com/user-attachments/assets/bb4a9a29-d04d-450d-bcf9-abb93fe6827e" />
* SSH from mgmt01 to nginx
```
curl -so wazuh-agent-4.3.11.deb https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.3.11-1_amd64.deb && sudo WAZUH_MANAGER='172.16.200.10' WAZUH_AGENT_GROUP='linux' dpkg -i ./wazuh-agent-4.3.11.deb`
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```
* yay
  * <img width="394" height="149" alt="image" src="https://github.com/user-attachments/assets/ce6f98c4-b01e-49fd-9f4f-39fe1af6e51d" />
* DHCP wazuh agent
  * [USE THIS GUIDE TO MANUALLY ADD](https://github.com/rune-seregina/sec350-sp26/wiki/Lab06-%E2%80%90-Port-Forwarding-&-Jump-Boxes#wazuh-agent-on-jump)
  * mgmt01
    * `wget https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.7.5-1_amd64.deb`
    * `scp wazuh-agent_4.7.5-1_amd64.deb rune@172.16.150.50:/home/rune-admin/`
 * dhcp
    * `sudo dpkg -i wazuh-agent_4.7.5-1_amd64.deb`
    * `sudo apt-get install -f`
    * `sudo nano /var/ossec/etc/ossec.conf`
      * <img width="292" height="89" alt="image" src="https://github.com/user-attachments/assets/c75df895-5e4d-46bd-a94e-e184455ee91b" />
    * `sudo systemctl enable wazuh-agent && sudo systemctl start wazuh-agent && sudo systemctl status wazuh-agent`
***
#### Troubleshooting
* RIP edge01...
* Trying to use Chrome Remote Desktop without having a fully configured firewall lead to my connection dropping a few times because CRD needs an internet connection on either side to function. What I ended up doing was creating each firewall zone but temporarily setting each default action to accept so I could do some basic configuration before setting my restrictive firewall rules. Then as soon as I was able to configure my WAN-to-LAN and LAN-to-WAN firewalls my CRD connection stopped dropping :)
* tried to do the regular wazuh command on dhcp before I remembered that you CAN'T!! don't try that
***
#### Reflection
ALL THINGS CONSIDERED. It wasn't too bad thanks to my detailed documentation and assessment prep. I made sure to try and read through the lab instructions so that everything that required less restrictive firewalls was done first before adding firewall rules. Had some minor troubleshooting but nothing terrible!