
## How Operating Systems Allocate Memory

Memory allocation refers to how the operating system assigns portions of **main memory (RAM)** to different processes. Since multiple processes run at the same time and memory is limited, the OS must allocate memory efficiently while ensuring protection, isolation, and performance.

Over time, several memory allocation techniques have evolved, each solving problems of the previous ones.

---

## 1. Partitioned Memory Allocation

In partitioned allocation, main memory is divided into contiguous blocks called partitions. Each partition can hold exactly one process at a time.

Partitions can be either fixed-size or variable-size. In fixed partitioning, memory is divided beforehand into blocks of fixed sizes. In variable partitioning, memory blocks are created dynamically based on process size.

Because a process must fit entirely inside a single partition, this technique requires **contiguous memory allocation**. If the allocated partition is larger than the process, the unused space inside the partition is wasted. This wasted memory is known as **internal fragmentation**.

Partitioned allocation is simple to implement but inefficient for systems where processes have varying memory requirements.

---

## 2. Paged Memory Management

Paging was introduced to overcome the limitations of contiguous memory allocation.

In paging, a process’s logical (virtual) memory is divided into fixed-size blocks called **pages**. Physical memory (RAM) is also divided into fixed-size blocks of the same size called **frames**. A page can fit exactly into any frame.

The operating system maintains a **page table** for each process, which maps virtual page numbers to physical frame numbers. Because of this mapping, pages of a process can be placed anywhere in physical memory. The process no longer requires contiguous memory.

Paging completely eliminates **external fragmentation** and greatly reduces **internal fragmentation**. However, it introduces overhead in address translation, which is handled using hardware support like the MMU and TLB.

Paging is a **non-contiguous memory allocation technique** and is the foundation of modern memory management systems.

---

## 3. Segmented Memory Management

Segmentation divides a process into **logical units called segments**, such as code, data, stack, and heap. Each segment represents a meaningful part of the program and can be of different size.

The operating system uses a **segment table** to map each segment to its physical memory location. Each entry in the segment table contains a base address and a limit.

Segmentation improves logical organization and allows fine-grained protection and sharing. However, since segments are variable in size and must be placed contiguously, segmentation can suffer from **external fragmentation**.

Like paging, segmentation is also a **non-contiguous allocation technique**, but at the segment level rather than fixed-size blocks.

---

## 4. Segmentation with Paging

Segmentation with paging combines the strengths of both segmentation and paging.

First, a process is divided into logical segments (such as code, data, and stack). Then, each segment is further divided into fixed-size pages. Paging is applied within each segment.

This approach provides logical organization through segmentation and efficient physical memory usage through paging. It significantly reduces fragmentation while still supporting protection and sharing.

Modern operating systems internally use concepts similar to segmentation with paging.

---

## Fragmentation

### Internal Fragmentation

Internal fragmentation occurs when allocated memory is larger than what a process actually needs. The unused space lies **inside** the allocated block.

For example, if memory is allocated in blocks of 20 KB and a process requires only 18 KB, the remaining 2 KB is wasted as internal fragmentation.

Internal fragmentation is common in fixed-size allocation techniques like paging.

---

### External Fragmentation

External fragmentation occurs when free memory exists in small, scattered blocks throughout memory. Even if the total free memory is sufficient, a process may not be allocated memory because the free blocks are not contiguous.

External fragmentation mainly occurs in contiguous allocation techniques like partitioning and segmentation.

---

## Translation Lookaside Buffer (TLB)

Paging introduces a performance issue: translating a virtual address to a physical address requires accessing the page table in memory. This can slow down execution.

To solve this, systems use a **Translation Lookaside Buffer (TLB)**. The TLB is a small, fast cache that stores recent virtual-to-physical address translations.

When the CPU generates a virtual address, the MMU first checks the TLB. If the mapping is found, the physical address is obtained immediately. If not, the page table in memory is accessed, and the result is stored in the TLB for future use.

By reducing memory accesses, the TLB significantly improves performance.

---
## Multilevel Page Table

A multilevel page table is used when the virtual address space is very large. Instead of maintaining one large page table, the page table is divided into multiple levels.

Only the required portions of the page table are kept in memory. This greatly reduces memory usage and makes paging scalable for large address spaces.

Multilevel paging trades slightly increased lookup time for significant memory savings.

---

## Virtual Memory

Virtual memory is a memory management technique that allows a system to run programs larger than the available physical memory. It gives each process the illusion of having a large, continuous memory space.

Pages that are not actively needed are stored on disk and loaded into RAM only when required. This allows efficient multitasking and better utilization of physical memory.

Virtual memory provides isolation, protection, and flexibility while maximizing system performance.

---

## Implementing Virtual Memory

### Demand Paging

In demand paging, pages are loaded into memory only when they are actually needed. If a page is not present in memory and the process tries to access it, **a page fault occurs**. The operating system then loads the required page from secondary storage into memory.

A page replacement algorithm decides which page to remove if memory is full.

---

### Demand Segmentation

Demand segmentation works similarly to demand paging, but instead of pages, entire segments are loaded into memory when required. The choice of which segment to replace depends on a segment replacement strategy.

---

## Page Replacement Algorithms

A **page fault** occurs when a process tries to access a page that is not currently present in main memory (RAM). When this happens and memory is full, the operating system must decide **which page to remove** to make space for the required page. This decision is made using a **page replacement algorithm**.

---

### 1. Optimal Page Replacement (OPT)

Optimal page replacement removes the page that **will not be used for the longest time in the future**. This algorithm produces the **minimum possible number of page faults**, making it ideal for comparison.

However, it is **not implementable in real systems** because the operating system cannot predict future page references.

**Key idea:** Replace the page whose next use is farthest in the future.

---

### 2. FIFO (First-In-First-Out)

FIFO replaces the page that **entered memory first**, regardless of how frequently or recently it has been used.

This algorithm is simple to implement but can perform poorly because it ignores usage patterns. FIFO can also suffer from **Belady’s Anomaly**, where increasing the number of frames leads to more page faults.

**Key idea:** Oldest page is replaced first.

---

### 3. LRU (Least Recently Used)

LRU replaces the page that **has not been used for the longest time in the past**. It assumes that pages used recently are likely to be used again.

LRU is a practical approximation of the optimal algorithm and usually performs much better than FIFO. However, it requires tracking recent usage, which adds overhead.

**Key idea:** Replace the page least recently accessed.

---

### 4. LFU (Least Frequently Used)

LFU replaces the page that has been **used the fewest times** over a period of time. Each page maintains a usage count, and the page with the lowest count is removed.

LFU works well when access frequency is stable, but it may perform poorly if a page was heavily used in the past but is no longer needed.

**Key idea:** Replace the least frequently accessed page.

---

## Important Terms

- **Page Fault**: Occurs when a required page is not in main memory.
- **Frame**: Fixed-size block of physical memory.
- **Reference String**: Sequence of page numbers accessed by the CPU.
- **Belady’s Anomaly**: In FIFO, increasing frames can increase page faults.
- **OPT**: Theoretical best algorithm.
- **LRU**: Best practical approximation of OPT.

---

## Thrashing

Thrashing occurs when the system spends most of its time **swapping pages between RAM and disk** instead of executing processes. As a result, CPU utilization drops sharply and system performance becomes very poor.

Thrashing usually happens when too many processes compete for limited memory.

---

## Working Set Model

The working set of a process is the set of pages it has used recently, within a fixed time window Δ. The idea is that a process will keep using the same pages again and again for some time.

The operating system tries to keep all pages of a process’s working set in memory. If the system does not have enough frames to hold the working sets of all processes, pages are continuously swapped in and out, leading to **thrashing**.

To avoid thrashing, the total size of all working sets should not exceed the number of available memory frames.

---

## Local vs Global Page Replacement

In **local replacement**, a process can replace only its own pages. This prevents one process from affecting the performance of others and provides better isolation.

In **global replacement**, any process can replace any page in memory. This can improve overall system throughput but may cause one process to steal pages from another, increasing the risk of thrashing.

---
