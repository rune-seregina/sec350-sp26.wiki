**Objective:** <br></br>
***
**Table of Contents**
* Intro
  * [Overview](#overview)
* Technical Content
  * [Configuring rw01](#configuring-rw01)
  * [Configuring basic routing on fw01](#configuring-basic-routing-on-fw01)
* Conclusion
  * Reflection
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
    * <img width="257" height="369" alt="image" src="https://github.com/user-attachments/assets/c7f4699f-5246-4869-84c9-ce9ae7e885f2" />
* Gateway and DNS
  * <img width="639" height="157" alt="{DB4FA376-49F0-4CE6-BB00-E620D200F85D}" src="https://github.com/user-attachments/assets/fb6aadae-be22-4dbb-b22f-484876e637eb" />
* nothing is.. working???
  * <img width="676" height="231" alt="{2B5073E0-BEF1-4907-B1CD-9CAA6926364D}" src="https://github.com/user-attachments/assets/9d7ec571-5551-4c65-8cac-b7de0eee7385" />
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
