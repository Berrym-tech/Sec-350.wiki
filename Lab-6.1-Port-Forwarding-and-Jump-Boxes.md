
## Netplan configuration
* sudo vi /etc/netplan/00-installer-config.yaml
* Should look similar to below

*    network:
*      ethernet:
          ens160:
            addresses:
                - <ip adress of machine>
            gateway4: <ip address of dateway>
            nameservers:
               addresses: <[addresse(s) of nameserver(s)/dns>
       version 2
## Port Forwarding and firewall adjustments for vyos
### Port Forwarding on Fw01
*   set nat destination rule 10 description 'HTTP->WEB01'
*   set nat destination rule 10 destination port '80'
*   set nat destination rule 10 inbound-interface 'eth0'
*   set nat destination rule 10 protocol 'tcp'
*   set nat destination rule 10 translation address '172.16.50.3'
*   set nat destination rule 10 translation port '80'

Creation of a passwordless user on jump
Key-based ssh to the jump box
Agent installation on jump
