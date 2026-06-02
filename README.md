# Distributed Scheduler Demo

A reference implementation and architecture guide for building reliable distributed schedulers using Spring Boot, JobRunr, ShedLock, PostgreSQL, and Kubernetes.

## Overview

In distributed environments, multiple application instances may execute the same scheduled job simultaneously, resulting in duplicate processing, duplicate payments, inconsistent state updates, and race conditions.

This repository demonstrates proven patterns for:

* Distributed Job Scheduling
* Cluster-safe Job Execution
* Future-Dated Job Processing
* Distributed Locking
* Idempotent Execution
* Retry Handling
* High Availability Scheduling

## Problem Statement

Consider a payment system running in Kubernetes:

```text
Pod-1
Pod-2
Pod-3
Pod-4
```

A scheduler runs every 5 minutes.

Without coordination:

* All pods execute the same job
* Duplicate payment processing occurs
* Duplicate notifications are sent
* Financial transactions may be executed multiple times

## Solution Architecture

```mermaid
flowchart TD

    A[Kubernetes Cluster]

    A --> P1[Scheduler Pod 1]
    A --> P2[Scheduler Pod 2]
    A --> P3[Scheduler Pod 3]

    P1 --> DB[(PostgreSQL Lock Table)]
    P2 --> DB
    P3 --> DB

    DB --> L[Distributed Lock]

    L --> J[Job Execution]

    J --> S[Business Service]

    S --> E[Kafka Event]

    E --> N[Notification Service]
```

## Core Components

| Component            | Responsibility            |
| -------------------- | ------------------------- |
| Scheduler            | Trigger jobs              |
| JobRunr              | Background job processing |
| ShedLock             | Distributed locking       |
| PostgreSQL           | Lock persistence          |
| Business Service     | Execute domain logic      |
| Kafka                | Event publishing          |
| Notification Service | Customer notifications    |

## Scheduled Payment Flow

```mermaid
sequenceDiagram

Scheduler->>ShedLock: Acquire Lock

ShedLock-->>Scheduler: Lock Granted

Scheduler->>Database: Fetch Pending Payments

Scheduler->>Payment Service: Process Payment

Payment Service->>Kafka: Payment Processed

Kafka->>Notification Service: Send Notification

Scheduler->>ShedLock: Release Lock
```

## Future-Dated Job Scheduling

A common FinTech scenario:

```text
Loan Approved:
2026-06-01

Value Date:
2026-06-08

Disbursement:
2026-06-08
```

Instead of polling continuously, a future job can be scheduled.

### Flow

```mermaid
flowchart LR

A[Loan Approved]
--> B[Determine Value Date]

B --> C[Schedule Future Job]

C --> D[Job Stored]

D --> E[Execute On Value Date]

E --> F[Update Status]
```

## Distributed Locking Strategy

Only one node may execute a critical job.

```mermaid
flowchart TD

A[Pod-1]
--> B{Lock Available?}

B -->|Yes| C[Execute Job]

B -->|No| D[Skip Execution]

E[Pod-2]
--> B

F[Pod-3]
--> B
```

## Idempotency Design

Every job must be safe to execute multiple times.

Example:

```text
Payment ID:
PAY-1001

Status:
COMPLETED

Duplicate Execution:
Ignored
```

### Techniques

* Unique Business Keys
* Database Constraints
* Status Verification
* Idempotency Tokens

## Retry Strategy

Transient failures should be retried.

```mermaid
flowchart TD

A[Job Execution]

A --> B{Success?}

B -->|Yes| C[Completed]

B -->|No| D[Retry]

D --> E{Retry Limit?}

E -->|No| A

E -->|Yes| F[Failed Queue]
```

## JobRunr Example Use Cases

### Payment Status Validation

```text
Validate payment status every hour
```

### Weekend Processing

```text
Schedule execution on next business day
```

### Contract Expiry

```text
Run contract expiry validation on future date
```

### Loan Repayment Reminder

```text
Notify customer 3 days before due date
```

## Technology Stack

| Layer      | Technology         |
| ---------- | ------------------ |
| Backend    | Java, Spring Boot  |
| Scheduler  | JobRunr            |
| Locking    | ShedLock           |
| Database   | PostgreSQL         |
| Messaging  | Kafka              |
| Deployment | Docker, Kubernetes |
| Monitoring | ELK, Grafana       |

## Reliability Principles

### Single Execution

Only one node executes a critical job.

### Fault Tolerance

Jobs survive application restarts.

### High Availability

Any node can take over if another node fails.

### Idempotency

Duplicate execution does not cause duplicate business actions.

## Deployment Architecture

```mermaid
flowchart LR

Dev[Developer]
--> Git[GitHub]

Git --> CI[CI/CD]

CI --> K8S[Kubernetes]

K8S --> P1[Pod-1]
K8S --> P2[Pod-2]
K8S --> P3[Pod-3]

P1 --> DB[(PostgreSQL)]
P2 --> DB
P3 --> DB
```

## Future Enhancements

* Quartz Scheduler Integration
* Redis Distributed Locks
* Dynamic Cron Management
* Multi-Tenant Scheduling
* Saga Integration
* Event-Driven Scheduling

## Real-World Use Cases

* Loan Disbursement Scheduling
* Payment Status Validation
* Settlement Processing
* Contract Expiry Management
* Reminder Notifications
* Compliance Jobs

## Author

Mohammad Adil

🏦 FinTech Backend Lead
☕ Java Architect
⚡ Kafka & Microservices
🤖 AI Engineer
