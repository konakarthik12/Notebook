# GIOS Final Exam Study Guide (P3 + P4)

Condensed versions of the P3 and P4 lecture notes, meant for final exam review. Each guide starts with a TL;DR, puts comparisons in tables, and keeps the key diagrams and quiz formulas. Every guide links back to its full note.

| Lesson | Guide | One-line takeaway |
|---|---|---|
| P3L1 | [Scheduling](P3L1%20Scheduling.md) | Short timeslices suit I/O-bound tasks, long ones CPU-bound; MLFQ, O(1) vs. CFS; co-schedule CPU-bound with memory-bound threads |
| P3L2 | [Memory Management](P3L2%20Memory%20Management.md) | Page table math, multi-level tables + TLB, buddy/slab allocators, demand paging, COW |
| P3L3 | [Inter-Process Communication](P3L3%20Inter-Process%20Communication.md) | Message passing (syscall + copy every time) vs. shared memory (set up once, you synchronize) |
| P3L4 | [Synchronization Constructs](P3L4%20Synchronization%20Constructs.md) | Spinlock variants vs. latency/delay/contention; Anderson queueing lock |
| P3L5 | [I/O Management](P3L5%20IO%20Management.md) | PIO vs. DMA, VFS objects, inode max-file-size math |
| P3L6 | [Virtualization](P3L6%20Virtualization.md) | Type 1/2; binary translation vs. paravirtualization; shadow page tables; device models |
| P4L1 | [RPC](P4L1%20RPC.md) | Stubs, IDL, binding; Sun RPC/XDR encoding sizes |
| P4L2 | [Distributed File Systems](P4L2%20Distributed%20File%20Systems.md) | Sharing semantics, NFS, Sprite's trace-driven design |
| P4L3 | [Distributed Shared Memory](P4L3%20Distributed%20Shared%20Memory.md) | Granularity and false sharing; strict ⊃ sequential ⊃ causal ⊃ weak |
| P4L4 | [Datacenter Technologies](P4L4%20Datacenter%20Technologies.md) | Homogeneous vs. heterogeneous scale-out; IaaS/PaaS/SaaS; 1 − (1−p)ⁿ |

**Answers to the official review questions:** [Final Exam Questions - Answers](Final%20Exam%20Questions%20-%20Answers.md)

**Extra practice problems (new, not from the sample final):** [Practice Problems](Practice%20Problems.md)

Practice questions: [P4LX Final Preparation](../P4LX%20Final%20Preparation.md) · [P4LX2 Final Exam Review Questions](../P4LX2%20Final%20Exam%20Review%20Questions.md)
