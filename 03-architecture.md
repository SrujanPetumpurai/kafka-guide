## Architecture

## Creating a topic
- Kafka stores events that belong to the same topic together. Like all transactions belong in one topic ,All geo locations updates from a mobile phone belong in one topic.
- You need to create topic in the terminal so that you can push/pull messages to it.
- Open another terminal and do this
```js
$ bin/kafka-topics.sh --create --topic quickstart-events --bootstrap-server localhost:9092
```
 > **Note:** You can keep --help after kafka cli tools without any arguments to get info about those tools
 > ex: kafka-topics.sh --help | kafka-console-producer.sh --help

- Use command `kafka-topics.sh` to get usage information
- When a event happens and kafka records it, it is called message or record.
- `clients` are the one that create applications to write and read events to/from kafka.
- Kafka runs as a cluster of servers that store topic partitions and handle read/write requests. These servers are called brokers.
Instead of storing a topic on a single broker, Kafka splits the topic into multiple partitions and distributes them across multiple brokers. This allows parallel processing, higher throughput, scalability, and fault tolerance(if one broker fails the others will pick up it's work), enabling multiple consumers to read events simultaneously.

## Partitions
- Topics are partitioned, meaning topics are spread over a number of parts and are stored in multiple brokers

## Replication
- To make your data fault tolerant and highly available, every topic can be replicated.
A commmon production practice is setting replicaiton factor as 3. This would make sure there are always 3 copies of your data.
- The original copy becomes the leader and the other 2 copies become the followers. The other copies would be place in different broker than the one the leader resides in and when and if the leader copy's brokers shuts down, the followers will take the place of the leader.



