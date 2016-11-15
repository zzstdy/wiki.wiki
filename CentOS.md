## ntp

```
yum install -y ntp
systemctl enable ntpd
systemctl start ntpd
systemctl status ntpd
#可以使用ntpstat命令获取系统每次校正时间间隔
#ntp主配置文件位于/etc/ntp.conf
```