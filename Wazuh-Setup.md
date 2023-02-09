### Commands
* ping -c1 google.com
### Firewall Commands on fw01
* set protocols rip interface eth2
* set protocols rip network 172.16.50.0/29
### Firewall Commands on fw-mgmt
* set protocols rip interface eth0
* set protocols rip network '172.16.200.0/28'
* set nat source rule 30 description "NAT FROM MGMT to WAN"
* set nat source rule 30 outbound-interface eth0
set nat source rule 30 source address 172.16.200.0/28
* set nat source rule 30 translation address masquerade
* commit
* save
* show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack"
### IP Config Commands on Wazuh
* nano /etc/netplan/00-installer-config.yaml
Should look similar to
* ![image](https://user-images.githubusercontent.com/71224774/217688697-b64e6c9c-88ee-4888-8647-ba5ffe650037.png)
### Commands to run on Wazuh
* curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
On MGMT you can now browse to the Wazuh site using the Wazuh IP address and login info shown below.
### Login
User: admin
Password: 1A7cR3Bj7bWc,esX7K8zz4u2D*Yka03b
