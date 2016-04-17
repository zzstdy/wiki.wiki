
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
publisher
```
package main

import (
	"github.com/streadway/amqp"
	"log"
)

func main() {
	// 连接到rabbit
	conn, err := amqp.Dial("amqp://guest:guest@192.168.99.100:5672")
	if err != nil {
		log.Fatal(err)
	}
	defer conn.Close()
	// 获取channel
	ch, err := conn.Channel()
	if err != nil {
		log.Fatal(err)
	}
	defer ch.Close()
	// 声明exchange
	err = ch.ExchangeDeclare("hello-exchange", "direct", true, false, false, false, nil)
	if err != nil {
		log.Fatal(err)
	}
	// 创建一个纯文本消息
	msg := amqp.Publishing{
		ContentType: "text/plain",
		Body:        []byte("Hello")}
	// 发布消息
	err = ch.Publish("hello-exchange",
		"hola", //routing key
		false, false, msg)
	if err != nil {
		log.Fatal(err)
	}
}

```
consumer
```
package main

import (
	"github.com/streadway/amqp"
	"log"
)

func main() {
	// 连接
	conn, err := amqp.Dial("amqp://guest:guest@192.168.99.100:5672")
	if err != nil {
		log.Fatal(err)
	}
	defer conn.Close()
	// 获取channel
	ch, err := conn.Channel()
	if err != nil {
		log.Fatal(err)
	}
	defer ch.Close()
	// 声明exchange
	err = ch.ExchangeDeclare("hello-exchange", "direct", true, false, false, false, nil)
	// 声明queue
	q, err := ch.QueueDeclare("hello-queue", false, false, false, false, nil)
	if err != nil {
		log.Fatal(err)
	}
	// 通过routing key "hola"将exchange和key绑定起来
	err = ch.QueueBind("hello-queue", "hola", "hello-exchange", false, nil)
	if err != nil {
		log.Fatal(err)
	}
	log.Println(q)

	msgs, err := ch.Consume("hello-queue", "", true, false, false, false, nil)
	if err != nil {
		log.Fatal(err)
	}
	sign := make(chan bool)
	go func() {
		for msg := range msgs {
			log.Printf("Received a message: %s", msg.Body)
		}
	}()
	log.Printf(" [*] Waiting for messages. To exit press CTRL+C")
	<-sign
}
```

