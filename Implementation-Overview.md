# SAGAS

* We're using **SAGAs** for scenarios where items are abundant in stock.
* This makes sense because SAGAs allow each step (like adjusting stock, making payments) to be handled independently and in a non-blocking manner.
* This can be faster and more efficient when the likelihood of transaction failure is low (due to sufficient stock).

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

# 2PC

* We've chosen **2PC** for handling orders involving items with low stock.
* In such cases, the risk of transaction failure (due to stock running out) is higher.
* The 2PC ensures that all parts of the transaction either succeed together or fail together, thus maintaining data consistency across the distributed services involved in the transaction.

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