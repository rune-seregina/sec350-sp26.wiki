**Table of Contents**
* Intro
  * [Overview](#overview)
  * [IP Assignments](#ip-assignments-for-machines-staying)
  * [Network Diagram to Be](#network-diagram-to-be)
* Technical Content
  * [Uploading Current fw01-config for edge01](#uploading-current-fw01-config-for-edge01)
  * [nginx on jump](#nginx-on-jump)
  * [Ubuntu DHCP Server on jump](#ubuntu-dhcp-server-on-jump)
  * [SSH Keys Between Windows and Linux](#ssh-keys-between-windows-and-linux)
* Conclusion
  * [Troubleshooting](#troubleshooting)
  * [Reflection](#reflection)
***
#### Overview
In two weeks, several systems from my environment will be removed. These include:
* rw01
* fw01
* web01

New issued machines will be:

* traveler (same IP as rw01)
* edge01 (same config as fw01)
* web01 (replaced with nginx server)
* dhcp (DHCP server in the LAN)

Research tasks for the assessment include:

* DHCP on Ubuntu
* Nginx Web Server on Ubuntu
* Deleting agents from Wazuh
* Passwordless login from Windows to Linux

Tasks for this assessment prep:
* Backing up fw01 configuration commands
* nginx web server, nginx dhcp server
* ssh practice using wks1
* Create overall assessment plan
***
#### IP Assignments (for machines staying)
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
#### Network Diagram to Be
* <img width="615" height="511" alt="{85160407-74BA-4E71-AE56-CF7E0B6E2CFE}" src="https://github.com/user-attachments/assets/04da45ed-cd61-4b6e-a1cc-e08d48b876b4" />
***
#### Uploading Current fw01-config for edge01
* Added mgmt01 listen address on fw01 (should've done this a long time ago lol)
  * `set service ssh listen-address 172.16.140.10` (commit & save)
* SSH from mgmt01 to fw01
  * `ssh rune@172.16.150.2`
  * copy config command from [Exporting Firewall Config](https://github.com/rune-seregina/sec350-sp26/wiki/Lab03-%E2%80%90-Segmentation#exporting-firewall-config)
  * `show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack" > /config/fw01-config-3.txt`
  * `exit`
  * `scp rune@172.16.150.2:/config/fw01-config-3.txt .`
* GitHub add
  * `mkdir sec335-sp26/week7config`
  * `sudo cp fw01-config-3.txt sec335-sp26/week7config`
  * `git pull`
  * `git add .`
  * `git commit -m "week 7 firewall config`
  * `git push`
* [fw01 week 7 config](https://github.com/rune-seregina/sec350-sp26/blob/main/week7firewallconfig/fw01-config-3.txt)
***
#### nginx on jump
* Since I need to install a new web server, I temporarily changed my firewall rules to allow for software add.
  * [Rule Documentation](https://github.com/rune-seregina/sec350-sp26/wiki/Lab05-%E2%80%90-Wazuh---WAF#checking-firewall-rules-for-web01-software-add)
```
set firewall ipv4 name DMZ-to-WAN rule 999 description "Temp rule for software updates"
set firewall ipv4 name DMZ-to-WAN rule 999 action accept
set firewall ipv4 name DMZ-to-WAN rule 999 source address 172.16.50.4
```
  * <img width="544" height="98" alt="image" src="https://github.com/user-attachments/assets/d1b98458-839b-4939-b6b5-be920f971dfc" />
* Installing nginx
  * `sudo apt update`
  * `sudo apt install nginx`
  * `cd /var/www/html`
  * edit the index.html file found there
    * `sudo nano index.nginx-debian.html`
    * <img width="300" height="128" alt="image" src="https://github.com/user-attachments/assets/fc594ba6-63d6-4517-82c7-8d79ae8b757d" />
* Delete temp rule 999 from DMZ-to-LAN
  * `delete firewall ipv4 name DMZ-to-WAN rule 999
* LAN-to-DMZ firewall rule
  * port 80 is allowed for web01, but I need to allow port 80 on jump now as well
```
set firewall ipv4 name LAN-to-DMZ rule 30 description "Allow port 80 from LAN to jump-rune"
set firewall ipv4 name LAN-to-DMZ rule 30 action accept
set firewall ipv4 name LAN-to-DMZ rule 30 destination address 172.16.50.4
set firewall ipv4 name LAN-to-DMZ rule 30 destination port 80
set firewall ipv4 name LAN-to-DMZ rule 30 protocol tcp
```
  * <img width="521" height="131" alt="image" src="https://github.com/user-attachments/assets/0563e08e-c440-4cfe-a77e-866dbab6eecb" />
* <img width="481" height="181" alt="image" src="https://github.com/user-attachments/assets/013d1576-8df9-441f-86c9-588067c0b685" />
***
#### Ubuntu DHCP Server on jump
* Re-add rule 999 on fw01
```
set firewall ipv4 name DMZ-to-WAN rule 999 description "Temp rule for software updates"
set firewall ipv4 name DMZ-to-WAN rule 999 action accept
set firewall ipv4 name DMZ-to-WAN rule 999 source address 172.16.50.4
```
* Change network adapter to be on the LAN
  * `sudo nano /etc/netplan/50-cloud-init.yaml`
  * new address: 172.16.150.4/24
  * <img width="710" height="270" alt="{7A62F4B5-1EE8-4FFE-831C-BFACE0D43548}" src="https://github.com/user-attachments/assets/875e24cc-18ed-41b4-8d0b-eea0c2694b64" />
  * `sudo netplan apply`
  * <img width="673" height="189" alt="{0B5451A6-7A61-4126-9B14-CE12778456A7}" src="https://github.com/user-attachments/assets/617678bc-5592-4d60-a752-c290123cffd9" />
* I followed [this guide](https://medium.com/@sydasif78/setting-up-a-dhcp-server-on-ubuntu-a-guide-for-network-engineer-d620c5d7afb2)
  * `sudo apt install isc-dhcp-server`
  * `sudo systemctl status isc-dhcp-server`
  * `sudo mv /etc/dhcp/dhcpd.conf /etc/dhcp/dhcpd.conf.orig`
  * `sudo nano /etc/dhcp/dhcpd.conf`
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
  * <img width="635" height="283" alt="image" src="https://github.com/user-attachments/assets/f9ddd68a-2cbd-439d-98f4-34d7b0548fd1" />
  * `/etc/default/isc-dhcp-server` 
    * <img width="780" height="432" alt="{F9F6305E-0304-4347-BC62-240DCAF95BFA}" src="https://github.com/user-attachments/assets/2d94e542-26b0-4e1d-8e40-f52d314bceeb" />
  * `sudo systemctl start isc-dhcp-server`
  * `sudo systemctl status isc-dhcp-server`
  * `sudo systemctl enable isc-dhcp-server`
  * <img width="794" height="495" alt="{238E1888-2BB1-44F8-845B-F1278CA8962E}" src="https://github.com/user-attachments/assets/48ec676d-2899-4eff-95c8-edd624880d29" />
* wks01
  * Network Internet Access (lower right corner) > Network & Internet Settings > Change Adapter Options > Ipv4 > Obtain an IP Address automatically
  * run `netsh int ip reset` and `netsh winsock reset` and reboot Windows (see [troubleshooting](#troubleshooting))
  * <img width="387" height="114" alt="{9CAA2685-C9DB-4D80-A252-CB2EBEBC3C97}" src="https://github.com/user-attachments/assets/f7c8e2e7-f444-4632-b29b-264dd9e28fcd" />
***
#### SSH Keys Between Windows and Linux
* SSH from mgmt01 to wazuh
* Generate Key in PowerShell
  * `ssh-keygen -t ed25519 -f C:\Users\rune\.ssh\wazuh_access_key -C "mgmt02-to-wazuh access key"`
  * set a passphrase
  * <img width="523" height="248" alt="{2AC71731-DD8A-403B-869C-FDC56C147BBE}" src="https://github.com/user-attachments/assets/1139c82c-5312-4493-8402-148dab736d60" />
* Add key to SSH Agent
  * `sc.exe config ssh-agent start= demand`
  * `sc.exe start ssh-agent`
  * `sc.exe query ssh-agent`
  * `ssh-add C:\Users\rune\.ssh\wazuh_access_key`
    * <img width="474" height="339" alt="{AC6377DD-606D-493D-B370-BEB2EC121F5F}" src="https://github.com/user-attachments/assets/96980453-feab-4986-8f4a-2f904ea097ea" />
* Add key to wazuh
  * `Get-Content C:\Users\rune\.ssh\wazuh_access_key`
  * `ssh rune@172.16.200.10`
  * `nano ~/.ssh/authorized_keys
    * paste key
      * <img width="662" height="54" alt="{8A9B9189-EA28-4ACF-835E-BA9FC6A11851}" src="https://github.com/user-attachments/assets/630691d8-4ba4-4061-9f94-5d4b6c47b8b4" />
* `ssh -i C:\Users\rune\.ssh\wazuh_access_key rune@172.16.200.10`
  * <img width="697" height="385" alt="{00030A13-C7EF-42F6-B447-8A31B8999072}" src="https://github.com/user-attachments/assets/a7a32c1d-6b26-45f9-9f99-6294026e21c9" />

***
#### Troubleshooting
* GitHub decided it couldn't pull my GitHub because of permissions issues during the firewall config push.
  * I couldn't remember which user I had set up my SSH key with
  * turned out to be user `rune`
  * kept getting error:
    * <img width="934" height="81" alt="{D3044526-BC13-4704-B873-A452CC18353B}" src="https://github.com/user-attachments/assets/15e04b07-0b89-427e-985f-2c1b46820735" />
  * "Permission Denied" told me it was a permissions issue
    * `sudo chown -R rune:rune .`
    * <img width="563" height="133" alt="{AACCE81F-61EC-4D16-9F20-5FCF5C6E9B50}" src="https://github.com/user-attachments/assets/face4781-6d34-451d-99df-5dfbd2182b18" />
    * Not sure what happened there... but it worked!
* I'm so silly but I fat-fingered the IP address for jump when making the temp firewall rule to install nginx and tried to hard to troubleshoot it before realizing
  * * <img width="763" height="137" alt="image" src="https://github.com/user-attachments/assets/1a5fc4e0-e386-4219-8ae4-5518dd77b021" />
  * Even after doing this I was struggling with connectivity :(
    * Made sure DMZ-to-WAN was working "allow traffic back" was working
      * <img width="782" height="124" alt="image" src="https://github.com/user-attachments/assets/65960d26-2f00-4ac1-83b7-386930a8ef51" />
    * Made sure jump had connectivity to the firewall
      * <img width="395" height="69" alt="image" src="https://github.com/user-attachments/assets/4d781e8e-3b50-47c3-8ced-c28a2f8eb2fc" />
    * Looked at vyos logs
      * <img width="924" height="152" alt="image" src="https://github.com/user-attachments/assets/c724eb53-bb6d-4f0d-b467-6fa857f36b34" />
  * Oh... I'm silly... my rule is just wrong
* I am again, a bit silly, and forgot to move my jump box to a new network adapter and assign an IP address within the LAN I was setting up DHCP for so I ran into issues with setting up the DHCP server before I realized.
  * Then, I kept getting this error when switching wks01 over to automatic DHCP configuration
  * <img width="812" height="201" alt="{5A5E3915-3C9C-4105-BC21-2EA30FB07BEA}" src="https://github.com/user-attachments/assets/460d8fb2-f147-4cd5-9dac-9e7e64c755ae" />
  * Fix: run `netsh int ip reset` and `netsh winsock reset` and reboot Windows
    * <img width="425" height="355" alt="{AA9CA103-743E-4D89-8CA3-F0BDFC7CBE19}" src="https://github.com/user-attachments/assets/022354d2-d1a6-4d32-912d-579ced6a2e59" />
* Holy balls Windows FOUGHT ME about SSH keys. genuinely still don't know what the issue was it kept giving me permissions errors for a key I made natively in Windows that should not have had permissions errors. Then I made sure the permissions errors were fixed and accurate and it still said my permissions were too tight. And then it said my private key format was wrong but no it was not??? I reverted my snapshot and tried it again and it worked just fine.
***
#### Reflection
:((( Ugh this lab was ANNOYING so much random troubleshooting either due to my own fault or random issues that I still don't understand why they happened. I do feel more prepared for the assessment tho which is all I can ask for.