
## Netplan configuration
* sudo vi /etc/netplan/00-installer-config.yaml
* Should look similar to below

*    network:
*       ethernet:
*          ens160:
            addresses:
                - <ip adress of machine>
            gateway4: <ip address of dateway>
            nameservers:
               addresses: <[addresse(s) of nameserver(s)/dns>
       version 2
## Port Forwarding and firewall adjustments for vyos
### Port Forwarding
Creation of a passwordless user on jump
Key-based ssh to the jump box
Agent installation on jump
