# Background Jobs & Messaging

Background Jobs are tasks that run outside the main request-response cycle. They allow the application to respond to users without waiting for time-consuming operations to finish.

Example: After a user registers:
1. The application saves the user's information.
2. It returns a successful response.
3. Email verification and welcome messages are handled in the background.

This improves API responsiveness and prevents users from waiting for non-essential operations.

## Job Queues

A Job Queue stores tasks so they can be processed later by another part of the application.

Key terms:
- **Job:** A specific task to be performed.
- **Queue:** A structure that holds pending jobs.
- **Worker:** A process that retrieves and executes jobs.
- **Producer:** The component that creates and adds jobs to the queue.
- **Consumer:** The component that retrieves jobs from the queue.

## Message Brokers

A Message Broker is an intermediary that receives messages from producers and delivers them to consumers.

Example: After an order is placed, several services may need to react:
- The inventory service updates stock.
- The shipping service receives the order.
- The notification service sends a confirmation.

A message broker allows these services to communicate without requiring direct connections between every service.

### RabbitMQ

RabbitMQ is a message broker that receives, routes, and delivers messages to consumers.

- **Acknowledgment (ACK):** The consumer confirms that a message has been processed successfully.
- If processing fails, the message may be delivered again, depending on the broker configuration.

RabbitMQ is commonly used for task queues and message routing.

### Apache Kafka

Apache Kafka is a distributed event-streaming platform designed to publish, store, and process large streams of events.

Key terms:
- **Topic:** A named category of messages, such as `orders`.
- **Partition:** A topic subdivision that enables parallel processing.
- **Offset:** The position of a message within a partition.
- **Consumer Group:** A group of consumers that share the work of reading a topic's partitions.

Kafka is commonly used in Event-Driven Architectures.

### Event-Driven Architecture

An architecture in which components communicate by publishing and reacting to events.

Example: When an order is created, the order service publishes an `OrderCreated` event. Other services can independently react to that event.

### RabbitMQ vs. Kafka

| RabbitMQ | Kafka |
|---|---|
| Message broker. | Distributed event-streaming platform. |
| Focuses on message delivery and routing. | Focuses on storing and streaming events. |
| Commonly used for job queues and task distribution. | Commonly used for event streaming and event-driven systems. |
| Messages are typically acknowledged and then removed, depending on queue configuration. | Events are retained according to topic retention settings and can be read again. |

## Scheduled Tasks

A Scheduled Task is a task configured to run at a specific time or at regular intervals.

### Cron Jobs

Cron Jobs are scheduled tasks commonly used on Unix-like systems.

Examples:
- Generate a daily report at midnight.
- Update selected data every hour.
- Send reminder emails every day.
