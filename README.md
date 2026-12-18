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


## Lab 8 - Fanout and Topic Routing

### Questions

1. Two consumers sharing one queue compete for messages, so each message is normally processed by one consumer. Two queues bound to a fanout exchange each receive their own copy.

2. When Analytics was stopped, its Ready count increased because messages remained in its queue. Notification continued processing its own copies.

3. The pattern order.* matches exactly one word after order, such as order.created. The pattern order.# matches zero or more words, such as order.created.online.

4. The listener works with different queues because the queue name is passed as a command-line argument. The same Python code can therefore listen to different queues.

5. A poison message is a message that repeatedly fails processing. Dead-lettering requires a configured dead-letter exchange or queue route so RabbitMQ knows where to send it.

6. A message does not create two copies in the same queue just because two bindings match it. A message published before a queue or binding exists is not stored for that queue.

7. Fanout is useful when every subscriber should receive the same event without filtering.
