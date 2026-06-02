# Distributed Locking

```mermaid
flowchart TD

P1[Pod-1]
--> L{Lock Available?}

P2[Pod-2]
--> L

P3[Pod-3]
--> L

L -->|Yes| E[Execute Job]

L -->|No| S[Skip Execution]
```
