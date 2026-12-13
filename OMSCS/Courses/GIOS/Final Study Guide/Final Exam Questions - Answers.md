---
tags: OMSCS, GIOS, StudyGuide, Final
---
# GIOS Final Exam Review: Detailed Answers (P3 + P4)

Answers to the official final-exam review questions, grouped by lesson. Each section links to its condensed guide.

**Contents:**
[P3L1](#p3l1-scheduling) · [P3L2](#p3l2-memory-management) · [P3L3](#p3l3-inter-process-communication) · [P3L4](#p3l4-synchronization-constructs) · [P3L5](#p3l5-io-management) · [P3L6](#p3l6-virtualization) · [P4L1](#p4l1-rpc) · [P4L2](#p4l2-distributed-file-systems) · [P4L3](#p4l3-distributed-shared-memory) · [P4L4](#p4l4-datacenter-technologies)

---

## P3L1 Scheduling
*Guide: [P3L1 Scheduling](P3L1%20Scheduling.md)*

### 1. How does scheduling work? What are the basic steps and data structures?
The **CPU scheduler** decides which task in the **ready queue (runqueue)** runs next on a CPU. On a multi-CPU system it also decides *which* CPU.

**When it runs:**
- The CPU becomes idle (the running task blocked on I/O, waited on a lock, or exited).
- A new task becomes ready (an I/O completed, an interrupt woke a thread, a thread was created).
- The running task's **timeslice expires** (a timer interrupt).

**Steps:**
1. The current task stops running (it blocks, yields, or is preempted by a timer interrupt).
2. The kernel saves its context (registers, PC, SP) in the task's control block (PCB/TCB).
3. If the task is still runnable, it goes back into the runqueue.
4. The scheduler applies its **policy** to pick the next task from the runqueue.
5. **Dispatch:** context-switch to the chosen task (restore its registers, switch the address space and page table register if it's a different process), enter user mode, and jump to its saved PC.

**Data structures:** the **runqueue** is only *logically* a queue. Its structure is tightly coupled to the policy:
- FCFS → a FIFO queue
- SJF → a list ordered by run time, or a balanced tree
- Priority → one queue per priority level, or a tree ordered by priority
- MLFQ → several queues with different timeslices
- Linux O(1) → two arrays (active and expired) of 140 priority lists plus a bitmap
- Linux CFS → a red-black tree ordered by `vruntime`
- Multi-CPU → **per-CPU runqueues** plus load balancing

### 2. What are the overheads of scheduling? Short vs. long timeslices?
**Overheads:** every preemption costs the timer interrupt, running the scheduler itself, and the **context switch** (saving and restoring state, possibly switching the address space and losing cache and TLB contents). This time does no useful work. **Rule of thumb: the timeslice must be much larger than the context switch time.**

| | Short timeslices (frequent preemption) | Long timeslices (infrequent preemption) |
|---|---|---|
| ✅ | Better responsiveness; short tasks finish sooner; I/O-bound tasks get the CPU quickly, issue their next I/O and keep devices busy | Less switching overhead → higher CPU utilization and throughput |
| ❌ | More overhead; worse cache locality | Worse wait time and responsiveness; I/O requests start later |
| Who benefits | **I/O-bound / interactive** tasks | **CPU-bound** (batch) tasks |

- I/O-bound tasks usually block before their slice ends, so a long slice hardly affects them. What hurts them is a long slice given to a *CPU-bound* task they're waiting behind.
- In a **mix**, short slices let I/O tasks interleave, which keeps both the CPU and the devices busy. That's why MLFQ gives different slices to different kinds of tasks.

### 3. Compute metrics for a workload under a scheduling discipline
**Definitions** (all tasks arrive at t = 0 unless stated):
- **Throughput** = number of tasks ÷ time until the last task completes
- **Avg. completion time** = mean of each task's finish time
- **Avg. wait time** = mean time from arrival until each task *first* starts running
- **CPU utilization** = useful run time ÷ (run time + overhead)

**Example 1, run to completion.** T1 = 1 s, T2 = 10 s, T3 = 1 s, arriving in the order T1, T2, T3:

| Policy | Order | Throughput | Avg. completion | Avg. wait |
|---|---|---|---|---|
| FCFS | T1, T2, T3 | 3/12 = **0.25 tasks/s** | (1 + 11 + 12)/3 = **8 s** | (0 + 1 + 11)/3 = **4 s** |
| SJF | T1, T3, T2 | 3/12 = **0.25** | (1 + 2 + 12)/3 = **5 s** | (0 + 1 + 2)/3 = **1 s** |

SJF doesn't change throughput, but it minimizes average completion and wait time.

**Example 2, timeslicing with overhead.** Two CPU-bound tasks of 10 s each, with a 0.1 s context switch:

| Timeslice | Total time | Throughput | Avg. wait | Avg. completion |
|---|---|---|---|---|
| 1 s | 20 + 19 × 0.1 = 21.9 | 2/21.9 = **0.091** | (0 + 1.1)/2 = **0.55 s** | (20.8 + 21.9)/2 = **21.35 s** |
| 5 s | 20 + 3 × 0.1 = 20.3 | 2/20.3 = **0.098** | (0 + 5.1)/2 = **2.55 s** | (15.2 + 20.3)/2 = **17.75 s** |
| ∞ (FCFS) | 20 | 2/20 = **0.1** | (0 + 10)/2 = **5 s** | (10 + 20)/2 = **15 s** |

For CPU-bound tasks, a longer slice gives better throughput and completion time but worse wait time.

**Example 3, CPU utilization quiz.** 10 I/O-bound tasks, each running 1 ms and then blocking, plus 1 CPU-bound task, with 0.1 ms per context switch.
1. Find one **recurring interval** in which every task runs once.
2. Add the useful run time and the switch overhead inside it.

- **1 ms slice:** running = 10 × 1 + 1 = 11 ms; overhead = 11 × 0.1 = 1.1 ms → 11/12.1 ≈ **91%**
- **10 ms slice:** running = 10 × 1 + 10 = 20 ms; overhead = 1.1 ms → 20/21.1 ≈ **95%**

(The I/O tasks block after 1 ms either way, so only the CPU-bound task's slice changes.)

**Exam tips:**
- Draw a timeline (Gantt chart).
- Put a context switch between every pair of consecutive slices, but **not after the last one**.
- With I/O phases, a task that's blocked doesn't use the CPU, so another task can run in that gap.

### 4. MLFQ: motivation and queues; vs. O(1); why CFS?
**Motivation:** we want short slices for I/O-bound tasks and long slices for CPU-bound tasks, but the scheduler **doesn't know in advance** which kind a task is, and a task's behavior can change over time. MLFQ *learns* this from feedback.

**Structure and movement:**
- Several queues. The **top** queue has the highest priority and the shortest slice (e.g. 8 ms); lower queues have lower priority and longer slices (16 ms, …, down to FCFS at the bottom).
- New tasks start in the **top** queue.
- A task that **uses its whole slice** looks CPU-bound → it's **pushed down** a level.
- A task that **gives up the CPU early** (blocks on I/O) **stays** in its queue, and a task in a lower queue that starts behaving that way can be **boosted back up**.
- The scheduler always runs tasks from the highest non-empty queue. It differs from a plain priority queue because of this **feedback** (tasks move between levels) and because each level has a different slice.

**Linux O(1) scheduler:**
- 140 priority levels: 0–99 real-time, 100–139 timesharing (default 120, nice −20…+19).
- Slice length depends on priority: higher priority gets a longer slice.
- **Feedback via sleep time:** a task that sleeps a lot looks interactive → priority boosted (−5); a task that rarely sleeps → priority lowered (+5).
- **Two arrays, active and expired**, each with a list per priority and a bitmap. Picking the next task means finding the first set bit and taking the head of that list → **O(1)**. Adding a task is also O(1).
- A task whose slice expires moves to the **expired** array. When the active array is empty, the two arrays are **swapped**.

**Similarity to MLFQ:** both use multiple levels with different slices, adjusted by feedback.
**Difference:** O(1) uses sleep time to nudge static priorities, and uses the active/expired array scheme instead of moving tasks down through queues.

**Problems with O(1) that led to CFS:**
- A task that used up its slice goes to the expired array and **can't run again until *every* active task has run** → unpredictable delays and jitter for interactive work (e.g. audio and video streaming).
- **No fairness guarantees.**

**CFS (Linux 2.6.23):**
- A **red-black tree** ordered by **`vruntime`** (nanoseconds of CPU time used, scaled by priority).
- It always runs the **leftmost** task (the one with the least `vruntime`). It periodically updates the running task's `vruntime` and preempts it once it's no longer the smallest.
- Low-priority tasks' `vruntime` advances **faster**; high-priority tasks' advances **slower**.
- Picking the next task is O(1); inserting is O(log n).
- The result is fair, proportional CPU sharing.

### 5. Fedorova's paper: the scheduler's goal and useful performance counters
**Setting:** hyperthreaded (SMT/CMT) processors, where several hardware threads share one core's pipeline and caches.

**Goal:** co-schedule threads on the hardware contexts of a core so as to **maximize the core's utilization, and hence system throughput**, by minimizing contention for shared resources. The ideal is to **mix CPU-bound and memory-bound threads**:
- Two CPU-bound threads on one core → they fight over the pipeline and each slows down.
- Two memory-bound threads → both are often stalled on memory, so the pipeline sits idle.
- A mix → while the memory-bound thread waits for memory, the CPU-bound thread uses the pipeline.

**Telling the two apart:** sleep time doesn't work (memory stalls aren't sleeps), so use **hardware performance counters**:
- **IPC/CPI** (instructions or cycles per instruction). Low CPI (≈1) means CPU-bound; high CPI means memory-bound.
- **Cache misses** (L1, L2, LLC)
- Other counters: TLB misses, stall cycles, power and energy
- Tools: `perf`, `oprofile`

**Findings:**
- Picking threads with a mix of CPIs works well on synthetic workloads.
- But **real applications' CPIs cluster in a narrow range (about 2–5)**, so CPI alone doesn't separate them well enough.
- Other factors matter more in practice, especially **last-level cache (LLC) contention**. A scheduler should be aware of resource contention, not just balance load.

---

## P3L2 Memory Management
*Guide: [P3L2 Memory Management](P3L2%20Memory%20Management.md)*

### 6. Mapping process memory to physical memory; missing page; unallocated page; write-protected page / COW
**Mapping:**
- Each process has a virtual address space divided into **pages**. The OS keeps a **per-process page table** that maps each virtual page number (VPN) to a physical frame number (PFN), along with flags (present/valid, dirty, accessed, protection R/W/X).
- The hardware **MMU** translates every access: VA = VPN + offset → PA = PFN + offset. The **TLB** caches recent translations.
- On a context switch, the OS points the page table base register (e.g. CR3 on x86) at the new process's table.
- Physical memory is allocated lazily (**allocation on first touch**).

**Page not present in physical memory** (valid page, but swapped out or not loaded yet):
1. The MMU sees present = 0 → **page fault** → trap into the kernel with the faulting address and an error code.
2. The OS checks that the address is legal, finds the page on disk or swap, picks a free frame (evicting one if needed), and issues the I/O.
3. When the I/O completes, it updates the PTE (new PFN, present = 1) and **restarts the faulting instruction**.

**Page that was never allocated to the process:**
- The fault handler finds that the address isn't in any valid region → a **protection error**. The process gets **SIGSEGV** (segmentation fault), which usually kills it.

**Writing a write-protected page, and copy-on-write (COW):**
- The MMU checks the protection bits and faults. If the page really is read-only (e.g. code), the result is SIGSEGV.
- **COW:** on `fork`, instead of copying the parent's whole address space, the OS maps the child's virtual pages to the **same physical frames** and marks them **read-only** in both processes.
  - Reads just work.
  - On the first **write** to such a page, the write faults. The OS sees it's a COW page, **copies just that page** to a new frame, gives the writer write permission to the copy, and restarts the write.
  - You pay the copy cost only for pages that are actually modified.

### 7. More virtual memory than physical memory; demand paging; page replacement
- The virtual address space can be much larger than RAM. Only the **working set** needs to be in RAM; the rest lives on disk in swap.

**Demand paging:**
- Pages are brought into memory only when they're accessed (through the page-fault steps above), and written out to swap when memory is needed elsewhere.
- **Pinned** pages are never swapped out (e.g. DMA buffers, some kernel memory).

**Page replacement:**
- **When:** a page-out daemon runs when free memory falls below a threshold (above the high watermark of used memory), preferably while CPU usage is low.
- **Which pages:** those unlikely to be used soon.
  - **LRU**, approximated with the **accessed bit**. Linux uses a **second-chance / clock** variant: a page whose accessed bit is set gets its bit cleared and is spared once; it's evicted only if it's still unreferenced on the next pass.
  - Prefer **clean pages** (dirty bit = 0), since they can be dropped without being written to disk.
  - Never evict pinned or non-swappable pages.

### 8. How does address translation work? What's the TLB for?
**Translation:**
1. Split the VA into the VPN (high bits) and the offset (low bits, log₂ of the page size).
2. Use the VPN to index the page table (walking each level of a multi-level table).
3. Get the PFN, check the valid and protection bits, then PA = PFN concatenated with the offset.
4. All of this is done in **hardware by the MMU**. The OS only steps in on a fault.

**The TLB:**
- A page-table walk costs one memory access **per level** *before* the actual data access. A 4-level table means 5 memory accesses for one load.
- The **TLB** is a small, fast cache inside the MMU that holds recent VPN → PFN translations, including protection bits.
- On a **TLB hit**, translation costs about a cycle. On a **miss**, the hardware walks the page table and fills the TLB.
- Thanks to **temporal and spatial locality**, even a small TLB (e.g. 64 entries) has a very high hit rate.
- On a context switch, the TLB is flushed unless its entries are tagged with an address-space ID.

### 9. Relationships: address size, address space, page size, page table size
For an **n-bit address**, a page size of **2ᵏ bytes**, and PTEs of size **e**:

| Quantity | Formula |
|---|---|
| Address space | 2ⁿ bytes (byte-addressable) |
| Offset bits | k = log₂(page size) |
| VPN bits | n − k |
| Number of PTEs (flat table) | 2ⁿ⁻ᵏ |
| Flat page table size | 2ⁿ⁻ᵏ × e (per process!) |

**Examples:**
- 32-bit addresses, 4 kB pages (k = 12), 4 B PTEs → 2²⁰ PTEs × 4 B = **4 MB per process**
- 64-bit addresses, 4 kB pages, 8 B PTEs → 2⁵² × 8 B = **32 PB** (impossible, hence hierarchical tables)
- 12-bit addresses: 32 B pages → 2¹²/2⁵ = **128 PTEs**; 512 B pages → **8 PTEs**

**Larger pages** → fewer VPN bits → a smaller page table and more TLB reach, but more **internal fragmentation**.
For example, 2 MB pages use 21 offset bits and need 512× fewer PTEs than 4 kB pages.

### 10. Benefits of hierarchical page tables; sizes per level
**Benefits:**
- A flat table needs an entry for **every** virtual page, even the unused ones.
- A hierarchical table has an outer **page directory** whose entries point to inner tables. **Inner tables exist only for regions that are actually used**, so sparse address spaces (code at the bottom, stack at the top, a big gap in between) need far less memory.
- They also give finer control over which regions are mapped.

**Cost:** more memory accesses per translation (one per level), which the TLB helps hide.

**Working out sizes.** For a VA split into **p₁ | p₂ | d**:
- The outer table has 2^p₁ entries.
- Each inner table has 2^p₂ entries.
- Each inner table covers 2^(p₂ + d) bytes of virtual memory.

| Example | Outer table | Each inner table | Each inner table covers |
|---|---|---|---|
| 32-bit, split 10 \| 10 \| 12, 4 B PTEs | 2¹⁰ entries = 4 kB | 2¹⁰ entries = 4 kB | 2²² B = 4 MB |
| 12-bit, split 2 \| 4 \| 6 (lecture quiz) | 4 entries | 16 entries | 2¹⁰ B = 1 kB |

- **32-bit example:** a process that uses only 8 MB needs the 4 kB directory plus two 4 kB inner tables, **12 kB in total** instead of a 4 MB flat table.
- **Lecture quiz:** a flat table with 64 B pages would always need 2⁶ = 64 entries. With the two-level 2|4|6 split, if one 1 kB region is never used, its inner table isn't allocated, which saves 16 entries.

---

## P3L3 Inter-Process Communication
*Guide: [P3L3 Inter-Process Communication](P3L3%20Inter-Process%20Communication.md)*

### 1. What does the OS do so processes can share memory? Same virtual addresses?
**What the OS does:**
- Creates a shared memory object or segment (identified by a key, or a name/file descriptor).
- Allocates physical frames for it.
- When each process **attaches** (`shmat` / `mmap`), the OS adds page-table entries in that process's address space pointing to **the same physical frames**.
- Enforces permissions, and keeps the segment alive until it's explicitly destroyed (it outlives detach).

**Same virtual addresses?** **No, not necessarily (and usually not).** Each process maps the segment wherever there's room in its own address space. The physical address is the same, but the virtual addresses differ.
- That's why you **shouldn't store raw pointers inside shared memory**. Store offsets from the segment's start instead.
- The physical frames don't need to be contiguous either.

### 2. Is copying still needed with shared memory? Copy vs. map costs; message vs. shared memory trade-offs
**Copying:**
- Shared memory **removes the kernel's copies**: there's no copy into a kernel buffer and back out.
- But often data still has to be **copied once into the shared region**, unless the producer builds it there to begin with. For example, a cache reads file data and writes it into the segment for the proxy.
- So there are fewer copies, not necessarily zero.

**Copy vs. map:**
- **Copy (message passing):** CPU cycles to copy the data on **every** message, twice (user → kernel → user), plus a syscall per send and receive.
- **Map:** setting up a mapping is **expensive** (a syscall, page-table updates, TLB effects), but it's done **once** and the mapping can be reused for many transfers. It pays off when the mapping is reused, or for one *large* transfer (mapping cost grows with pages, copying grows with bytes).
- Windows **LPC** uses exactly this trade-off: small messages are copied, large ones are mapped.

| | **Message-based** | **Shared memory** |
|---|---|---|
| Per-message cost | A syscall + copy on each send and receive (a request/response takes 4 user/kernel crossings and 4 copies) | No syscalls after setup; plain loads and stores |
| Setup | Simple | Create, attach, agree on a layout |
| Synchronization | **Done by the kernel** (the channel is a queue) | **Your job:** mutexes, condition variables or semaphores in the shared memory, plus your own protocol and buffer management |
| Errors | Hard to get wrong | Easy to get races and bugs |
| Best for | Small or occasional messages; simplicity | Large or frequent data transfers; performance |

### 3. Ways to synchronize between processes (Project 3 options)
1. **Pthreads mutexes and condition variables in shared memory.**
   - Initialize the attributes with `pthread_mutexattr_setpshared(&attr, PTHREAD_PROCESS_SHARED)` and `pthread_condattr_setpshared(...)`.
   - The mutex and condition variable themselves must live **inside the shared segment**.
2. **Semaphores.**
   - POSIX **named semaphores** (`sem_open`), or unnamed ones (`sem_init(&s, 1, n)` with `pshared = 1`) placed in shared memory.
   - System V semaphores (`semget`/`semop`).
   - Counting semaphores can track free and full slots in a shared buffer pool.
3. **Message queues** (POSIX `mq_*` or System V `msgget`/`msgsnd`/`msgrcv`).
   - Used for *signaling*: "data is ready in segment X" / "segment X is free again".
   - `mq_notify` can give asynchronous notification.
4. **Sockets or pipes** as a control channel, with bulk data going through shared memory.

A typical Project 3 design: a pool of shared segments. Segment IDs are passed through a message queue (or a command channel), and each segment holds a pshared mutex and condition variables (or semaphores) that coordinate the proxy and cache as they write and read chunks.

---

## P3L4 Synchronization Constructs
*Guide: [P3L4 Synchronization Constructs](P3L4%20Synchronization%20Constructs.md)*

### 4. Why do we need a hardware atomic instruction? Examples?
**Why:** a lock has to **check** that it's free **and** **set** it to busy as one indivisible step. In plain software:
```c
while (lock == BUSY);   // check
lock = BUSY;            // set
```
two threads on different CPUs can both see the lock as free before either one sets it → **both enter the critical section**. The check and the set are separate instructions, and the gap between them is exactly the race we're trying to prevent. Software-only solutions (Peterson's algorithm) don't scale and break under modern memory reordering.

The hardware provides **atomic read-modify-write** instructions. The memory system guarantees **atomicity** and **mutual exclusion**: concurrent atomics on the same address are serialized, and only one succeeds at a time.

**Examples:**
- **`test_and_set(lock)`:** returns the old value and sets the lock to 1.
- **`read_and_increment` / fetch-and-add:** returns the old value and increments it.
- **`compare_and_swap(addr, expected, new)`:** writes `new` only if `*addr == expected`.
- Also x86 `XCHG` and `LOCK`-prefixed instructions, and ARM's load-linked/store-conditional.

### 5. Why are spinlocks useful? Use them everywhere instead of mutexes?
**Why they're useful:**
- A spinlock **busy-waits** instead of blocking. There's no context switch, no sleep and wakeup, and no scheduler involvement.
- If the lock will be released **very soon** (a short critical section held by a thread running on another CPU), spinning for a few hundred cycles is **cheaper than two context switches**.
- They're also the building block *inside* other synchronization constructs (mutexes, semaphores and the scheduler use spinlocks internally), and they're needed where you can't sleep, such as interrupt handlers.

**Not everywhere:**
- Spinning **wastes CPU**. If the critical section is long, or does I/O, or the lock holder gets preempted, waiters burn cycles for nothing.
- On a **single CPU**, a spinning thread prevents the lock holder from running at all, so it can only waste its whole timeslice.
- Spinning also creates bus and coherence traffic.
- **Use a spinlock** only for short critical sections on multiprocessors. **Use a mutex** (block) when the wait might be long.
- Many real mutexes are **adaptive**: they spin briefly, then block.

### 6. Why have higher-level constructs (RW locks, monitors)?
With plain mutexes and condition variables:
- It's **error-prone**: forgetting to unlock, unlocking the wrong mutex, signaling the wrong condition variable.
- It's **not expressive**: something like "many readers OR one writer" needs extra helper variables and careful hand-written logic.

**Reader/writer locks:**
- Express the *type of access* directly. **Shared** for readers: many can hold the lock at once. **Exclusive** for writers.
- This allows more **concurrency** than a mutex, which would serialize even the readers.
- The policy (reader vs. writer preference, upgrade and downgrade) is built in, rather than re-implemented by every programmer.

**Monitors (Java `synchronized`, MESA):**
- Bundle the shared resource, its lock and its condition variables together. **Locking on entry and unlocking on exit happen automatically**, so you can't forget them.
- You get the right semantics with less code and fewer bugs.

**Other constructs:**
- **Semaphores** generalize a mutex to N concurrent holders.
- **Barriers** make N threads wait for each other.
- **RCU** lets readers proceed with no locking at all.

They're "more powerful" because they **capture richer synchronization patterns safely**. Underneath, they're all still built on spinlocks or atomics.

### 7. Anderson's evolution from test-and-set to the queueing lock
**Metrics:** **latency** (time to acquire a free lock), **delay** (time from a release to the next acquire), **contention** (bus and coherence traffic). Remember that **atomics bypass the caches**: they always go to memory and generate coherence traffic.

1. **Test-and-set spinlock:** `while (test_and_set(lock) == busy);`
   - ✅ Lowest latency; good delay.
   - ❌ **Every spin is an atomic** → constant memory and coherence traffic from every waiter → terrible contention that also slows down the lock holder.

2. **Test-and-test-and-set (spin on read):** `while (lock == busy || test_and_set(lock) == busy);`
   - *Fixes:* waiters spin on their **cached copy** with ordinary reads, and only try the atomic when the lock looks free.
   - *New problem:* when the lock is released, **every** waiter sees it free at the same moment and they **all** run `test_and_set`.
     - With **write-invalidate** coherence, each atomic invalidates everyone's cached copy, so they all miss and re-read → a storm of traffic (roughly O(N²) per release).
     - On non-coherent machines it's no better than plain test-and-set; with **write-update** it's OK.

3. **Delay after release:** when you see the lock become free, **wait a moment** before trying the atomic.
   - *Fixes:* the thundering herd. Some waiters see the lock already taken after their delay and never run the atomic.
   - ❌ Worse delay.
   - Variant, **delay after every reference:** also works on non-coherent machines, but delay gets even worse.
   - Delay values: **static** (a fixed value, e.g. based on CPU ID; simple, but wasteful under low contention) or **dynamic / exponential backoff** (grows with *perceived* contention, measured by failed `test_and_set`s).

4. **Queueing (Anderson) lock:**
   - *Fixes:* the root cause, which is that **everyone sees the lock become free at once**.
   - Each arriving thread takes a ticket with `myplace = read_and_increment(queuelast)` and spins on **its own array slot** `flags[myplace]`, each slot on its **own cache line**.
   - On unlock, it sets `flags[myplace + 1] = has_lock`. Only **one** waiter sees the change, so there's a **direct handoff**.
   - ✅ Best delay and contention. ❌ Higher latency (`read_and_increment` costs more than `test_and_set`), needs cache coherence and cache-line-aligned slots, and uses O(N) space per lock.

**Results:**
- **High contention:** the queueing lock is best (static delay beats dynamic, and delay after each reference beats delay after release); test-and-test-and-set is worst.
- **Low contention:** test-and-test-and-set is best (low latency) and the queueing lock is worst. Among delay variants, dynamic beats static.

---

## P3L5 I/O Management
*Guide: [P3L5 IO Management](P3L5%20IO%20Management.md)*

### 8. Steps to send to and receive from a device; PIO vs. DMA
**Sending** (e.g. a network packet, or writing a file block):
1. The user process makes a system call (`send`, `write`).
2. The **kernel stack** processes it: builds the packet (TCP/IP headers) or finds the target disk block (FS → block layer).
3. It calls the **device driver**, which programs the device: writes a command (e.g. "transmit") to the **command register**, and either supplies the data through the **data registers** (PIO) or tells the DMA controller where the buffer is (DMA).
4. The **device** performs the operation: puts the packet on the wire, or writes the block.
5. **Completion** is reported by an **interrupt** (or found by **polling** the status register). Then the driver and kernel complete the request and the result travels back up to the process. With synchronous I/O, the blocked thread becomes runnable at this point.

**Receiving:**
1. The device gets the data (a packet arrives, or a disk read finishes) and places it in its registers or, with DMA, directly into a memory buffer the driver set up earlier.
2. It raises an **interrupt** (or the CPU **polls** and finds it).
3. The driver's interrupt handler picks up the data and hands it up the kernel stack (network protocol processing, or filling the buffer cache).
4. The kernel copies the data to the waiting process (or the process reads it through a later syscall) and wakes it up.

**Accessing device registers:** through **memory-mapped I/O** (registers appear at physical addresses set by BARs, so the CPU uses normal loads and stores) or **I/O port** instructions (`in`/`out`).

| | **Programmed I/O (PIO)** | **DMA** |
|---|---|---|
| Who moves the data | **The CPU**, one register-sized store at a time | **The DMA controller**, directly between memory and the device |
| Steps for a 1500 B packet with 8 B registers | 1 command store + 188 data stores = **189 CPU stores** | 1 command store + **1 DMA configuration** (buffer address and size) |
| Extra hardware | None | A DMA controller |
| Gotcha | — | Setting up DMA is more complex and costly; the buffer must stay in physical memory (be **pinned**) until the transfer finishes |
| Best for | Small transfers | Large transfers |

### 9. The VFS stack and its entities; data structures vs. maximum file and FS size
**Stack:**
- The application works with **files** (open/read/write via file descriptors).
- The **VFS** gives one interface over all file systems: ext4, NFS, tmpfs, …
- Below it: the **specific file system** (where file blocks live) → the **generic block layer** (a standard block interface, plus I/O scheduling) → the **device driver** → the **device**.

| Entity | Purpose |
|---|---|
| **File** | What the VFS operates on |
| **File descriptor** | A per-process handle to an open file (current offset, mode) |
| **inode** | A persistent per-file record: the list of the file's data blocks, size, permissions, owner, timestamps. *A file is identified by its inode.* |
| **dentry** | One path component (`/`, `users`, `alice`), cached **in memory** (the dentry cache) to speed up path lookups. Not stored on disk as such |
| **superblock** | Per-FS metadata: block size, number of inodes and blocks, where the inode table, free bitmaps and data blocks are |

**On-disk layout (ext2):** block groups, each with a superblock copy, a group descriptor, block and inode **bitmaps**, an **inode table** and **data blocks**.

**Maximum file size from inode structure.** With block size **B** and pointer size **p**, each indirect block holds **N = B / p** pointers.

$$\text{max file} = (\#\text{direct}) \cdot B + N \cdot B + N^2 \cdot B + N^3 \cdot B$$

(the last three terms are the single, double and triple indirect pointers)

| B (block) | p (pointer) | N | Direct (12) | Single | Double | Triple | ≈ Max |
|---|---|---|---|---|---|---|---|
| 1 kB | 4 B | 256 | 12 kB | 256 kB | 64 MB | 16 GB | **~16 GB** |
| 8 kB | 4 B | 2048 | 96 kB | 16 MB | 32 GB | 64 TB | **~64 TB** |

- **Bigger blocks** help in two ways: each pointer covers more data, *and* each indirect block holds more pointers.
- **Maximum file-system size** is limited by how many blocks a pointer can name: **2^(8p) blocks × B**. For example, 4 B pointers with 4 kB blocks → 2³² × 4 kB = **16 TB**.
- **Access cost** grows with indirection: reading a block through a direct pointer takes 2 disk reads (inode + data), single indirect 3, double 4, triple 5.

### 10. VFS optimizations and how they change device access
| Optimization | What it does | Effect on device access |
|---|---|---|
| **Caching / buffering** (buffer and page cache) | Keep file blocks in RAM; reads and writes hit memory; dirty blocks are flushed later (periodically or on `fsync`) | **Fewer** accesses. Repeated reads cost nothing; many writes to one block become one flush |
| **I/O scheduling** | Reorder and merge pending requests (e.g. write 17 before 25) to reduce disk-head movement | Same number of accesses, but **cheaper**: more sequential, less seeking |
| **Prefetching / read-ahead** | When block 17 is read, also read 18 and 19 | Slightly **more** data read, but **fewer separate** accesses later (cache hits); exploits spatial locality |
| **Journaling / logging** | Write changes (block, offset, value) **sequentially** to a log, and apply them to their real locations later in batches | Random writes become **sequential appends** (faster), and crash recovery is quick; the in-place updates happen later, in batches |

---

## P3L6 Virtualization
*Guide: [P3L6 Virtualization](P3L6%20Virtualization.md)*

### 1. What is virtualization? History? Hosted vs. bare-metal? Paravirtualization?
**Definition (Popek & Goldberg):**
- A **virtual machine** is an **efficient, isolated duplicate of the real machine**, supported by a **virtual machine monitor (VMM, or hypervisor)**.
- The VMM must provide **fidelity** (the environment is essentially identical to the real hardware), **performance** (at most a minor slowdown, with most instructions running directly on the hardware), and **safety and isolation** (the VMM keeps full control of the hardware).
- Containers, the JVM and emulators don't meet this definition.

**History:**
- **1960s–70s:** IBM mainframes (CP-67, VM/370) ran multiple OSes on one expensive machine.
- Virtualization then faded when cheap commodity machines made "just buy another server" the easier answer.
- **Late 1990s–2000s:** it came back because datacenters were full of **underused servers**, each running one OS or app, which wasted hardware, power, cooling and admin staff. Virtualization brought **consolidation** (lower cost, better utilization), **migration** (availability), plus security, debugging and legacy OS support.
- **1998:** VMware (Rosenblum, Stanford) with binary translation. **2003:** Xen with paravirtualization. **~2005–06:** Intel VT-x and AMD-V hardware support.

| | **Bare-metal (Type 1, hypervisor-based)** | **Hosted (Type 2)** |
|---|---|---|
| Runs on | Directly on the hardware | Inside a normal host OS |
| Devices | A **privileged service VM** (Xen **dom0**) runs the drivers; or the VMM has its own (ESX) | The **host OS** owns the hardware and drivers; a VMM module provides the virtual hardware |
| Examples | Xen, VMware ESX, Hyper-V | **KVM** (Linux kernel module + QEMU), VirtualBox, VMware Workstation/Fusion |
| Trade-off | Leaner and more isolated; best for servers | Reuses the host OS's drivers and ecosystem; easy on desktops |

**Paravirtualization:**
- The **guest OS is modified** so it knows it's running virtualized. Instead of executing privileged instructions and being trapped (or translated), it calls the hypervisor explicitly with **hypercalls**, much like system calls.
- **Why it's useful:**
  - It avoids x86's virtualization problems without costly binary translation → **better performance**.
  - It allows cooperative optimizations: batching page-table updates, and **split-device drivers** instead of emulating devices.
- **Cost:** you need a modified guest OS. Pioneered by **Xen**.

### 2. Problems virtualizing x86; protection then and now; the fixes
**The classic approach:**
- **Trap-and-emulate.** Run the guest OS at a *lower* privilege level than the hypervisor.
- Normal instructions run directly on the hardware. **Privileged instructions trap** to the hypervisor, which checks them and **emulates** the expected behavior (or terminates the VM if the operation is illegal).

**x86 protection, then:**
- **4 rings**: ring 0 is most privileged, ring 3 least.
- Without virtualization: OS in ring 0, applications in ring 3.
- With virtualization: hypervisor in ring 0, **guest OS in ring 1**, applications in ring 3.

**The problem:**
- **17 privileged instructions didn't trap** when executed in ring 1; they **failed silently**.
- Example: **`POPF`/`PUSHF`** modify the interrupt-enable flag. In ring 1, `POPF` just ignored the change.
- The guest believed it had enabled or disabled interrupts, and the hypervisor never knew it tried. Trap-and-emulate was impossible.

**The fixes:**
1. **Binary translation (VMware):**
   - **Dynamically** inspect guest *kernel* code blocks before they run, and rewrite the 17 bad instructions into safe sequences that emulate the right behavior.
   - Everything else runs natively. Translated blocks are cached.
   - Gives **full virtualization**: the guest is unmodified.
2. **Paravirtualization (Xen):** modify the guest to use **hypercalls** instead.
3. **Hardware support (Intel VT-x / AMD-V, ~2005):**
   - Adds **root and non-root modes**. The hypervisor runs in root mode. The guest OS runs in **ring 0 of non-root mode**, so it sees the privilege level it expects, and the 17 instructions now **trap** to the hypervisor (a **VMexit**). **VMentry** returns to the guest.
   - Also: a per-vCPU **VMCS** control structure, **extended/nested page tables**, a **tagged TLB** (no flush when switching VMs), multiqueue devices and interrupt routing to specific VMs.
   - Plain trap-and-emulate became practical, and much of the old overhead went away.

**Memory virtualization** is another part of the problem:
- There are three kinds of address: guest virtual, guest "physical" and machine.
- Before EPT, the hypervisor kept **shadow page tables** (guest virtual → machine) for the MMU to use, and write-protected the guest's own page tables so it could keep the shadows in sync.

### 3. How does device virtualization work? Pass-through vs. split-device?
Devices are harder to virtualize than the CPU or memory: there's huge diversity and no standard interface, so the hypervisor can't just trap and emulate one common specification. There are three models.

- **Pass-through:**
  - The VMM configures access, then gives a VM **exclusive, direct access** to a physical device (its registers and memory via BARs, today with IOMMU help).
  - ✅ Near-native performance, since the VMM isn't on the data path.
  - ❌ The device **can't easily be shared**, and the VM is tied to that exact hardware, so **migration is hard**.
- **Hypervisor-direct:**
  - The VMM intercepts every device access, converts it into a generic I/O operation, and runs it through the **VMM's own I/O stack and drivers**. VMware ESX uses this model.
  - ✅ The VM is decoupled from the physical device, so sharing and migration are easy.
  - ❌ Emulation adds latency, and the device drivers must be integrated into the hypervisor.
- **Split-device driver:**
  - The driver is split in two. A **front-end driver in the guest** (a simple, virtualization-aware interface) sends requests through shared memory to a **back-end driver in a service VM or host** (e.g. Xen dom0), and the back-end uses the real driver.
  - ✅ No device emulation, and the back-end can manage sharing among guests well.
  - ❌ Needs **modified guests** (paravirtualization).

---

## P4L1 RPC
*Guide: [P4L1 RPC](P4L1%20RPC.md)*

### 4. Motivation; design points; options and trade-offs
**Motivation:**
- Client/server apps (like GetFile or an image-processing service) all repeat the same IPC work: create and connect sockets, allocate buffers, define a protocol, serialize arguments, copy data, handle errors.
- RPC turns a remote operation into what **looks like a local procedure call**, and **generates** all that plumbing: stubs, marshalling, transport.
- Benefits: a **higher-level interface**, **shared error handling**, **cross-machine conversion** (endianness, type sizes), and **type checking**.

**Design points:**

| Design point | Options | Trade-offs |
|---|---|---|
| **Interface specification (IDL)** | **Language-agnostic** (XDR in Sun RPC, protobuf in gRPC) or **language-specific** (Java RMI) | Agnostic: any language, but you learn a separate IDL and use generated code. Specific: natural for programmers, but locks you into one language. Include **version numbers** so servers can be upgraded incrementally |
| **Binding & registry** (which server, and how to reach it) | **Distributed** registry (a global, well-known directory of services) or **per-machine** registry (the client must know the host; the registry gives the port) | Distributed: flexible discovery, but more infrastructure. Per-machine: simple, but the client must know where the service is. Both need naming conventions |
| **Pointers** | **Disallow** them, or **serialize the pointed-to data** (deep copy) | Disallowing is simple but restrictive. Copying is convenient, but costs more and *changes the semantics*: the server works on a copy, so changes don't affect the client's original |
| **Partial failures** (a call hangs: server crashed? service crashed? network down? request or reply lost?) | Timeouts and retries; special RPC error codes or exceptions | The client **can't tell** which failure happened. Retrying risks running the call **twice** (at-least-once); it's safe only for **idempotent** operations. Stronger guarantees (at-most-once, using request IDs and duplicate filtering) cost more |
| **Synchrony** | Synchronous (block, like a local call) by default; async variants exist | Simple vs. better concurrency |

**Steps of a call:**
1. **Register:** the server registers its procedures, argument types and location.
2. **Bind:** the client finds and connects to the server.
3. **Call:** the client calls the stub and blocks.
4. **Marshal:** the client stub serializes the args.
5. **Send** the request.
6. **Receive:** the server stub gets it (and checks access).
7. **Unmarshal** the args.
8. **Call** the real procedure.
9. **Return:** the results go back the same way.

### 5. What Sun RPC does for each design point
| Design point | Sun RPC (ONC RPC) |
|---|---|
| **IDL** | **XDR**, a language-agnostic `.x` file with types, then `program`, `version` and `procedure` numbers. `rpcgen` generates `*.h`, `*_clnt.c` (client stub), `*_svc.c` (server skeleton and `main`) and `*_xdr.c` (marshalling). **You implement** the `*_svc` procedure. `rpcgen` output isn't thread-safe unless you use **`-M`** |
| **Binding** | A **per-machine registry daemon, `portmapper` (rpcbind)**, on port **111**. Servers register (program, version, protocol, port). The client calls `clnt_create(host, PROG, VERS, "tcp")`, which asks that host's portmapper for the port and returns a **client handle (`CLIENT *`)** used in every call. `rpcinfo -p` lists registered services |
| **Pointers** | **Allowed and serialized**: XDR follows the pointer and marshals the data it points to |
| **Failures** | **Timeouts and retries** (over UDP, or TCP), and as much error information as possible (e.g. `RPC_TIMEDOUT`, `clnt_perror`). No exactly-once guarantee |
| **Transport** | TCP or UDP (TI-RPC is transport-independent) |
| **On the wire** | Transport header + RPC header (**program/procedure ID, version, request (transaction) ID**) + XDR-encoded data |

Program IDs: `0x20000000–0x3FFFFFFF` are for users (e.g. `SQUARE_PROG = 0x31230000`).

### 6. Marshalling and unmarshalling; serializing complex variable-size data; Sun RPC/XDR specifics
- **Marshalling:** converting a call's arguments, which may be scattered around the client's memory (structs, arrays, strings, pointed-to data), into **one contiguous buffer** in an **agreed format** that can be sent over the network and decoded correctly on any machine.
- **Unmarshalling:** the reverse. Parse the buffer, allocate memory, and rebuild the data structures in the receiver's own native layout.
- These routines are **generated automatically** from the IDL. You don't hand-write them.

**Variable-size and complex data:**
- **Length-prefixed** encoding: write the length (or element count), then the elements.
- Nested structures are encoded **recursively**, field by field.
- Pointers are **followed** and the target data is encoded in line (e.g. linked lists become "present flag + value" chains).
- The receiver uses the lengths to know how much to read and allocate.

**XDR specifics:**
- **Big-endian** byte order on the wire. Both sides convert as needed.
- Everything is encoded in **multiples of 4 bytes**, with zero padding.
- Integers are two's complement; floats are IEEE.
- Extra types: `hyper` (64-bit int), `quadruple` (128-bit float), `opaque` (raw bytes), `const`.
- `int a[80]` is a **fixed** array (no length sent). `int a<80>` is a **variable** array with a maximum of 80, encoded as **4-byte length + elements**. In C it becomes a struct with `a_len` and `a_val`.
- `string s<80>` is a NUL-terminated `char *` in C, but on the wire it's **4-byte length + characters, with no NUL, padded to 4 bytes**.
- Free decoded memory with `xdr_free()` and the generated `*_freeresult()`.

**Examples:**
- `string data<10> = "Hello"` → in C: 6 B (including NUL). On the wire: 4 (length = 5) + 5 + **3 padding = 12 B**.
- `int data<5>` holding 5 ints → on the wire: 4 + 5 × 4 = **24 B**. In C: 24 B of data plus a 4 B pointer (on a 32-bit machine) = **28 B**.

---

## P4L2 Distributed File Systems
*Guide: [P4L2 Distributed File Systems](P4L2%20Distributed%20File%20Systems.md)*

### 7. Design options for a distributed service; stateless vs. stateful; caching, replication, partitioning
**Design options:**
- **Where data lives:** one server; many servers with **replication** or **partitioning**; or peers.
- **How clients access it:**
  - **Upload/download:** move the whole file; fast local access, but the server loses control.
  - **True remote access:** every operation goes to the server; consistent, but slow and doesn't scale.
  - **The practical compromise:** clients **cache** parts of files, *and* the server stays involved for coherence.
- **Sharing semantics:** UNIX, session, periodic/lease-based, immutable files, or transactions.

| | **Stateless server** (e.g. NFSv3) | **Stateful server** (e.g. NFSv4, Sprite) |
|---|---|---|
| Keeps | Nothing about clients; every request is **self-contained** (file handle, offset, …) | Who has which file open and in what mode, who caches what, locks, versions |
| ✅ | Simple; **crash recovery is trivial** (just restart); no memory or CPU spent on state; scales with the number of clients | Enables **caching with coherence**, locking, leases, delegation, incremental operations; smaller requests |
| ❌ | **Can't support coherent caching** or locking (clients must poll); larger requests | State costs memory and CPU; **crashes need recovery** (checkpoint the state or rebuild it from clients); more complex |

| Technique | Benefits | Costs |
|---|---|---|
| **Caching** (client memory or disk, server buffer cache) | Lower latency; less server load and network traffic → scalability | **Coherence**: clients may see stale data, so you need invalidation, polling or leases plus a stateful server; more complex |
| **Replication** (each server holds all files) | Load balancing for reads, **availability, fault tolerance** | **Writes** are expensive or complex (write to all synchronously, or write to one and propagate); replicas must be **reconciled** (e.g. by voting); costs more storage |
| **Partitioning** (each server holds a subset) | **Scales with data size**; single-file writes are simple (one owner); more total capacity | A failed server **loses its partition** (combine with replication to fix this); **hot spots** make load balancing hard |

In practice you **combine** them: partition the data and replicate each partition, with caching in front.

### 8. Sprite: how the trace data drove the design; per-file, per-client and per-server data structures
| Observation from the traces | Design decision |
|---|---|
| 33% of accesses are **writes** (a lot) | Caching is worthwhile, but **write-through isn't enough** (it would send every write to the server) → **write-back** |
| 75% of files are open < 0.5 s, 90% < 10 s | **Session semantics** (write back on close) would still cost too much, since closes are constant → **don't write back on close** |
| 20–30% of new data is deleted within **30 s**, 50% within 5 min | **Delay write-back: every 30 s, flush blocks that haven't been modified for 30 s.** Data deleted before then is never written to the server at all |
| **Concurrent write sharing is rare** | Don't optimize for it. When it does happen, just **disable caching** for that file and send all access through the server (correct, if slow) |
| — | **Every `open` goes to the server**, so the server knows the sharing pattern and can detect stale caches (using versions) and recall dirty blocks. **Directories aren't cached** on clients (they're shared and change often) |

**Data structures:**
- **Client, per file:**
  - Cached? (yes/no)
  - Which blocks are cached
  - **For each dirty block, the time it was last modified** (drives the 30-second flush)
  - **Version number** (to detect a stale cache on open)
- **Server, per file:**
  - **Current readers**
  - **Current writer**
  - **Version number**
  - **Cacheable?** (turned off during concurrent write sharing)
  - (also: the **last writer**, which may still hold dirty blocks)

**How the operations work:**
- **Sequential write sharing** (W₂ opens the file after W₁ closed it): the server asks W₁ for any remaining dirty blocks, increments the version (so stale caches are thrown away), and W₂ can cache the file.
- **Concurrent write sharing** (W₃ opens it while W₂ still has it open for writing): the server pulls W₂'s dirty blocks, then **marks the file not cacheable** for everyone. All reads and writes go through the server until enough clients close the file, and then it becomes cacheable again.

---

## P4L3 Distributed Shared Memory
*Guide: [P4L3 Distributed Shared Memory](P4L3%20Distributed%20Shared%20Memory.md)*

### 9. Trade-offs of sharing granularity
The **unit** that is shared and kept coherent:

| Granularity | ✅ | ❌ |
|---|---|---|
| **Cache line** (~64 B) | Fine-grained; little false sharing | One network round trip per 64 B → **overhead far too high** for a network |
| **Variable** | Matches what the program actually shares | Still small units, so high overhead; the programmer must mark what's shared |
| **Page** (4 kB) | The **OS and MMU can track it transparently** (page faults); network cost is amortized over a bigger unit | **False sharing**; may move data nobody needs |
| **Object** | Language runtime semantics; no OS changes; can be fine-tuned | Not general (one language or runtime) |

- **Bigger units:** fewer messages, but more **false sharing**.
- **False sharing:** node A writes only `x`, node B writes only `y`, but `x` and `y` are on the same page. Each write invalidates or moves the whole page to the other node even though the two don't really share data, so the page **ping-pongs** between them.
- Mitigation: lay out data so that each node's private data sits on separate pages from truly shared data (programmer or compiler help).

### 10. Mechanisms for consistency; why home nodes; global index vs. local index structures
**What a DSM needs:**
- **Detect accesses** to shared state (MMU traps).
- **Find the data's current location and owner.**
- **Move or replicate** data (migration for single-reader/single-writer, replication for multiple readers).
- **Run a coherence protocol**: push invalidations or updates, or pull on demand.
- **Implement a consistency model** that decides *when* updates must become visible.

**Home nodes:**
- Each page (or object) has a **home or manager node** responsible for it. The home node:
  - tracks the page's state: who has copies, who is the current **owner** or writer (which may *not* be the home node), whether it's dirty, locked or cacheable
  - **coordinates coherence**: sends invalidations, grants write access, recalls the latest copy
- **Why use them:**
  - There's always **one place to ask** about a page, so you don't need to broadcast.
  - Coherence decisions are serialized per page, which avoids races between nodes.
  - The management work is **spread across all nodes**: every node is home for its share of the pages, so there's no single central bottleneck.
- The page address itself can encode the home: **node ID + page frame number**.

**Global index vs. local index:**
- **Global map (replicated on every node):** object/page ID → **manager node ID**.
  - It's **small**: just a mapping, or even a function of the address.
  - It **rarely changes** (only when the manager changes, e.g. on node failure or rebalancing).
  - So it's cheap to copy to every node, and any node can find a page's manager **locally, without a network lookup**.
- **Local metadata (partitioned, kept only at the manager):** the detailed per-page state (sharers, owner, dirty, locks).
  - It's **large** and **changes on every access**.
  - Replicating it everywhere would mean a coherence problem for the metadata itself.
  - Keeping it only at the home node means **one writer per piece of metadata**, and the memory cost is spread across nodes.
- This split also allows **changing a page's manager** without rebuilding everything: update the global map and move that page's metadata.

### 11. How would you implement a DSM?
A sketch of a **page-based software DSM**:
1. **Address space:**
   - Every node reserves the same range of virtual addresses for the shared region.
   - Each page has a home node, either by a simple rule (e.g. `page_id % N`) or through the replicated global map.
2. **Interception through the MMU:**
   - Map the shared pages with protections that reflect the local state:
     - **invalid** (not present locally) → any access faults
     - **read-only** (a valid shared copy) → writes fault
     - **read-write** (this node is the exclusive owner)
   - Install a **page-fault handler** (e.g. a SIGSEGV handler plus `mprotect` at user level, or in the kernel) that calls the DSM layer.
   - Local accesses to pages already in the right state run at **full speed, with no DSM involvement**.
3. **Read fault:**
   - Ask the page's home node for a copy.
   - The home node fetches the latest version from the current owner if needed, adds this node to the page's **copyset (sharers)**, and sends the page.
   - Map it read-only.
4. **Write fault:**
   - Ask the home node for write ownership.
   - The home node **invalidates all other copies** (or, under a relaxed model, records the write to propagate at the next sync), transfers ownership, and replies.
   - Map the page read-write.
5. **Coherence and consistency:**
   - Choose the model. **Sequential consistency** means invalidate on every write (simple, but slow).
   - **Release/weak consistency** means buffering changes and propagating them only at **sync points** (lock release/acquire, barriers), e.g. by sending **diffs** of dirty pages against a saved *twin* copy. That's much less traffic, and it allows multiple writers at once.
6. **Support pieces:**
   - **Distributed locks and barriers** (also managed by home nodes).
   - Using **dirty bits** to find what changed.
   - Optional **replicas** for reliability.
   - **Rebalancing** (moving a manager) by updating the global map.
   - Failure handling.

### 12. Consistency models: guarantees and checking an execution
A **consistency model** is a contract between the memory system and software: *"if you follow these rules (e.g. use these sync operations), memory will behave in this specified way."* It specifies the **order** in which updates become visible and **when** they become visible.

| Model | Guarantee | Notes |
|---|---|---|
| **Strict** | Every write is visible to everyone **immediately**, in real-time order | Ideal but **impossible** in a distributed system (latency, reordering); not even guaranteed on one SMP without locks |
| **Sequential** | The result is as if all operations ran in **some single interleaving**, the **same one for every process**, with each process's own operations in **program order** | Writes can be "reordered" between processes, but **everyone must agree** on the order |
| **Causal** | Writes that are **causally related** (a process read a value, then wrote something, so its write may depend on it) must be seen **in the same order by everyone**. **Concurrent** (unrelated) writes can be seen in **different orders** by different processes. A single processor's own writes stay in order | Weaker than sequential |
| **Weak** | Ordering is only guaranteed around **synchronization operations**. After process A does a `sync`, its earlier writes become visible to process B **only once B also syncs**. Between syncs there are no guarantees | Variants: one global sync; sync per page or region; separate **acquire/release** (entry/exit). Least traffic, most work for the programmer |

The models are nested: **strict ⊂ sequential ⊂ causal ⊂ weak** in terms of which executions they allow. Strict allows the fewest, weak the most.

**How to check an execution:**
1. Find the **causal edges**: whenever a process reads value *v* and later writes *w*, then *w* depends on *v* (it must be seen after *v*).
2. **Causal?** Check that no process sees an effect without its cause. If P sees *w*, a later read by P must not return a value older than *v*. If some process does, it's **not causal** (and so not sequential either).
3. **Sequential?** Try to build **one global order** of all writes that every process's reads agree with. If two processes see two writes in **opposite orders**, it's **not sequential**. If they're unrelated writes, though, it may still be causal.
4. **Weak?** If there are no sync operations, weak consistency makes no promises, so anything is allowed. With syncs, check that every read made after a sync sees all writes made before the matching sync.

**Example:** P1: W(m1) = x. P2: R(m1) = x, then W(m2) = y. So y depends on x.
- **P3** reads m2 = y and then m1 = x → OK under every model.
- **P4** reads m2 = y and then m1 = 0 → **violates causal**. P4 saw the effect y without its cause x. It also violates sequential.
- If instead m1 and m2 were written **independently** by P1 and P2 (with no read in between), then P3 seeing x then y while P4 sees y then x would be **causal but not sequential**.

![Causal example](../images/Pasted%20image%2020221204210822.png)

---

## P4L4 Datacenter Technologies
*Guide: [P4L4 Datacenter Technologies](P4L4%20Datacenter%20Technologies.md)*

### 3. Homogeneous vs. heterogeneous design for large-scale services
|  | **Homogeneous ("functionally homogeneous", all nodes equal)** | **Heterogeneous ("functionally heterogeneous", specialized nodes)** |
|---|---|---|
| What nodes do | **Any node can handle any request and any step** (each node can *reach* all data; it doesn't have to *store* it all) | Each node or group handles **specific steps or request types** (e.g. image service, search service, DB tier) |
| ✅ Pros | **Simple** front end and load balancing (a round-robin load balancer, no request-type state); simple management; scale by just adding identical nodes | **Locality and caching**: each node works on its own subset of data, so caches stay hot; each service can be tuned, sized and scaled independently according to demand |
| ❌ Cons | **Little benefit from caching or locality** (any node may get any request, so data is less likely to already be cached there) | **Complex routing** (the front end must know which node handles what); complex management; must **profile** demand to keep services balanced, or hot services become bottlenecks while others sit idle |
| Scaling | Add more processes, servers or storage behind the load balancer | Find the most-used request types and services, scale those, split overloaded services, shrink underused ones |

(Boss-worker style front ends can be used in either design.)

### 4. History, motivation, service models and enabling technologies of cloud computing
**History and motivation:**
- Companies traditionally bought hardware for their **peak** demand: wasted capacity most of the time, and **dropped requests and lost revenue** when demand went above the peak.
- **Amazon** had sized its infrastructure for the holiday peak, so it sat mostly idle the rest of the year. It opened that capacity to third parties through web APIs, for a fee, which became **AWS / EC2** (2006).
- **Animoto** (April 2008) shows why it mattered: after launching on Facebook, it grew from **50 to 3,400 VMs in about a week** (750k new users in 3 days). That would have been impossible with in-house provisioning.
- **Vision:** computing as a **public utility** (McCarthy, 1961).
- **Definition (NIST):** on-demand network access to a shared pool of configurable resources, rapidly provisioned and released with minimal management effort.
- **Properties:**
  - **Elastic, on-demand** capacity that follows load, both up and down
  - **Pay-per-use**, fine-grained pricing (on-demand, reserved, spot)
  - **Professionally managed** infrastructure
  - **API-driven** self-service
- **Limitations:** API lock-in, hardware dependence, latency, privacy and security.

**Deployment models:**
- **Public:** third-party tenants share a provider's cloud
- **Private:** an organization uses cloud technology internally
- **Hybrid:** private plus public (for failover, spikes, testing)
- **Community:** shared by groups with a common mission

**Service models:**

| Model | Provider manages | You manage | Example |
|---|---|---|---|
| **IaaS** | Hardware, virtualization | OS, middleware, runtime, data, apps | AWS EC2 |
| **PaaS** | + OS, runtime, middleware | Your apps and data | Google App Engine |
| **SaaS** | Everything | Just your data and usage | Gmail |

**Cloud requirements:**
- **Fungible** resources
- **Elastic** allocation
- **Management at scale**
- **Handling failures**
- **Multi-tenancy** (performance isolation)
- **Security** (protect tenants from each other, customers from the provider, and the provider from customers)

**Enabling technologies:**
- **Virtualization** (fungible, isolated, multi-tenant resources: everything from P3L6)
- **Resource provisioning and scheduling** (Mesos, YARN)
- **Big data processing** (Hadoop MapReduce, Spark)
- **Big data storage:** distributed append-only file systems (GFS/HDFS), NoSQL, distributed in-memory caches
- **Software-defined networking, storage and datacenters**
- **Monitoring and real-time log processing** (Flume, CloudWatch, Log Insight, Datadog, Prometheus)
- These let the cloud act as a big-data engine: storage, processing, caching, query front ends, analytics/ML, and streaming.

### 5. What about scale makes the cloud practical, and what makes failures unavoidable?
**Why scale makes the cloud practical:**
- **Law of large numbers:** any one customer's demand swings wildly, but **the total across many customers is fairly steady and predictable**. The provider can size for the total (plus some headroom), keep utilization high, and still give each customer elastic capacity, because their peaks rarely line up.
- **Economies of scale:** buying, powering, cooling and managing hardware **in bulk** brings the per-unit cost down. Automation spreads the management cost over many machines. The provider can sell capacity for less than customers would pay to run it themselves, and still make a profit.

**Why scale makes failures unavoidable:**
- If each component fails independently with probability *p*:
  - P(one component doesn't fail) = 1 − p
  - P(none of *n* components fail) = (1 − p)ⁿ
  - **P(at least one failure somewhere) = 1 − (1 − p)ⁿ**, which approaches 1 as *n* grows
- With p = 0.03:
  - **n = 10 → 1 − 0.97¹⁰ ≈ 26%**
  - **n = 100 → 1 − 0.97¹⁰⁰ ≈ 95%**
- A datacenter has tens of thousands of servers, disks, switches and power supplies, so **something is always broken**.
- Systems must be **designed to tolerate failure**: replication, checkpointing, timeouts and retries, health monitoring, automatic failover.
- This is why **dealing with failures** is one of the core cloud requirements.
