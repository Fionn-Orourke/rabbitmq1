# CICD2 - RabbitMQ Labs

## Lab 7 - RabbitMQ Fundamentals

### Questions

1. A producer sends messages, a queue stores messages until they are processed, and a consumer receives and processes messages.

2. When the worker was stopped, the Ready count increased because RabbitMQ stored incoming messages until a consumer became available.

3. While processing, the Consumers count increased and the Unacknowledged count showed messages delivered but not yet acknowledged.

4. HTTP 202 Accepted means the order was accepted for processing. It does not guarantee that the order was successfully processed.

5. Await allows the asynchronous function to wait for RabbitMQ without blocking the event loop from handling other work.

6. Changing prefetch_count to 2 allowed RabbitMQ to deliver up to two unacknowledged messages. The worker still processed orders one at a time.

7. With two consumers, the Consumers count was 2 and Unacknowledged could reach 2, with each worker holding one message.

8. When a worker stopped before acknowledging a message, RabbitMQ could requeue it and deliver it to another worker. This can cause duplicate delivery.

9. An event loop manages asynchronous tasks. When a function awaits network activity, the loop can run other tasks until the operation finishes.

### Additional Task

Added a delivery_method field to orders. The worker displays whether an order is for delivery or collection.

