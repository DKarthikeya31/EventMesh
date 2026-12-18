# EventMesh: Distributed Order Event Processing Systems

> A Distributed event processing platform built using Apache Kafka and Java to demonstrate asynchronous communication, event-driven architecture, reliable message processing, and fault recovery .

## 1. Overview

EventMesh is a distributed order event processing system designed to process business events asynchronously.

Modern applications generate large numbers of events, including order creation, payments, inventory updates, shipment notifications, and customer notifications.

Processing all these operations synchronously can increase response times and create tight coupling between services.

EventMesh demonstrates how event streaming enables independent services to communicate through durable event streams.

## 2. Problem Statement

Traditional synchronous communication creates dependencies between services.

For example, when an order is created, an application might need to communicate with:

- Payment service.
- Inventory service.
- Notification service.
- Shipping service.
- Analytics service.

If one dependent service becomes unavailable, the entire workflow can be affected.

EventMesh addresses this problem through asynchronous event processing and independent consumers.

## 3. Core Features

### Event Production
- Create order events.
- Publish events to Kafka topics.
- Define structured event schemas.
- Include event identifiers and timestamps.

### Event Consumption
- Consume events asynchronously.
- Implement multiple consumer groups.
- Process events independently.
- Track processing status.

### Reliability
- Retry failed events.
- Prevent duplicate processing.
- Handle invalid messages.
- Implement dead-letter queues.
- Recover from consumer failures.

### Observability
- Track event processing latency.
- Monitor consumer lag.
- Record processing failures.
- Log event metadata.

## 4. Technology Stack

| Category | Technology |
 |---|---|
| Language | Java |
| Framework | Spring Boot |
| Messaging | Apache Kafka |
| Database | PostgreSQL |
| ORM | Spring Data JPA |
| Containerization | Docker |
| Testing | JUnit / Mockito |
| Build Tool | Maven |
| Monitoring | Prometheus / Grafana |

## 5. System Architecture

```mermaid
flowchart TD
    A[Order API] --> B[Event Producer]
    B --> C[Kafka Topic]

    C --> D[Payment Consumer Group]
    C --> E[Inventory Consumer Group]
    C --> F[Notification Consumer Group]

    D --> G[(Payment Database)]
    E --> H[(Inventory Database)]
    F --> I[(Notification Database)]

    D --> J[Retry Topic]
    E --> J
    F --> J

    J --> K[Retry Consumer]
    K --> L[Dead Letter Topic]
```

## 6. Event Processing Workflow

```mermaid
sequenceDiagram
    participant API as Order API
    participant P as Producer
    participant K as Kafka
    participant C as Consumer
    participant DB as Database

    API->>P: Create order event
    P->>K: Publish event
    K->>C: Deliver event
    C->>DB: Process event
    DB-->>C: Commit successful
    C->>K: Commit offset
```

The implementation should explicitly document the relationship between database transactions, processing completion, and Kafka offset commits.

## 7. Project Structure

```text
eventmesh/
│
├── order-producer/
│   └── src/main/java/com/eventmesh/producer/
│       ├── controller/
│       ├── service/
│       ├── producer/
│       ├── event/
│       └── config/
│
├── event-consumers/
│   └── src/main/java/com/eventmesh/consumer/
│       ├── payment/
│       ├── inventory/
│       ├── notification/
│       ├── retry/
│       ├── dlq/
│       └── config/
│
├── shared/
│   └── src/main/java/com/eventmesh/shared/
│       ├── schema/
│       ├── model/
│       └── constants/
│
├── docs/
│   ├── images/
│   ├── architecture.md
│   ├── event-flow.md
│   └── failure-handling.md
│
├── docker-compose.yml
├── .env.example
├── .gitignore
├── pom.xml
└── README.md
```

## 8. Event Schema

Example order event:

```json
{
  "eventId": "evt-10001",
  "eventType": "ORDER_CREATED",
  "aggregateId": "order-10001",
  "occurredAt": "2026-12-03T10:00:00Z",
  "version": 1,
  "payload": {
    "customerId": "customer-101",
    "totalAmount": 1499.00
  }
}
```

Use stable event contracts and document schema evolution.

## 9. Kafka Concepts Implemented

- Producers.
- Brokers.
- Topics.
- Partitions.
- Consumer groups.
- Offsets.
- Replication.
- Retention.
- Consumer lag.
- Delivery semantics.
- Retry mechanisms.
- Dead-letter topics.

## 10. Implementation Roadmap

### Phase 1 — Kafka Fundamentals
- Run Kafka using Docker.
- Create topics.
- Implement a basic producer.
- Implement a basic consumer.

### Phase 2 — Event Architecture
- Define event schemas.
- Publish order events.
- Create independent consumer groups.
- Implement asynchronous processing.

### Phase 3 — Database Integration
- Persist processed events.
- Maintain processing records.
- Handle transaction boundaries.

### Phase 4 — Reliability
- Implement idempotent consumers.
- Add retry handling.
- Create dead-letter topics.
- Handle consumer restarts.
- Test duplicate event delivery.

### Phase 5 — Advanced Kafka
- Understand partition assignment.
- Configure consumer concurrency.
- Study ordering guarantees.
- Experiment with producer acknowledgements.
- Implement transactional outbox patterns.

### Phase 6 — Monitoring
- Measure consumer lag.
- Track throughput.
- Monitor processing latency.
- Monitor failures and retries.

## 11. Failure Scenarios

Test and document:

- Consumer crashes during processing.
- Duplicate event delivery.
- Invalid event payload.
- Database unavailable.
- Kafka broker unavailable.
- Consumer lag increases.
- Retry attempts are exhausted.

Explain how the application behaves and recovers from each scenario.

## 12. Performance Testing

Measure:

- Events published per second.
- Events consumed per second.
- End-to-end processing latency.
- Consumer lag.
- Retry rate.
- Failure rate.
- Recovery time.

## 13. Engineering Concepts Demonstrated

- Event-driven architecture.
- Asynchronous communication.
- Distributed messaging.
- Kafka partitioning.
- Consumer groups.
- Idempotency.
- At-least-once processing.
- Transactional outbox.
- Retry mechanisms.
- Dead-letter queues.
- Fault recovery.
- Eventual consistency.

## 14. Future Improvements

- Add Schema Registry.
- Implement Avro or Protobuf.
- Add distributed tracing.
- Introduce Kubernetes deployment.
- Add stream processing.
- Integrate with FulfillX.

## 15. Learning Objectives

Understand how distributed applications communicate reliably through event streams, how message processing failures are handled, and how asynchronous systems are monitored and scaled.

---

**Project Status:** In Development

**Author:** Your Name
