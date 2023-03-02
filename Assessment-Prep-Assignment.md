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
### Config Commands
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
# Web01 --> Nginx
### Change the config
* Set the Network adapter to the DMZ network
### Config Commands

# DHCP Server on LAN

