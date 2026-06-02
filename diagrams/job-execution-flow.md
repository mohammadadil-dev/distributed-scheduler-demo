# Job Execution Flow

```mermaid
flowchart LR

A[Scheduler Trigger]
--> B[Acquire Lock]

B --> C[Fetch Records]

C --> D[Execute Business Logic]

D --> E[Publish Event]

E --> F[Update Status]

F --> G[Release Lock]
```
