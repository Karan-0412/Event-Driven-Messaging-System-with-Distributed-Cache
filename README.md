A pub-sub Message queue system is designed to facilitate asynchronous communication between publishers and subscriber through topic

The system needs to support :
    Multiple topic 
    Efficient Message Publishing
    Reliable Message Delivery to subscribers
    Parallel Subscriber Execution
    High throughput and low latency

A topic is a category or feed name to which messages are published.

Publishers send messages to specific topics, and subscribers consume messages from this topics they're interested in.
Topics act as logical channels that separate difference streams of data.

Each topic is split into partitiions, which are the fundamental unit of parallelism in Kafka :
->Partitions allow horizontal scaling for message processing.
->Each partitions is an ordered immutable sequence of messages.
->Message within a partition are assigned a sequential ID called an offset
->Partitions are distributed across brokers in a kafka cluster.(to  handle fault tolerance and can give higher availability)

// Producer can only produce at the end
// whereas consumer can access from any where
// we can also reset the consumer offset to consume from start

A offset is a unique identifier for each message within a partition :
->It's a sequential integer assigned when a message is published to a partition
->Consumers track their position in each partition using offsets
-> This allows consumers to resume from where they left off after a failue


Consumer Lag : Consumer lag is the difference between the producer offset and the consumer offset, indicating how many messages the consumer is behind.

//Very Important : 
Parallel Consumption : Subscribers(consumers) should be designed to run in parallel, improving throughput and scalability.

//Operations : 
Publishers create and send messages to specific topics
The system stores messages manage their distribution
Subscribers recieve messages from topics they've subscribed to
The system handles concurrent message processing by multiple subscribers.

// Features :
Topic based message routing
Parallel processing of messages by subscribers
Message persistence for reliability
Support for multiple publishers and subscribers.

// Pub-Sub Message Queue system :
Message : Class representing the message payload
Topic : Entity that categorizes messages and maintains a list of messages 
IPublisher : Interface for publishing messages to topics.
ISubscriber : Interface for receiving and processing messages from subscribed topics.
TopicSubscriber : associate a subscriber with a topic and tracks message consumption offset.
TopicPublisher : associate a publisher with a topic(that this publisher will produce to these topics) 
KafkaController : Central component that manages topics, publishers, subscribers and message delivery.

// Challanges :
Concurrency Control : Managing concurrent access to topics and messages
Message Delivery : Ensuring all subscribers receive messages reliably and concurrently
Offset Management : Tracking which messages each subscriber has processed.
Parallelism : Supporting parallel message processing by subscribers
State Management : maintaining topic state and subscriber positions in  message streams





"# Event-Driven-Messaging-System-with-Distributed-Cache" 
