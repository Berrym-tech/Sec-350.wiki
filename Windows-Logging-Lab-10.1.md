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
![image](https://user-images.githubusercontent.com/71224774/231779546-47f4f0e5-ef9e-47ef-9af0-ed799a9c9773.png)
Changed the Option domain-name-servers to 172.16.200.11 which is our domain controllers IP.
### Setting up Wazuh
To set up wazuh I had to create a rule 999 to allow an internet connection to our MGMT2 box so the installer would install. After it had grabbed the package I deleted the rule 999 and got everything set up perfectly. I did however decide to type the command in instead of scping it to the MGMT02 box.

