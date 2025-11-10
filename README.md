# CST8915-Lab7

## Youtube Link
https://youtu.be/R3_H6MaWd-s

## RabbitMQ Analysis
RabbitMQ is a stateful application although in the Algonquin Pet Store, the RabbitMQ is deployed as stateless. Running RabbitMq without persistent storage would mean that when the service goes down, the messages in the queue would get lost when the RabbitMQ pod is deleted or restarted. Potential solutions could be changing RabbitMQ configuration from ```kind: Deployment``` to ```kind: StatefulSet```, this allows data to be preserved even if the pod is rescheduled or a node is updated. You can also switch to Azure Service Bus, and change where order-service sends the order requests.
