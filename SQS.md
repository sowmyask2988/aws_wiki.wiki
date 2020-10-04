* Amazon SQS provides queues for high-throughput, system-to-system messaging.
* You can use queues to decouple heavyweight processes and to buffer and batch work.
* Amazon SQS stores messages until microservices and serverless applications process them.
* You can't change the queue type after you create a queue.
* Two types
  * Standard
    * At-least-once delivery, message ordering isn't preserved
      * At-least once delivery
      * Best-effort ordering
  * FIFO
    * First-in-first-out delivery, message ordering is preserved
      * First-in-first-out delivery
      * Exactly-once processing

* Visibility timeout(0 seconds and 12 hours): the length of time that a message received from a queue (by one consumer) will not be visible to the other message consumers.
* Message retention period(1 minute and 14 days): the amount of time that Amazon SQS retains a message that does not get deleted.
* Delivery delay( 0 seconds and 15 minutes): the amount of time to delay the first delivery of each message added to this queue.
* Maximum message size(1 KB and 256 KB): the maximum message size for this queue.
* Receive message wait time(0 and 20 seconds): the maximum amount of time that polling will wait for messages to become available.
* Content-based deduplication: Amazon SQS can automatically create deduplication IDs, based on the body of the message.

* Dead-letter queues => If a message can't be consumed successfully, you can send it to a dead-letter queue (DLQ). Dead-letter queues let you isolate problematic messages to determine why they are failing.

* Lambda can be triggred

* If you don't want to delete an Amazon SQS queue but need to delete all of the messages from it, purge the queue. 

