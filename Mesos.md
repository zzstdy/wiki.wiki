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
# 查看log
 tail /home/zookeeper/data/zookeeper.out
```

### Mesos
```
#安装Mesosphere仓库
rpm -Uvh http://repos.mesosphere.com/el/7/noarch/RPMS/mesosphere-el-repo-7-1.noarch.rpm
#安装mesos master,slave和marathon
yum -y install mesos marathon
#临时禁用开机启动,配置好后再开启
systemctl disable mesos-master mesos-slave marathon
# mesos相关的配置文件在以下几个目录里
cd /etc/mesos
vi zk
zk://192.168.61.11:2181,192.168.61.12:2181,192.168.61.13:2181/mesos
cd /etc/mesos-master
echo "erich-cluster" > cluster #集群名称
echo 2 > quorum #设定原则是超过Mesos master节点数的一半,这里3个master节点，故设置为2。如果只启动一个master测试,可先设置为1
cat workdir #mesos的工作目录
echo "192.168.61.11" > ip  //设置master ip，分别在各个节点设置
echo "mesos1" > hostname   //设置master hostname
cd /etc/mesos-slave
cat workdir 
echo "192.168.61.11" > ip 
#启动master和slave
systemctl start mesos-master
systemctl start mesos-slave
#开机启动
systemctl enable mesos-master mesos-slave
# 日志在/var/log/mesos目录下
# 被选举为master的主机上可查看mesos的web界面 http://192.168.61.xx:5050/
# 运行第一个mesos任务，并可在web界面查看
MASTER=$(mesos-resolve `cat /etc/mesos/zk`)
mesos-execute --master=$MASTER --name="cluster-test" --command="sleep 60"
```

### 使用marathon运行docker容器

安装[[Docker]]

```
cd /etc/mesos-slave
echo 'docker,mesos' > containerizers
systemctl restart mesos-slave
docker pull nginx

systemctl enable marathon
systemctl start marathon
# marathon启 动的时候会读取/etc/mesos/zk配置文件，通过Zookeeper来找到Mesos Master
```
在marathon web页面http://192.168.61.11:8080/创建Application，json输入模式
```
{
  "id": "/srv/sms",
  "cmd": null,
  "cpus": 0.2,
  "mem": 32,
  "disk": 0,
  "instances": 1,
  "constraints": [
    [
      "hostname",
      "UNIQUE",
      ""
    ]
  ],
  "container": {
    "type": "DOCKER",
    "docker": {
      "image": "nginx",
      "network": "BRIDGE",
      "portMappings": [
        {
          "containerPort": 80,
          "hostPort": 0,
          "servicePort": 0,
          "protocol": "tcp"
        }
      ],
      "parameters": []
    },
    "volumes": []
  },
  "env": {},
  "labels": {},
  "healthChecks": [
    {
      "protocol": "HTTP",
      "path": "/",
      "portIndex": 0,
      "gracePeriodSeconds": 300,
      "intervalSeconds": 60,
      "timeoutSeconds": 20,
      "maxConsecutiveFailures": 3
    }
  ]
}
```
或者直接调用marathon的webapi
```
curl -X POST http://192.168.61.11:8080/v2/apps-d @nginx.json \
-H "Content-type: application/json"
```

## Mesos服务发现与负载均衡

Marathon-lb既是一个服务发现工具，也是负载均衡工具，它集成了haproxy，自动获取各个app的信息，为每一组app生成haproxy配置
Marathon-lb运行时绑定在各组app定义的服务端口（servicePort，如果app不定义servicePort，marathon会随机分配端口号）上，可以通过marathon-lb所在节点的相关服务端口访问各组app。
```
docker pull mesosphere/marathon-lb:v1.4.2
#docker命令启动
docker run -d --privileged -e PORTS=9090 --net=host mesosphere/marathon-lb:v1.4.2 sse -m http://192.168.61.11:8080 --group external
#marathon启动
{
  "id": "marathon-lb",
  "cmd": null,
  "cpus": 0.5,
  "mem": 256,
  "disk": 0,
  "instances": 1,
  "constraints": [
    [
      "hostname",
      "UNIQUE"
    ]
  ],
  "container": {
    "type": "DOCKER",
    "docker": {
      "image": "mesosphere/marathon-lb:v1.4.2",
      "privileged": true,
      "network": "HOST",
      "parameters": []
    },
    "volumes": []
  },
  "args": [
    "sse",
    "-m",
    "http://192.168.61.11:8080",
    "--group",
    "external",
"--group",
    "sms"
  ],
  "healthChecks": [
  ]
}

{
  "id": "/srv/sms",
  "cmd": null,
  "cpus": 0.2,
  "mem": 32,
  "disk": 0,
  "instances": 1,
  "constraints": [
    [
      "hostname",
      "UNIQUE",
      ""
    ]
  ],
  "container": {
    "type": "DOCKER",
    "docker": {
      "image": "nginx",
      "network": "BRIDGE",
      "portMappings": [
        {
          "containerPort": 80,
          "hostPort": 0,
          "servicePort": 17936,
          "protocol": "tcp"
        }
      ],
      "parameters": []
    },
    "volumes": []
  },
  "env": {},
  "labels": {
    "HAPROXY_GROUP": "sms"
  },
  "healthChecks": [
    {
      "protocol": "HTTP",
      "path": "/",
      "portIndex": 0,
      "gracePeriodSeconds": 300,
      "intervalSeconds": 60,
      "timeoutSeconds": 20,
      "maxConsecutiveFailures": 3
    }
  ]
}
```





