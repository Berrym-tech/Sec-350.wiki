We first started this lab off by downloading and installing chrome remote desktop on our newly set up Mgmt01 server so we could remote into it without having to run through the vm.
### Commands for Log01
* sudo -i
* nano /etc/rsyslog.conf
(Comment out the module and input lines for TCP and UDP)
* yum -y install wget
* nano /etc/rsyslog.conf
* cd /etc/rsyslog.d/
* wget https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf
* cat 03-sec350.conf
* systemctl restart rsyslog
* logger -t SEC350 Testing web01->log01 custom rsyslog configuration
* ls -lR --color /var/log/remote-syslog/
* cat /var/log/remote-syslog/web01-Maxwell/2023.02.01.SEC350.log
### Commands for Web01
* sudo -i
* nano /etc/rsyslog.d/sec350.conf
Write in that file authpriv*@172,16.50.5
### Commands for rw01
*ssh maxwell@172.16.50.3
* Fail a few login passwords
* login for real on the 3rd try
### Commands for mgmt01
* ssh maxwell@172.16.50.5
* sudo su
* cd /var/log/remote-syslog/web01-maxwell/
* ls
* cat 2023.02.2.Login.log
### Commands for fw01
* set system syslog host 172.16.50.5 facility authpriv level info
* commit
* save
### Commands for mgmt01
*ssh maxwell@172.16.150.2
Fail the login multiple time



