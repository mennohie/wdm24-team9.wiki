From Phase 1:

```mermaid
sequenceDiagram
    participant O as Order Service
    participant MB as Message Broker
    participant S as Stock Service
    participant P as Payment Service

    O->>MB: reserve command
    MB->>P: reserveCredit
    MB->>S: reserveStock
    S->>MB: reserve response
    P->>MB: reserve response
    MB->>O: approve/reject

    MB->>P: compensateCredit
    P->>P: compensate
    MB->>S: compensateStock
    S->>S: compensate
    S->>MB: acknowledgement
    P->>MB: acknowledgement
```