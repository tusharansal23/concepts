# APACHE KAFKA

## Introduction

It is a distributed **event streaming platform** developed by LinkedIn. 
It is used to handle large-scale real-time data streams efficiently and reliably.

- It follows the **pub-sub** model(publish-subscribe) where producers send messages to topics and consumers read them.
- It provides high scalability, fault-tolerance and fast data processing.
- It is ideal for real-time data streaming and event-driven applications.

## Components and Description

![Main Terminology & Components in detail](https://www.tutorialspoint.com/apache_kafka/images/fundamentals.jpg)

### Topics

A stream of messages belonging to a particular category is called a topic. Data is stored in topics.

Topics are split into partitions. For each topic, Kafka keeps a minimum of one partition. Each such partition contains messages in an immutable ordered sequence. A partition is implemented as a set of segment files of equal sizes.

### Partition

Topics may have many partitions, so it can handle an arbitrary amount of data.

### Partition offset

Each partitioned message has a unique sequence id called as **offset**.

### Replicas of partition

Replicas are nothing but "backups" of a partition. Replicas are never read or write data. They are used to prevent data loss.

### Brokers

It is an **individual Kafka Server** (a machine or container) that receives, stores and serves event data. Multiple brokers work together to form a **Kafka cluster**

### Producers

Producer is any client application or service that creates and send events to a kafka topic

### Consumers

Consumer is any application or service that reads and processes events from Kafka topics

### Leader

**Leader** is the node responsible for all reads and writes for the given partition. Every partition has one server acting as a leader.

### References

* [GeeksforGeeks](https://www.geeksforgeeks.org/apache-kafka/apache-kafka/)
* [tutorialspoint](https://www.tutorialspoint.com/apache_kafka/apache_kafka_fundamentals.htm)
