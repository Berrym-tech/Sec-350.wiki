### Commands for Firewall LAN-to-MGMT
set firewall group port-group DOMAIN-PORTS port 88
set firewall group port-group DOMAIN-PORTS port 135
set firewall group port-group DOMAIN-PORTS port 139
set firewall group port-group DOMAIN-PORTS port 389
set firewall group port-group DOMAIN-PORTS port 445
set firewall group port-group DOMAIN-PORTS port 53
set firewall group port-group DOMAIN-PORTS port 49152-65535
set firewall name LAN-to-MGMT rule 50 action accept
set firewall name LAN-to-MGMT rule 50 destination group port-group DOMAIN-PORTS
set firewall name LAN-to-MGMT rule 50 protocol tcp
set firewall name LAN-to-MGMT rule 55 action accept
set firewall name LAN-to-MGMT rule 55 destination group port-group DOMAIN-PORTS
set firewall name LAN-to-MGMT rule 55 protocol udp
set firewall name LAN-to-MGMT rule 60 action accept
set firewall name LAN-to-MGMT rule 60 destination port 3389
set firewall name LAN-to-MGMT rule 60 protocol tcp
### DNS Configuration
![image](https://user-images.githubusercontent.com/71224774/231628796-a9f22b7b-9e41-4f5a-a538-0eb69edb3f5c.png)

