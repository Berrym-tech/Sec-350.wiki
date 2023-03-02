# RW01 --> Traveler
### Change the config
* Set the Network adapter to the WAN network
* Login using the champuser login
### Config Commands
* Passwd (Change the users password)
* sudo su
* adduser Maxwell
* passwd Maxwell
* usermod -aG sudo maxwell
* hostnamctl set-hostname Traveler-Maxwell
* nmtui
* Address: 10.0.17.21/24
* Gateway: 10.0.17.2
* DNS: 10.0.17.2
* ip a
# FW01 --> Edge01
### Change the config
* Set the Network adapter to all the networks (Wan on Adapter 1, LAN on adapter 3 and DMZ on adapter 2)
### Config Commands for NAT and Startup
* configure
* set system host-name Edge01-Maxwell
* commit save
* set interfaces ethernet eth0 description SEC350-Wan
* set interfaces ethernet eth1 description Maxwell-Lan
* set interfaces ethernet eth2 description Maxwell-DMZ
* set interfaces ethernet eth0 address 10.0.17.121/24
* set interfaces ethernet eth1 address 172.16.50.2/24
* set interfaces ethernet eth2 address 172.16.150.2/24
* set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
* set system name-server 10.0.17.2
* commit save
* exit
* show interfaces
Test by pinging google
* ping -c1 google.com
* set nat source rule 10 description 'NAT FROM DMZ to WAN'
* set nat source rule 10 outbound-interface 'eth0'
* set nat source rule 10 source address '172.16.50.0/29'
* set nat source rule 10 translation address 'masquerade'
* set nat source rule 20 description 'NAT FROM LAN to WAN'
* set nat source rule 20 outbound-interface 'eth0'
* set nat source rule 20 source address '172.16.150.0/24'
* set nat source rule 20 translation address 'masquerade'
* set nat source rule 30 description 'NAT FROM MGMT to WAN'
* set nat source rule 30 outbound-interface 'eth0'
* set nat source rule 30 source address '172.16.200.0/28'
* set nat source rule 30 translation address 'masquerade'
* set protocols rip interface eth2
* set protocols rip network '172.16.50.0/29'
* set service dns forwarding allow-from '172.16.50.0/29'
* set service dns forwarding allow-from '172.16.150.0/24'
* set service dns forwarding allow-from '172.16.200.0/28'
* set service dns forwarding listen-address '172.16.50.2'
* set service dns forwarding listen-address '172.16.150.2'
* set service dns forwarding listen-address '172.16.150.10'
* set service dns forwarding listen-address '172.16.200.2'
* set service dns forwarding system
* set service ssh listen-address '0.0.0.0'
### Zone Policy Commands
* set zone-policy zone WAN interface eth0
* set zone-policy zone DMZ interface eth1
* set zone-policy zone LAN interface eth2
* set zone-policy zone DMZ from LAN firewall name LAN-to-DMZ
* set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ
* set zone-policy zone LAN from DMZ firewall name DMZ-to-LAN
* set zone-policy zone LAN from WAN firewall name WAN-to-LAN
* set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN
* set zone-policy zone WAN from LAN firewall name LAN-to-WAN
### DMZ-to-LAN rules
* set firewall name DMZ-to-LAN default-action drop
* set firewall name DMZ-to-LAN enable-default-log
* set firewall name DMZ-to-LAN rule 1 action accept
* set firewall name DMZ-to-LAN rule 1 state established enable
* set firewall name DMZ-to-LAN rule 10 action accept
* set firewall name DMZ-to-LAN rule 10 description 'wazuh agent communications with wazuh server'
* set firewall name DMZ-to-LAN rule 10 destination address 172.16.200.10
* set firewall name DMZ-to-LAN rule 10 destination port 1514,1515
* set firewall name DMZ-to-LAN rule 10 protocol TCP
### DMZ-to-WAN rules
* set firewall name DMZ-to-WAN default-action drop
* set firewall name DMZ-to-WAN enable-default-log
* set firewall name DMZ-to-WAN rule 1 action accept
* set firewall name DMZ-to-WAN rule 1 state established enable
### LAN-to-DMZ rules
* set firewall name LAN-to-DMZ default-action drop
* set firewall name LAN-to-DMZ enable-default-log
* set firewall name LAN-to-DMZ rule 1 action accept
* set firewall name LAN-to-DMZ rule 1 state established enable
* set firewall name LAN-to-DMZ rule 10 action accept
* set firewall name LAN-to-DMZ rule 10 description 'Allow LAN http access to web01'
* set firewall name LAN-to-DMZ rule 10 destination address 172.16.50.3
* set firewall name LAN-to-DMZ rule 10 destination port 80
* set firewall name LAN-to-DMZ rule 10 protocol TCP
* set firewall name LAN-to-DMZ rule 20 action accept
* set firewall name LAN-to-DMZ rule 20 description 'Allow mgmt01 to ssh into DMZ systems'
* set firewall name LAN-to-DMZ rule 20 destination port 22
* set firewall name LAN-to-DMZ rule 20 protocol TCP
* set firewall name LAN-to-DMZ rule 20 source address 172.16.150.10
* set firewall name LAN-to-WAN default-action drop
* set firewall name LAN-to-WAN enable-default-log
* set firewall name LAN-to-WAN rule 1 action accept
### WAN-to-DMZ rules
* set firewall name WAN-to-DMZ default-action drop
* set firewall name WAN-to-DMZ enable-default-log
* set firewall name WAN-to-DMZ rule 10 action accept
* set firewall name WAN-to-DMZ rule 10 description 'Allow http from WAN to DMZ'
* set firewall name WAN-to-DMZ rule 10 destination address 172.16.50.3
* set firewall name WAN-to-DMZ rule 10 destination port 80
* set firewall name WAN-to-DMZ rule 10 protocol TCP
### WAN-to-LAN rules
* set firewall name WAN-to-LAN default-action drop
* set firewall name WAN-to-LAN enable-default-log
* set firewall name WAN-to-LAN rule 1 action accept
* set firewall name WAN-to-LAN rule 1 state established enable
## Commands for Fw-Mgmt-Maxwell
* set interfaces ethernet eth0 address 172.16.150.3/24
* set interfaces ethernet eth0 description LAN
* set interfaces ethernet eth1 address 172.16.200.2/28
* set interfaces ethernet eth1 description MGMT
* set system host-name fw-mgmt-Maxwell
* set system name-server 172.16.150.2
* set protocols rip interface eth0
* set protocols rip network 172.16.200.0/28
* set protocols static route 0.0.0.0/0 next-hop 172.16.150.2
* set service dns forwarding allow-from '172.16.200.0/28'
* set service dns forwarding listen-address 172.16.200.2
* set service dns forwarding system
* set service ssh listen-address 0.0.0.0
### Zone-policy rules
* set zone-policy zone LAN from MGMT firewall name MGMT-to-LAN
* set zone-policy zone LAN interface eth0
* set zone-policy zone MGMT from LAN firewall name LAN-to-MGMT
* set zone-policy zone MGMT interface eth1
### LAN-to-MGMT rules
* set firewall name LAN-to-MGMT default-action drop
* set firewall name LAN-to-MGMT enable-default-log
* set firewall name LAN-to-MGMT rule 1 action accept
* set firewall name LAN-to-MGMT rule 1 state established enable
* set firewall name LAN-to-MGMT rule 10 action accept
* set firewall name LAN-to-MGMT rule 10 destination address 172.16.200.10
* set firewall name LAN-to-MGMT rule 10 destination port 1514,1515
* set firewall name LAN-to-MGMT rule 10 protocol TCP
* set firewall name LAN-to-MGMT rule 20 action accept
* set firewall name LAN-to-MGMT rule 20 description 'MGMT01 tls to wazuh'
* set firewall name LAN-to-MGMT rule 20 destination address 172.16.200.10
* set firewall name LAN-to-MGMT rule 20 destination port 443
* set firewall name LAN-to-MGMT rule 20 protocol TCP
* set firewall name LAN-to-MGMT rule 30 action accept
* set firewall name LAN-to-MGMT rule 30 description 'MGMT01 ssh to wazuh'
* set firewall name LAN-to-MGMT rule 30 destination address 172.16.200.10
* set firewall name LAN-to-MGMT rule 30 destination port 22
* set firewall name LAN-to-MGMT rule 30 protocol TCP
### MGMT-to-LAN rules
* set firewall name MGMT-to-LAN default-action drop
* set firewall name MGMT-to-LAN description 'MGMT access to LAN'
* set firewall name MGMT-to-LAN enable-default-log
* set firewall name MGMT-to-LAN rule 1 action accept
* set firewall name MGMT-to-LAN rule 1 state established enable
* set firewall name MGMT-to-LAN rule 10 action accept
* set firewall name MGMT-to-LAN rule 10 description MGMT access to DMZ
* set firewall name MGMT-to-LAN rule 10 destination address 172.16.50.0/29
* set firewall name MGMT-to-LAN rule 20 action accept
* set firewall name MGMT-to-LAN rule 20 description MGMT access to LAN
* set firewall name MGMT-to-LAN rule 20 destination address 172.16.150.0/24

# Web01 --> Nginx
### Change the config
* Set the Network adapter to the DMZ network
### Config Commands

# DHCP Server on LAN

