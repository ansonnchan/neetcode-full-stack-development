# 08. Create a Pub/Sub Topic and Subscription

## Overview

Google Cloud Pub/Sub is a fully managed messaging service that allows different components of an application to communicate asynchronously.

Instead of having services communicate directly with one another, they can publish messages to a Pub/Sub topic. Other services subscribe to that topic and receive notifications when new messages become available.

In our video-processing application, Pub/Sub connects Google Cloud Storage with our Cloud Run video-processing service. When a user uploads a video, a notification is published to Pub/Sub, which then delivers it to our service through an HTTP POST request.

This allows our application to process videos asynchronously without requiring the storage service to communicate directly with our processing service.


## Key Concepts

- **Google Cloud Pub/Sub:** A fully managed messaging service that allows applications and services to communicate asynchronously through messages. Publishers send messages to topics, and subscribers receive those messages through subscriptions.

- **Topics:** Named resources to which publishers send messages. A topic acts as a communication channel between publishers and subscribers. Publishers don't need to know which services will eventually consume their messages.

- **Subscriptions:** Resources that represent interest in messages published to a topic. A subscription determines how messages are delivered to a subscriber. Multiple subscriptions can be attached to the same topic.

- **Push vs. Pull Subscriptions:**
  - **Push:** Pub/Sub automatically sends messages to a subscriber through HTTP POST requests. Our Cloud Run service uses this approach.
  - **Pull:** The subscriber actively requests messages from Pub/Sub when it is ready to process them.

  Push subscriptions eliminate the need for our application to continuously poll Pub/Sub for new messages.

- **Message Durability:** Pub/Sub stores published messages until they can be successfully delivered and acknowledged, subject to its retention and subscription configuration.

  For example, imagine Cloud Run temporarily becomes unavailable because of a crash or insufficient resources. Pub/Sub can retain the undelivered message and attempt delivery again later.

  This prevents temporary service outages from immediately resulting in lost messages.

- **Automatic Retries:** If a push delivery fails or isn't acknowledged successfully, Pub/Sub can retry delivering the message. This makes the messaging system more resilient to temporary failures.

  Importantly, Pub/Sub generally provides at-least-once delivery, meaning a message can be delivered more than once. Our application should therefore handle duplicate messages safely.

- **Fan-out:** A messaging pattern in which one published message is distributed to multiple independent subscribers.

  For example, when a user uploads a video, multiple services might need to react:
  - Our video-processing service converts the video.
  - A database service updates video metadata or processing status.
  - A notification service informs the user when processing is complete.

  Instead of publishing separate messages to each service, we can publish one message to a topic with multiple subscriptions.

- **Fully Managed Service:** Google manages the underlying messaging infrastructure, including its availability, scaling, and operational maintenance. We don't need to provision and maintain our own message brokers or manually manage their infrastructure.

## Architecture & Workflow

### 1. Push-Based Messaging

Our application uses a push subscription to deliver messages directly to our Cloud Run service.

```text
Google Cloud Storage
    (Raw Video Bucket)
            |
            | New video uploaded
            v
       Cloud Pub/Sub
          (Topic)
            |
            | Push notification
            | HTTP POST
            v
        Cloud Run
    (Video Processing API)
            |
            v
      Process Video
```

The workflow:

1. A user uploads a video to Google Cloud Storage.
2. A notification is published to a Pub/Sub topic.
3. Pub/Sub sends an HTTP POST request to our Cloud Run endpoint.
4. Cloud Run receives the notification and starts processing the video.

**Why push instead of polling?**

Without push subscriptions, our application would need to periodically ask Pub/Sub whether new messages are available.

For example, we might check every few seconds:

```text
Application          Pub/Sub
     |                   |
     |---- Any messages?->|
     |<------ None -------|
     |                   |
     |---- Any messages?->|
     |<------ None -------|
     |                   |
     |---- Any messages?->|
     |<---- New message --|
```

This creates unnecessary requests when there are no messages to process.

With push subscriptions, Pub/Sub initiates delivery whenever messages are available, eliminating the need for continuous polling.

### 2. Message Durability and Retries

One of the biggest advantages of Pub/Sub is that message delivery is decoupled from the availability of the receiving service.

```text
       Pub/Sub
          |
          | HTTP POST
          v
       Cloud Run
          |
          X
     Service unavailable
          |
          v
    Message retained
          |
          v
     Retry delivery
          |
          v
       Cloud Run
          |
          v
   Process successfully
          |
          v
   Acknowledge message
```

If Cloud Run temporarily becomes unavailable, Pub/Sub can retry delivery instead of immediately losing the message.

This makes the overall application more resilient to temporary outages.

### 3. Fan-out: Multiple Subscriptions

A single topic can have multiple subscriptions.

Each subscription independently receives messages published to that topic.

```text
                 Publisher
                     |
                     v
                Pub/Sub Topic
                     |
          +----------+----------+
          |          |          |
          v          v          v
      Sub A        Sub B      Sub C
          |          |          |
          v          v          v
       Cloud Run   Database  Notification
       Processing   Service    Service
        Service
```

This pattern is called **fan-out**.

For example, a single video-upload event can trigger multiple independent operations without the original publisher needing to know about every downstream service.

**Important:** Multiple subscriptions receive their own copies of the messages. Multiple subscribers sharing one subscription behave differently: they distribute the workload rather than each receiving every message.

## Implementation

For our video-processing application, the important configuration is connecting our Google Cloud Storage notifications to a Pub/Sub topic and then connecting that topic to a push subscription.

1. Create a Pub/Sub topic to receive video-upload notifications.
2. Configure Google Cloud Storage to publish notifications to the topic when new videos are uploaded.
3. Create a push subscription associated with the topic.
4. Configure the push endpoint to point to our Cloud Run `/process-video` endpoint.
5. Ensure the appropriate IAM permissions allow the notification publisher and Pub/Sub push service to access their respective resources.
6. Deploy the Cloud Run service and verify that it successfully receives and processes notifications.

## Important Details

### Push Subscription

Our Cloud Run service receives notifications through an HTTP POST request.

The request contains a Pub/Sub message envelope, including the Base64-encoded message data.

We decode the payload to retrieve information about the uploaded video.

### Message Acknowledgment

Pub/Sub needs to know whether a message was successfully processed.

For push subscriptions, a successful HTTP response (typically a 2xx status) acknowledges the message.

If our service returns an unsuccessful response or delivery times out, Pub/Sub can retry the message according to its retry policy.

### At-Least-Once Delivery

Pub/Sub can deliver the same message more than once.

For example, our service might successfully process a video but fail to return its HTTP response before the delivery deadline.

Pub/Sub may interpret this as an unsuccessful delivery and send the message again.

We should design our processing workflow to be idempotent, meaning processing the same event multiple times should not cause unintended side effects.

### Scalability and Reliability

Because Pub/Sub is fully managed, Google handles the underlying messaging infrastructure and scaling.

Our application doesn't need to operate its own message broker or continuously poll for messages.

However, our Cloud Run service still needs to be configured to handle incoming requests, resource limits, and concurrent processing appropriately.

## Key Takeaways

- Pub/Sub is a fully managed messaging service that enables asynchronous communication between application components.
- Publishers send messages to topics, while subscribers receive messages through subscriptions.
- Push subscriptions deliver messages through HTTP requests, eliminating the need for polling.
- Pub/Sub retains messages and retries unsuccessful deliveries, improving resilience to temporary failures.
- Multiple subscriptions attached to one topic enable fan-out, allowing multiple services to react independently to the same event.
- Pub/Sub generally provides at-least-once delivery, so consumers should handle duplicate messages safely.
- Managed services reduce infrastructure maintenance and allow applications to scale without managing their own message brokers.

## Related Concepts

- **Message Queues:** Systems that allow services to communicate asynchronously through messages.
- **Event-Driven Architecture:** An architecture in which components react to events rather than directly calling one another.
- **Producer / Consumer Pattern:** Publishers produce messages, while consumers process them.
- **At-Least-Once Delivery:** A delivery guarantee where messages may be delivered more than once but are retried until acknowledged or otherwise handled by the subscription's delivery policy.
- **Idempotency:** Designing operations so that processing the same request or event multiple times doesn't produce unintended side effects.
- **Dead-Letter Topics:** Topics used to route messages that cannot be successfully delivered after configured retry attempts.
- **Backpressure:** A mechanism for preventing downstream services from being overwhelmed when incoming work exceeds their processing capacity.
- **Cloud Run:** Managed compute platform that runs containerized applications and can receive Pub/Sub push notifications through HTTP endpoints.
