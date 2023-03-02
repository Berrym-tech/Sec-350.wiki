## RW01 --> Traveler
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
## FW01 --> Edge01
### Config Commands

## Web01 --> Nginx

## DHCP Server on LAN

