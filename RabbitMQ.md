
* AMQP命令
 * queue.declare消费者和生产者都可以使用此命令来创建队列
 * basic.consumme命令完成订阅,讲channel置为接收模式
 * basic.get从队列中获得单条消息,而不是持续订阅
 * basic.act消费者对接收到的消息显式发送一个确认
 * basic.reject消费者拒绝消息
* exchange
 * 使用exchange.declare命令声明
 * 四种类型的exchange
    * direct 如果routing key匹配的话，消息就被投递到指定的队列
    * fanout 将接收到的消息广播到绑定的队列上
    * topic 可以使来自不同源头的消息能够到达同一个队列
    * headers 不常用
* vhost

 ```
 rabbitmqctl add_vhost testvh
 rabbitmqctl list_vhosts
 rabbitmqctl delete_vhost testvh
 ```
* 关键消息持久化,必须做到如下三点 --- 性能代价
  * delivery mode设置为2
  * 发送到持久化的exchange中
  * 到达持久化的queue

* docker
  
 ```Bash
  docker run -d --hostname my-rabbit --name rabbit -p 15672:15672 -p 5672:5672 -e RABBITMQ_ERLANG_COOKIE='secret' rabbitmq:3-management
  
 docker run -it --rm --link rabbit:my-rabbit -e RABBITMQ_ERLANG_COOKIE='secret' -e RABBIT MQ_NODENAME=rabbit@my-rabbit rabbitmq bash

 rabbitmqctl list_users
```
* hello

<script src="https://gist.github.com/zzstdy/41d65444d6eb2f32e3b8dab0c70e51a2.js"></script>