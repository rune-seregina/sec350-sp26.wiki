**Table of Contents**
* Intro
  * [Overview](#overview)
  * [IP Assignments](#ip-assignments)
  * [Network Diagram](#network-diagram)
* Technical Content
  * [Configure wks01](#configuring-wks01)
  * [NAT from MGMT to WAN](#nat-from-mgmt-to-wan)
  * [Configure fw-mgmt](#configure-fw-mgmt)
  * [Configure mgmt02](#configure-mgmt02)
  * [RIP on fw01 and fw-mgmt](#rip-on-fw01-and-fw-mgmt)
  * [Configure server Wazuh](#configure-server-wazuh)
  * [Update Client Logging Configurations](#update-client-logging-configurations)
  * [Exporting Firewall Config](#exporting-firewall-config)
* Conclusion
  * [Troubleshooting](#troubleshooting)
  * [Reflection](#reflection)
***
#### Overview
This lab focuses on segmenting the existing network by adding a new firewall and new network for LAN management. Also, I prepare to retire log01-rune and replace it with a new server on the new MGMT network.
* <img width="478" height="506" alt="image" src="https://github.com/user-attachments/assets/ae5d97cc-5942-434a-8d56-f1f43a1b20f8" />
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
#### Configure wks01
* LAN device!
  * <img width="459" height="30" alt="image" src="https://github.com/user-attachments/assets/55c3defb-8d6a-4cbe-bfa6-2f0dc1e4f15e" />
* Set system hostname:
  * File Explorer > This PC > Properties > Change Settings (Computer name) > "To rename this computer..." > wks01-rune
* New local admin
  * search "lusrmgr.msc" > Users > Add user
    * Username: rune, Desc: local admin account, Password never expires
    * double click new account > Member of: Administrators
  * Restart to apply changes
* Change Default Admin Password
  * On champuser account:
    * search "lusrmgr.msc" > users > champuser > Set Password > Proceed
* Configure IP
  * Network & Internet settings > Change Adapter Options > IPv4 > Properties: 172.16.150.50
    * <img width="314" height="361" alt="image" src="https://github.com/user-attachments/assets/602e4551-68cb-4c1d-9996-8d3f65062572" />
* Testing
  * Ping to default gateway worked
    * <img width="331" height="81" alt="image" src="https://github.com/user-attachments/assets/7def25d5-28f5-403e-891b-5731d8026a44" />
  * DNS resolution worked
    * <img width="379" height="75" alt="image" src="https://github.com/user-attachments/assets/ff22e50a-0d6d-451a-af0c-9e4c8557b5ac" />
  * Accessing DMZ based web server
    * <img width="591" height="416" alt="image" src="https://github.com/user-attachments/assets/207dbdfb-d332-4034-83ad-fa0a12b9e6ba" />
***
#### NAT from MGMT to WAN
* We want to add a new management subnet under the WAN: 172.16.200.0/28. Here is the firewall rule for that:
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
#### Configure fw-mgmt
* This firewall will seperate main LAN network from the systems used by administrators to manage the LAN.
  * <img width="543" height="55" alt="image" src="https://github.com/user-attachments/assets/d0382195-8a73-4075-9d70-8f8f68325f6d" />
    * eth0: LAN
    * eth1: MGMT
* set hostname
```
configure
set system host-name fw-mgmt-rune
commit
save
exit
exit
```
* Change default user password
```
configure
set system login user vyos authentication plaintext-password <password>
commit
save
```
* and add a new named admin user
```
configure
set system login user rune full-name "Rune"
set system login user <username> authentication plaintext-password <password>
commit 
save
```
* interface descriptions
```
set interfaces ethernet eth0 description "RUNE-LAN"
set interfaces ethernet eth1 description "RUNE-MGMT"
```
*  interface addresses
```
set interfaces ethernet eth0 address 172.16.150.3/24
set interfaces ethernet eth1 address 172.16.200.2/28
```
* gateway next-hop and DNS to fw01's LAN address
```
set protocols static route 0.0.0.0/0 next-hop 172.16.150.2
set system name-server 172.16.150.2
```
* DNS forwarding
```
set service dns forwarding listen-address 172.16.200.2
set service dns forwarding allow-from 172.16.200.0/28
set service dns forwarding system
commit
save
```
***
#### Configure mgmt02
* On MGMT subnet
  * <img width="380" height="23" alt="image" src="https://github.com/user-attachments/assets/cdfeeb5e-c49c-4a3a-aeb4-a258d87bcd23" />
* Set system hostname:
  * File Explorer > This PC > Properties > Change Settings (Computer name) > "To rename this computer..." > mgmt02-rune
* New local admin
  * search "lusrmgr.msc" > Users > Add user
    * Username: rune, Desc: local admin account, Password never expires
    * double click new account > Member of: Administrators
  * Restart to apply changes
* Change Default Admin Password
  * Administrator Account on mgmt02 already prompted user to change password at login!
* Configure IP
  * Network & Internet settings > Change Adapter Options > IPv4 > Properties: 172.16.200.11/28
    * <img width="274" height="311" alt="image" src="https://github.com/user-attachments/assets/06d6e601-159d-4315-936d-ad0c9c6d877e" />
***
#### RIP on fw01 and fw-mgmt
* fw01: enable RIP on LAN interface (eth2) and advertise DMZ network
```
configure
set protocols rip interface eth2
set protocols rip network 172.16.50.0/29
commit
save
```
* fw-mgmt: enable RIP on LAN interface eth0 and advertise the MGMT network
```
configure
set protocols rip interface eth0
set protocols rip network 172.16.200.0/28
commit
save
```
***
#### Configure server Wazuh
* Another MGMT network device
  * <img width="378" height="23" alt="image" src="https://github.com/user-attachments/assets/4562926f-ed89-4464-b141-6490ccdb90ee" />
* Basic setup:
  * change password for default user
     * `passwd`
  * add new user
    * `sudo adduser rune`
  * make user a sudo user
    * `sudo usermod -aG sudo rune`
  * change to new user
    * `su rune`
  * change hostname
    * `sudo hostnamectl set-hostname wazuh-rune`
    * `sudo vi /etc/hosts`
      * <img width="338" height="105" alt="image" src="https://github.com/user-attachments/assets/6bb10e0c-5f47-4670-8f1f-493d50efe850" />
    * `sudo hostnamectl set-hostname your-new-name`
      * <img width="115" height="23" alt="image" src="https://github.com/user-attachments/assets/d999dd7a-6c44-414c-ac36-c7ebd550c4ca" />
* IP via netplan
  * `sudo vi /etc/netplan/50-cloud-init.yaml`
    * <img width="479" height="220" alt="image" src="https://github.com/user-attachments/assets/0f51651c-a249-47b3-a0b8-c46c5c9f4ffb" />
  * `sudo netplan apply`
    * <img width="595" height="178" alt="image" src="https://github.com/user-attachments/assets/e33218fc-98f6-4318-bd80-52676613bcbd" />
  * Testing:
    * <img width="362" height="81" alt="image" src="https://github.com/user-attachments/assets/2f6061fd-85f0-4821-a5af-5dbefacf308f" />
    * <img width="499" height="82" alt="image" src="https://github.com/user-attachments/assets/93b563ae-213d-46a3-9204-7adf80d8d6c4" />
***
#### Update Client Logging Configurations
* web01 - remove rsyslog dropin config from /etc/rsyslog.d
  * `sudo rm /etc/rsyslog.d/sec350.conf`
* fw01 - delete rsyslog host 172.16.50.5 settig from config
```
configure
delete system syslog remote 172.16.50.5
commit 
save
```
***
#### Exporting Firewall Config
* fw01:
  * `show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack" \
> /config/fw01-config-1.txt
  * `set service ssh` (configure, commit, and save)
    * after transferring the file, turn ssh back off: `delete service ssh`
* fw-mgmt
  *   * `show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack" \
  * `set service ssh` (configure, commit, and save)
    * after transferring the file, turn ssh back off: `delete service ssh`
> /config/fw-mgmt-config-1.txt
* mgmt01:
  * `scp rune@172.16.150.2:/config/fw01-config-1.txt`
    * <img width="803" height="156" alt="image" src="https://github.com/user-attachments/assets/d25a1e32-ae1d-4cbf-b807-a58c4204f067" />
  * (as rune) `ssh-keygen -t rsa -b 4096`
  * `eval "$(ssh-agent -s)"`
  * `ssh-add /home/rune/.ssh/id_rsa`
  * `cat /root/.ssh/id_ed25519.pub`
    * copy this output to GitHub: Settings > SSH and GPG keys > New SSH key > Authentication key
  * `ssh -T git@github.com`
    * (should see "You've successfully authenticated, but...")
  * `apt-get install git`
    * git clone (SSH URL found on main page)
  * `cp /home/champuser/fw01-config-1.txt /home/rune/` (oops)
  * `mkdir sec350-sp26/fw-config`
  * `cp fw01-config-1.txt sec350-sp26/firewall-config`
  * `git config --global user.email "your.email@gmail.com"`
  * `git config --global user.name "name"`
  * push to repository
* mgmt02:
  * `scp rune@172.16.200.2:/config/fw-mgmt-config-1.txt`
    * <img width="810" height="101" alt="image" src="https://github.com/user-attachments/assets/fd5c0b93-9f4c-4ec4-b775-83596aec7622" />
  * `scp C:\Users\rune\fw-mgmt-config-1.txt rune@172.16.150.10:/home/rune`
    * <img width="806" height="160" alt="image" src="https://github.com/user-attachments/assets/9943a5ae-cacf-4baa-a51e-c619ce3adb0d" />
* mgmt01:
  * `cp fw-mgmt-config-1.txt sec350-sp26/firewall-config`
  * push to repository
***
#### Troubleshooting
* Only trick part was trying to figure out how to get the firewall configuration files onto GitHub! I ultimately decided to clone my repository on mgmt01 instead of copy-pasting with CRD but it took me a bit to get everything sorted with scp.
***
#### Reflection
* This lab was a bit taxing, lots more set-up which I feel like I have been doing for 3 weeks straight but such is the networking/sysadmin life I suppose