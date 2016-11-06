## 安装

### 安装环境

CentOS7
* mesos1 192.168.61.11, zk1 
* mesos2 192.168.61.12, zk2
* mesos3 192.168.61.13, zk3

### ZooKeeper

```
useradd zookeeper
su zookeeper
cd /home/zookeeper
mkdir data
cd /home/zookeeper/zookeeper-3.4.9/conf
cp zoo-sample.cfg zoo.cfg

#zoo.cfg
tickTime=2000
initLimit=10
syncLimit=5
dataDir=/home/zookeeper/data
clientPort=2181
dataLogDir=/home/zookeeper/data
server.1=192.168.61.11:2182:2183
server.2=192.168.61.12:2182:2183
server.3=192.168.61.13:2182:2183

cd /home/zookeeper/data/
echo 1 > myid  #mesos1
echo 2 > myid  #mesos2
echo 3 > myid  #mesos3

cd /etc/systemd/system
touch zookeeper.service

#zookeeper.service
[Unit]
Description=Zookeeper
Before=
After=network.target

[Service]
Type=forking
User=zookeeper
Environment=ZOO_LOG_DIR=/home/zookeeper/data JAVA_HOME=/usr/local/jdk
ExecStart=/home/zookeeper/zookeeper-3.4.9/bin/zkServer.sh start
ExecStop=/home/zookeeper/zookeeper-3.4.9/bin/zkServer.sh stop
ExecReload=/home/zookeeper/zookeeper-3.4.9/bin/zkServer.sh restart
Restart=on-abort

[Install]
WantedBy=multi-user.target

systemctl enable zookeeper
systemctl start zookeeper
systemctl status -l zookeeper
# 查看各节点zk的状态
 /home/zookeeper/zookeeper-3.4.9/bin/zkServer.sh status
```

