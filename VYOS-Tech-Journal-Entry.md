
## Commands
* show interfaces (Shows all ethernet and loopback interfaces that are configured)

### The next 3 are only for if you need to delete an interface from the list above.

* delete interfaces ethernet eth0 address dhcp
* commit
* Save

### Moving on to all the configurations

* Configure (Get into configuration mode)
* set interfaces ethernet eth0 description SEC350-Wan
* set interfaces ethernet eth1 description Maxwell-Lan
* set interfaces ethernet eth2 description Maxwell-DMZ
* commit
* save
* exit
* show interfaces
* Config
* set interfaces ethernet eth0 address 10.0.17.121/24
* set interfaces ethernet eth1 address 172.16.50.2/24
* set interfaces ethernet eth2 address 172.16.150.2/24
* show interfaces
* Set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
* Set system name-server 10.0.17.2
* Commit
* Save
* exit

For VYOS we had to set everything up so that we have the correct IP's, Hostnames and correct pathways so that everything will be able to connect together smoothly.

