## 从源码编译安装
[参考](https://www.zabbix.com/documentation/3.2/manual/installation/install)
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

## 基于容器安装

[参考](https://www.zabbix.com/documentation/3.2/manual/installation/containers)

### 安装web interface

```
docker pull zabbix/zabbix-web-nginx-mysql
```

```
docker run --name zabbix-webui -p 13307:80 -e DB_SERVER_HOST="192.168.61.100" -e DB_SERVER_PORT=13306 -e MYSQL_USER="zabbix" -e MYSQL_PASSWORD="zabbix" -e ZBX_SERVER_HOST="192.168.61.100" -e TZ="Asia/Shanghai" -d zabbix/zabbix-web-nginx-mysql
```

* 默认用户密码admin zabbix
