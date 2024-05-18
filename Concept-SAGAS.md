![0 OZEToHT0UrRMytrJ](https://github.com/mennohie/wdm-project-group-9/assets/83027725/51d12e7d-14f6-469d-9459-5f7825fc495b)

* Sagas are a method of handling transactions that span multiple services, where each transaction is broken down into multiple smaller transactions.
* Each sub-transaction can be independently executed, and if any of them fail, sagas ensure that the system is returned to a consistent state through compensating transactions, effectively allowing an overall transaction to be either fully completed or fully rolled back.

# Example

Here’s a simple saga involving a flight booking system:

```mermaid
sequenceDiagram
    participant C as Client
    participant B as Booking Service
    participant A as Airline Service
    participant H as Hotel Service

    C->>B: Start booking
    B->>A: Book flight
    A-->>B: Flight booked
    B->>H: Book hotel
    H-->>B: Hotel booked
    B-->>C: Booking confirmed

    Note over B,H: If hotel booking fails
    B->>A: Cancel flight
    A-->>B: Flight cancelled
    B-->>C: Booking failed, transaction rolled back
```

# Pros/Cons

**Pros:**
- **Fault Tolerance:** Sagas help maintain consistency across a distributed system without the need for locking resources, thus improving resilience and fault tolerance.
- **Independence:** Services can operate independently, improving modularity and scalability.
- **Failure Handling:** Allows systems to handle failures and rollback partially completed transactions without significant downtime or user impact.

**Cons:**
- **Complexity:** Implementing sagas adds complexity to system design, especially in tracking and handling compensating transactions.
- **Performance:** The need to execute compensating transactions can lead to performance issues, particularly if rollbacks are frequent.
- **Data Consistency:** Maintaining eventual consistency is challenging and requires careful design to ensure all compensating actions are correctly implemented.