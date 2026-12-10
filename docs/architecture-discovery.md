# Digital Content Billing and Subscription Platform

# Architecture Discovery

## Overall Flow

1. Business Domain
2. Service Boundaries
3. Data Ownership
4. Communication
5. Saga & Distributed Transactions
6. Security
7. API Contracts
8. Kafka & Outbox
9. Idempotency & Resilience
10. Consistency & Concurrency
11. Observability
12. Scaling & Deployment
13. CI/CD
14. Final Architecture

## Progress
Numbers in brackets are topic numbers used in `state.md`.

### ✅ Completed

- Business Domain (1-8)
- Service Boundaries (1-8)
- Plan Ownership (1-8)
- Subscription Ownership (1-8)
- Billing Ownership (1-8)
- Payment Ownership (1-8)
- Notification Ownership (1-8)
- Database per Service (1-8)
- Saga Orchestration (9-11)
- Payment UNKNOWN (9-11)
- Command vs Event (13-14)
- Communication Model (13-14)
- API Gateway (15)
- API Contracts (17)
- Kafka Architecture (18; schema evolution details still open)
- Transactional Outbox (19)
- Detailed Idempotency (12, 20)

### 🔄 In Progress

- Retry Strategy (21)
- Security Architecture (16, partially decided)

### ⏳ To Do

- Resilience Patterns (22)
- Saga Failure/Compensation, final state machine (23)
- Eventual Consistency (24)
- Concurrency (25)
- Observability (26)
- Failure Boundaries (27)
- Scaling Boundaries (28)
- Database Design (29)
- Deployment Architecture (30)
- CI/CD (31)
- Final Architecture Documentation (32)

---

## Rule
What architectural decisions have we made and what is still being designed?

## Maintenance Rule
Update this document whenever a major architecture decision is finalized.