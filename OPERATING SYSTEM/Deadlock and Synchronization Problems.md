## Deadlock

A deadlock is a situation in which a set of processes are permanently blocked because each process is waiting for a resource that is held by another process in the same set. Since none of the processes release their resources, the system cannot make progress.

Deadlocks typically occur in systems where processes compete for multiple shared resources.

<!-- Image reference removed: Pasted image 20260103232338.png (image not found in repository) -->

---
## Necessary Conditions for Deadlock

A deadlock can occur **only if all four of the following conditions hold simultaneously**:

**Mutual Exclusion**  
At least one resource must be held in a non-shareable mode, meaning only one process can use it at a time.

**Hold and Wait**  
A process is holding at least one resource while waiting to acquire additional resources held by other processes.

**No Preemption**  
Resources cannot be forcibly taken from a process; they must be released voluntarily.

**Circular Wait**  
A circular chain of processes exists where each process is waiting for a resource held by the next process in the chain.

If any one of these conditions is eliminated, deadlock cannot occur.

---

## Handling Deadlock

Operating systems handle deadlock using one of the following strategies:

### Deadlock Prevention and Avoidance

Deadlock prevention works by **eliminating at least one of the four necessary conditions**, ensuring that deadlock can never occur.

Deadlock avoidance allows all four conditions but **carefully checks each resource request** to ensure the system never enters an unsafe state. Banker’s Algorithm is a classic example.

---

### Deadlock Detection and Recovery

In this approach, deadlock is allowed to occur. The system periodically checks for deadlock using detection algorithms. Once detected, the system recovers by terminating or preempting one or more processes to break the deadlock.

---

### Ignoring Deadlock

Some systems ignore deadlock entirely, assuming it is rare. If deadlock occurs, the system is restarted. This approach is used in general-purpose operating systems where deadlocks are infrequent.

---

## Critical Section Problem

A critical section is a part of a program where shared resources are accessed. To avoid race conditions and deadlocks, the following conditions must be satisfied:

**Mutual Exclusion** ensures only one process executes the critical section at a time.  
**Progress** ensures that processes not in the critical section do not block others unnecessarily.  
**Bounded Waiting** ensures that every process gets a chance to enter the critical section within a finite time.

---

## Classical Synchronization Problems

### Producer–Consumer Problem

In this problem, a producer generates data and places it in a shared buffer, while a consumer removes data from the buffer. The buffer has limited capacity.

The challenge is to prevent the producer from adding data when the buffer is full and prevent the consumer from removing data when the buffer is empty. At the same time, race conditions must be avoided.

This problem is solved using a combination of **semaphores** (to track empty and full slots) and a **mutex** (to ensure exclusive access to the buffer).

---

### Dining Philosophers Problem

This problem models multiple processes competing for multiple shared resources. Philosophers sit at a table and need two chopsticks to eat.

Deadlock can occur if each philosopher picks up one chopstick and waits for the other. Starvation may also occur if a philosopher never gets both resources.

Solutions focus on breaking circular wait, such as limiting the number of philosophers eating at once or enforcing an order on resource acquisition.

---

### Readers–Writers Problem

In this problem, multiple readers and writers access a shared data structure. Readers can access the data simultaneously, but writers require exclusive access.

The challenge is to maximize concurrency while preventing data inconsistency and starvation. Solutions use locks or semaphores with different priority strategies for readers and writers.

---

## Deadlock Avoidance: Banker’s Algorithm

Deadlock avoidance ensures the system never enters an unsafe state.

A system is in a **safe state** if there exists an order in which all processes can complete using the available resources.

### Banker’s Algorithm (Idea)

The operating system maintains information about:
- Available resources
- Maximum resources each process may need
- Currently allocated resources
- Remaining resource needs

Before granting a request, the system simulates allocation and checks whether all processes can still complete. If yes, the request is granted; otherwise, it is denied.

---
