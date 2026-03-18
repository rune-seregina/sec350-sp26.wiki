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
  * `set interfaces ethernet eth1 description SEC350-LAN`
* set interface addresses
  * `set interfaces ethernet eth0 address 10.0.17.127/24`
  * `set interfaces ethernet eth1 address 172.16.50.2/29`
  * `set interfaces ethernet eth1 address 172.16.150.2/24`
* oh hmm..eth0 has a dhcp address... let me [delete it](https://github.com/rune-seregina/sec350-sp26/wiki/Lab01-%E2%80%90-Routing-and-DMZ#vyos-guide)
  * `delete interfaces ethernet eth0 address dhcp`
  * looks better
    * <img width="338" height="311" alt="{DCE57D22-70F2-4671-9567-F1BA68C70FB9}" src="https://github.com/user-attachments/assets/9cfbaf01-c0f6-401e-b9f5-1ce9e8047c8d" />
* gateway and DNS
  * `set protocols static route 0.0.0.0/0 next-hop 10.0.17.2`
  * `set system name-server 10.0.17.2`
* Now that I have my interfaces configured, I made config a little easier by setting up an SSH rule from edge01 to mgmt01
  * `set service ssh listen-address 172.16.140.10`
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