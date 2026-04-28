# Amazon-Scale E-Commerce Architecture
## Distributed Microservices with Docker, Kafka, Redis, and CI/CD

---

## Overview

This document defines a production-grade architecture for building a scalable, fault-tolerant e-commerce platform using:

- Docker (local orchestration & containerization)
- Kafka (event streaming backbone)
- PostgreSQL (service-owned persistence)
- Redis (caching, locking, ephemeral state)
- CI/CD pipelines (automated delivery)

This is not a theoretical design. It explicitly addresses:
- Failure scenarios
- Data consistency trade-offs
- Service boundaries
- Operational concerns

---

# Phase 1: Infrastructure & Local Orchestration

## 1.1 Networking

- Create a **dedicated Docker network**
- Enable **service discovery via DNS (service names)**
- Restrict external exposure:
  - Only API Gateway is public
  - Internal services remain private

---

## 1.2 Event Streaming (Kafka)

### Components
- Kafka Cluster (KRaft mode preferred)
- Schema Registry (AVRO/Protobuf)
- Kafka UI (monitoring)

### Required Design Decisions
- Topic partitioning strategy
- Retention policies
- Dead Letter Queues (DLQ)

### Guarantees
- At-least-once delivery
- Event durability

### Risks
- Consumer lag
- Event duplication
- Out-of-order processing

---

## 1.3 Database Layer

- Each microservice owns its **own PostgreSQL database**
- No shared databases across services

### Migration Strategy
- Dedicated migration container
- Runs on startup:
  1. Wait for DB readiness
  2. Apply versioned migrations
  3. Exit

### Requirements
- Idempotent migrations
- Version tracking per service
- Rollback capability

---

## 1.4 Redis Layer

### Responsibilities
- Distributed locks (inventory protection)
- Shopping cart storage (TTL-based)
- Rate limiting
- Idempotency keys

### Failure Strategy
- Define fallback behavior:
  - Lock failure → reject request
  - Cache miss → fallback to DB

---

## 1.5 Search Layer

### Options
- Elasticsearch (powerful, operational overhead)
- Redisearch (simpler, limited flexibility)

### Trade-off
| Feature        | Elasticsearch | Redisearch |
|----------------|-------------|-----------|
| Query Power    | High        | Medium    |
| Complexity     | High        | Low       |
| Maintenance    | Heavy       | Light     |

---

# Phase 2: Monorepo & Shared Libraries

## 2.1 Goals

- Enforce contracts across services
- Synchronize versions
- Improve developer velocity

---

## 2.2 Shared Libraries

### `@app/contracts`
- Event schemas (AVRO/Protobuf)
- Versioned and backward-compatible

---

### `@app/messaging`
- Kafka abstraction
- Handles:
  - Serialization
  - Retry logic
  - DLQ routing

---

### `@app/validations`
- Centralized request validation (Joi/Zod)

---

### `@app/auth`
- JWT verification
- RBAC guards

---

# Phase 3: Microservices

---

## 3.1 Identity Service

### Responsibilities
- User registration
- Authentication
- Token issuance

### Missing Considerations
- Refresh token rotation
- Token revocation

---

## 3.2 Catalog Service (Read-Heavy)

### Responsibilities
- Product management
- Search indexing

### Behavior
- Writes → DB
- Async sync → search engine

### Trade-off
- Eventual consistency (stale reads possible)

---

## 3.3 Inventory Service (Critical Path)

### Responsibilities
- Stock management
- Oversell prevention

### Mechanism
1. Acquire Redis lock
2. Check DB stock
3. Reserve stock
4. Release lock

### Risks
- Deadlocks
- Redis failure
- Race conditions

---

## 3.4 Order Service (Core System)

### Responsibilities
- Cart management (Redis)
- Order lifecycle management

### Requirements
- Explicit state machine
- Optimistic locking (versioning)

### Example States
- Pending
- Confirmed
- Paid
- Shipped
- Delivered
- Cancelled

---

# Phase 4: Distributed System Patterns

---

## 4.1 Outbox Pattern

### Purpose
Ensure atomicity between:
- DB writes
- Event publishing

### Flow
1. Write business data
2. Write event to Outbox table
3. Background worker publishes to Kafka

---

## 4.2 Inbox Pattern

### Purpose
Prevent duplicate processing

### Flow
1. Check Inbox table
2. If event exists → skip
3. Else:
   - Process event
   - Store event ID

---

## 4.3 Sagas (Distributed Transactions)

### Example Flow
1. OrderCreated event
2. Inventory reserves stock
3. Payment processed

### Failure Example
- Inventory fails → Order cancelled
- Payment fails → rollback inventory

### Reality
- Events may be delayed
- System must tolerate inconsistency

---

# Phase 5: Testing Strategy

---

## 5.1 Unit Testing

- Mock DB repositories
- Mock Kafka producers

---

## 5.2 Validation Testing

- Test schema validation (Joi/Zod)

---

## 5.3 State Machine Testing

- Ensure valid transitions only

---

## 5.4 Contract Testing

- Validate event schemas across services

---

## 5.5 Failure Simulation

Simulate:
- Kafka downtime
- Redis failure
- Partial DB writes

---

# Phase 6: CI/CD Pipeline

---

## 6.1 Docker Strategy

### Multi-Stage Build
- Builder stage → compile app
- Runner stage → lightweight runtime

---

## 6.2 Continuous Integration (CI)

On every push:
- Lint code
- Run tests
- Validate contracts

Fail → block merge

---

## 6.3 Continuous Deployment (CD)

On merge to main:
1. Build Docker images
2. Push to registry
3. Deploy to staging
4. Run smoke tests
5. Promote to production

---

# API Gateway (Critical Component)

## Responsibilities
- Routing
- Authentication
- Rate limiting
- Request aggregation

## Options
- Kong (production-grade)
- NGINX (lightweight)
- Custom NestJS gateway (flexible)

## Rule
Only gateway is publicly exposed.

---

# Failure & Scaling Considerations

---

## Key Questions

- What happens if Kafka is delayed?
- What if Redis is unavailable?
- What if one service is slow or down?

---

## Design Principles

- Assume partial failure
- Embrace eventual consistency
- Prefer idempotency everywhere

---

# Conclusion

This architecture provides:

- Scalability via microservices
- Reliability via event-driven design
- Flexibility via decoupled services

However, it introduces:

- Operational complexity
- Eventual consistency challenges
- Debugging difficulty

---

## Final Insight

A system like this does not fail all at once.

It fails:
- Gradually
- Asynchronously
- In ways that are hard to detect

Design for failure—not success.