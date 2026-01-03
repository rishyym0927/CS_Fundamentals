## Process

A process is an independent program in execution. It represents a running instance of a program along with all the resources required to execute it. Each process has its own **virtual address space**, which includes its code segment, data segment, heap, and stack. This isolation ensures that one process cannot directly access or modify the memory of another process, providing strong protection and fault isolation.

The operating system maintains a data structure called the **Process Control Block (PCB**) for each process. The PCB stores important information such as the process state, program counter, CPU registers, scheduling information, and memory management details. Because a process owns its resources, creating and managing processes requires significant system overhead.

---
## Thread

A thread is the smallest unit of execution within a process. A process may contain one or more threads. All threads within the same process share the same address space, code, heap, and global variables. **However, each thread has its own stack, program counter, and register set.**

Threads are designed to enable concurrent execution within a process. Since threads share memory, communication between them is fast and does not require special mechanisms. However, this shared access also introduces challenges such as race conditions and data inconsistency if proper synchronization is not used.

---
## Address Space

An address space refers to the range of memory addresses that a program or process is allowed to access. It defines all the possible memory locations a process can use during its execution. The address space includes different regions such as the code segment, data segment, heap, and stack.

Each process is given its own address space by the operating system. This separation ensures that one process cannot directly read or modify the memory of another process, providing safety, security, and stability in the system.

---

## Virtual Address Space

A virtual address space is a logical view of memory presented to a process. Instead of accessing physical memory directly, a process uses virtual addresses, which are mapped to physical memory locations by the operating system and hardware (using the Memory Management Unit).

**The virtual address space makes it appear as if each process has a large, continuous block of memory starting from address zero. In reality, the physical memory may be fragmented and shared among many processes**. This abstraction simplifies programming and allows features such as memory protection, efficient memory usage, and process isolation.

Each process has its own virtual address space, independent of other processes, even if multiple processes are running the same program.

---

## Virtual Address Space Layout

A typical virtual address space of a process is divided into multiple regions:

- The **text (code) segment**, which contains the executable instructions.
- The **data segment**, which stores global and static variables.
- The **heap**, which is used for dynamic memory allocation.
- The **stack**, which stores function calls, local variables, and return addresses.

The operating system manages these regions and controls how they are mapped to physical memory.

---

## Process Control Block (PCB)

The Process Control Block (PCB) is a data structure maintained by the operating system to store all the information required to manage a process. Every process in the system has exactly one PCB.

The PCB contains essential details such as the process identifier, current state of the process, program counter, CPU registers, scheduling information, and memory management data. It also stores information about open files, I/O status, and accounting details.

The operating system uses the PCB during context switching to save the state of a process when it is not running and to restore it when the process resumes execution.

---

## Relationship Between Address Space and PCB

The PCB acts as the control center for a process, while the address space defines where the process can operate in memory. Information about the process’s virtual address space, such as page tables or memory mappings, is referenced by the PCB. Together, they allow the operating system to track, schedule, protect, and manage processes efficiently.

---
## Address Space and Memory Management

Each process operates in its own virtual address space, which is isolated from other processes by the operating system and hardware support. This isolation prevents unintended interference between processes and improves system reliability.

Threads within a process do not have separate address spaces. They operate within the same memory space and can freely access shared data. Only the stack and CPU registers are private to each thread. This design makes threads lightweight but increases the responsibility of the programmer to ensure correct synchronization.

---

## Context Switching

Context switching is the mechanism by which the operating system switches the CPU from one execution unit to another.

A process context switch involves saving and restoring the entire process state, including memory mappings, page tables, and kernel data structures. This makes process context switching relatively expensive.

A thread context switch is more efficient because threads within the same process share the same address space. Only the thread-specific context, such as registers and stack pointers, needs to be saved and restored.

---

## CPU Scheduling

The operating system schedules CPU time at the thread level. Each thread is treated as an independent schedulable entity by the scheduler. This allows multiple threads from the same process to run in parallel on multi-core systems.

Processes act as containers for resources, while threads represent the actual units of execution that compete for CPU time.

---

## Communication Mechanisms

Communication between processes requires explicit inter-process communication (IPC) mechanisms because processes do not share memory by default. Common IPC mechanisms include pipes, message queues, shared memory, and sockets.

Threads communicate by directly accessing shared memory within the same process. This eliminates the need for IPC but requires synchronization mechanisms such as mutexes, semaphores, or condition variables to maintain data consistency.

---

## Synchronization and Concurrency

Because threads share memory, concurrent access to shared data can lead to problems such as race conditions, deadlocks, and inconsistent states. Synchronization techniques are essential to control access to shared resources.

Processes naturally avoid many of these issues due to memory isolation. However, synchronization is still required when processes communicate using shared resources or IPC mechanisms.

---

## Creation and Resource Overhead

Creating a process involves allocating a new address space, initializing kernel data structures, and loading the program into memory. This makes process creation relatively expensive in terms of time and system resources.

Creating a thread requires fewer resources, as the address space is already available. Only thread-specific structures such as the stack and thread control block need to be created, making threads faster and more efficient to create.

---

## Fault Isolation and Reliability

If a process terminates or crashes, the operating system can safely reclaim its resources without affecting other processes. This strong isolation improves system reliability.

If a thread fails within a process, it can corrupt shared memory or destabilize the entire process. As a result, thread-level failures are more difficult to isolate and recover from.

---

## Kernel-Level and User-Level Threads

Kernel-level threads are managed directly by the operating system. The kernel schedules these threads and allows true parallel execution on multi-core processors.

User-level threads are managed by user-space libraries without direct kernel involvement. While they are faster to create and manage, they may not fully utilize multi-core systems and can be blocked by system calls.

Modern operating systems primarily rely on kernel-level threads for efficient and scalable execution.

---

## Practical Usage

Processes are commonly used when strong isolation, security, and fault tolerance are required. Threads are preferred when tasks share data heavily and require high performance and responsiveness.

Most modern applications use a combination of processes and threads to balance performance, safety, and scalability.

---
## Why Use `fork()` Instead of Threads?

We use `fork()` instead of threads when we need **strong isolation, safety, and independent execution**.

A process created using `fork()` has its **own separate address space**, so a failure in the child process does not affect the parent. This makes processes safer than threads, which share memory and can corrupt each other’s data if something goes wrong.

`fork()` is also used when a process needs to **run a completely different program**, which is done using `fork()` followed by `exec()`. Threads cannot easily replace the entire program image like this.

---

## When to Use `fork()`

Use `fork()` when:
- You need **process isolation** and fault tolerance
- A child process may **crash or misbehave**
- You want to **run another program** (`fork + exec`)
- Security and stability are more important than performance
- Building servers that handle requests in separate processes

Examples:
- Web servers creating worker processes
- Shells running external commands
- System services and daemons

---

## When to Use Threads Instead

Threads should be used when:
- Tasks need to **share data frequently**
- High performance and low overhead are required
- Tasks are tightly related
- Fast context switching is important

Examples:
- Multithreaded applications
- GUI applications
- In-process task parallelism

---

