**Table of Contents**
* Intro
  * [IP Assignments](#ip-assignments)
  * [Network Diagram](#network-diagram)
* Technical Content
  * [rw01, web01, log01 - Update syslog entries to include timezones](#rw01-web01-log01---update-syslog-entries-to-include-timezones)
  * [Set up mgmt01](#set-up-mgmt01)
  * [New Firewall rules for LAN](#new-firewall-rules-for-lan)
  * [Install Chrome Remote Desktop](#install-chrome-remote-desktop)
* Conclusion
  * [Troubleshooting](#troubleshooting)
  * [Reflection](#reflection)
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
  * 172.16.50.5/29 -->
  * Gateway: 172.16.50.2/29
* mgmt01-rune
  * Management system
  * Ubuntu Linux
  * 172.16.150.10/24
  * Gateway: 172.16.150.2/24 (LAN gateway)
***
#### Network Diagram
* x
***
#### rw01, web01, log01 - Update syslog entries to include timezones
* rw01:
  * `sudo vi /etc/rsyslog.conf`
    * comment out the line where the cursor is:
      * <img width="416" height="156" alt="{BE4255CF-A228-4128-B700-41D254BC3BE8}" src="https://github.com/user-attachments/assets/5216a46a-5cad-4417-9b55-27b22f2df860" />
  * `sudo systemctl restart rsyslog`
  * test:
    * `logger -t test timingiseverything2`
    * `sudo cat /var/log/syslog | grep timingiseverything2`
      * <img width="488" height="28" alt="{7D126F50-62F9-4CAF-ACBF-B5C124929C5E}" src="https://github.com/user-attachments/assets/3867821e-313b-4805-8734-3d975a9993a1" />
* web01:
  * `sudo vi /etc/rsyslog.conf`
  * comment out the line where the cursor is:
    * <img width="497" height="43" alt="{B7C8F12C-7138-4FAF-BB9B-F1E80B7C42AA}" src="https://github.com/user-attachments/assets/3171c5ae-9e5a-46dc-a1b4-5c4614b3ee62" />
  * `sudo systemctl restart rsyslog`
  * test:
    * `logger -t test timecheck1onWeb01`
    * `sudo cat /var/log/messages | grep timecheck1onWeb01`
      * <img width="507" height="32" alt="{796428FB-B6D7-45BA-8A9F-F705D228A61F}" src="https://github.com/user-attachments/assets/eb7ea608-4a8f-4bfa-bf9e-b8a8cc7fba24" />
* log01
  * `sudo vi /etc/rsyslog.conf`
  * comment out the same line as before
    * <img width="497" height="43" alt="{B7C8F12C-7138-4FAF-BB9B-F1E80B7C42AA}" src="https://github.com/user-attachments/assets/3171c5ae-9e5a-46dc-a1b4-5c4614b3ee62" />
  * `sudo systemctl restart rsyslog`
  * test:
    * `logger -t test timecheck1onLog01`
    * `sudo cat /var/log/messages | grep timecheck1onLog01`
      * <img width="434" height="31" alt="{C570B6C2-734C-4E4F-BBF7-4AA5E501CCD4}" src="https://github.com/user-attachments/assets/99fbbda8-1ccf-4593-92d6-49ffc8ac8e82" />
***
#### Set up mgmt01
* mgmt01 will be in the LAN
  * <img width="391" height="22" alt="{B686CB83-32BE-49FC-AFB4-162F2929C370}" src="https://github.com/user-attachments/assets/8f011cfb-a18b-4e53-a246-663fab58b232" />
* change default password
  * `sudo passwd champuser`
* add new user and add to sudo group
  * `sudo adduser rune`
  * `sudo usermod -aG sudo rune`
  * `sudo su rune`
* add proper IP address
  * `nmtui`
    * address: 172.16.150.10/24
    * default: 172.16.50.2/24
    * <img width="337" height="58" alt="{D1BA9D93-C034-4C33-878C-ABA951B6DABE}" src="https://github.com/user-attachments/assets/0cece0e5-f761-4e79-a443-13903b66ab86" />
    * <img width="427" height="52" alt="{ED2187F1-DE6D-4AFD-B742-555EC1126717}" src="https://github.com/user-attachments/assets/4ab4a228-5bf5-4761-ae3c-20b5dc2116bd" />
* change hostname
  * `nmtui`
    * Set System Hostname
      * mgmt01-rune
  * <img width="203" height="15" alt="{8C1DA938-27E9-47A7-896B-92E0C472EB4F}" src="https://github.com/user-attachments/assets/14c2f57f-f2d4-4bb2-a0d7-b211d56fc708" />
***
#### New Firewall rules for LAN
* NAT source rule from LAN to WAN
```
configure
set nat source rule 20 description "NAT FROM LAN TO WAN"
set nat source rule 20 outbound-interface name eth0
set nat source rule 10 source address 172.16.150.0/24
set nat source rule 10 translation address masquerade
commit
save
```
* Additional DNS forwarding entries
  * New listening address
  * allowed IP for LAN
```
set service dns forwarding listen-address 172.16.150.2
set service dns forwarding allow-from 172.16.150.0/24
set service dns forwarding system
commit
save
```
***
#### Install Chrome Remote Desktop
* Open chrome and browse to https://remotedesktop.google.com/headless
***
#### Troubleshooting
* a
***
#### Reflection
* a