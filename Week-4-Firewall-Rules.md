# [fw-01-rune](https://github.com/rune-seregina/sec350-sp26/blob/main/week4-firewall-config/fw01-config-2.txt)
* ## Basic info
  * ### Interfaces
    * eth0 - WAN - 10.0.17.127/24
    * eth1 - DMZ - 172.16.50.2/29
    * eth2 - LAN - 172.16.150.2/24
  * ### Gateway and DNS
    * Static Route: 0.0.0.0/0 next-hop 10.0.17.2
    * Name Server: 10.0.17.2
  * Users: vyos and rune
* ## Routing
  * ### DNS Forwarding
    * Listen Address: 172.16.50.2
    * Allow from: 172.16.50.0/29
  * ### NAT
    * source rule 10: NAT from DMZ to WAN
      * outbound interface: eth0
      * source address 172.16.50.0/29
      * translation address masquerade
    * source rule 20: NAT from LAN to WAN
      * outbound interface: eth0
      * source address: 172.16.150.0/24
      * translation address: masquerade
    * source rule 30: NAT from MGMT to WAN
      * outbound-interface: eth0
      * source address: 172.16.200.0/28
      * translation address: masquerade
  * ### RIP
    * Interface: eth2 
    * Network: 172.16.50.0/29
* ## Firewall Rules
  * Zones:
    * WAN: member eth0
    * DMZ: member eth1
    * LAN: member eth2
  * ### DMZ-to-LAN
    * default-action drop
    * default-log
    * zone: LAN from DMZ
     * Rules:
      * #### rule 1: "Allow traffic back from DMZ to LAN"
        * action accept:
          * state established
      * #### rule 10: "Allow Wazuh Agent connections"
        * action accept:
          * destination address: 172.16.200.10
          * destination port: 1514-1515
          * protocol: tcp
  * ### DMZ-to-WAN
    * default-action drop
    * default-log
    * zone: WAN from DMZ
     * Rules:
      * #### rule 1: "Allow traffic back from DMZ to WAN"
        * action accept:
          * state established
  * ### LAN-to-DMZ
    * default-action drop
    * default-log
    * zone: DMZ from LAN
     * Rules:
      * #### rule 1: "Allow traffic back from Wazuh to DMZ"
        * action accept:
          * state established
      * #### rule 20: "Allow port 80 from LAN to web01-rune"
        * action accept:
          * destination address: 172.16.50.3
          * destination port: 80
          * protocol: tcp
      * #### rule 21: "Allow port 22 from mgmt01-rune to DMZ"
        * action accept:
          * destination port: 22
          * protocol: tcp
          * source address: 172.16.150.10
  * ### LAN-to-WAN
    * default-action drop
    * default-log
    * zone: WAN from LAN
     * Rules:
      * #### rule 1: "Allow tall connections from LAN to WAN"
        * action accept
  * ### WAN-to-DMZ
    * default-action drop
    * default-log
    * zone: DMZ from WAN
     * Rules:
      * #### rule 10: "Allow HTTP from WAN to web01-rune"
        * action accept:
          * destination address: 172.16.50.3
          * destination port: 80
          * protocol: tcp
  * ### WAN-to-LAN
    * default-action drop
    * default-log
    * zone: LAN from WAN
     * Rules:
      * #### rule 1: "Allow traffic back from WAN to LAN"
        * action accept:
          * state established
***
# [fw-mgmt](https://github.com/rune-seregina/sec350-sp26/blob/main/week4-firewall-config/fw-mgmt-config-02.txt)
* ## Basic info
  * ### Interfaces
    * eth0 - LAN - 10.0.16.150.3/24
    * eth1 - MGMT - 172.16.200.2/28
  * ### Gateway and DNS
    * Static Route: 0.0.0.0/0 next-hop 172.16.150.2
    * Name Server: 172.16.150.2
  * Users: vyos and rune
* ## Routing
  * ### DNS Forwarding
    * Listen Address: 172.16.200.2
    * Allow from: 172.16.200.0/28
  * ### RIP
    * Interface: eth0
    * Network: 72.16.200.0/28
* ## Firewall Rules
  * Zones:
    * LAN: member eth0
    * MGMT: member eth1
  * ### LAN-to-MGMT
    * default-action drop
    * default-log
    * zone: MGMT from LAN
     * Rules:
      * #### rule 1: "Allow traffic back from LAN to MGMT"
        * action accept:
          * state established
      * #### rule 10: "Allow 1514,1515/tcp from LAN to wazuh-rune"
        * action accept:
          * destination address: 172.16.200.10
          * destination port: 1514-1515
          * protocol: tcp
      * #### rule 20: "Allow 443/tcp from mgmt01-rune to wazuh-rune"
        * action accept:
          * destination address: 172.16.200.10
          * destination port: 443
          * protocol: tcp
          * source address: 172.16.150.10
      * #### rule 30: "Allow 22/tcp from mgmt01-rune to wazuh-rune"
        * action accept:
          * destination address: 172.16.200.10
          * destination port: 22
          * protocol: tcp
          * source address: 172.16.150.10
  * ### MGMT-to-LAN
    * default-action drop
    * default-log
    * zone: LAN from MGMT
     * Rules:
      * #### rule 1: "Allow traffic back from MGMT to LAN"
        * action accept:
          * state established
      * #### rule 10: "Allow MGMT to LAN all connections"
        * action accept:
          * destination address: 172.16.150.0/24
      * #### rule 20: "Allow all MGMT to DMZ connections"
        * action accept:
          * destination address: 172.16.50.0/29