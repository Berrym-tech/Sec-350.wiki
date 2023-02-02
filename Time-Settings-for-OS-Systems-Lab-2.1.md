### Commands for RW01 (Ubuntu Linux)
* Date
* logger -t test whattimeisit
* sudo cat /var/log/syslog | grep whattimeisit
* sudo -i
* nano /etc/rsyslog.conf
* cat /var/log/syslog | grep whattimeisit
* logger -t test timelonweb01

For the time settings for an Ubuntu system, I ran a test using the logger command and then I cat(ed) the file to see the timestamp. After this was done I went into the config file and commented out a line or two that were impeding on the timestamp that shows the date and time.

### Commands for Web01 (CentOS)
* logger -t test timelonweb01
* sudo -i
* cat /var/log/messages | grep timelonweb01
* systemctl restart rsyslog
* logger -t test time2onweb01
* cat /var/log/messages | grep time2onweb01
### Commands for Log01 (CentOS)
* logger -t test timelonlog01
* sudo -i
* cat /var/log/messages | grep time1
* systemctl restart rsyslog
* logger -t test time2onlog01
* cat /var/log/messages | grep time2

For the CentOS systems I did virtually the same thing with the commands and everything turned out the same.

