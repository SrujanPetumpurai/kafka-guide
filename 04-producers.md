# Producer
- Producers are those client application that publish(write) events to kafka
- Use the following command to write events to the topic quickstart-events
```js
$ bin/kafka-console-producer.sh --topic quickstart-events --bootstrap-server localhost:9092
>This is my first event
>This is my second event
```