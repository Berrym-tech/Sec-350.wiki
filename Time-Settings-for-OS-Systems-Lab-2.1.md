### Commands for RW01
* Date
* logger -t test whattimeisit
* sudo cat /var/log/syslog | grep whattimeisit
* sudo -i
* nano /etc/rsyslog.conf
* cat /var/log/syslog | grep whattimeisit
* logger -t test timelonweb01
### Commands for Web01
* logger -t test timelonweb01
* sudo -i
* cat /var/log/messages | grep timelonweb01
* systemctl restart rsyslog
* logger -t test time2onweb01
* cat /var/log/messages | grep time2onweb01
### Commands for Log01
* logger -t test timelonlog01
* sudo -i
* cat /var/log/messages | grep time1
* systemctl restart rsyslog
* logger -t test time2onlog01
* cat /var/log/messages | grep time2

