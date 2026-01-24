**Table of Contents**
* Intro
  * [IP Assignments](#ip-assignments)
  * [Network Diagram](#network-diagram)
* Technical Content
  * [rw01, web01, log01 - Update syslog entries to include timezones](#rw01-web01-log01---update-syslog-entries-to-include-timezones)
  * [Set up mgmt01](#set-up-mgmt01)
  * [New Firewall rules for LAN](#new-firewall-rules-for-lan)
  * [Install Chrome Remote Desktop](#install-chrome-remote-desktop)
  * [log01 Log Organization](#log01-log-organization)
  * [Logging Authorization Events](#logging-authorization-events)
  * [Key based SSH authentication](#key-based-ssh-authentication)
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
  * 172.16.50.5/29
  * Gateway: 172.16.50.2/29
* mgmt01-rune
  * Management system
  * Ubuntu Linux
  * 172.16.150.10/24
  * Gateway: 172.16.150.2/24 (LAN gateway)
***
#### Network Diagram
* <img width="960" height="720" alt="SEC350 Network Diagram V2" src="https://github.com/user-attachments/assets/b23c5fe2-26fc-4954-9693-7f25adc51fbe" />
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
    * <img width="306" height="65" alt="{1C37A2CA-E6B9-4589-981A-60724791A048}" src="https://github.com/user-attachments/assets/8fa8024b-346a-403e-a453-db3c51b55c7c" />
    * `sudo systemctl restart NetworkManager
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
set nat source rule 20 source address 172.16.150.0/24
set nat source rule 20 translation address masquerade
commit
save
```
* Additional DNS forwarding entries
  * New listening address
  * allowed IP for LAN
```
configure
set service dns forwarding listen-address 172.16.150.2
set service dns forwarding allow-from 172.16.150.0/24
commit
save
```
* while we're here, let's change the default password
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
* test DNS resolution on mgmt01
  * <img width="420" height="50" alt="{821C5CCC-24C3-443C-A42D-D60A4ADB0106}" src="https://github.com/user-attachments/assets/0cf9e835-b9ef-489d-8bc4-6f906d3599a0" />
***
#### Install Chrome Remote Desktop
* Open chrome and browse to https://remotedesktop.google.com/headless
  * log in with school email
* download Debian Linux version and click next
* run `sudo apt-get update` in terminal
* run `sudo apt install ./chrome-remote-desktop_current_amd64.deb` from Downloads directory
  * <img width="431" height="61" alt="{8E5A8D89-5DCA-4163-A8FB-20B0F1F3668C}" src="https://github.com/user-attachments/assets/58e0c94a-123a-4dd3-8d14-b78fe2da7cec" />
* go back to browser and hit authorize
* select Debian Linux command 
* set pin in terminal
* log out of mgmt01 in proxmox
* on host machine, go to remotedesktop.google.com/access and connect
  * <img width="1142" height="688" alt="{21F6C8CB-FA8A-4E4A-AD5A-8C0FB2E46391}" src="https://github.com/user-attachments/assets/3e813ee8-2bfa-47a1-89f4-8343c8b7c80e" />
***
#### log01 Log Organization
* Make some changes to rsyslog.conf - recomment these lines
  * <img width="602" height="189" alt="Screenshot 2026-01-23 200538" src="https://github.com/user-attachments/assets/ae2651b0-1ef9-45f5-b4e1-514dfd2bd8f6" />
* I want to get [this](https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf) custom rsyslog file. Instead of manually typing it, I install wget to copy it into my machine that way.
  * `cd /etc/rsyslog.d`
  * `sudo dnf update`
  * `sudo dnf install wget`
  * `sudo wget https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf`
  * `cat 03-sec350.conf`
    * <img width="806" height="201" alt="image" src="https://github.com/user-attachments/assets/6569e84d-fa21-4e32-a657-704eb09c1196" />
* restart rsyslog and test
  * log01-rune:
    * `sudo systemctl restart rsyslog`
  * web01-rune (ssh from mgmt in a new terminal instance):
    * `logger -t I am testing rsyslog from web01`
  * log01-rune:
    * `sudo ls -lR /var/log/remote-syslog/`
      * <img width="662" height="156" alt="image" src="https://github.com/user-attachments/assets/2ed94a5f-7f11-4aa2-a636-988b63d0b0b8" />
    * `cat /var/log/remote-syslog/web01-rune...`
      * <img width="666" height="585" alt="image" src="https://github.com/user-attachments/assets/0ed15a39-edb1-4c58-9633-8c1f535a5ed0" />
***
#### Logging Authorization Events
* This is rsyslog client configuration on web01 so that authentication events are forwarded to the log server.
  * sudo vi /etc/rsyslog.d/sec350.conf`
  * add second line (`auth.priv.*@172.16.50.5`)
    * <img width="432" height="104" alt="image" src="https://github.com/user-attachments/assets/770b3c50-1844-408c-8964-9cd026f8bb75" />
  * `sudo systemctl restart rsyslog`
  * Test by SSH from rw01-rune to web01-rune with an incorrect password attempt
    * rw01 --> web01
      * <img width="764" height="155" alt="image" src="https://github.com/user-attachments/assets/caa3e2e1-59dc-421b-82c2-91a9781a18cc" />
    * log01
      * `sudo -i`
      * `cd /var/log/rsyslog/web01-rune`
      * `ls`
      * `cat (sshd log)`
        * <img width="1113" height="132" alt="image" src="https://github.com/user-attachments/assets/8b4865ce-71b8-4f1e-8240-6e285d19d00e" />
* Next, we will do logging authorization events for fw01
```
conf
set system syslog remote 172.16.50.5 facility authpriv level info`
commit
save
```
  * exit until login is prompted
  * login with an incorrect password attempt
  * Check log01 for logs
    * use `tree` after installing (`sudo dnf install tree`) to view log directory structure
      * <img width="378" height="235" alt="image" src="https://github.com/user-attachments/assets/43e60d86-2cd1-420c-801a-981a2b534e19" />
    * cat the login file
      * <img width="1140" height="121" alt="image" src="https://github.com/user-attachments/assets/0a5bb8a3-5d02-40c7-8f57-de1c9cd8d16a" />
***
#### Key based SSH authentication 
* mgmt01-rune --> web01-rune & log01-rune
* `ssh-keygen -t ed25519`
* `ssh-copy-id rune@172.16.50.5`
* `ssh-copy-id rune@172.16.50.3`
* <img width="563" height="136" alt="image" src="https://github.com/user-attachments/assets/40fe58b7-4397-4aee-abd4-b8a6a7bb5972" />
***
#### Troubleshooting
* When going to install Chrome Remote Desktop after creating my firewall rules, I still did not have hostname resolution on mgmt01. This was an easy fix, as I forgot to set 172.16.150.2 as my DNS server when using nmtui so I went back and did that and restarted network manager and it worked!
* At some point, ProxMox kept giving me connection errors for all of my VMs... I went what the heck is ProxMox down... then did my step by step troubleshooting of logging out of Prox, logging back in, clearing my Chrome cache, logging back in... what fixed it was signing out of my workstation and signing back in (don't ask me why)
***
#### Reflection
* The second half of this lab with the logs was SO fun it was so cool to see the possibilities of logs and how to configure a log server and client. This lab had significantly less instruction than lab 1 and I like that approach that makes me look through my other GitHub pages or do further research to figure out how to do something.