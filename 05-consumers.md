# Consumers
- Consumers are those that subscribe(read and process) to a particular topic.  
- Use the following command to read from a specific topic
```js
$ bin/kafka-console-consumer.sh --topic quickstart-events --from-beginning --bootstrap-server localhost:9092
This is my first event
This is my second event
```