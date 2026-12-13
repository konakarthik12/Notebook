---
tags: OMSCS, GIOS, Scheduling, StudyGuide
---
# P3L1 Scheduling — Condensed

> **TL;DR:** The scheduler picks which ready task runs next (and on which CPU). Policy and runqueue data structure go hand in hand. Short timeslices help I/O-bound tasks; long timeslices help CPU-bound tasks. Linux went O(1) → CFS. On SMT/multicore, think cache affinity and mixing CPU-bound with memory-bound threads.
>
> Full notes: [P3L1 Scheduling](../P3L1%20Scheduling.md)

## When does the scheduler run?
- CPU goes idle
- A task becomes ready (I/O completes, interrupt, new task created)
- A timeslice expires

To dispatch a task it does a context switch, enters user mode and sets the PC.

## Metrics
Throughput · avg. completion time · avg. wait time · CPU utilization

## Algorithms at a glance

| Algorithm | Idea | Runqueue | Notes |
|---|---|---|---|
| **FCFS** | Run in arrival order | FIFO queue | Simple; long jobs block short ones |
| **SJF** | Shortest job first | Ordered list (O(n) insert) or tree (O(log n)) | Must *estimate* run time (history, windowed avg.) |
| **SJF + preempt** | Preempt if a shorter job arrives | same | |
| **Priority + preempt** | Preempt if a higher-priority job arrives | Per-priority queues or ordered tree | **Starvation** → fix with **priority aging** (priority = f(actual priority, time waiting)) |
| **Round robin** | Pick first task; tasks may yield on I/O | FIFO | With **timeslicing**, tasks are preempted after their quantum |

### Priority inversion
A low-priority task holds a lock that a high-priority task needs, so a medium-priority task effectively runs ahead of the high one.
**Fix:** temporarily boost the lock holder's priority to the waiter's, then drop it after unlock (priority inheritance).

![Priority inversion](../images/Pasted%20image%2020221009170610.png)

## Timeslices
- **Timeslice (quantum):** the max uninterrupted time a task gets. A task can run for less (it blocks on I/O, or a higher-priority task arrives).
- Pros: short tasks finish sooner, better responsiveness, I/O starts sooner, and the scheduler doesn't need to know run times.
- Cons: overhead from interrupts, scheduling and context switches. **Keep the timeslice ≫ the context switch time.**

| Task type | Prefers | Why |
|---|---|---|
| CPU-bound | **Longer** timeslice | Fewer context switches → higher throughput and utilization |
| I/O-bound | **Shorter** timeslice | Issues I/O sooner → better device utilization and responsiveness |

### CPU utilization formula (common quiz)
1. Find a recurring interval in which every task gets to run once.
2. Add up the useful run time and the context switch overhead inside it.

$$\text{util} = \frac{t_{running}}{t_{running} + t_{overhead}}$$

*Example (10 I/O tasks that each run 1 ms and then block, 1 CPU task, 0.1 ms per switch):*
- 1 ms slice: 11 / (11 + 1.1) ≈ **91%**
- 10 ms slice: 20 / (20 + 1.1) ≈ **95%**

## Multi-Level Feedback Queue (MLFQ)
![MLFQ](../images/Pasted%20image%2020221010195444.png)

- Top queue: shortest slice (8 ms), highest priority (I/O-bound). Bottom queue: longest slice (≈FCFS), lowest priority (CPU-bound).
- New tasks enter at the **top**.
- A task that uses its whole slice is **pushed down**. A task that yields early **stays**, or is **pushed up** from a lower queue.
- MLFQ ≠ plain priority queues, because of the **feedback** that moves tasks between levels. (Solaris used 60 levels.)

## Linux schedulers

| | **O(1)** | **CFS** (replaced O(1) in 2.6.23) |
|---|---|---|
| Structure | Two arrays, **active** and **expired**, each with 140 priority lists plus a bitmap | **Red-black tree** ordered by `vruntime` |
| Pick next | Bitmap finds the highest-priority non-empty list → O(1) | Leftmost node → O(1) |
| Add task | O(1) | O(log n) |
| Priorities | 0–99 real-time, 100–139 timesharing (default 120, nice −20…19) | `vruntime` advances **slower** for high priority and **faster** for low priority |
| Feedback | Long sleep → interactive → priority −5 (boost); short sleep → priority +5 | A running task is preempted once its `vruntime` exceeds the leftmost one |
| Flow | A task whose slice expires goes to **expired**; swap the arrays when active is empty | Single tree for all priorities |
| Problem | Poor interactive performance, no fairness guarantees | — |

## Multi-CPU scheduling
- **Cache affinity:** keep a task on the same CPU so its cache stays hot → use **per-CPU runqueues** and a hierarchical scheduler with load balancing (by queue length, or when a CPU goes idle).
- **NUMA-aware scheduling:** keep a task near the memory node that holds its data.
- **Hyperthreading (SMT/CMT):** several register sets per core give near-zero-cost switches (vs. 100+ cycles for a memory access). They appear to the OS as extra CPUs.

### What to co-schedule on hyperthreads (Fedorova paper)
- **Mix CPU-bound and memory-bound threads** on the same core. Two CPU-bound threads contend for the pipeline; two memory-bound threads leave the CPU idle.
- To tell them apart, use **hardware counters** (IPC/CPI, cache misses) via `perf` or `oprofile`. Sleep time doesn't work, because memory-bound ≠ I/O-bound.
- **CPI** is good in theory, but real workloads cluster around CPI 2–5, so it's a weak signal in practice.
- **Takeaway:** contention for the **last-level cache (LLC)** matters most. Schedulers should be contention-aware, not just load-balancing.
