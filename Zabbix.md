# 从源码编译安装

```
groupadd zabbix
useradd -g zabbix zabbix
 cd zabbix-3.2.1/
./configure --enable-server --enable-agent --with-mysql --with-net-snmp --with-libcurl --with-libxml2 --with-openipmi --with-unixodbc --prefix=/home/zabbix/zabbix
make install
```

* 如果缺少xxx library

```
yum install mysql-devel 
yum install libxml2-devel 
yum install unixODBC-devel 
yum install net-snmp-devel 
yum install OpenIPMI-devel 
yum install curl-devel 
```

* 修改配置文件zabbix_server.conf中的数据库的IP,端口,用户名,密码等信息
* 运行`sbin/zabbix_server`

