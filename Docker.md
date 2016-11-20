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

## 构建镜像

* 从小做起
 * 从最小化的基础镜像开始,如Alpine,标准出一个特定的镜像版本，并尽可能的将其用于所有容器
* 保持镜像小巧
 * 在一条命令中使用临时文件，并删除它们
   ```
     RUN tar -zxvf a.tar.gz \
     && ...   \
     && rm -f a.tar.gz
   ```
 * 在启动容器时通过环境变量配置让镜像可重用

## Docker Storage Driver

[Docker Storage Driver](https://docs.docker.com/engine/userguide/storagedriver/#)

* 每个容器分为两层
 * 初始层(init)，基于父镜像的基础镜像层。包含每个Docker容器都会出现的一些基本文件。
 * 容器文件系统层，初始层之上的镜像层。
* Storage Drivers
 * AUFS
 * [DeviceMapper](https://docs.docker.com/engine/userguide/storagedriver/device-mapper-driver/#)
 * BTRFS
 * OverlayFS
 * ZFS


## 容器监控工具
 * [cAdvisor](https://github.com/google/cadvisor)
 * [Prometheus](https://prometheus.io/)

## 编排与部署
 *  [docker compose](https://docs.docker.com/compose/install/)
