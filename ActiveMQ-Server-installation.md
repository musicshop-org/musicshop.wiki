Used the following docker image:\
https://hub.docker.com/r/webcenter/activemq/

Used Version: 5.14.3

Downloading docker image with:\
`docker pull webcenter/activemq`


Docker container setup:\
```
docker run --name='activemq' -d 
-e 'ACTIVEMQ_ADMIN_LOGIN=admin' -e 'ACTIVEMQ_ADMIN_PASSWORD=yourPassword' \
-v /data/activemq:/data \
-v /var/log/activemq:/var/log/activemq \
-p 8161:8161 \
-p 61616:61616 \
-p 61613:61613 \
webcenter/activemq
```

Code to publish a message:
```java
ConnectionFactory connectionFactory = new ActiveMQConnectionFactory("tcp://10.0.40.162:61616");
Connection connection = connectionFactory.createConnection();
Session session = connection.createSession(false,ActiveMQSession.INDIVIDUAL_ACKNOWLEDGE);
Topic topic = session.createTopic("topicName");
connection.start();

Message msg = session.createTextMessage("messageContent");
MessageProducer producer = session.createProducer(topic);
producer.send(msg,javax.jms.DeliveryMode.PERSISTENT, javax.jms.Message.DEFAULT_PRIORITY, Message.DEFAULT_TIME_TO_LIVE);
```

Message.DEFAULT_TIME_TO_LIVE = 0L -> Message will never expire\
javax.jms.DeliveryMode.PERSISTENT -> Message will be persisted even when the activemq server is shut down

ActiveMQ Web Console:\
http://10.0.40.162:8161/