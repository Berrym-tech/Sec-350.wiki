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
## Web01 --> Nginx

## DHCP Server on LAN

