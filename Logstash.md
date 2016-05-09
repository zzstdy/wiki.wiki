## 安装

```
wget https://download.elastic.co/logstash/logstash/logstash-2.3.2.tar.gz
tar -zxvf logstash-2.3.2.tar.gz
mv logstash-2.3.2 /home/logstash
cd /home/logstash/
bin/logstash -e 'input { stdin {} } output { stdout {} }'
helloworld
2016-05-09T13:52:46.930Z cent7 helloworld
```
将输出格式改成JSON格式
```
 bin/logstash -e 'input { stdin {} } output { stdout { codec => json} }'
```
`bin/logstash --help`查看命令行参数
` bin/logstash-plugin  list | grep -P 'stdout|stdin'`查看logstash的插件。logstash的插件是通过Gem安装的。`bin/logstash-plugin  --help`。

[配置文档](https://www.elastic.co/guide/en/logstash/current/configuration.html)

