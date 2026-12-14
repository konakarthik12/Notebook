---
tags: OMSCS, GIOS, StudyGuide, Final
---
# GIOS Final: Extra Practice Problems (P3 + P4)

New problems written from the lecture notes, in the style of the sample final. **None of them repeat the sample final's questions.** Try each one first, then click **Solution** to check your answer.

**Contents:**
[Scheduling](#scheduling-p3l1) · [Memory](#memory-management-p3l2) · [IPC](#ipc-p3l3) · [Synchronization](#synchronization-p3l4) · [I/O](#io-management-p3l5) · [Virtualization](#virtualization-p3l6) · [RPC](#rpc-p4l1) · [DFS](#distributed-file-systems-p4l2) · [DSM](#distributed-shared-memory-p4l3) · [Datacenters](#datacenter-technologies-p4l4)

---

## Scheduling (P3L1)

### 1. FCFS vs. SJF vs. round robin
Three CPU-bound tasks arrive at t = 0 in the order **T1 (3 s), T2 (4 s), T3 (2 s)**. Ignore context-switch overhead.
For each policy, compute **throughput**, **average completion time** and **average wait time** (time until a task first runs):
1. FCFS
2. SJF
3. Round robin with a 1 s timeslice

<details><summary>Solution</summary>

**FCFS** runs T1 (0–3), then T2 (3–7), then T3 (7–9).
- Throughput = 3 / 9 = **0.33 tasks/s**
- Completion = (3 + 7 + 9) / 3 = **6.33 s**
- Wait = (0 + 3 + 7) / 3 = **3.33 s**

**SJF** runs T3 (0–2), then T1 (2–5), then T2 (5–9).
- Throughput = **0.33**
- Completion = (2 + 5 + 9) / 3 = **5.33 s**
- Wait = (0 + 2 + 5) / 3 = **2.33 s**

**Round robin, 1 s slices:**
```
0-1 T1 | 1-2 T2 | 2-3 T3 | 3-4 T1 | 4-5 T2 | 5-6 T3 (T3 done) | 6-7 T1 (T1 done) | 7-9 T2 (T2 done)
```
- Throughput = **0.33**
- Completion = (T1 7 + T2 9 + T3 6) / 3 = **7.33 s**
- Wait = (0 + 1 + 2) / 3 = **1 s**

**Takeaways:**
- Throughput is the same for all three: the same work with no overhead takes the same total time.
- SJF has the best completion time.
- Round robin has the best wait time but the **worst completion time**, because interleaving pushes every finish toward the end.

</details>

### 2. MLFQ trace
An MLFQ has three queues: **Q0 (8 ms slice)**, **Q1 (16 ms slice)** and **Q2 (FCFS)**.
- **Task X** is purely CPU-bound and needs **30 ms** of CPU in total.
- **Task Y** repeatedly runs **2 ms**, then blocks on I/O for 10 ms.

Both start at t = 0.
1. In which queue does X finish? How much CPU does it use in each queue?
2. Which queue does Y stay in?
3. Y's I/O finishes while X is running in Q1. What happens?

<details><summary>Solution</summary>

1. X uses its full **8 ms in Q0**, so it's demoted to Q1. There it uses its full **16 ms**, so it's demoted to Q2 (24 ms used so far). It finishes its remaining **6 ms in Q2**.
2. **Q0.** Y always gives up the CPU before its 8 ms slice ends, so it's never demoted.
3. Y is in a **higher-priority queue**, so it **preempts X**. Y runs its 2 ms, blocks again, and X resumes in Q1.

</details>

### 3. CFS
Three runnable tasks of equal priority have `vruntime` values **A = 10 ms, B = 4 ms, C = 7 ms**.
1. Which task runs next, and why?
2. Roughly when will that task be preempted, and which task runs after it?
3. If B were a **higher-priority** task, would its `vruntime` grow faster or slower while it runs?
4. What's the cost of picking the next task, and of inserting a task?

<details><summary>Solution</summary>

1. **B.** It's the leftmost node in the red-black tree (smallest `vruntime`, so it has had the least CPU so far).
2. When B's `vruntime` grows past **7 ms** (C's value), it's no longer the smallest. It's preempted and re-inserted, and **C** runs next.
3. **Slower.** High-priority tasks' `vruntime` advances slowly, so they stay on the left of the tree and get more CPU time.
4. Picking the next task is **O(1)** (the leftmost node is cached). Inserting is **O(log n)**.

</details>

### 4. Priority inversion
On one CPU there are three threads: **L** (low priority), **M** (medium, CPU-bound) and **H** (high).
- L acquires mutex X.
- H becomes ready, preempts L, and tries to lock X, so it blocks.
- M then becomes ready.
1. Without any fix, in what order do things run, and why is that bad?
2. What's the fix, and what's the order with it?

<details><summary>Solution</summary>

1. M has a higher priority than L, so **M runs** (possibly for a long time). L can't finish its critical section, so it can't release X, so H stays blocked. The effective order is **M → L (unlocks) → H**: the **high-priority task is waiting on the medium-priority one**. That's priority inversion.
2. **Priority inheritance / boosting:** when H blocks on X, **temporarily raise L to H's priority**. Now M can't preempt L, so L finishes its critical section and unlocks; its priority drops back; H runs, then M. Order: **L → H → M**.

</details>

### 5. Hyperthreading co-scheduling
A machine has 2 cores with 2 hardware threads each. Four threads have measured CPIs of **1, 1, 6, 6**.
How should you pair them on the cores, and why? Which hardware counter did you use?

<details><summary>Solution</summary>

Pair **(CPI 1 + CPI 6)** on each core.
- CPI ≈ 1 means CPU-bound; a high CPI means memory-bound.
- Mixing them means that while the memory-bound thread waits for memory, the CPU-bound thread uses the pipeline.
- Two CPU-bound threads would fight over the pipeline. Two memory-bound threads would leave the core idle.

The counter used is **CPI** (cycles per instruction), the inverse of IPC. Cache-miss counters would also work. (Fedorova's caveat: real applications' CPIs fall in a narrow 2–5 range, so it's rarely this clear-cut.)

</details>

---

## Memory Management (P3L2)

### 6. Address translation by hand
A machine has **16-bit virtual addresses** and **256-byte pages**.
1. How many bits are the offset and the VPN? How many PTEs does a flat page table have?
2. If PTEs are 2 bytes, how big is each process's page table?
3. The page table maps **VPN 0x12 → PFN 0x3C**. What's the physical address of VA **0x12AB**?
4. What happens if the valid bit for VPN 0x12 is 0?

<details><summary>Solution</summary>

1. Offset = log₂(256) = **8 bits**. VPN = 16 − 8 = **8 bits**. So 2⁸ = **256 PTEs**.
2. 256 × 2 B = **512 B**.
3. VA 0x12AB splits into VPN **0x12** and offset **0xAB**. Then PA = PFN 0x3C followed by offset 0xAB = **0x3CAB**.
4. The MMU raises a **page fault** and traps into the OS. The OS either loads the page from disk (if the address is legal), updates the PTE and restarts the instruction, or sends **SIGSEGV** (if the address is illegal).

</details>

### 7. Four-level page tables (x86-64 style)
Virtual addresses are **48 bits**, pages are **4 kB**, PTEs are **8 B**, and the table has **4 levels of 9 bits each** (9+9+9+9+12).
1. How big would a **flat** page table be?
2. How big is each table at any level of the 4-level scheme?
3. A tiny process uses only **one code page at the very bottom** of the address space and **one stack page at the very top**. How much page-table memory does it need?

<details><summary>Solution</summary>

1. 2⁴⁸⁻¹² = 2³⁶ entries × 8 B = 2³⁹ B = **512 GB per process**. That's impossible, which is why hierarchical tables exist.
2. 2⁹ entries × 8 B = **4 kB** (exactly one page).
3. 1 top-level table. Then, because the two pages fall under **different top-level entries**, each needs its own table at levels 3, 2 and 1. That's 1 + 2 + 2 + 2 = **7 tables × 4 kB = 28 kB**, instead of 512 GB.

</details>

### 8. Copy-on-write
A parent process has **100 pages**. It calls `fork()`. Afterwards, the child writes to **10 different pages**, and the parent writes to **5 other pages** (none of them the child's 10).
1. How many pages are copied at fork time?
2. How many page copies happen in total?
3. How many physical frames do the two processes use together at the end?

<details><summary>Solution</summary>

1. **0.** The child's page table points to the parent's frames, and all of them are marked read-only.
2. Each first write to a shared page faults and copies **just that page**: 10 + 5 = **15 copies**.
3. 100 originals + 15 copies = **115 frames** (instead of 200 for a full copy).

</details>

### 9. Buddy allocator
A buddy allocator manages a **64 kB** region. Requests arrive in this order: **A = 7 kB, B = 16 kB, C = 3 kB**.
1. What size block does each request get, and at what offset (assume it always uses the lowest-addressed free block that fits)?
2. How much internal fragmentation is there?
3. A is freed, then C is freed. What merges happen?

<details><summary>Solution</summary>

1. Each request is rounded up to a power of 2: A gets **8 kB**, B gets **16 kB**, C gets **4 kB**.
   - Split 64 → 32 + 32. Split [0–32) → 16 + 16. Split [0–16) → 8 + 8. **A = [0–8 kB)**.
   - **B = [16–32 kB)**.
   - Split [8–16) → 4 + 4. **C = [8–12 kB)**.
2. A wastes 1 kB, B wastes 0, C wastes 1 kB: **2 kB** of internal fragmentation.
3. **Free A:** its buddy [8–16) is split and partly used by C, so **no merge**.
   **Free C:** its buddy [12–16) is free → merge into [8–16). That block's buddy [0–8) is free (A) → merge into [0–16). That block's buddy [16–32) is B, which is in use → stop. Result: a **free 16 kB block at [0–16)**.

</details>

### 10. Incremental checkpointing
A process has **1,000 pages**. It's checkpointed every **10 s**, and about **50 pages** are modified in each interval.
1. Over one minute (6 checkpoints after the initial full one), how many pages are copied with full checkpoints vs. incremental ones?
2. What hardware feature makes the incremental version possible?
3. What's the downside of incremental checkpoints at recovery time?

<details><summary>Solution</summary>

1. **Full:** 6 × 1,000 = **6,000 pages**. **Incremental:** 6 × 50 = **300 pages** (plus the initial 1,000 in both cases).
2. The MMU's **dirty bit** (or write-protecting pages and catching the write faults) shows which pages changed since the last checkpoint.
3. Recovery has to **combine the base checkpoint with every diff** to rebuild the state, which is slower. Diffs can be merged in the background to limit this.

</details>

---

## IPC (P3L3)

### 11. Pointers in shared memory
Process P1 maps a shared segment at VA **0x7000** and P2 maps the same segment at VA **0x9000**. P1 builds a linked list in the segment and stores the pointer **0x7010** in it as the "next" field.
1. What goes wrong when P2 follows that pointer?
2. What should P1 store instead?

<details><summary>Solution</summary>

1. In P2's address space, 0x7010 isn't the same memory, and may not be mapped at all. P2 reads garbage or crashes. **The same physical memory is mapped at different virtual addresses** in each process.
2. Store an **offset from the start of the segment** (here **0x10**). Each process adds its own base address: P1 gets 0x7010, P2 gets 0x9010.

</details>

### 12. Choosing an IPC mechanism
For each case, would you choose **message passing** or **shared memory**? Why?
1. Two processes exchange a small command (~64 bytes) a few times per second.
2. A video decoder passes 8 MB frames to a renderer 60 times per second.
3. A one-off transfer of a 4 kB config blob.

<details><summary>Solution</summary>

1. **Message passing** (pipe, message queue or socket). It's simple, the kernel handles synchronization, and the per-message syscalls and copies are negligible at this rate.
2. **Shared memory.** Copying 8 MB twice per frame (user → kernel → user) is expensive. Mapping a set of buffers **once** and reusing them amortizes the setup, and after that there are no syscalls or kernel copies. You must add synchronization yourself, e.g. a process-shared mutex and condition variable, or semaphores, inside the segment.
3. **Message passing.** Setting up a mapping for a single small transfer isn't worth it. (This is the copy-vs-map trade-off that Windows LPC makes.)

</details>

### 13. Synchronizing over System V shared memory
You put a `pthread_mutex_t` into a shared segment so two processes can use it.
1. What attribute must you set, and with which call?
2. Where must the mutex live?
3. If pthreads aren't available, name two OS-provided alternatives.

<details><summary>Solution</summary>

1. `pthread_mutexattr_setpshared(&attr, PTHREAD_PROCESS_SHARED)`, then `pthread_mutex_init(&shm->mutex, &attr)`. Condition variables need the same thing (`pthread_condattr_setpshared`).
2. **Inside the shared memory segment.** A mutex in one process's private memory is invisible to the other process.
3. **Semaphores** (a binary semaphore works as a mutex; System V `semop` or POSIX `sem_*` with `pshared = 1`), and **message queues** (send "ready" / "done" messages to coordinate access).

</details>

---

## Synchronization (P3L4)

### 14. Counting semaphore
`sem_init(&s, 0, 3)` is called. Then **five** threads each call `sem_wait(&s)`.
1. How many threads proceed, and what's the semaphore's value?
2. One of the running threads calls `sem_post(&s)`. What happens?
3. What initial value makes it behave like a mutex?

<details><summary>Solution</summary>

1. **3 proceed** (3 → 2 → 1 → 0). The other **2 block**. The value is **0**.
2. One blocked thread is woken and proceeds. The value stays at 0 (the post's increment is used up by the woken thread).
3. **1** (a binary semaphore).

</details>

### 15. Reader/writer lock policy
Readers R1 and R2 hold a reader/writer lock. Writer W arrives and waits. Then reader R3 arrives.
1. Under a **reader-preference** policy, what happens to R3? What's the risk?
2. Under a **writer-preference** policy?

<details><summary>Solution</summary>

1. R3 **enters immediately**, since reading is shared. Risk: if new readers keep arriving, **W can starve**.
2. R3 **waits behind W**. Once R1 and R2 leave, W gets exclusive access, and then R3 runs. Readers can be delayed more, but writers can't starve.

</details>

### 16. Anderson queueing lock trace
A queueing lock has **p = 4** slots. Initially `flags = [has_lock, must_wait, must_wait, must_wait]` and `queuelast = 0`. Threads T1, T2 and T3 call `lock()` in that order.
1. What `myplace` does each thread get? Who enters the critical section?
2. T1 unlocks. What exactly changes, and who notices?
3. Why must each flag be on a separate cache line?
4. Under **light** load, is this the best lock? Why or why not?

<details><summary>Solution</summary>

1. `read_and_increment` hands out **0, 1, 2**. T1 sees `flags[0] == has_lock` and **enters**. T2 spins on `flags[1]` and T3 spins on `flags[2]`.
2. T1 sets `flags[0] = must_wait` (resetting its slot for reuse) and `flags[1] = has_lock`. **Only T2** is spinning on that slot, so only T2 sees the change: a **direct handoff**, with no rush of threads trying an atomic at once.
3. If two flags shared a cache line, a write to one would invalidate the other waiter's cached copy too, bringing back the coherence traffic the lock is designed to avoid (false sharing).
4. **No.** `read_and_increment` is a more expensive atomic than `test_and_set`, so **latency** is worse. Under light load, **test-and-test-and-set** wins.

</details>

### 17. Which spinlock?
For each case, pick a spinlock (test-and-set, test-and-test-and-set, delay after release, delay after each reference, or queueing) and say why:
1. A **non-cache-coherent** machine.
2. A cache-coherent **write-invalidate** machine with 32 CPUs often fighting over the same lock.
3. A cache-coherent **write-update** machine with low contention.

<details><summary>Solution</summary>

1. **Delay after each reference.** Without coherence, "spinning on a cached copy" doesn't work, since every read goes to memory. Delaying between checks cuts down that traffic.
2. **Queueing lock.** Under high contention it scales best: no herd of atomics at each release, and a direct handoff. (Static delay beats dynamic delay under high load, but the queue is best overall.)
3. **Test-and-test-and-set.** With write-update, the new value is pushed straight to the waiters' caches, with no invalidation storm. Low contention means low latency matters most.

</details>

---

## I/O Management (P3L5)

### 18. PIO vs. DMA count
A process writes a **4 kB disk block**. The device's data register is **4 bytes** wide.
1. With PIO, how many CPU store instructions does it take (including 1 command write)?
2. With DMA?
3. What must the OS do to the buffer's memory for DMA, and why?

<details><summary>Solution</summary>

1. 1 command + 4096 / 4 = 1 + **1024** = **1025 stores**.
2. **1 command store + 1 DMA configuration** (the buffer's physical address and length).
3. **Pin** the buffer's pages so they can't be swapped out or moved during the transfer. The DMA controller uses the **physical address** it was given and knows nothing about virtual memory.

</details>

### 19. A different inode layout
An inode has **8 direct pointers, 1 single-indirect and 1 double-indirect** pointer (no triple). Blocks are **2 kB** and pointers are **4 B**.
1. How many pointers fit in a block?
2. What's the maximum file size?
3. Reading the byte at file offset **20 MB** (nothing cached): how many disk reads does it take?
4. What's the largest **file system** that 4-byte block pointers can address?

<details><summary>Solution</summary>

1. 2048 / 4 = **512 pointers per block**.
2. Add up what each kind of pointer reaches:
   - direct: 8 × 2 kB = 16 kB
   - single indirect: 512 × 2 kB = 1 MB
   - double indirect: 512² × 2 kB = 2¹⁸ × 2¹¹ B = 2²⁹ B = 512 MB
   - **Total ≈ 513 MB**
3. Direct pointers cover 0–16 kB, and the single indirect covers 16 kB up to about 1 MB. 20 MB is past that, so it's in the **double-indirect** range. Reads: **inode → double-indirect block → single-indirect block → data block = 4 reads**.
4. 2³² blocks × 2 kB = 2⁴³ B = **8 TB**.

</details>

### 20. VFS objects
Match each one to its description: **file descriptor, inode, dentry, superblock**.
- (a) Lives only in memory; caches the result of resolving one path component.
- (b) A per-process handle to an open file, including its current offset.
- (c) Persistent record of a file's blocks, size and permissions.
- (d) File-system-wide layout: where inodes, data blocks and free-block maps are.

<details><summary>Solution</summary>

**(a) dentry · (b) file descriptor · (c) inode · (d) superblock**

</details>

### 21. Which optimization?
For each situation, name the file-system optimization that helps and say whether it **reduces the number of device accesses** or **makes them cheaper**:
1. A program reads a log file sequentially from start to end.
2. Pending writes are for blocks 90, 12, 88 and 14.
3. A program rewrites the same small config block 100 times in one second.
4. Many small scattered metadata updates, where crash safety matters.

<details><summary>Solution</summary>

1. **Prefetching / read-ahead.** Later reads hit the cache → **fewer** separate accesses.
2. **I/O scheduling** (reorder to 12, 14, 88, 90) → the same number of accesses, but **cheaper** (less disk-head movement).
3. **Caching / buffering** (write-back). The 100 writes go to memory and reach the disk once → **fewer** accesses.
4. **Journaling.** Scattered writes become sequential log appends, which are **cheaper**, and the log makes crash recovery quick.

</details>

---

## Virtualization (P3L6)

### 22. Name the technique
1. Unmodified Windows runs on a pre-2005 x86 CPU, and the VMM rewrites guest kernel code blocks on the fly.
2. A modified Linux kernel calls the hypervisor directly to update its page tables.
3. Since 2006, an unmodified guest kernel runs in ring 0 and its privileged instructions cause VMexits.
4. Why couldn't plain trap-and-emulate work on pre-2005 x86?

<details><summary>Solution</summary>

1. **Binary translation** (full virtualization, VMware).
2. **Paravirtualization** using **hypercalls** (Xen).
3. **Hardware-assisted virtualization** (Intel VT-x / AMD-V). The guest runs in **non-root mode, ring 0**, and the hypervisor in **root mode**.
4. **17 privileged instructions didn't trap** when run in ring 1; they failed silently (e.g. `POPF` changing the interrupt flag). The hypervisor never got control, and the guest wrongly believed the change had worked.

</details>

### 23. Shadow page tables
1. A shadow page table maps which addresses to which?
2. Why does the hypervisor write-protect the guest's own page tables?
3. What hardware feature made shadow page tables mostly unnecessary?

<details><summary>Solution</summary>

1. **Guest virtual address → machine address**, skipping the guest's "physical" addresses. The hardware MMU uses this table directly.
2. So that it **traps whenever the guest changes a mapping**, and can update the shadow table to match.
3. **Extended / nested page tables** (EPT/NPT): the hardware walks both levels itself. (Tagged TLBs also avoid flushing on VM switches.)

</details>

### 24. Device model choice
Which device virtualization model fits each requirement?
1. A database VM needs near-native NIC performance and will never be migrated.
2. Many VMs must share one disk, and VMs must be live-migratable between hosts; the guest OSes can't be modified.
3. Xen guests running modified Linux need efficient, shared network access.

<details><summary>Solution</summary>

1. **Pass-through:** direct device access, with the VMM out of the data path.
2. **Hypervisor-direct:** the VMM intercepts and emulates accesses, so VMs are decoupled from the physical device (good for sharing and migration), and guests needn't be modified.
3. **Split-device driver:** a front-end driver in the guest talks to a back-end in dom0. No emulation, good for sharing, but it requires paravirtualized guests.

</details>

---

## RPC (P4L1)

### 25. XDR wire size
An XDR `.x` file defines:
```c
struct student {
    int    id;
    string name<20>;
    int    scores<10>;
};
```
How many bytes are sent over the wire for `id = 7, name = "Bob", scores = [90, 85]`?

<details><summary>Solution</summary>

- `id`: **4 B**
- `name`: 4 B length + 3 chars + 1 B padding (to reach a multiple of 4) = **8 B** (no `\0` is sent)
- `scores`: 4 B length + 2 × 4 B = **12 B**
- **Total = 24 bytes**

</details>

### 26. Retrying after a timeout
A client's RPC call times out. It can't tell whether the request was lost, the server crashed, or the reply was lost. Which of these calls are **safe to retry automatically**?
1. `read(file, offset = 0, len = 100)`
2. `append(file, "hello")`
3. `set_balance(acct, 50)`
4. `deposit(acct, 50)`

<details><summary>Solution</summary>

Safe to retry: **1 and 3**. They're **idempotent**: running them twice has the same effect as running them once.

Not safe: **2 and 4**. If the first request actually ran, a retry would append twice or deposit twice. These need **at-most-once** semantics (request IDs plus duplicate detection on the server), or a check with the application before retrying.

</details>

### 27. RPC design trade-offs
1. Name the four main RPC design decisions.
2. What are the two options for handling pointer arguments, and the downside of each?
3. Sun RPC binding: where does a client look up a service's port, and on which port does that lookup service listen?

<details><summary>Solution</summary>

1. **Binding** (how to find the server), **IDL** (interface and encoding), **pointers**, and **partial-failure handling**.
2. **Disallow pointers:** simple, but restrictive for programmers. **Serialize the pointed-to data:** convenient, but a deep copy costs time, and the server works on a copy, so its changes don't affect the client's original.
3. The **per-machine registry, `portmapper` (rpcbind)**, on **port 111**. `clnt_create(host, prog, vers, proto)` asks that host's portmapper for the port and returns a client handle.

</details>

---

## Distributed File Systems (P4L2)

### 28. Server crash recovery
A DFS server crashes and reboots.
1. If it's **stateless** (like NFSv3), what do clients need to do?
2. If it's **stateful** (like Sprite or NFSv4), what's the problem, and what are the options?
3. Can a stateless server support Sprite-style caching? Why not?

<details><summary>Solution</summary>

1. **Nothing special.** Every request is self-contained (file handle, offset…), so clients just retry, and the rebooted server can handle them.
2. The server has lost track of who has which files open and cached, and who holds locks or dirty data. It must **rebuild that state**: from a checkpoint or on-disk log, or by asking clients to re-report their opens and cached files. Until then, consistency guarantees are at risk.
3. **No.** Coherent caching needs the server to know **who caches what**, so it can invalidate copies, recall dirty blocks or turn caching off. A stateless server doesn't keep that information.

</details>

### 29. Sprite scenarios
Using Sprite's rules (write back blocks unmodified for 30 s, every 30 s; every open goes to the server; no caching under concurrent write sharing):
1. Client A opens file F for writing, writes from t = 0 to t = 5 s, and closes it at t = 6 s. At t = 20 s, client B opens F for reading. What does the server do, and what does B see?
2. Now A **still has F open for writing** when B opens it for reading at t = 20 s. What changes?
3. A writes one block at t = 0, never touches it again, and nobody else opens F. Roughly when is that block written to the server?

<details><summary>Solution</summary>

1. **Sequential sharing.** A's dirty blocks probably haven't been written back yet (they're less than 30 s old). B's open goes to the server, which **contacts A to retrieve the dirty blocks** and bumps the file's **version**. B reads the latest data and **can cache** the file.
2. **Concurrent write sharing** (open on more than one client, with at least one writer). The server fetches A's dirty blocks and **marks F not cacheable**. From then on, all of A's and B's reads and writes go to the server, until enough closes make F cacheable again.
3. At the **first 30-second scan once the block has been unmodified for 30 s**, so around t = 30 s (worst case just under 60 s, depending on when the scan runs). If F is deleted before then, the data may **never** be written back. That was one of Sprite's goals.

</details>

### 30. Replication vs. partitioning under failure
A file service runs on **3 servers** with requests evenly spread across files.
1. With **full replication**, what share of requests fail when one server crashes? What does a write cost?
2. With **even partitioning**?
3. How do real systems get the best of both?

<details><summary>Solution</summary>

1. **0%.** The other two servers have every file. But each **write must reach all replicas** (or be written once and propagated, then reconciled).
2. **~33%.** That server's third of the files is unavailable. Writes are simple (one owner per file).
3. **Partition the data, then replicate each partition** (e.g. 3 copies). That gives scalability *and* fault tolerance.

</details>

---

## Distributed Shared Memory (P4L3)

### 31. False sharing
```c
struct { int a; int b; } counters;   // both fields on the same 4 kB page
```
Node 1 increments `a` 1,000 times while node 2 increments `b` 1,000 times, interleaved. The DSM shares at **page granularity** and allows a **single writer** per page.
1. Why is this slow even though the nodes never touch each other's variable?
2. How would you fix it?

<details><summary>Solution</summary>

1. **False sharing.** Each write needs write ownership of the **whole page**. Since `a` and `b` are on the same page, it **ping-pongs** between the nodes, with up to about 2,000 page transfers and invalidations, even though no data is actually shared.
2. Put `a` and `b` on **different pages** (pad or align them), or use **object-level** granularity so each variable is tracked separately.

</details>

### 32. Home node at work
Page P's home node is **node 3**. Nodes **1 and 4** have read-only copies. A process on **node 2** writes to P. Walk through what happens.

<details><summary>Solution</summary>

1. Node 2 has no writable mapping for P, so the write **traps** (MMU fault) into the DSM layer.
2. Node 2 looks up P's manager in its local copy of the **replicated global map** (page → home node) and finds node 3, with no network lookup needed.
3. Node 2 sends a **write request** to node 3.
4. Node 3 checks P's **local metadata** (sharers = {1, 4}, current owner), **invalidates the copies on nodes 1 and 4**, and gets the latest data from the current owner if needed.
5. Node 3 records **node 2 as the new owner** and replies with the page or write permission.
6. Node 2 maps P **read-write** and restarts the write.

</details>

### 33. Sequential or causal?
All memory starts at 0. P1 does `W(m1) = a`. P2 does `W(m2) = b`. Neither one reads anything first.
- P3 reads `m1 = a`, then `m2 = 0`.
- P4 reads `m2 = b`, then `m1 = 0`.
1. Is this execution **sequentially consistent**?
2. Is it **causally consistent**?

<details><summary>Solution</summary>

1. **No.** P3 sees the m1 write **before** the m2 write, and P4 sees the m2 write **before** the m1 write. Sequential consistency requires **all processes to agree on one order** of the writes.
2. **Yes.** The two writes are **concurrent**: no process read one value before writing the other, and each comes from a different process. Causal consistency lets concurrent writes appear in different orders to different processes.

</details>

### 34. Weak consistency
P1: `W(m1) = 1`, then `Sync`. Afterwards, P2 does the following. Which reads are **allowed** under weak consistency?
1. P2 reads `m1 = 0` **without** doing its own `Sync`.
2. P2 does `Sync`, then reads `m1 = 0`.
3. P2 does `Sync`, then reads `m1 = 1`.

<details><summary>Solution</summary>

1. **Allowed.** Without a sync of its own, P2 gets no guarantee of seeing P1's update.
2. **Not allowed.** After P1's sync, and P2's own sync after it, P2 must see every update P1 made before its sync.
3. **Allowed** (and required).

</details>

### 35. Global map vs. local metadata
Why does a page-based DSM **replicate** the page → home-node map on every node, but **partition** the per-page state (sharers, owner, locks) across the home nodes?

<details><summary>Solution</summary>

- The **map** is small and **rarely changes** (only on rebalancing or failure). Copying it everywhere lets any node find a page's manager **locally, with no network round trip**.
- The **per-page state** is large and **changes on almost every access**. Replicating it would create a coherence problem for the metadata itself. Keeping it only at the home node gives **one owner per piece of metadata**, and spreads both the memory and the management work across all nodes.

</details>

---

## Datacenter Technologies (P4L4)

### 36. Failure probability
Each component fails independently with probability **p = 0.01**.
1. What's the probability that at least one of **50** components fails?
2. Of **500** components?
3. What design lesson follows?

<details><summary>Solution</summary>

1. 1 − 0.99⁵⁰ ≈ 1 − 0.605 = **~39%**
2. 1 − 0.99⁵⁰⁰ ≈ 1 − 0.0066 = **~99.3%**
3. At datacenter scale, **something is always failing**. Systems need replication, retries and timeouts, failover and health monitoring as **normal** operation, not as an exception.

</details>

### 37. Service models
Classify each one as **IaaS, PaaS or SaaS**, and say what the customer manages:
1. Renting a Linux VM, then installing your own runtime and app.
2. Pushing code to a platform that runs and scales it for you (e.g. Google App Engine, Heroku).
3. Using a hosted email or file-sync product (e.g. Gmail, Dropbox).

<details><summary>Solution</summary>

1. **IaaS.** You manage the OS, middleware, runtime, data and app.
2. **PaaS.** You manage only the app and its data.
3. **SaaS.** You manage only your data and settings.

</details>

### 38. Why the cloud works
Customer A needs **100 servers** for one week a year and **5** the rest of the time. Explain, using the two economic principles from lecture, why a cloud provider can offer this cheaply.

<details><summary>Solution</summary>

- **Law of large numbers:** across thousands of customers, individual peaks don't line up, so **total demand is fairly steady**. The provider can size for the total and use the capacity others aren't using that week to serve A's spike. A doesn't have to buy 100 servers that sit idle 51 weeks a year.
- **Economies of scale:** buying and running hardware in bulk (power, cooling, staff, automation) makes the **per-server cost lower** than A could achieve alone, so the provider can charge A per use and still make a profit.

</details>

### 39. Homogeneous or heterogeneous?
A photo site serves three kinds of requests: **upload + resize** (CPU-heavy), **thumbnail browsing** (very cacheable), and **search** (needs a large in-memory index). Would you use a functionally homogeneous or heterogeneous design? Give one benefit and one cost.

<details><summary>Solution</summary>

**Heterogeneous** (specialized nodes):
- **Benefit:** each service gets the right hardware and its own **cache and locality**. Thumbnail nodes keep hot images in memory, search nodes keep the index in RAM, and each tier scales independently according to demand.
- **Cost:** a **more complex front end** (route requests by type) and more management. You also need to **profile** load to avoid hot spots and idle nodes.

*(A homogeneous design would have simpler routing, but every node would need the index and the CPU power, and its caches would be diluted.)*

</details>
