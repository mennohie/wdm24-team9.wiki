From phase 1:

```mermaid
sequenceDiagram
    participant O as Order Service
    participant MB as Message Broker
    participant S as Stock Service
    participant P as Payment Service

    O->>MB: query to commit
    MB->>P: hasCredit
    MB->>S: hasStock
    S->>MB: hasStock (yes/no)
    P->>MB: hasCredit (yes/no)
    MB->>O: all ready or not
    O->>MB: commit/abort
    MB->>P: subtractAmount/abort
    MB->>S: updateStock/abort
    S->>MB: Acknowledgement
    P->>MB: Acknowledgement
    MB->>O: Acknowledgement
```