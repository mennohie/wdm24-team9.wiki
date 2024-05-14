# Two-Phase Commit

![1 iqYgeXnqvNzQVyi6UeYssQ@2x](https://github.com/mennohie/wdm-project-group-9/assets/83027725/059e7c12-b613-42ca-b335-3dc1fd4c2b1a)

## Phase 1: Prepare Phase
1. **Initiation**: \
The transaction coordinator (which could be a database or a designated system component) sends a `prepare` request to all participating nodes (i.e., all systems involved in the transaction) asking if they can commit the transaction.
2. **Voting**: \
Each node executes the transaction up to the point where it will be ready to commit and locks the transaction resources. \
The node then responds to the coordinator with a vote: either "yes" (if the node is ready to commit the transaction without any issues) or "no" (if the node cannot commit due to some error like constraint violation, resource unavailability, etc.).
   
## Phase 2: Commit/Rollback Phase
1. **Decision**: 
   - If all nodes respond with "yes", the coordinator sends a `commit` command to all nodes. \
Each node then commits the transaction locally and releases any locked resources.
   - If any node votes "no", the coordinator sends a `rollback` command to all nodes. \
Each node aborts the transaction, undoes any changes, and releases the locked resources.
2. **Completion**:
   - Each node completes the commit or rollback, then sends an acknowledgment to the coordinator.
   - Once all acknowledgments are received, the coordinator completes the transaction process.

## Example

Assume you have two databases, **DB1** and **DB2**. \
You want to transfer $100 from Account A in DB1 to Account B in DB2.

### Phase 1: Prepare Phase
```mermaid
sequenceDiagram
    participant TC as Transaction Coordinator
    participant DB1 as Database 1
    participant DB2 as Database 2

    TC->>+DB1: prepare (Can you deduct $100 from Account A?)
    DB1->>-TC: Yes (Prepared and locked)

    TC->>+DB2: prepare (Can you add $100 to Account B?)
    DB2->>-TC: Yes (Prepared and locked)
```

1. **Begin Transaction**:
   - The transaction coordinator (TC), which can be a separate entity or part of one of the databases, starts the transaction and logs it.

2. **Prepare to Commit**:
   - **TC** sends a `prepare` message to both **DB1** and **DB2** asking if they can commit a transfer of $100 from Account A to Account B.
   - **DB1** checks if Account A has at least $100. \
It deducts $100 from Account A in preparation for the transfer but does not yet finalize the change. \
It locks the account from other transactions and sends a "yes" vote to **TC**.
   - **DB2** prepares to receive $100 by checking if it can accept this amount (e.g., checking against account limits). \
It sets aside space for this addition but does not finalize it. \
It sends a "yes" vote to **TC** after locking the relevant resources.

### Phase 2: Commit/Rollback Phase
```mermaid
sequenceDiagram
    participant TC as Transaction Coordinator
    participant DB1 as Database 1
    participant DB2 as Database 2

    TC->>+DB1: commit (Finalize $100 deduction from Account A)
    DB1->>-TC: Acknowledgment (Committed and unlocked)

    TC->>+DB2: commit (Finalize $100 addition to Account B)
    DB2->>-TC: Acknowledgment (Committed and unlocked)
```

1. **Commit/Rollback Decision**:
   - Since both **DB1** and **DB2** sent "yes" votes, **TC** decides to commit the transaction.
   - **TC** sends a `commit` command to both **DB1** and **DB2**.

2. **Commit at Each Node**:
   - **DB1** receives the commit command, finalizes the deduction of $100 from Account A, releases the lock, and sends an acknowledgment back to **TC**.
   - **DB2** receives the commit command, finalizes the addition of $100 to Account B, releases the lock, and sends an acknowledgment back to **TC**.

3. **Complete the Transaction**:
   - **TC** receives acknowledgments from both **DB1** and **DB2**. \
It logs the successful completion of the transaction and informs any interested parties or systems that the transaction has been successfully committed.

### What if Something Goes Wrong?
- **If Either Votes No**: If, for instance, **DB1** found that Account A did not have enough funds and voted "no", **TC** would send a `rollback` command to both **DB1** and **DB2**. \
Both databases would undo any provisional changes and release any locks.
- **System Failure**: If **TC** crashes between the phases, both databases would remain in a locked and pending state. \
Recovery mechanisms must be in place to check the last known state from **TC**'s logs and either continue to commit or rollback based on the last consistent state known.

## Pros and Cons
**Pros**:
- **Atomicity Across Nodes**: Guarantees that all changes in a distributed transaction either commit or roll back together, maintaining data integrity.
- **Consistency**: Ensures that all nodes or databases in the transaction remain consistent with each other.

**Cons**:
- **Performance Overhead**: Waiting for all participants to vote in the first phase and confirm in the second phase can lead to significant delays, especially in systems with high latency or many participants.
- **Blocking and Resource Locking**: Participants hold onto resources while they wait for the decision in the second phase, which can lead to resource locking and decrease system availability.
- **Failure Susceptibility**: The protocol can be vulnerable to failures, such as a coordinator crash or network issues, which might leave transactions in an uncertain state. This requires additional mechanisms to handle failures, such as timeouts and recovery procedures.

Given its strict and somewhat rigid nature, the Two-Phase Commit protocol is best used in environments where achieving a strict consistency model outweighs the performance penalties and potential decrease in availability. In modern distributed systems, alternatives like the Three-Phase Commit protocol or different consensus algorithms like Paxos or Raft are sometimes preferred due to their ability to handle node failures more gracefully.
