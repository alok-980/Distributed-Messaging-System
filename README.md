# Build Your Own Kafka

A simple Kafka-like distributed messaging system written in Java. Brokers form a cluster coordinated through ZooKeeper, topics are split into partitions stored as append-only log segments, and each partition is replicated using a leader-follower model.

## Features

- Topics with multiple partitions
- Leader-follower replication
- Controller election and broker failure detection through ZooKeeper
- Binary wire protocol over TCP
- Producer and consumer client APIs

## Project Structure

```
build-your-own-kafka/
├── src/
│   ├── main/
│   │   └── java/
│   │       └── com/
│   │           └── simplekafka/
│   │               ├── broker/
│   │               │   ├── BrokerInfo.java
│   │               │   ├── Partition.java
│   │               │   ├── Protocol.java
│   │               │   ├── SimpleKafkaBroker.java
│   │               │   └── ZookeeperClient.java
│   │               └── client/
│   │                   ├── SimpleKafkaClient.java
│   │                   ├── SimpleKafkaConsumer.java
│   │                   └── SimpleKafkaProducer.java
│   └── test/
│       └── java/
└── pom.xml
```

| File | Purpose |
|------|---------|
| `BrokerInfo` | Id, host and port of a broker |
| `Protocol` | Binary request/response format used by brokers and clients |
| `ZookeeperClient` | Connection, nodes and watches for ZooKeeper |
| `Partition` | Log segments and index files on disk |
| `SimpleKafkaBroker` | Broker server: networking, controller, topics, replication |
| `SimpleKafkaClient` | Low-level client: metadata, send and fetch |
| `SimpleKafkaProducer` | High-level producer API |
| `SimpleKafkaConsumer` | High-level consumer API |

## Prerequisites

- Java 11 or higher
- Apache Maven
- Apache ZooKeeper

## Build

```bash
mvn clean package
```

The runnable jar is created at `target/build-your-own-kafka-1.0-SNAPSHOT.jar`.

## Run

**1. Start ZooKeeper** on port `2181`.

**2. Start three brokers**, each in its own terminal. Arguments: `<brokerId> <host> <port> [zkPort]`

```bash
java -cp target/build-your-own-kafka-1.0-SNAPSHOT.jar com.simplekafka.broker.SimpleKafkaBroker 1 localhost 9091 2181
java -cp target/build-your-own-kafka-1.0-SNAPSHOT.jar com.simplekafka.broker.SimpleKafkaBroker 2 localhost 9092 2181
java -cp target/build-your-own-kafka-1.0-SNAPSHOT.jar com.simplekafka.broker.SimpleKafkaBroker 3 localhost 9093 2181
```

**3. Produce messages.** Arguments: `<broker> <port> <topic>`

```bash
java -cp target/build-your-own-kafka-1.0-SNAPSHOT.jar com.simplekafka.client.SimpleKafkaProducer localhost 9091 test-topic
```

The producer creates the topic if it does not exist (3 partitions, replication factor 2) and sends 10 messages to random partitions.

**4. Consume messages.** Arguments: `<broker> <port> <topic> <partition>`

```bash
java -cp target/build-your-own-kafka-1.0-SNAPSHOT.jar com.simplekafka.client.SimpleKafkaConsumer localhost 9091 test-topic 0
```

A consumer reads one partition. Run it for partitions `0`, `1` and `2` to see all messages.

## Data Directory

Each broker stores its data under `data/`:

```
data/
└── <brokerId>/
    └── <topic>/
        └── <partitionId>/
            ├── 00000000000000000000.log
            └── 00000000000000000000.index
```