**Table of Contents**
* Intro
  * [Overview](#overview)
  * [IP Assignments](#ip-assignments)
  * [Network Diagram](#network-diagram)
* Technical Content
  * [Remove Static Route](#remove-static-route)
  * [Port Forwarding](#port-forwarding)
  * [Jump Box](#jump-box)
  * [Firewalls and SSH](#firewalls-and-ssh)
  * [Passwordless User](#passwordless-user)
  * [Port Forward to Jump](#port-forward-to-jump)
  * [Wazuh Agent on Jump](#wazuh-agent-on-jump)
* Conclusion
  * [Troubleshooting](#troubleshooting)
  * [Reflection](#reflection)
***
#### Overview
Even with strict firewall rules now in place, rw01 has too much information about the internal DMZ network. To fix this, I aim to mask the presence of the DMZ al ltogether using NAT destination rules.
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
* jump-rune
  * Jump box - initial access point for remote administration
  * Ubuntu Linux
  * 172.16.50.4/29 
  * Gateway: 172.16.50.2/29 (fw01 DMZ gateway)
***
#### Network Diagram
* <img width="940" height="699" alt="{0B21A44F-9895-47BD-8A97-42581A676921}" src="https://github.com/user-attachments/assets/05b1111a-c9cf-4b63-8f4c-1ff22236c403" />
***
#### Remove Static Route
* `sudo ip route del 172.16.50.0/29`
* <img width="403" height="134" alt="image" src="https://github.com/user-attachments/assets/7e889031-f927-401d-a515-d8a87efd2252" />
***
#### Port Forwarding
* Instead of just having NAT source rules when dealing with traffic from inside the network going out, I want to include a NAT destination rule (aka Port Forwarding) so that any port 80 traffic coming to the eth0 interface will be forwarded on to web01.
```
set nat destination rule 10 description "HTTP -> WEB01 NAT"
set nat destination rule 10 destination port 80
set nat destination rule 10 inbound-interface name eth0
set nat destination rule 10 protocol tcp
set nat destination rule 10 translation address 172.16.50.3
set nat destination rule 10 translation port 80
```
* <img width="480" height="254" alt="{F5778B20-7B80-4363-89D5-1803842E0116}" src="https://github.com/user-attachments/assets/f6d2ef68-76aa-40d9-a842-3769452cba8c" />
* Test that it worked by curling my fw01's eth0 interface IP address from rw01
  * <img width="304" height="133" alt="{7ADC983D-541E-4382-96DB-BD48D9412278}" src="https://github.com/user-attachments/assets/d5ba5f3f-5e40-4ad5-849e-154802602148" />
***
#### Jump Box
* Configuring jump
  * DMZ device
    * <img width="394" height="26" alt="{F08B5F79-D727-4A6E-BE79-441CBBB3C5CC}" src="https://github.com/user-attachments/assets/3088c4d3-4537-4633-ace3-0d1b4fad052a" />
* Basic setup:
  * change password for default user
    * `passwd`
  * add new user
    * `sudo adduser rune`
  * change hostname
    * `sudo hostnamectl set-hostname rw01-rune`
    * `sudo vi /etc/hosts`
      * <img width="133" height="35" alt="{0A5D2715-5EED-4D43-8B44-80208C9A2913}" src="https://github.com/user-attachments/assets/c6c2ee5f-971e-4766-a9e6-1e219c9062e6" />
  * IP via netplan
    * `sudo vi /etc/netplan/50-cloud-init.yaml`
      * <img width="196" height="184" alt="{1B419F60-7650-4215-A956-A0A2D2FF0FDF}" src="https://github.com/user-attachments/assets/4a42944b-7bba-4bf2-9b88-a7116453b876" />
    * `sudo netplan apply`
* Test by checking IP address and curling for web01
  * <img width="635" height="314" alt="{6344CB55-42F2-4333-94C1-F555F02A8473}" src="https://github.com/user-attachments/assets/07fb1ce6-ef72-4202-980c-27efceb7da6f" />
***
#### Firewalls and SSH
* Adjust the firewall rules from LAN-TO-DMZ  such that mgmt01 can ssh into any server on the DMZ.
  * <img width="585" height="206" alt="{60FD360D-3900-428E-8102-531B9D15B5FD}" src="https://github.com/user-attachments/assets/7cf3aea9-bc92-42c5-b55f-89dc8de413c4" />
* Make sure that fw01 is only listening for SSH on the LAN interface (172.16.150.2) and not on all interfaces (0.0.0.0/0)
  * `set service ssh listen-address 172.16.150.2`
***
#### Passwordless User
* Key generation on rw01
  * `ssh-keygen -t ed25519 -f ~/keys/jump_access_key -C "rw01-to-jump access key"`
  * <img width="493" height="238" alt="{1CE07DDC-8A37-4B7A-86EC-BFDB9FA1DBF2}" src="https://github.com/user-attachments/assets/ae27a186-12c5-4962-adec-7822d9642bc9" />
* add to ssh-agent
  * `eval "$(ssh-agent -s)"`
  * `ssh-add jump_access_key`
    * <img width="408" height="47" alt="{C1335AD9-54F3-4756-8F25-B16CC85701FA}" src="https://github.com/user-attachments/assets/9ba5a5e2-66cd-4f22-9566-0385e92965de" />
* Copy to jump
  * using CRD and SSH on mgmt01 since there is no longer a route from rw01 to DMZ
  * `mkdir ~/.ssh`
  * `sudo nano ~/.ssh/authorized_keys`
    * paste in public key
  * `sudo chown rune:rune /home/rune/.ssh/authorized_keys`
  * `sudo chmod 600 /home/rune/.ssh/authorized_keys`
***
#### Port Forward to Jump
* Create a port forward for tcp/22 on the firewall and have it redirected to jump
```
set nat destination rule 20 description "SSH -> JUMP NAT"
set nat destination rule 20 destination port 22
set nat destination rule 2 inbound-interface name eth0
set nat destination rule 20 protocol tcp
set nat destination rule 20 translation address 172.16.50.4
set nat destination rule 20 translation port 22
```
  * <img width="414" height="215" alt="{FA34FA34-C722-406C-A10D-E45081E5DB24}" src="https://github.com/user-attachments/assets/482585f0-1ff8-485c-8e52-f149cc1193c1" />
* Adjust WAN-TO-DMZ to allow SSH from WAN into jump
  * <img width="529" height="131" alt="{E50B37C0-C10A-40BD-B7CA-83634801EA7E}" src="https://github.com/user-attachments/assets/7e12a2dd-0458-4370-9d43-cc94d6adba38" />
  * make sure traffic is allowed back
    * <img width="500" height="146" alt="{6042F9DA-C0D0-483E-8733-F93579638A00}" src="https://github.com/user-attachments/assets/71dd4e87-1039-44a5-831f-45d387ffcfc0" />
* Voila
  * <img width="837" height="511" alt="{82E88F14-3436-4F4B-8A9B-E4C9911641CB}" src="https://github.com/user-attachments/assets/65e9f15d-81a3-4ced-9dc7-f8c63ddd03f4" />
***
#### Create Account for Internal Admin
* `adduser rune-admin`
* `usermod -aG sudo rune-admin`
***
#### Wazuh Agent on Jump
* mgmt01
  * `wget https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.7.5-1_amd64.deb`
  * `scp wazuh-agent_4.7.5-1_amd64.deb rune-admin@172.16.50.4:/home/rune-admin/`
* jump
  * `sudo dpkg -i wazuh-agent_4.7.5-1_amd64.deb`
  * `sudo apt-get install -f`
  * `sudo nano /var/ossec/etc/ossec.conf`
    * add manager address of 172.16.200.10
    * <img width="292" height="89" alt="{0FDCB423-2C24-4B94-9F84-E0AA6615CD1E}" src="https://github.com/user-attachments/assets/d05f5b83-ac35-4c62-bf89-f6dddbf6a2a7" />
  * `sudo systemctl enable wazuh-agent && `sudo systemctl start wazuh-agent && `sudo systemctl status wazuh-agent`
    * <img width="756" height="366" alt="{EF769DFA-A998-4E4E-9E9C-C3EBB1B439ED}" src="https://github.com/user-attachments/assets/194d989b-d219-4ba4-a3d1-7cbe77c6a2b3" />
***
#### Troubleshooting
* I made rune a privileged user on jump-rune at first because I did not realize I was making an unprivileged ssh user and a privileged admin account, so I demoted rune (rip) and made rune-admin.
  * `sudo deluser rune sudo`
***
#### Reflection
Honestly, pretty fun lab! None of the concepts were super new but still took some research and figuring out but everything overall went pretty smoothly.