**Table of Contents**
* [User Configurations](#user-configurations)
* [Vyos Guide](#vyos-guide)
* [HTTPD Guide](#httpd-guide)
* [rsyslog Guide](#rsyslog-guide)
* [Chrome Remote Desktop Setup Guide](#chrome-remote-desktop-setup-guide)
* [Key-Based SSH Authentication](#key-based-ssh-authentication)
***
#### User Configurations
* Change password for a default user
  * `passwd`
  * `sudo passwd [default user]`
* Add a new user
  * `sudo adduser [newuser]`
* Make user a sudo user
  * `sudo usermod -aG sudo/wheel [newuser]`
* Change system hostname
  * Ubuntu: `sudo hostnamectl set-hostname rw01-rune`
  * nmtui > Set a System Hostname
* More info:
  * [Lab 01 - Configuring rw01](https://github.com/rune-seregina/sec350-sp26/wiki/Lab01-%E2%80%90-Routing-and-DMZ#configuring-rw01)
  * [Lab 01 - Configuring web01](https://github.com/rune-seregina/sec350-sp26/wiki/Lab01-%E2%80%90-Routing-and-DMZ#configuring-web01)
  * [Lab 01 - Configuring log01](https://github.com/rune-seregina/sec350-sp26/wiki/Lab01-%E2%80%90-Routing-and-DMZ#configuring-log01)
  * [Lab 02 - Configuring mgmt01](https://github.com/rune-seregina/sec350-sp26/wiki/Lab02-%E2%80%90-Timezones-&-Logging#set-up-mgmt01)
***
#### Vyos Guide
* [Setting a hostname](https://github.com/rune-seregina/sec350-sp26/wiki/Lab01-%E2%80%90-Routing-and-DMZ#configuring-basic-routing-on-fw01)
```
configure
set system host-name fw1-yourname
commit
save
exit
exit
```
  * log back in
* [Changing Default Password](https://github.com/rune-seregina/sec350-sp26/wiki/Lab02-%E2%80%90-Timezones-&-Logging#new-firewall-rules-for-lan)
```
set system login user vyos authentication plaintext-password <password>
```
* [New Named Admin User](https://github.com/rune-seregina/sec350-sp26/wiki/Lab02-%E2%80%90-Timezones-&-Logging#new-firewall-rules-for-lan)
```
set system login user rune full-name "Rune"
set system login user <username> authentication plaintext-password <password>
```
* [Interface Assignment](https://github.com/rune-seregina/sec350-sp26/wiki/Lab01-%E2%80%90-Routing-and-DMZ#configuring-basic-routing-on-fw01)
```
configure
set interfaces ethernet eth[X] description [description]
set interfaces ethernet eth[X] address [IPv4 Address][CIDR Mask]
commit
save
```
  * `show interfaces`
* [Deleting an interface's DHCP Address](https://github.com/rune-seregina/sec350-sp26/wiki/Lab01-%E2%80%90-Routing-and-DMZ#vyos-guide)
```
delete interfaces ethernet eth[X] address dhcp
```
* [Deleting an Interface's Manual Address
```
delete interfaces ethernet eth[X] address [IPv4 Address]/[CIDR Mask]
```
* [Set Default Gateway](https://github.com/rune-seregina/sec350-sp26/wiki/Lab01-%E2%80%90-Routing-and-DMZ#configuring-basic-routing-on-fw01)
```
set protocols static route 0.0.0.0/0 next-hop [Next Hop IP Address]
```
* [Set DNS Address](https://github.com/rune-seregina/sec350-sp26/wiki/Lab01-%E2%80%90-Routing-and-DMZ#configuring-basic-routing-on-fw01)
```
set system name-server [Name Server IP Address
```
* [NAT Forwarding](https://github.com/rune-seregina/sec350-sp26/wiki/Lab01-%E2%80%90-Routing-and-DMZ#configuring-fw01-for-nat-and-dns-forwarding-on-fw01)
```
configure
set nat source rule 10 description "[desc]"
set nat source rule 10 outbound-interface name eth[X]
set nat source rule 10 source address [Network Address][CIDR Mask]
set nat source rule 10 translation address masquerade
commit
save
```
* [DNS Forwarding](https://github.com/rune-seregina/sec350-sp26/wiki/Lab01-%E2%80%90-Routing-and-DMZ#configuring-fw01-for-dns-forwarding)
```
configure
set service dns forwarding listen-address [IPv4 Address][CIDR Mask]
set service dns forwarding allow-from [Network Address][CIDR Mask]
set service dns forwarding system
commit
save
```
  * don't do `set service dns forwarding system` on any subsequent DNS forwarding additions
***
#### HTTPD Guide
* [Install and start httpd](https://github.com/rune-seregina/sec350-sp26/wiki/Lab01-%E2%80%90-Routing-and-DMZ#configuring-httpd-on-web01)
```
sudo dnf update
sudo dnf install httpd
sudo systemctl start httpd
sudo systemctl enable httpd
sudo systemctl status httpd
```
* [Configure Firewall](https://github.com/rune-seregina/sec350-sp26/wiki/Lab01-%E2%80%90-Routing-and-DMZ#configuring-firewall-on-web01)
```
sudo systemctl status firewalld
sudo firewall-cmd --add-service=http --permanent
sudo firewall-cmd --add-service=https --permanent
sudo firewall-cmd --reload
```
* [Logging authpriv Authorization Events with rsyslog](https://github.com/rune-seregina/sec350-sp26/wiki/Lab02-%E2%80%90-Timezones-&-Logging#logging-authorization-events)
```
set system syslog remote 172.16.50.5 facility authpriv level info
```
* [Creating and Linking Firewall Zones to Interfaces](https://github.com/rune-seregina/sec350-sp26/wiki/Lab04-%E2%80%90-Wazuh-and-Network-Firewalls#configuring-fw01)
```
set firewall ipv4 name WAN-to-DMZ default-action drop
set firewall ipv4 name DMZ-to-WAN default-action drop
set firewall ipv4 name WAN-to-DMZ default-log 
set firewall ipv4 name DMZ-to-WAN default-log

set firewall zone WAN from DMZ firewall name DMZ-to-WAN 
set firewall zone DMZ from WAN firewall name WAN-to-DMZ 
```
* Creating Firewall Rules
  * Example:
```
set firewall ipv4 name DMZ-to-LAN rule 10 description "Allow Wazuh agent connections"
set firewall ipv4 name DMZ-to-LAN rule 10 action accept
set firewall ipv4 name DMZ-to-LAN rule 10 destination address 172.16.200.10
set firewall ipv4 name DMZ-to-LAN rule 10 destination port 1514-1515
set firewall ipv4 name DMZ-to-LAN rule 10 protocol tcp
```
  * preferred order: description > action accept > destination address > destination port > protocol > source destination > source port
  * Example for allowing established connections back out:
```
set firewall ipv4 name DMZ-to-WAN rule 1 description "Allow packets coming back from DMZ to WAN"
set firewall ipv4 name DMZ-to-WAN rule 1 action accept
set firewall ipv4 name DMZ-to-WAN rule 1 state established
```
  * Fixing mistakes is easy. instead of set firewall, use delete firewall and be as specific as you need to. If I wanted to delete rule 20 I would do:
    * `delete firewall ipv4 name DMZ-to-WAN rule 20`
  * Or if I wanted to just delete my source address I would do:
    * `delete firewall ipv4 name DMZ-to-WAN rule 20 source address 172.16.50.3`
    * More resources:
    * [Allowing HTTP inbound](https://github.com/rune-seregina/sec350-sp26/wiki/Lab04-%E2%80%90-Wazuh-and-Network-Firewalls#allow-http-inbound--from-wan-to-web01-dmz-append-rule-10-to-wan-to-dmz-firewall)
    * [Allowing Wazuh Agent Connections](https://github.com/rune-seregina/sec350-sp26/wiki/Lab04-%E2%80%90-Wazuh-and-Network-Firewalls#allow-wazuh-agent-communications)
    * [Allowing LAN clients to browse web01 in DMZ](https://github.com/rune-seregina/sec350-sp26/wiki/Lab04-%E2%80%90-Wazuh-and-Network-Firewalls#new-rule-on-lan-to-dmz-firewall)
    * [Allowing LAN to ssh to web91](https://github.com/rune-seregina/sec350-sp26/wiki/Lab04-%E2%80%90-Wazuh-and-Network-Firewalls#new-rule-on-lan-to-dmz-firewall)
    * [Allowing 1514-1515 tcp from LAN to Wazuh](https://github.com/rune-seregina/sec350-sp26/wiki/Lab04-%E2%80%90-Wazuh-and-Network-Firewalls#configuring-lan-to-mgmt)
    * [Allowing port 443 from mgmt01 to wazuh](https://github.com/rune-seregina/sec350-sp26/wiki/Lab04-%E2%80%90-Wazuh-and-Network-Firewalls#configuring-lan-to-mgmt)
    * [Allowing tcp from mgmt01 to wazuh](https://github.com/rune-seregina/sec350-sp26/wiki/Lab04-%E2%80%90-Wazuh-and-Network-Firewalls#configuring-lan-to-mgmt)
    * [Allowing MGMT to initiate any connection to LAN](https://github.com/rune-seregina/sec350-sp26/wiki/Lab04-%E2%80%90-Wazuh-and-Network-Firewalls#configuring-mgmt-to-lan)
    * [Allowing MGMT to initiate any connection to DMZ](https://github.com/rune-seregina/sec350-sp26/wiki/Lab04-%E2%80%90-Wazuh-and-Network-Firewalls#configuring-mgmt-to-lan)
***
#### rsyslog Guide
* [Server Setup](https://github.com/rune-seregina/sec350-sp26/wiki/Lab01-%E2%80%90-Routing-and-DMZ#configuring-rsyslog-services-on-log01)
  * Check status
    * `sudo systemctl status rsyslog`
  * Allow UDP and TCP through firewall
```
sudo firewall-cmd --add-port 514/tcp --permanent
sudo firewall-cmd --add-port 514/udp --permanent
sudo firewall-cmd --reload
```
  * edit /etc/rsyslog.conf to recieve syslog messages from tcp and udp 514 ports
    * <img width="366" height="125" alt="image" src="https://github.com/user-attachments/assets/325894f0-a47e-4287-a6e1-d84f0dbb414d" />
  * `sudo systemctl restart rsyslog`
  * `netstat -tupan | grep 514` (as root)
* [Client Setup](https://github.com/rune-seregina/sec350-sp26/wiki/Lab01-%E2%80%90-Routing-and-DMZ#configuring-rsyslog-client-on-web01)
  * `sudo systemctl status rsyslog`
  * Create configuration file
    * `sudo vi /etc/rsyslog.d/sec350.conf`
    * Add this line
      * user.notice @[log server IP address]
> [!NOTE]  
> What is this line? This is a filter selector that tells the system to act upon log messages generated at the "user" level that have a priority of "notice" or higher. These logs are sent over UDP (@, @@ would be TCP) to the remote syslog server.
  * `sudo systemctl restart rsyslog`
* [Test rsyslog messages between server and client](https://github.com/rune-seregina/sec350-sp26/wiki/Lab01-%E2%80%90-Routing-and-DMZ#test-rsyslog-messaging-from-web01-to-log01)
  * Server:
    * `tail -f /var/log/messages`
  * Client:
    * `logger -t test TESTFROMWEB01TOLOG1`
* [Update rsyslog Entries to Include Timezones](https://github.com/rune-seregina/sec350-sp26/wiki/Lab02-%E2%80%90-Timezones-&-Logging#rw01-web01-log01---update-syslog-entries-to-include-timezones)
  * `sudo vi /etc/rsyslog.conf`
  * Comment out this line (Ubuntu)
    * <img width="347" height="19" alt="image" src="https://github.com/user-attachments/assets/e50c0381-9518-4759-a562-aee0aadfc034" />
  * Or this line (Rocky)
    * <img width="484" height="17" alt="image" src="https://github.com/user-attachments/assets/510c5427-7857-4564-a5b4-55a21d3e9012" />
  * `sudo systemctl restart rsyslog`
* [Server Log Organization](https://github.com/rune-seregina/sec350-sp26/wiki/Lab02-%E2%80%90-Timezones-&-Logging#log01-log-organization)
  * `sudo vi /etc/rsyslog.conf`
  * Make sure these lines are commented:
    * <img width="602" height="189" alt="image" src="https://github.com/user-attachments/assets/d6f7d37c-f46f-4d22-9438-bc0cb8200f64" />
  * Installing [this](https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf) custom rsyslog configuration file:\
```
cd /etc/rsyslog.d
sudo dnf update
sudo dnf install wget
sudo wget https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf
sudo systemctl restart rsyslog
```
    * Testing from client:
      * Client:
        * logger -t I am testing rsyslog from web01
      * Server:
        * `sudo ls -lR /var/log/remote-syslog/`
        * `cat /var/log/remote-syslog/[directory name]...`
* [Logging authpriv Messages](https://github.com/rune-seregina/sec350-sp26/wiki/Lab02-%E2%80%90-Timezones-&-Logging#logging-authorization-events)
  * On client:
    * `sudo vi /etc/rsyslog.d/sec350.conf`
      * Add this line: `authpriv.* @[Log Server IP Address]`
    * `sudo systemctl restart rsyslog`
> [!NOTE]  
> authpriv is a facility for logging security related messages that may contain sensitive data such as login data.
***
#### Chrome Remote Desktop Setup Guide
* [Install Chrome Remote Desktop](https://github.com/rune-seregina/sec350-sp26/wiki/Lab02-%E2%80%90-Timezones-&-Logging#install-chrome-remote-desktop)
***
#### Key-Based SSH Authentication
* [Key-Based SSH Authentication](https://github.com/rune-seregina/sec350-sp26/wiki/Lab02-%E2%80%90-Timezones-&-Logging#key-based-ssh-authentication)
***
#### Wazuh Setup Guide
* [Wazuh Installation](https://github.com/rune-seregina/sec350-sp26/wiki/Lab04-%E2%80%90-Wazuh-and-Network-Firewalls#wazuh-installation)
  * [Wazuh OSSEC Agent Guide](https://github.com/rune-seregina/sec350-sp26/wiki/Lab04-%E2%80%90-Wazuh-and-Network-Firewalls#wazuh-ossec-agent-on-web01)