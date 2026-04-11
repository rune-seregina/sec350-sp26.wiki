**Table of Contents**
* Intro
  * [Overview](#overview)
  * [IP Assignments](#ip-assignments-for-machines-staying)
  * [Network Diagram](#network-diagram)
* Technical Content
  * [mgmt01 --> zeek](#mgmt01----zeek)
  * [DNS and Firewall](#dns-and-firewall)
  * [NTP](#ntp)
  * [Installing Zeek](#installing-zeek)
  * [Zeek Local Logs](#zeek-local-logs)
* Conclusion
  * [Troubleshooting](#troubleshooting)
  * [Reflection](#reflection)
***
#### Overview
I want to be able to monitor network traffic that goes into the DMZ and detect threats. Zeek is a tool for network monitoring and threat hunting that I will be installing and configuring in my environment.
***
#### IP Assignments
* zeek-rune
  * Networking Monitoring Service
  * Ubuntu Linux
  * 172.16.50.6/29 (DMZ)
  * 172.16.200.13/28 (MGMT)
  * Gateway: 172.16.50.2/29 (edge01 DMZ gateway)
  * MGMT (eth1): 172.16.200.2/28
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
* <img width="979" height="729" alt="{1FBF9AB7-3936-4EB3-90CB-9EE966F56B42}" src="https://github.com/user-attachments/assets/d4af3b11-2679-4b9c-92cb-3291556408ee" />
***
#### mgmt01 --> zeek
* New mgmt01 routing:
  * change network adapter from LAN to MGMT
  * add new network adapter on DMZ
* nmtui
  * Wired connection 1:
    * address: 172.16.200.13/28
    * <img width="405" height="75" alt="{EE1E6744-87DD-4E6A-9FB5-8709EEBA1F1F}" src="https://github.com/user-attachments/assets/0547a8e7-3723-4baa-9797-0545faef7162" />
  * Wired connection 2:
    * address: 172.16.50.6/29
    * <img width="416" height="175" alt="{FA290AC1-D9C2-4598-A393-D23E6EF030A8}" src="https://github.com/user-attachments/assets/db6247cb-22fb-45ce-8e35-783eb7566542" />
  * change system hostname
    * <img width="295" height="83" alt="{6EC0408E-C3FE-4088-B3AE-8201E9DE66F6}" src="https://github.com/user-attachments/assets/6f2ea302-f5d3-4753-935c-48cb7c7092e7" />
* Test
  * <img width="566" height="417" alt="{3477A765-E37A-4BB4-A3B3-486FB0EF40D5}" src="https://github.com/user-attachments/assets/28f1e77d-b017-4551-862c-65cc581f2f86" />
* Temp firewall rule for open internet
  * edge01 DMZ-to-WAN
> [!NOTE]
> Now that mgmt01 is now zeek (sad face), I want to make sure I don't leave internet access open. However, since mgmt01 is the only machine configured to push to GitHub, I've made my life easier by disabling this rule and re-enabling it any time I need to use zeek-rune for its mgmt01 properties.
  * `set firewall ipv4 name DMZ-to-WAN rule 999 disable`
```
set firewall ipv4 name DMZ-to-WAN rule 999 description "temp rule for zeek"
set firewall ipv4 name DMZ-to-WAN rule 999 action accept
```
***
#### DNS and Firewall
* Reverse lookup zone
  * Reverse Lookup Zone > New Zone > 172.16.200.x
  * <img width="360" height="281" alt="{73FF108E-7DF4-4A58-8C06-6520C7A907AD}" src="https://github.com/user-attachments/assets/f18288a8-2c5f-434c-860e-1d15c9fd3196" />
* New DNS entry for zeek:
  * mgmt02 > server manager > tools > DNS
  * MGMT02-RUNE > Forward Lookup Zones > rune.local > New Host (A or AAAA) > add info and add associated PTR record
    * <img width="285" height="327" alt="{A5E395D4-C8EC-49D9-89A7-B04E656C5E4F}" src="https://github.com/user-attachments/assets/6084afa0-3424-4a00-8071-4dbb40d913a7" />
  * make sure mgmt02 and wks01 rune also have PTR Records
    * <img width="545" height="379" alt="{527D40B6-8D61-49E9-9326-5822D8FC8703}" src="https://github.com/user-attachments/assets/b2af6115-67b0-4bf4-8408-a0768b1f9990" />
* Create a DMZ-to-WAN firewall rule that allows UDP 123 for all DMZ hosts (network time protocol)
```
set firewall ipv4 name DMZ-to-WAN rule 40 description "Allow UDP port 123 (network time protocol)"
set firewall ipv4 name DMZ-to-WAN rule 40 action accept
set firewall ipv4 name DMZ-to-WAN rule 40 destination port 123
set firewall ipv4 name DMZ-to-WAN rule 40 protocol tcp
```
* [Firewall Config](https://github.com/rune-seregina/sec350-sp26/blob/main/week11-fw-config/edge01-config-2.txt)
***
#### NTP
* Install and enable NTP
  * `sudo apt install ntp`
  * `sudo systemctl start ntp && sudo systemctl enable ntp && sudo systemctl status ntp`
  * `ntpq -p`
    * <img width="434" height="282" alt="{9B71E542-FE8F-48B7-A922-3C8300FF95C4}" src="https://github.com/user-attachments/assets/b7411248-0ee7-4799-9883-f89348271190" />
***
#### Installing Zeek
* To make my life easier, I redid my Chrome Remote Desktop connection so I could copy-paste my commands.
  * <img width="738" height="184" alt="{0CCD73B4-174B-48A4-A129-14B184DC6FE4}" src="https://github.com/user-attachments/assets/f2bd6b16-2072-4e1e-b468-6e4d977e6110" />
```
echo 'deb http://download.opensuse.org/repositories/security:/zeek/xUbuntu_22.04/ /' | sudo tee /etc/apt/sources.list.d/security:zeek.list

curl -fsSL https://download.opensuse.org/repositories/security:zeek/xUbuntu_22.04/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/zeek.gpg > /dev/null

sudo apt update
sudo apt install zeek
```
* Rename node.cfg
  * `sudo mv /opt/zeek/etc/node.cfg /opt/zeek/etc/node.orig`
* edit the new node.cfg
  * `sudo touch /opt/zeek/etc/node.cfg`
  * `sudo nano /opt/zeek/etc/node.cfg`
    * <img width="209" height="456" alt="{B683B831-616A-4FFC-AE5A-5C2B0D0E0300}" src="https://github.com/user-attachments/assets/2fcfce25-67dc-4091-b28c-f14ac2e704b9" />
* edit more config
  * `sudo nano /opt/zeek/etc/networks.cfg`
    * <img width="796" height="319" alt="{6703391D-FA8C-48D4-8824-645D2F50162F}" src="https://github.com/user-attachments/assets/441c36c1-a7a2-4019-9b49-f27e38d21a10" />
  * `sudo nano /opt/zeek/share/zeek/site/local.zeek`
    * <img width="885" height="754" alt="{D5D8737E-F3B7-4414-8DD2-53286DF4D25C}" src="https://github.com/user-attachments/assets/8851de0d-e86c-42a9-9be2-3397f245480e" />
  * `sudo nano /opt/zeek/etc/zeekctl.cfg`
    * <img width="807" height="648" alt="{5C56B972-9471-41BC-998E-22FDB7A751CE}" src="https://github.com/user-attachments/assets/3b36d032-b4b4-4ccb-8d6b-42dab016356a" />
* adjusting root's path
  * `sudo su`
  * `echo 'export PATH=$PATH:/opt/zeek/bin' >> /root/.profile`
  * `source /root/.profile`
  * `echo $PATH`
    * <img width="1125" height="62" alt="{F38C06F3-B39A-4084-9E7B-D6BB9EA05620}" src="https://github.com/user-attachments/assets/b4da86ea-f275-4f73-8e9d-2dbd74729d1a" />
* deploy
  * `zeekctl`
  * `deploy`
  * `status`
  * <img width="604" height="548" alt="{30E99F73-08A8-47D0-A598-09EB0B54EDA8}" src="https://github.com/user-attachments/assets/48aa3ad3-952b-4e01-a957-f843db12c348" />
***
#### Zeek Local Logs
* Generate logs by monitoring network traffic from wks01 
  * edge01: `timeout 60 tcpdump -i eth2 -w /tmp/dns_capture.pcap port 53`
  * `timeout 60 tcpdump -i eth2 -w /tmp/http_capture.pcap port 80`
> [!NOTE]
> This capture only looks for DNS (port 53) traffic, and will not create other log files such as HTTP. I made a new capture for port 80 and navigated to my nginx server to create http.log
  * `scp /tmp/dns_capture.pcap rune@172.16.50.6:/home/rune/dns_capture.pcap`
  * `scp /tmp/http_capture.pcap rune@172.16.50.6:/home/rune/http_capture.pcap`
  * process on zeek: `/opt/zeek/bin/zeek -C -r /home/rune/dns_capture.pcap policy/tuning/json-logs.zeek`
    * `/opt/zeek/bin/zeek -C -r /home/rune/http_capture.pcap policy/tuning/json-logs.zeek`
* Looking through logs
  * `cat dns.log | grep 172.16.150.50| grep google.com`
    * <img width="700" height="484" alt="image" src="https://github.com/user-attachments/assets/4614b043-ca9b-407d-8041-361c3d10704e" />
  * `cat http.log | grep "172.16.50.3"
    * <img width="689" height="78" alt="image" src="https://github.com/user-attachments/assets/417cf8fc-b56e-4cce-a2d0-83db7ca1a659" />
* Generate logs by monitoring network traffic from traveler
  * `timeout 60 tcpdump -i eth0 -w /tmp/traveler_capture.pcap`
  * `scp /tmp/traveler_capture.pcap rune@172.16.50.6:/home/rune/traveler_capture.pcap`
  * `/opt/zeek/bin/zeek -C -r /home/rune/traveler_capture.pcap policy/tuning/json-logs.zeek`
  * `cat http.log | grep 10.0.17.127`
    * <img width="701" height="178" alt="image" src="https://github.com/user-attachments/assets/9cf80c8e-d03a-4674-9d82-f4238f4e9507" />
  * `cat ssh.log | grep 10.0.17.127`
    * <img width="870" height="120" alt="image" src="https://github.com/user-attachments/assets/a7bae50b-c252-4284-8f99-60c9dbf50be4" />
* Generate RDP logs by monitoring network traffic from jump
  * `timeout 60 tcpdump -i eth2 -w /tmp/rdp_capture.pcap port 3389`
  * `scp /tmp/rdptraveler_capture.pcap rune@172.16.50.6:/home/rune/traveler_capture.pcap`
  * `/opt/zeek/bin/zeek -C -r /home/rune/rdp_capture.pcap policy/tuning/json-logs.zeek`
  * `cat rdp.log | grep 172.16.200.11`
    * <img width="883" height="216" alt="image" src="https://github.com/user-attachments/assets/ee0ba5e0-4899-42c1-9d18-e99a61445425" />
***
#### Troubleshooting
* Although the lab instructions did mention this, it was worded extremely confusingly and deceptively: Basically, the FIRST network adapter for mgmt01/zeek should be connected to the DMZ and the second one should be connected to MGMT in order for connectivity to work.
* Another thing the lab instructions confusingly did not mention was how Zeek generated logs. The initial lab instruction only told us to monitor port 53, but expected those logs to generate `http.log` when only DNS logs were present. I figured this out by doing more captures with different ports to generate the relevant logs.
* Similar to above, the lab instructions told us to RDP from traveler to wks01. This made no sense, as traveler has no access to the LAN, and sa NAT rule for RDP to wks01 doesn't exist and would be insecure. In order to receive RDP logs I recreated my Ad hoc tunnel from a different lab to show RDP from traveler --> jump --> mgmt02.
***
#### Reflection
This lab would have been easy breezy if the lab instructions made more sense. I still am glad I got to touch Zeek, as it's very cool how it collects and sorts network traffic.