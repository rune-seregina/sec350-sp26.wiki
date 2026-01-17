**Table of Contents**
* Intro
  * [Overview](#overview)
  * [IP Assignments](#ip-assignments)
  * [Network Diagram](#network-diagram)
* Technical Content
  * [Configuring rw01](#configuring-rw01)
  * [Configuring basic routing on fw01](#configuring-basic-routing-on-fw01)
  * [Configuring web01](#configuring-web01)
  * [Configuring fw01 for NAT and DNS Forwarding on fw01](#configuring-fw01-for-nat-and-dns-forwarding-on-fw01)
  * [Configuring fw01 for DNS forwarding](#configuring-fw01-for-dns-forwarding)
    * [vyos Guide](#vyos-guide)
  * [Configuring log01](#configuring-log01)
  * [Configuring httpd on web01](#configuring-httpd-on-web01)
  * [Configuring firewall on web01](#configuring-firewall-on-web01)
  * [Testing httpd on web01 from rw01](#testing-httpd-on-web01-from-rw01)
  * [Configuring rsyslog services on log01](#configuring-rsyslog-services-on-log01)
  * [Configuring rsyslog client on web01](#configuring-rsyslog-client-on-web01)
  * [Test rsyslog messaging from web01 to log01](#test-rsyslog-messaging-from-web01-to-log01)
    * [rsyslog Guide](#rsyslog-guide)
  * [Test SSH between machines](#test-ssh-between-machines)
* Conclusion
  * [Troubleshooting](#troubleshooting)
  * [Reflection](#reflection)
***
#### Overview
* <img width="525" height="514" alt="{D0FF5593-D182-4201-92AB-02370C9D275D}" src="https://github.com/user-attachments/assets/b0f12d80-d191-4933-bc82-90c964d9715d" />
* **rw01** = 10.0.17.27/24
  * "road warrior" Linux laptop
  * sits outside organization's network
  * TODO:
    * add sudo user
    * IP configuration
    * IP route (directing traffic to organization's DMZ)
* **fw01** = 10.0.17.127/24 (WAN), 172.16.50.2/29 (DMZ), 172.16.150.2 (LAN)
  * vyos firewall connecting ISP, DMZ, and LAN networks
  * TODO:
    * add and set adapters in prox
    * set hostname
    * IP address config (3 interfaces)
    * set default routing rules
    * set DNS forwarding + rules
    * set NAT rules
* **web01** = 172.16.50.3/29
  * organizations Rocky web server within DMZ
  * TODO:
    * add user, set password, add to wheel
    * set hostname
    * set IP config (gateway, DNS)
    * set firewall rules
    * configure as web server
    * configure as rsyslog client
* **log01** = 172.16.50.5/29
  * organization's rocky log server (in DMZ for now)
  * TODO:
    * add user, set password, add to wheel
    * set hostname
    * IP config (gateway + DNS)
    * set firewall rules
    * configure as rsyslog server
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
  * Gateway: 172.16.50.2/29 (DMZ gateway)
* log01-rune
  * Log system for web server
  * Rocky Linux
  * 172.16.50.5/29
  * Gateway: 172.16.50.2/29
***
#### Network Diagram
* <img width="901" height="678" alt="image" src="https://github.com/user-attachments/assets/1f628786-faa6-4623-99dd-5f13a1572246" />
***
#### Configuring rw01
* Ensure rw01 is on the WAN in prox
  * <img width="310" height="32" alt="{EBE0802F-3C74-41FE-8858-226943565CC1}" src="https://github.com/user-attachments/assets/cec88edd-3df1-4cfe-9011-3218c88e44f9" />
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
    * `sudo hostnamectl set-hostname rw01-rune`
  * edit wired connection
    * `nmtui`
      * edit wired connection
      * ipv4 config: manual
      * IP: 10.0.17.27/24
      * default gateway/DNS: 10.0.17.2
        * <img width="582" height="56" alt="image" src="https://github.com/user-attachments/assets/fc829a8e-d598-408c-b7a1-665afcc2636a" />
  * default gateway is down? 
    * <img width="232" height="24" alt="image" src="https://github.com/user-attachments/assets/e9a0e907-a477-4111-8ce8-afb726d2404a" />
    * yes, default gateway was down, see [troubleshootig](#troubleshooting)

***
#### Configuring basic routing on fw01
* prox network adapters
  * <img width="565" height="76" alt="{292CA65A-902A-47B8-83BE-C24401B4520B}" src="https://github.com/user-attachments/assets/0fd3a66b-ca96-48c1-9bbe-1bd049d78a87" />

    * net0 = WAN
    * net1 = DMZ
    * net3 = LAN
    * NOTE: i mixed up DMZ and LAN for the first half of this config and then went back to fix it.
* set hostname
  * `configure`
  * `set system host-name fw1-yourname`
  * `commit`
  * `save`
  * `exit`
  * `exit`
  * voila
    * <img width="261" height="55" alt="{88A829C2-5012-4623-A600-94A1B0F476E1}" src="https://github.com/user-attachments/assets/a5c7b26d-610b-4832-ab41-f2782d4e5072" />
* interface assignment 
  * `show interfaces`
    * <img width="612" height="130" alt="{20CEA728-B699-42FC-8BF7-77C165113CA0}" src="https://github.com/user-attachments/assets/f063b555-9665-4011-8d97-8e2e069b8068" />
    * <img width="531" height="196" alt="{1CD1447E-BB36-481D-9EA3-A0EF5D3F9476}" src="https://github.com/user-attachments/assets/7b6a03dc-a81e-4ea0-8dfb-1e315d0898e9" />
    * <img width="618" height="45" alt="{333D4020-47ED-4FEB-9631-D7E1EE9EA557}" src="https://github.com/user-attachments/assets/510999ce-08d6-400d-b4b8-dacce46900f3" />
    * <img width="534" height="201" alt="{330FF6C5-DC15-4692-BBED-2A7DD07E08D1}" src="https://github.com/user-attachments/assets/d1cd14c6-1fee-4e0c-9c46-0ade536318ea" />
    * <img width="283" height="373" alt="image" src="https://github.com/user-attachments/assets/943c0139-1edf-40ec-93ee-9567e4129e3f" />
* Gateway and DNS
  * <img width="639" height="157" alt="{DB4FA376-49F0-4CE6-BB00-E620D200F85D}" src="https://github.com/user-attachments/assets/fb6aadae-be22-4dbb-b22f-484876e637eb" />
* nothing is.. working???
  * <img width="676" height="231" alt="{2B5073E0-BEF1-4907-B1CD-9CAA6926364D}" src="https://github.com/user-attachments/assets/9d7ec571-5551-4c65-8cac-b7de0eee7385" />
  * default gateway was down. see [troubleshooting](#troubleshooting)
***
#### Configuring web01
* network device should be on the DMZ network
  * <img width="368" height="23" alt="{2B229E2F-4A89-48DA-B67D-D7B94B7DA16D}" src="https://github.com/user-attachments/assets/8a0d4a8c-8f9c-47d5-816d-999a75b10952" />
* set IP
  * `nmtui`
    * edit a connection (ens18)
    * IP address: 172.16.50.3/29
    * default gateway/DNS is firewall DMZ interface: 172.16.50.2/29
    * refresh: `sudo systemctl restart NetworkManager`
      * <img width="647" height="194" alt="{1B5E00A4-2404-4BFD-B20B-1B1FCFA04295}" src="https://github.com/user-attachments/assets/3e9e2bb9-b9dd-4e2e-8116-42782323f413" />
* add a new sudo/wheel user
  * `sudo adduser rune`
  * `sudo passwd rune`
  * `sudo usermod -aG wheel rune`
* change default user password
  * `passwd champuser`
* set hostname
  * `sudo nmtui`
  * Set system hostname > web01-rune
* check ping to default gateway
  * <img width="377" height="41" alt="{336107EC-9077-4CE5-978C-AC267C8FF365}" src="https://github.com/user-attachments/assets/7f9c2f5d-b2a6-4560-a7d2-db27354c27e3" />
***
#### Configuring fw01 for NAT and DNS Forwarding on fw01
* fw01 config
```
configure
set nat source rule 10 description "NAT FROM DMZ to WAN"
set nat source rule 10 outbound-interface name eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade
commit
save
```
  * <img width="438" height="236" alt="{21280FBD-A4C8-42C2-B36A-51F33FE4B1BB}" src="https://github.com/user-attachments/assets/7e2864d3-ceed-4c90-9dc6-e41be31c0913" />
* check that pings work on web01, but not DNS
  * <img width="406" height="123" alt="{191BE4F4-9985-4418-AC87-2A85B2F6EAE1}" src="https://github.com/user-attachments/assets/5432e549-f34c-4315-8fb5-1affcfe91322" />
***
#### Configuring fw01 for DNS forwarding
* set dns forwarding on fw01
```
configure
set service dns forwarding listen-address 172.16.50.2
set service dns forwarding allow-from 172.168.50.0/29
set service dns forwarding system
commit
save
```
* check dns on web01! 
  * <img width="569" height="44" alt="{08BA42FF-07A0-4813-9E2E-417BB210103A}" src="https://github.com/user-attachments/assets/13d4c9e2-3dea-4521-8f39-35fdf1805d58" />
***
#### Configuring log01
* log01 will start on DMZ and then be put in its own network
  * bridge to DMZ network
* set IP
  * `nmtui`
    * edit a connection (ens18)
    * IP address: 172.16.50.5/29
    * default gateway/DNS is firewall DMZ interface: 172.16.50.2/29
    * refresh: `sudo systemctl restart NetworkManager`
    * <img width="460" height="28" alt="{9BF199C4-2296-4AA3-A406-75840EB6D14A}" src="https://github.com/user-attachments/assets/2fe9c60b-2e9b-401d-9523-ffe411729c37" />
* change default user password
  * `sudo passwd champuser`
* add a new sudo/wheel user
  * `sudo adduser rune`
  * `sudo passwd rune`
  * `sudo usermod -aG wheel rune`
* set hostname
  * `sudo nmtui`
  * Set system hostname > log01-rune
* install ifconfig 
  * `sudo dnf update`
  * `sudo dnf install net-tools`
  * `ifconfig`
  * <img width="499" height="248" alt="{7C7C8267-96DA-49B2-B006-9FBA1F421346}" src="https://github.com/user-attachments/assets/0e06fa23-deeb-410d-b856-39dd2cb48656" />
***
#### Configuring httpd on web01
* install and start httpd
  * `sudo dnf update`
  * `sudo dnf install httpd`
  * `sudo systemctl start httpd`
  * `sudo systemctl enable httpd`
  * `sudo systemctl status httpd`
*** 
#### Configuring firewall on web01
* check firewall status
  * `sudo systemctl status firewalld`
* add http and https as services
  * `sudo firewall-cmd --add-service=http --permanent`
  * `sudo firewall-cmd --add-service=https --permanent`
  * `sudo firewall-cmd --reload`
***
#### Testing httpd on web01 from rw01
* add static route to DMZ from rw01
  * `sudo ip route add 172.16.50.0/29 via 10.0.17.127`
* yaaay
  * <img width="297" height="50" alt="image" src="https://github.com/user-attachments/assets/a80438f3-0eab-48d8-b9ae-1a59f0317588" />
  * <img width="752" height="319" alt="image" src="https://github.com/user-attachments/assets/0c70920e-e5f1-4af2-8929-2fb43b8b0e0c" />
***
#### Configuring rsyslog services on log01
* rsyslog was present and running
  * `sudo systemctl status rsyslog`
  * <img width="540" height="165" alt="image" src="https://github.com/user-attachments/assets/fdcd2901-52c1-4a34-b50e-6dbb9dc988e8" />
* allow udp and tcp ports on firewall permanently
  * `sudo firewall-cmd --add-port 514/tcp --permanent`
  * `sudo firewall-cmd --add-port 514/udp --permanent`
  * `sudo firewall-cmd --reload`
* edit  /etc/rsyslog.conf to recieve syslog messages from tcp and udp 514 ports
  * uncommented tcp and udp lines
  * <img width="366" height="125" alt="image" src="https://github.com/user-attachments/assets/6a1157a6-2838-45f3-bee6-49e28dc969e6" />
  * `sudo systemctl restart rsyslog`
* check with netstat
  * `netstat -tupan | grep 514` (as root
  * <img width="595" height="67" alt="image" src="https://github.com/user-attachments/assets/5b07ab2f-0ad5-4503-b646-608b6777b1e7" />
***
#### Configuring rsyslog client on web01
* rsyslog is already running on web01
  * `sudo systemctl status rsyslog`
* create conf file: /etc/rsyslog.d/sys350.conf
  * `sudo vi /etc/rsyslog.d/sec350.conf`
* add the following line:
  * `user.notice @172.16.50.5`
  * <img width="170" height="20" alt="image" src="https://github.com/user-attachments/assets/050d0011-a009-414e-b7bb-6a7745f83080" />
* restart rsyslog
  * `sudo systemctl restart rsyslog`
***
#### Test rsyslog messaging from web01 to log01
* log01:
  * `tail -f /var/log/messages`
* web01:
  *  use the local logger utility to send a syslog message
    * `logger -t test TESTFROMWEB01TOLOG1`
***
#### Test SSH between machines
* rw01->SSH->web01->SSH->log01
  * <img width="456" height="198" alt="image" src="https://github.com/user-attachments/assets/8b34ac38-e453-4261-9dba-46226e7f74ce" />
***
#### vyos Guide
* Configuration in vyos has three steps:
  * `configure` (enters configure mode)
  * `commit` (applies your config changes)
  * `save` (saves changes to the persistent config file)
* Setting a system hostname
  * `set system host-name [name]`
* Interface Descriptions
  * `set interfaces ethernet eth[#] description [desc]`
* Interface Addresses
  * `set interfaces ethernet ethX address [IP]/[mask]`
* Set Default Gateway
  * `set protocols static route 0.0.0.0/0 next-hop [upstream]`
* Set DNS Server
  * `set system name-server 10.0.17.2`
* Creating a Rule for NAT and DNS Forwarding
  * `set nat source rule 10 description [desc]`
  * `set nat source rule 10 outbound-interface name eth[#]` < wan interface
  * `set nat source rule 10 source address [address]` < dmz network address
  * `set nat source rule 10 translation address masquerade`
* Deleting an interface's DHCP address
  * `delete interfaces ethernet eth[#] address dhcp`
* Deleting an interface's manual address
  * `delete interfaces ethenet eth[#] address [IP]/[mask]`
***
#### rsyslog Guide
* Server Config
  * Enabling UDP and TCP 514 for syslog traffic permanently 
    * `sudo firewall-cmd --add-port 514/tcp --permanent`
    * `sudo firewall-cmd --add-port 514/udp --permanent`
    * `sudo firewall-cmd --reload`
  * Enabling syslog messages over ports TCP/UDP 514
   * `sudo vi /etc/rsyslog.conf`
    * uncomment tcp and udp lines
      * <img width="366" height="125" alt="image" src="https://github.com/user-attachments/assets/6a1157a6-2838-45f3-bee6-49e28dc969e6" />
    * `sudo systemctl restart rsyslog`
    * check to see if this worked correctly:
      * `netstat -tupan | grep 514` < from root
* Client Config
  * Create a new config file to add a client rule
    * `sudo vi /etc/rsyslog.d/sec350.conf`
    * add this line:
      * <img width="631" height="35" alt="image" src="https://github.com/user-attachments/assets/83a1d3ac-4156-46fc-9ae1-2a605ff3f137" />
        * `user` is the syslog facility
        * `notice` is the syslog priority
        * `@` signifies UDP, `@@` would signify TCP
        * `172.16.50.5` is the remote syslog server
    * `sudo systemctl restart rsyslog`
* Test messaging between server and client using logger utility
  * On server:
    * `tail -f /var/log/messages`
  * On client:
    * `logger -t test TESTMESSAGE`
***
#### Troubleshooting
* No IP on rw01-rune
  * no IP address is set :(
    * <img width="588" height="70" alt="{45CB5C9E-9D1C-4EE4-AC9D-3D9AF3782A85}" src="https://github.com/user-attachments/assets/43b1b946-9905-437d-b2fa-bb684236d566" />
  * tried fixing with netplan
    * `sudo nano /etc/netplan/00-installer-config.yaml`
    * <img width="487" height="347" alt="{2ECA280D-BEBF-4A6B-A0B3-90D4A39945BD}" src="https://github.com/user-attachments/assets/aa164b90-5724-4ab2-a47a-c2a33104306a" />
    * `sudo chmod 600 /etc/netplan/*.yaml`
    * `sudo netplan apply`
    * `sudo apt install net-tools` (erm... did not work... even with `sudo apt-get update` or `--fix-missing`
  * this didn't work because it makes a whole new connection instead of editing an existing connection. Fixed with nmtui
* default gateway is down???
  * firewall can't ping google (probably related to above)
  * oh hey, guess what. I waited a day and the default gateway came back up
    * <img width="323" height="65" alt="image" src="https://github.com/user-attachments/assets/a4c5c79a-e9cd-48e9-a21a-2717f8451f6b" />
* getting errors when trying to connect to web01 from rw01
  * <img width="232" height="54" alt="{8522382B-99E7-4464-B4AA-DB65E09984D4}" src="https://github.com/user-attachments/assets/fcb67e18-b6db-4a64-b040-12bcab13c180" />
  * used netplan
    * <img width="319" height="240" alt="{156D2FA8-40FF-4562-BA28-FF6968EC851B}" src="https://github.com/user-attachments/assets/56c9fa57-ae8c-4404-b522-b837dcf72074" />
    * so... I broke it... messed too much with netplan and nmtui and gui and i just didn't have a default gateway anymore? it just kept disappearing so i reverted my snapshot :(
    * upon resetting a few times the fix was surprisingly simple! using the ip route command stopped giving me TTL errors and i was able to connect to the web page
***
#### Reflection
I did not take a sysadmin class last semester so I felt a bit rusty doing the basic setup. It was my first time using vyos as well, but everything went pretty smoothly except for the default gateway being down at first which made me think I was doing things very wrong (but it was fine).