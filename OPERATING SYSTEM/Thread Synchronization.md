
Thread synchronization is the technique used to control how multiple threads access shared resources. Since threads run concurrently and share the same memory space, unsynchronized access can lead to incorrect results, data corruption, or unpredictable behavior. The main goal of synchronization is to ensure **data consistency**, **correct execution order**, and **safe access to shared resources**.

When multiple threads access shared data, the section of code that accesses this shared data is called a **critical section**. Synchronization mechanisms ensure that critical sections are executed safely.

---

## Why Synchronization Is Needed

Threads execute independently and can be paused or resumed at any time by the scheduler. This means two threads might try to read or write the same variable at the same time. Without synchronization:
- Updates can be lost
- Data can become inconsistent
- Program output can vary on each run

Synchronization prevents these problems by controlling thread execution.

---

## Mutex (Mutual Exclusion)

A mutex is a locking mechanism that allows **only one thread at a time** to enter a critical section. When a thread acquires a mutex, all other threads attempting to acquire the same mutex must wait until it is released.

The mutex ensures **exclusive access** to a shared resource. It is commonly used when a resource must never be accessed by more than one thread simultaneously, such as updating a shared variable or writing to a file.

Once the thread finishes its work, it releases the mutex, allowing another waiting thread to enter the critical section.

---

## Semaphore

A semaphore is a synchronization mechanism that controls access to a shared resource using a **counter**. Unlike a mutex, which allows only one thread, a semaphore can allow **multiple threads** to access a resource at the same time, depending on the counter value.

Each time a thread enters the critical section, the semaphore counter decreases. When the counter reaches zero, no more threads are allowed to enter. Threads must wait until the counter increases again.

Semaphores are commonly used when managing a fixed number of identical resources, such as database connections or thread pools.

---

## Event (Wait/Notify Mechanism)

The wait/notify mechanism is used for **coordination between threads**, rather than mutual exclusion. One thread can wait for a specific condition or event to occur, while another thread signals when that condition is met.

A waiting thread goes into a blocked state and releases any locks it holds. When another thread notifies or signals the event, the waiting thread wakes up and continues execution.

This mechanism is useful when threads must execute in a specific order, such as a producer waiting for a consumer to process data, or a worker thread waiting for a task to be assigned.

---

## Comparison of Synchronization Mechanisms

- A **mutex** provides strict mutual exclusion and is used when only one thread must access a resource.
- A **semaphore** allows controlled access by multiple threads using a counter.
- **Wait/notify** is used for coordination and ordering between threads, not direct resource protection.

Each mechanism serves a different purpose, and choosing the correct one depends on the nature of the shared resource and the required coordination between threads.

---

<!-- Image reference removed: Pasted image 20260103230808.png (image not found in repository) -->