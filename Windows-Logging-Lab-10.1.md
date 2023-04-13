### Firewall Changes
* set firewall group port-group DOMAIN-PORTS port 88
* set firewall group port-group DOMAIN-PORTS port 135
* set firewall group port-group DOMAIN-PORTS port 139
* set firewall group port-group DOMAIN-PORTS port 389
* set firewall group port-group DOMAIN-PORTS port 445
* set firewall group port-group DOMAIN-PORTS port 53
* set firewall group port-group DOMAIN-PORTS port 49152-65535
* set firewall name rule 50 action accept
* set firewall name rule 50 destination group port-group DOMAIN-PORTS
* set firewall name rule 50 protocol tcp
* set firewall name rule 55 action accept
* set firewall name rule 55 destination group port-group DOMAIN-PORTS
* set firewall name rule 55 protocol udp
* set firewall name rule 60 action accept
* set firewall name rule 60 destination port 3389
* set firewall name rule 60 protocol tcp
### DHCP Server Changes