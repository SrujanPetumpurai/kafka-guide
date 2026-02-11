# Installation
- Kafka runs on a java 17+ environment,so the easiest way to use kafka is through docker

## Using a JVM Based Apache kafka Docker Image

```js
$ docker pull apache/kafka:4.1.1 //To pull the image
$ docker run -d --name kafka \
  -p 9092:9092 \
  -e KAFKA_LISTENERS=PLAINTEXT://0.0.0.0:9092 \
  -e KAFKA_ADVERTISED_LISTENERS=PLAINTEXT://localhost:9092 \
  apache/kafka:4.1.1
```

