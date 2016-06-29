## 安装
[CentOS上安装](https://docs.docker.com/engine/installation/linux/centos/)
启动docker daemon
```
systemctl  start docker.service
systemctl enable docker.service #设置开机启动
```

## docker命令
* run `docker help run` 关键参数 -d -m(如10m 1g) -v --restart(no, on-failure, always)
* docker images 和 ps中的 filter参数 在[docker command reference](https://docs.docker.com/engine/reference/commandline/images/)可以查看具体内容

* 清理untagged镜像(none镜像) `docker rmi $(docker images -f "dangling=true" -q)`

* 监控相关命令 images, inspect, ps, top, port

## 容器监控工具
 * [cAdvisor](https://github.com/google/cadvisor)
 * [Prometheus](https://prometheus.io/)

## 编排与部署
 *  [docker compose](https://docs.docker.com/compose/install/)
