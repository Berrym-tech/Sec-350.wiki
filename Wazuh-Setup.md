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

### After login
After you login you can create new groups and new agents that you can assign to those groups as shown below.
![image](https://user-images.githubusercontent.com/71224774/217690289-a66a90fe-ecd9-4df0-bf14-dcfce72124b9.png)
![image](https://user-images.githubusercontent.com/71224774/217690495-6cd3907f-fe42-4b14-92b2-147f33a8c687.png)
![image](https://user-images.githubusercontent.com/71224774/217690557-ade79731-c2d1-42ac-ba62-6d000e88a8a1.png)
After completing this, you can connect those agents to a server through the enable, start and status systemctl commands.
### Logging
Finally you can now get logs from your server and you can see security alerts and do alert monitoring.

