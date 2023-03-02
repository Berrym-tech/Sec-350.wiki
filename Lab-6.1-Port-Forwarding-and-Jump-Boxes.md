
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
* set nat destination rule 10 description 'HTTP->WEB01'
* set nat destination rule 10 destination port '80'
* set nat destination rule 10 inbound-interface 'eth0'
* set nat destination rule 10 protocol 'tcp'
* set nat destination rule 10 translation address '172.16.50.3'
* set nat destination rule 10 translation port '80'
* set nat destination rule 20 destination port 22
* set nat destination rule 20 inbound-interface eth0
* set nat destination rule 20 protocol tcp
* set nat destination rule 20 translation address 172.16.50.4
* set nat destination rule 20 translation port 22
* set nat destination rule 20 description WAN->JUMP
* commit save
### Firewall Adjustments
* set service ssh listen-address 172.16.150.2
* del service ssh listen-address 0.0.0.0
* show service
* commit save
## Creation of a passwordless user on jump
Do the initial setup for the jump box: Set IP, Hostname, change the adapter to the DMZ network and whatever else must be done so that your VM is properly set up.
* sudo su
* vi /etc/netplan/00-installer-config.yaml
* vi /etc/hostname
* netplan try
* passwd champuser (Change champusers password)
* adduser maxwell
* usermod -aG sudo maxwell
* reboot
* Login and get into root
* useradd -mk /etc/skel -s /bin/bash -d /home/maxwell-jump maxwell-jump
* cd /home/maxwell-jump
* mkdir .ssh
## Key-based ssh to the jump box

## Agent installation on jump
