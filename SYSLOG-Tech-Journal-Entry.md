## Commands

### On LOG01

* sudo su
* firewall-cmd --list-all
* cd /etc/
* ls
* nano rsyslog.conf (Uncomment the UDP and TCP syslogs then save)
* exit 
* netstat -tupan : grep 514

### On WEB01

* nano /etc/rsyslog.d/sec350.conf
* user.notice @172.16.50.5
* :wq (Writes and quits the new file)

### On LOG01

* tail -f the /var/log/messages
* sudo su
* systemctl restart rsyslog
* logger -t test TESTFROMWEB01TOLOG01

This helps to test the connectivity between the 2 servers and it helps us see if they can send messages between each other which they can.


