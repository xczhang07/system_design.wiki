# Basic Concept
[Apache Kafka](https://notes.stephenholiday.com/Kafka.pdf) is an open-source distributed event streaming platform that can be used either as a [message queue](https://www.hellointerview.com/learn/system-design/in-a-hurry/key-technologies#queue) or as a [stream processing system](https://www.hellointerview.com/learn/system-design/in-a-hurry/key-technologies#streams--event-sourcing).

## Kafka features
* High performance
* Scalability
* Durability
* Partition Append-log feature benefits:
> * **Immutability**: Once written, messages in a partition cannot be altered or deleted. This immutability is crucial for Kafka’s performance and reliability. It simplifies replication, speeds up recovery processes, and avoids consistency issues common in systems where data can be changed.
> * **Efficiency**: By restricting operations to appending data at the end of the log, Kafka minimizes disk seek times, which are a major bottleneck in many storage systems.
> * **Scalability**: The simplicity of the append-only log mechanism facilitates horizontal scaling. More partitions can be added and distributed across a cluster of brokers to handle increasing loads, and each partition can be replicated across multiple brokers to enhance fault tolerance.
* Replication Model
> * Leader-follower replication model
> * Leader Replica Assignment: Each partition has a designated leader replica, which resides on a broker. This leader replica is responsible for handling all read and write requests for the partition.
> * Follower Replication: Alongside the leader replica, several follower replicas exist for each partition, residing on different brokers. These followers do not handle direct client requests; instead, they passively replicate the data from the leader replica. 
> * Synchronization and Consistency: Followers continuously sync with the leader replica to ensure they have the latest set of messages appended to the partition log.
* Consumer Pull-Based Model
> * it lets consumers control their consumption rate.
> * simplifies failure handling.
> * prevents overwhelming slow consumers.
> * enables efficient batching.
* Kafka message format
> * header
> * key
> * value
> * timestamp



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
**Step1**: When an event occurs, the producer formats a message, also referred to as a record, and sends it to a Kafka topic. A message consists of one required field, the value, and three optional fields: a key, a timestamp, and headers. The key is used to determine which partition the message is sent to, and the timestamp is used to order messages within a partition. Headers, like HTTP headers, are key-value pairs that can be used to store metadata about the message.

**note**:  the key is used to determine which partition the message is sent to. If you don't provide a key, Kafka will randomly assign the 
message to a partition. So when designing a large, distributed system like you're likely to be asked about in your interview, you'll want 
to use keys to ensure that messages are processed in order, and the choice of that key is important. 

**Step2**: When a message is published to a Kafka topic, Kafka first determines the appropriate partition for the message. This partition selection is critical because it influences the distribution of data across the cluster. This is a two-step process:
> * **Partition Determination**: Kafka uses a partitioning algorithm that hashes the message key to assign the message to a specific partition. If the message does not have a key, Kafka can either round-robin the message to partitions or follow another partitioning logic defined in the producer configuration. This ensures that messages with the same key always go to the same partition, preserving order at the partition level.
> * **Broker Assignment**: Once the partition is determined, Kafka then identifies which broker holds that particular partition. The mapping of partitions to specific brokers is managed by the Kafka cluster metadata, which is maintained by the Kafka controller (a role within the broker cluster). The producer uses this metadata to send the message directly to the broker that hosts the target partition.

# Kafka in Interview
When shall we use kafka in interview ? 
## Message Queue
> * You have processing that can be done asynchronously.  Youtube
> * You need to ensure that messages are processed in order. Ticket Master
> * You want to decouple the producer and consumer so that they can scale independently.

## Stream
> * You require continuous and immediate processing of incoming data, treating it as a real-time flow. Design Ads Click Aggregator
> * Messages need to be processed by multiple consumers simultaneously.  Facebook live comments

## Handle Hot Partition
> * Random partitioning with no key: if your case doesn't need the message in order.
> * Use a compound key: eg: for an ads aggregator: adsId + userId/geoId/...
> * Back pressure: slow down the producer rate.

## Fault Tolerance
> * Consumer: 1. offset management. 2. rebalancing.

## Retry
> * 1. DLQ for consumer to push the dead events. 2. Retry topic for retry config times.

## Retention Policy
> * 1. retention.ms: default 7 days.
> * 2. retention.bytes: default 1G.
No matter which one reached, the message will be purged.

# Install kafka
> * install JDK(java development kit), kafka is running on java virtual machine.**brew install openjdk@17** # Or openjdk@11, or openjdk (which installs the latest LTS)
> * install kafka: **brew install kafka** (this command will install kafka and zookeeper)
> * starting kafka with steps:
> > * start kafka: **brew services start kafka** 
> > > * ==> Successfully started `kafka` (label: homebrew.mxcl.kafka)
> > * list kafka instance info: **brew services info kafka**
> > > * kafka (homebrew.mxcl.kafka)
Running: ✔
Loaded: ✔
Schedulable: ✘
> > * create kafka topics: **/opt/homebrew/bin/kafka-topics --bootstrap-server localhost:9092 --create --topic my_first_topic --partitions 1 --replication-factor 1**
> > > * Created topic my_first_topic.
> > * list kafka topics info: **/opt/homebrew/bin/kafka-topics --bootstrap-server localhost:9092 --list**
> > > * my_first_topic

## Open a new terminal to start a kafka producer
> * **/opt/homebrew/bin/kafka-console-producer --bootstrap-server localhost:9092 --topic my_first_topic**
> Then you can type some msg as example:
> * >This is my first formal msg
> * >Hey hello
> * >here is the live msg again

## Open another terminal to start a kafka consumer
> * **/opt/homebrew/bin/kafka-console-consumer --bootstrap-server localhost:9092 --topic my_first_topic --from-beginning**
> Then you will receive all the msg you just typed in kafka producer
> * >This is my first formal msg
> * >Hey hello
> * >here is the live msg again

# Stop Kafka Service
* > **brew services stop kafka**
