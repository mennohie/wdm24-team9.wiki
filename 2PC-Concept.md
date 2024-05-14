Two-phase locking (2PL) is a concurrency control method used in database systems to ensure consistency and prevent anomalies in transactions. It involves two phases:
1. **Locking Phase:** A transaction locks all the resources (data items) it needs to access before it starts executing any operation.
2. **Unlocking Phase:** All locks are released after the transaction completes its execution, whether successful or not.

## Example

Here’s an example involving a hotel booking system, using 2PL:

```mermaid
sequenceDiagram
    participant C as Client
    participant B as Booking Service
    participant A as Airline Service
    participant H as Hotel Service

    Note over B: Locking Phase Starts
    C->>B: Start booking
    B->>+A: Request lock on flight data
    A-->>B: Lock granted
    B->>+H: Request lock on hotel data
    H-->>B: Lock granted

    B->>A: Book flight
    A-->>B: Flight booked
    B->>H: Book hotel
    H-->>B: Hotel booked
    B-->>C: Booking confirmed

    Note over B: Unlocking Phase Starts
    B->>A: Release flight data lock
    A-->>B: Flight data lock released
    B->>H: Release hotel data lock
    H-->>B: Hotel data lock released
```

## Main Pros/Cons

**Pros:**
- **Consistency:** Ensures data consistency by preventing other transactions from accessing the locked resources until the transaction is complete, reducing the risk of data anomalies.
- **Simple to Implement:** The rules are straightforward, making it easier to implement compared to more complex concurrency control mechanisms.

**Cons:**
- **Deadlocks:** The use of locks can lead to deadlocks where two or more transactions are stuck waiting on each other to release locks.
- **Resource Intensiveness:** Locking resources can be resource-intensive and can severely limit the concurrency in a system, especially if transactions require many resources or hold them for long periods.
- **Throughput Impact:** By locking resources for the duration of the transaction, 2PL can reduce the overall throughput of the system, as other transactions must wait for resources to be released.