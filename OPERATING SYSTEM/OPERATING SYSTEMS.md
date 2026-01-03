
## 1. What are operating systems?

An operating system (OS) is a program that provides an interface between the user and the computer hardware. It manages the system’s hardware and software resources and ensures that programs run smoothly and efficiently.

The core component of an operating system is the **kernel**. The kernel acts as a bridge between applications and the hardware such as the CPU, memory, and input/output devices. It has **direct access to the hardware** and is responsible for managing processes, memory, files, and networking. By controlling these critical operations, the kernel maintains the stability and performance of the system.



![image.png](https://eraser.imgix.net/workspaces/U3FxMvXaLCxEunY5uN5Y/TRP3lrZWmXVdfgNxuCQt6HBcjkJ3/image_87OJktsLPN--iNOZg4crm.png?ixlib=js-3.7.0 "image.png")



- **Batch OS** – Jobs executed in batches (e.g., early IBM systems).
- **Multiprogramming OS** – Several programs in memory share CPU.
- **Multitasking OS** – Multiple tasks executed apparently simultaneously.
- **Distributed OS** – Multiple machines share resources over a network.
- **Real-Time OS (RTOS)** – Guarantees deadlines (used in embedded systems).


## Multitasking

Multitasking is the ability of an operating system to run multiple tasks or processes at the same time. **The CPU switches rapidly between different processes**, giving each one a small amount of execution time. This creates the illusion that all programs are running simultaneously, even though a single CPU may be executing only one process at a time. Multitasking improves system efficiency and enhances user experience by allowing applications like browsers, music players, and editors to run together smoothly.

## Multiprogramming

Multiprogramming is an operating system technique where multiple programs are kept in the main memory at the same time. **When one program is waiting for input/output operations, the CPU switches to another program instead of staying idle.** This maximizes CPU utilization and improves overall system throughput. Unlike multitasking, multiprogramming mainly focuses on efficient use of the CPU rather than user interaction.

## Distributed Operating System

A distributed operating system manages a group of independent computers and makes them appear as a single unified system to the user. These computers communicate and coordinate with each other through a network. The operating system handles resource sharing, process execution, and data management across multiple machines. Distributed systems improve reliability, scalability, and performance, as tasks can be shared among different computers instead of relying on a single system.


---
## 2. How do users access computer resources?

1) User mode and kernel mode are two execution modes used by an operating system to protect system resources. In user mode, a process can only access the data and memory that belong to the user application. It cannot directly access hardware or perform critical operations, which helps prevent system crashes and misuse of resources.

2) Kernel mode has full access to the computer’s hardware and all system resources. Processes running in this mode can execute privileged instructions such as input/output operations, memory management, process control, and device management. Most applications normally run in user mode. Whenever an application needs to perform an operation that requires kernel privileges, it makes a system call. **A system call is a controlled request that transfers execution from user mode to kernel mode so that the operating system can safely perform the required task**.


<!-- Image reference removed: Pasted image 20260103214048.png (image not found in repository) -->


---
## Kernel Architectures

### a) Monolithic Kernel
In a monolithic kernel, all operating system services run in **kernel mode**. This includes process management, memory management, file systems, device drivers, and system calls. Since all components operate in the same address space, communication between them is fast, resulting in high performance. However, a failure in any one component can crash the entire system. A common example of a monolithic kernel is **Linux**.

### b) Microkernel
In a microkernel architecture, only the most essential services such as inter-process communication (IPC), basic scheduling, and minimal memory management run in **kernel mode**. Other services like device drivers, file systems, and network management run in **user space**. This design improves system stability and security because failures in user-space services do not crash the kernel. However, frequent communication between user space and kernel space can introduce performance overhead. **Minix** is a well-known example of a microkernel-based operating system.

### c) Hybrid Kernel
A hybrid kernel combines features of both monolithic and microkernel architectures. It keeps **performance-critical services** in kernel mode while moving less critical components to user space. This approach aims to balance performance, stability, and modularity. Hybrid kernels offer better reliability than monolithic kernels while avoiding some performance costs of microkernels. Examples of operating systems using a hybrid kernel architecture include **Windows and macOS.**

<!-- Image reference removed: Pasted image 20260103214416.png (image not found in repository) -->



## A) System Call

A system call is a controlled mechanism through which a program running in user mode requests a service from the operating system’s kernel. Since user-mode programs are not allowed to directly access hardware or critical system resources, they must rely on system calls to perform operations such as file access, process creation, memory allocation, and device communication. **When a system call is made, control is transferred from user mode to kernel mode, allowing the operating system to safely execute the requested operation and then return control back to the user program**.

## B) Interrupt

**An interrupt is a signal that temporarily halts the CPU’s current execution so it can respond to an important event**. Once the interrupt is handled, the CPU resumes execution from where it was interrupted. Interrupts allow the system to react immediately to events instead of continuously checking for them.

Interrupts can be generated by hardware, such as a keyboard input, mouse movement, or disk operation, or by software, such as a system call or an exception. By using interrupts, the operating system ensures efficient CPU utilization and quick response to real-time events, making the system both efficient and responsive.

## C) I/O Management

I/O management is the responsibility of the operating system to control and coordinate input and output devices efficiently. It ensures smooth data transfer between hardware devices and applications while optimizing performance.

**Spooling** is a technique where I/O jobs are placed in a queue and processed sequentially, such as in a print spooler. **Buffering** uses temporary memory to hold data during transfer, helping handle speed differences between devices. **Caching** stores frequently accessed data in faster memory to reduce access time. **Device drivers** act as intermediaries between the operating system and hardware devices, allowing the OS to communicate with different devices in a uniform manner.

---
## What is the difference between processes and threads?


| **Aspect** | **Process** | **Thread** |
| ----- | ----- | ----- |
| **Definition** | A process is an independent program in execution with its own memory space. | A thread is a smaller unit of a process that shares the same memory and resources. |
| **Memory** | Each process has a separate memory space. | Threads within the same process share memory and data. |
| **Communication** | Processes communicate through inter-process communication (IPC), which is slower. | Threads communicate easily since they share memory. |
| **Creation Overhead** | Creating a process is more expensive (requires more system resources). | Creating a thread is lighter and faster. |
| **Failure Impact** | If one process crashes, others are usually unaffected. | If one thread crashes, it can affect the entire process. |

**Read more at [Process Vs Threads](Process%20Vs%20Threads.md)**

---
## States of a Process

A process goes through several states during its lifetime. These states describe the current status of the process and help the operating system manage CPU scheduling and resource allocation. In an extended process model, a process can exist in the following seven states.

**New**:  
In this state, the process is being created. The operating system initializes the process control block (PCB), allocates required resources, and prepares the process to be admitted into the ready queue.

**Ready**:  
The process is loaded into main memory and is ready to execute, but it is waiting for CPU allocation. The process has all required resources except the CPU and is waiting in the ready queue to be scheduled by the CPU scheduler.

**Running**:  
In this state, the process is currently executing instructions on the CPU. At any given time, a single CPU core can execute only one process. The running process may move to another state due to completion, interruption, or resource request.

**Waiting (or Blocked)**:  
The process enters the waiting state when it cannot continue execution until a specific event occurs. This typically happens when the process requests I/O operations, waits for user input, or waits for a resource to become available.

**Terminated (or Completed)**:  
The process enters this state after it finishes execution or is forcibly terminated due to an error or external signal. The operating system releases all resources held by the process, and its PCB is removed.

**Suspended Ready**:  
In this state, the process is ready to execute but has been temporarily removed from main memory and placed in secondary storage. This usually occurs due to memory pressure or when the system needs to free up memory. Once memory becomes available, the process is moved back to the ready state.

**Suspended Blocked**:  
The process is suspended while it is waiting for an event or resource. Even if the required event occurs, the process cannot move to the ready state until it is brought back into main memory.

<!-- Image reference removed: Pasted image 20260103220904.png (image not found in repository) -->

---
## Context Switching

Context switching is the process of switching the CPU from one process or thread to another. When a context switch occurs, the operating system saves the current process’s state, such as the program counter and CPU registers, and then loads the saved state of the next process so it can continue execution from where it stopped.

Context switching happens when a running process finishes its allocated CPU time, when a higher-priority process needs to run, or when the current process is waiting for input/output operations. It also occurs during interrupts or system calls. Context switching allows the operating system to support multitasking by enabling multiple processes to share the CPU efficiently.

---
## Daemon Process

A daemon process is a background process that runs without user interaction. It usually starts when the system boots and runs until shutdown. Daemon processes do not have a controlling terminal and are mainly used to provide system services.

Examples include web servers, schedulers, and log management services.

---
## Zombie Process

A zombie process is a process that has finished execution but still remains in the process table. This happens because the parent process has not yet collected the child’s exit status using the `wait()` system call.

Zombie processes do not use CPU or memory but occupy an entry in the process table.

To remove zombie processes, the parent must call `wait()`. If the parent process terminates, the zombie is adopted by the `init` process, which automatically cleans it up.

---
## Orphan Process

An orphan process is a process whose parent has terminated before the child finishes execution. The operating system automatically assigns the orphan process to the `init` process (PID 1).

The `init` process becomes the new parent and collects the orphan’s exit status after it finishes, preventing zombie processes.

---
## Important Process-Related System Calls

### fork()
The `fork()` system call is used to create a new process. It creates a child process that is an exact copy of the parent process. Both processes continue execution from the next instruction after `fork()`.

- Returns **0** in the child process  
- Returns **child PID** in the parent process  

---
### exec()
The `exec()` family of system calls replaces the current process’s memory with a new program. The process ID remains the same, but the program being executed changes.

Used when a process wants to run a different program.

---
### wait()
The `wait()` system call is used by a parent process to wait for its child process to finish execution. It also allows the parent to collect the child’s exit status, preventing zombie processes.

---
### exit()
The `exit()` system call terminates the current process and returns control to the parent process.

---
## Race Condition

A race condition happens when two or more processes or threads try to access and modify shared data at the same time. The final result depends on which one runs first. If proper synchronization is not used, this can cause incorrect or inconsistent results.

For example, if two threads update the same variable simultaneously, the final value may become wrong. In short, a race condition is caused by unsynchronized access to shared resources.

---

## Inter-Process Communication (IPC)

Processes cannot directly share data because each process has its own separate memory space. To communicate safely, the operating system provides mechanisms called Inter-Process Communication (IPC).

Pipes allow data to flow in one direction, usually between related processes. Named pipes are similar but allow communication between unrelated processes. Message queues let processes exchange messages through an operating-system-managed queue. Shared memory allows multiple processes to access the same memory area and is the fastest IPC method, but it requires synchronization to avoid race conditions. **Semaphores** are used to control access to shared resources, and **sockets** enable communication between processes on the same machine or across different machines over a network.

In short, IPC allows processes to exchange data and coordinate their execution safely.

Read More About Thread Sync at [Thread Synchronization](Thread%20Synchronization.md)

---
## 9. How does the CPU schedule processes?
There are several CPU scheduling algorithms in order to achieve maximum CPU utilization:

1. **First Come First Serve (FCFS)**: Allocate resources to a process within the ready queue that requests the CPU first. It is a **non-preemptive algorithm** (the scheduled process will run until completed or blocked).
   
2. **Shortest Job First (SJF)**: Allocate resources to a process within the ready queue that has shortest execution time. It is a **non-preemptive algorithm**. Besides, there is also a longest job first (LJF) scheduling algorithm.
   
3. **Shortest Remaining Time First (SRTF)**: Allocate resources to a process within the ready queue that has shortest remaining execution time. **It is a preemptive algorithm **(the scheduled process can be preempted while a higher priority process enters). There is also a longest remaining time first (LRTF) scheduling algorithm.
   
4. **Round Robin**: Each process is allocated to a given **time called time slice** and executes until the time runs out.
   
5. **Priority Based**: Each process is assigned with a **given priority.** The higher the priority, the earlier to be selected.
   
6. **Multilevel Queue**: Processes are allocated in different queues in terms of their priority. Processes in lower level queues are allowed to execute until the processes in higher level queues are completed.
   
7. **Multilevel Queue Feedback**: This is the scheduling algorithm used in the UNIX system, which allows processes moving between each level queue. The process will be moved to the lower level queue if it costs too much execution time.


**MLFQ  is better because it adapts** to how processes behave. Interactive or short tasks get quick response by staying in high-priority queues, while long CPU-bound tasks gradually move down so they don’t block everything else. This prevents starvation, improves responsiveness, and gives a good balance between interactive and batch performance. Multilevel queue is static, but **MLFQ** is dynamic


## Scheduling Criteria (Performance Metrics)

The operating system uses several criteria to evaluate how good a scheduling algorithm is.

**CPU Utilization** refers to keeping the CPU as busy as possible so that it is not idle unnecessarily.

**Throughput** is the number of processes completed in a given amount of time. Higher throughput means more work is done efficiently.

**Turnaround Time** is the total time taken by a process from submission to completion.

**Waiting Time** is the amount of time a process spends waiting in the ready queue before getting CPU time.

**Response Time** is the time between submitting a request and getting the first response. This is especially important in interactive systems.

---

## Types of Schedulers

The operating system uses different schedulers to manage processes at different stages.

### Long-Term Scheduler (Admission Scheduler)

The long-term scheduler decides **which processes should be admitted into main memory** from the job pool on disk. It controls the **degree of multiprogramming**, meaning how many processes are allowed in memory at the same time. This scheduler runs **infrequently**.

Example: Selecting a few jobs from disk and loading them into memory.

---

### Medium-Term Scheduler (Swapper)

The medium-term scheduler temporarily **suspends and resumes processes** to manage memory efficiently. It performs **swapping**, which means moving processes between main memory and secondary storage.

It is used when memory is low and the system needs to free space. This scheduler runs **occasionally**.

Example: Suspending a process to free memory and resuming it later.

---

### Short-Term Scheduler (CPU Scheduler)

The short-term scheduler decides **which ready process will execute next on the CPU**. It runs **very frequently** and directly affects system performance and responsiveness.

This scheduler is responsible for CPU allocation and context switching.

Example: Choosing the next process from the ready queue to run on the CPU.

---
## Primary Memory (Internal Memory)

Primary memory consists of memory components that are **directly accessible by the CPU**. It is fast but limited in size.

This includes CPU registers, cache memory, and **main memory (RAM)**. Registers and cache are the fastest but very small, while main memory is larger but comparatively slower. Programs must be loaded into main memory before they can be executed by the CPU.

**Primary memory is volatile, meaning its contents are lost when the system is powered off.**

---

## Secondary Memory (External Memory)

Secondary memory consists of storage devices that are **not directly accessed by the CPU** and are accessed through input/output operations.

Examples include hard disks, SSDs, and optical disks. Secondary memory is much larger and cheaper than primary memory but significantly slower. It is used to store programs and data permanently.

**The operating system moves data between secondary memory and primary memory as needed, allowing systems to run programs larger than the available RAM.**

---

## Virtual Address and Physical Address

Modern operating systems use **virtual memory**, which means programs do not directly access physical memory.

A **virtual address** is the address generated and used by a program. When a program uses a pointer, accesses an array, or refers to a variable, it is using virtual addresses. These addresses are created and managed by the operating system and give the illusion that each process has its own continuous block of memory.

A **physical address** is the actual location in main memory (RAM) where the data is stored. Physical memory hardware understands only physical addresses.

The translation from virtual address to physical address is performed by a hardware component called the **Memory Management Unit (MMU)**, with help from data structures maintained by the operating system.

---

## Intuitive Understanding

You can think of a virtual address as a **logical or fake address** that a program sees and uses. It is safe, isolated, and specific to the process.

A physical address is the **real address in RAM** where the data actually exists. Programs never see or use physical addresses directly.

This separation allows the operating system to provide memory protection, process isolation, efficient memory usage, and the ability to run multiple programs simultaneously without conflicts.

Read more about **[Memory Allocation & Virtual Memory](Memory%20Allocation%20%26%20Virtual%20Memory.md)**

---
## 19. What is deadlock in operating systems?

Deadlock is a situation when more than two processes are waiting for the resource holding by each other, but no one is going to release first.

Deadlock will appear if the system satisfies all of the following conditions:

1. **Mutual exclusion**: Only one process is allowed to access at a time.
2. **Hold & wait**: A process is holding a resource that might be required by others, and also waiting for resources holding by others.
3. **No preemption**: A resource cannot be accessed by other processes unless the owner process releases it.
4. **Circular wait**: Each of the processes is waiting for the resource holding by another process.


![image.png](https://eraser.imgix.net/workspaces/U3FxMvXaLCxEunY5uN5Y/TRP3lrZWmXVdfgNxuCQt6HBcjkJ3/image_UGIM0C5-Sqnbc0WS5wOig.png?ixlib=js-3.7.0 "image.png")




Read more about deadlock at [Deadlock and Synchronization Problems](Deadlock%20and%20Synchronization%20Problems.md)

---
# File System (Simplified Notes)

## Directory Structures

A directory structure defines how files are organized on disk.

**Single-Level Directory**  
All files are stored in one directory. It is simple but causes name conflicts and poor organization.

**Two-Level Directory**  
Each user has their own directory. This avoids name conflicts and supports multi-user systems.

**Tree-Structured Directory**  
Files are organized hierarchically using folders and subfolders. This is the most common structure used in modern operating systems.

**Acyclic Graph (DAG) Directory**  
Allows files or directories to be shared using links, but cycles are not allowed.

**Quick summary:**  
Single = simple, Two-level = multi-user, Tree = hierarchy, DAG = sharing.

---

## File System Implementation (High-Level)

A file system uses several components to store and manage files.

- **Boot Block** stores information needed to boot the operating system.
- **Superblock** contains metadata about the file system, such as size and free space.
- **Inode Table** stores information about each file (size, permissions, data locations).
- **Directory Structure** maps file names to inodes.
- **Data Blocks** store the actual file contents.

Modern file systems like ext4 and NTFS use **inodes and journaling** to improve reliability.

---

## File System Management

The file system provides a way for users and programs to create, read, write, and organize files on storage devices.

### File Access Methods

**Sequential Access**  
Files are accessed in order, one block after another.

**Direct (Random) Access**  
Files can be accessed directly at any location.

**Indexed Access**  
Uses an index to quickly locate file blocks.

---

### File Allocation Methods

**Contiguous Allocation**  
Files are stored in consecutive disk blocks. Fast access but causes external fragmentation.

**Linked Allocation**  
Each block points to the next block. No fragmentation but slow random access.

**Indexed Allocation**  
An index block contains pointers to all file blocks. Supports fast random access with some overhead.

---

## Disk Scheduling (Simplified)

Disk scheduling decides the order in which disk I/O requests are handled to reduce disk head movement.

### Performance Terms
- **Seek Time**: Time to move disk head.
- **Rotational Latency**: Waiting for disk rotation.
- **Transfer Time**: Time to transfer data.

**Access Time = Seek Time + Rotational Latency + Transfer Time**

---

### Disk Scheduling Algorithms

**FCFS (First Come First Serve)**  
Requests are handled in arrival order. Simple but inefficient.

**SSTF (Shortest Seek Time First)**  
Serves the closest request to reduce seek time. Can cause starvation.

**SCAN (Elevator Algorithm)**  
Disk head moves in both directions like an elevator. Fair and predictable.

**C-SCAN**  
Disk head moves in one direction only. Provides uniform waiting time.

**LOOK / C-LOOK**  
Optimized versions of SCAN that stop at the last request instead of the disk end.

---

# System Security and Protection (Must-Know Basics)

## What is System Security?

System security protects the system from unauthorized access, misuse, and attacks, while ensuring data confidentiality, integrity, and availability.

---

## Protection vs Security

- **Protection** controls access to system resources.
- **Security** protects the system from external and internal threats.

---

## Access Control

Operating systems control who can access resources using:
- User authentication (login, passwords)
- File permissions (read, write, execute)
- Access control lists (ACLs)

---

## Authentication

Authentication verifies the identity of a user using:
- Passwords
- Biometrics
- Security tokens

---

## Common Security Threats

- **Malware** (virus, worm, trojan)
- **Unauthorized access**
- **Data leakage**
- **Denial of Service (DoS)**

---

1) Read more about booting of system at [Boot Process in Operating Systems](Boot%20Process%20in%20Operating%20Systems.md)








