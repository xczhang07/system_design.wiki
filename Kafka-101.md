# Basic Concept
[Apache Kafka](https://notes.stephenholiday.com/Kafka.pdf) is an open-source distributed event streaming platform that can be used either as a [message queue](https://www.hellointerview.com/learn/system-design/in-a-hurry/key-technologies#queue) or as a [stream processing system](https://www.hellointerview.com/learn/system-design/in-a-hurry/key-technologies#streams--event-sourcing).

## Kafka features
* High performance
* Scalability
* Durability

## Terminology
* **Producer**: A server or process puts the event into the queue.
* **Consumer**: A server or process reads the event from the queue and process.
* **Broker**: A Kafka cluster is made up of multiple brokers. These are just individual servers (they can be physical or virtual). Each broker is responsible for storing data and serving clients. The more brokers you have, the more data you can store and the more clients you can serve.
* **Partition**: Each broker has a number of partitions. Each partition is an ordered, immutable sequence of messages that is continually appended to. Partitions are the way Kafka scales as they allow for messages to be consumed in parallel.
* **Topic**: A topic is just a logical grouping of partitions. Topics are the way you publish and subscribe to data in Kafka. When you publish a message, you publish it to a topic, and when you consume a message, you consume it from a topic. Topics are always multi-producer; that is, a topic can have zero, one, or many producers that write data to it.

## Relationship
* Last up we have our producers and consumers. Producers are the ones who write data to topics, and consumers are the ones who read data from topics. 

## Note
* messages sent and received through Kafka require a user specified distribution strategy.

# How does kafka work?
