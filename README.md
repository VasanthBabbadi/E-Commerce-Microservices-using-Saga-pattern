E-Commerce Microservices with the Saga Pattern

Problem Statement
E-commerce transactions often involve multiple operations, including order creation, payment processing and inventory reservation. In a microservices architecture, these operations may execute in separate services with independent databases. A failure in one service can leave the overall transaction in an inconsistent state. For example, payment may succeed while inventory reservation fails.

This project aims to implement a distributed e-commerce backend using the Saga Pattern and Apache Kafka to coordinate local transactions, execute compensating actions after failures and achieve eventual consistency across services.
Project Overview
The proposed system uses Python and FastAPI to develop independent microservices. PostgreSQL provides persistent storage, while Apache Kafka enables asynchronous communication. An orchestration-based Saga coordinates order, payment and inventory operations and manages failure recovery.
Objectives
- Develop independently deployable microservices.
- Implement Saga-based distributed transaction coordination.
- Enable asynchronous communication using Kafka.
- Handle failures through retries and compensating transactions.
- Prevent duplicate processing through idempotency.
- Evaluate transaction latency, throughput and recovery time.
Proposed Technology Stack
Technology	Purpose
Python	Application development
FastAPI	REST APIs and microservices
PostgreSQL	Persistent data storage
SQLAlchemy	Database integration
Pydantic	Data validation
Apache Kafka	Event streaming
confluent-kafka	Python Kafka client
Docker / Docker Compose	Local deployment
Pytest	Automated testing
Git / GitHub	Version control
Python is the preferred implementation language; the final stack is subject to institute approval.
System Architecture
```mermaid
flowchart TD
    C[Customer / Frontend] --> G[API Gateway]
    G --> O[Order Service]
    O <--> K[Apache Kafka]
    K <--> S[Saga Coordinator]
    K <--> P[Payment Service]
    K <--> I[Inventory Service]
    K --> N[Notification Service]
    O --> OD[(Order DB)]
    P --> PD[(Payment DB)]
    I --> ID[(Inventory DB)]
    S --> SD[(Saga State DB)]
```
Modules
Module	Responsibility
Order Service	Create orders and track status
Payment Service	Simulate payments and refunds
Inventory Service	Reserve and release stock
Saga Coordinator	Coordinate transactions and compensations
Notification Service	Notify customers of outcomes
User and Product Services	Authentication and catalogue management (planned extensions)
API Gateway	Client-facing entry point
Transaction Workflow
Successful transaction
1. Customer places an order.
2. Payment service processes a simulated payment.
3. Inventory service reserves the requested stock.
4. Saga coordinator confirms the order.
5. Customer receives confirmation.
Failed transaction
1. Customer places an order and payment succeeds.
2. Inventory reservation fails because stock is unavailable.
3. Saga coordinator requests a compensating payment refund.
4. After compensation succeeds, the order is cancelled.
5. Customer receives a failure notification.
If compensation temporarily fails, the transaction remains in a recovery state and is retried rather than incorrectly marked as completed.
Pre-existing Work / Literature Survey
Source	Contribution	Relevance
Garcia-Molina and Salem, SAGAS (1987)	Introduces compensating transactions for long-running transactions	Theoretical foundation
Microsoft Azure Architecture Center	Explains Saga orchestration and choreography	Architecture design
AWS Prescriptive Guidance	Describes Saga implementation and failure recovery	Practical transaction workflows
Eventuate Tram examples	Java-based customer and order microservices	Implementation reference
Python Saga examples	Python-based message-driven transaction coordination	Alternative to Java
References
- SAGAS — original research paper (ACM)
- Microsoft Azure — Saga distributed transactions pattern
- AWS — Saga patterns
- Eventuate Tram — Customers and Orders
- Apache Kafka documentation
- FastAPI documentation
These references are starting points for the literature review; example implementations have not been independently executed or tested.
Proposed Improvements and Evaluation
- Transaction monitoring dashboard.
- Idempotent event processing to prevent duplicate payments and stock updates.
- Transactional outbox for reliable event publishing.
- Retry mechanisms and persistent Saga state.
- Failure simulation for insufficient stock, payment failure, duplicate messages and service interruption.
- Measurement of response time, throughput and recovery time.
These are proposed engineering objectives, not claims of novel research or proven performance improvements.
Development Roadmap
- [ ] Learn FastAPI and database integration.
- [ ] Implement basic order, payment and inventory services.
- [ ] Integrate Apache Kafka.
- [ ] Implement Saga coordination and compensating transactions.
- [ ] Add retries, idempotency and reliable event publishing.
- [ ] Test successful and failed transactions.
- [ ] Add monitoring and evaluate performance.
- [ ] Document setup and deployment instructions.
Getting Started
Setup commands, dependencies and API endpoint documentation will be added after the initial implementation. No runnable application is included at the proposal stage.
Expected Outcome
A working prototype that demonstrates event-driven order processing, distributed transaction coordination, automatic compensating actions and eventual consistency under defined failure scenarios. Payments will be simulated for development and testing.
Author
Vasanth Babbadi — B.Tech, Artificial Intelligence and Machine Learning
