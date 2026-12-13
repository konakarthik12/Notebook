---
tags: OMSCS, GIOS, Synchronization, StudyGuide
---
# P3L4 Synchronization Constructs — Condensed

> **TL;DR:** Every sync construct needs **hardware atomic instructions**. On multiprocessors, atomics bypass the cache and generate coherence traffic, so how a spinlock spins matters a lot. Anderson's paper: no spinlock wins everywhere. The **queueing lock** is best under high contention, and **test-and-test-and-set** is best under light contention.
>
> Full notes: [P3L4 Synchronization Constructs](../P3L4%20Synchronization%20Constructs.md)

## Constructs
- **Spinlock:** a mutex where the waiter *busy-spins* instead of blocking.
- **Semaphore:** an integer counter. `wait` decrements, or blocks if the value is 0; `post` increments. Initialized to 1, it's a mutex. API: `sem_init(&s, pshared, count)`, `sem_wait`, `sem_post`.
- **Reader/writer lock:** shared reads, exclusive writes (`read_lock`/`write_lock`). Semantics vary: recursive reads, upgrade/downgrade, how it interacts with priority.
- **Monitor:** a high-level construct that does lock, check and signal on entry and exit (Java `synchronized`, MESA).
- **Others:** serializers, path expressions, barriers (wait until N threads arrive), rendezvous, wait-free/RCU.

## Why hardware atomics?
`while (lock == BUSY); lock = BUSY;` is a race: two threads can both see the lock as free.
Atomic instructions (`test_and_set`, `read_and_increment`, `compare_and_swap`) check and set in one indivisible step.

## Caches & coherence (SMP)
- Write policies: **no-write** (bypass the cache), **write-through** (cache + memory), **write-back** (memory updated later).
- **Non-cache-coherent (NCC):** software keeps caches consistent. **Cache-coherent (CC):** hardware does, by either:
  - **Write-invalidate (WI):** invalidate other copies. Less traffic; cost amortized over several writes.
  - **Write-update (WU):** push the new value to other copies. Visible immediately.
- **Atomics go to the memory controller**, bypassing the cache, and **always** create coherence traffic → they're slow and cause contention.

## Spinlock metrics
1. **Latency:** time to acquire a *free* lock.
2. **Delay:** time from release to the next acquire.
3. **Contention:** bus/interconnect traffic.

(Lowering contention usually hurts 1 or 2.)

## Spinlock implementations

| Spinlock | Code idea | Latency | Delay | Contention |
|---|---|---|---|---|
| **Test-and-set** | `while(test_and_set(lock)==busy);` | ✅ best | ✅ | ❌ worst: spins on the atomic |
| **Test-and-test-and-set** (spin on read) | `while(lock==busy \|\| test_and_set(lock)==busy);` | OK | OK | NCC: no better · CC+WU: OK · **CC+WI: terrible** (everyone misses, then everyone runs `test_and_set`) |
| **Delay after release** | wait for free → `delay()` → try again | ✅ | ❌ worse | ✅ better |
| **Delay after each reference** | `delay()` on every failed check | OK | ❌ even worse | ✅ better; works on NCC |
| **Queueing (Anderson) lock** | each thread spins on its own array slot | ❌ (`read_and_increment` is costlier) | ✅ best: direct handoff | ✅ best: only one CPU sees the lock free |

- **Static delay:** a fixed delay (e.g. based on CPU ID). Simple, but wastes time under low contention.
- **Dynamic delay:** random backoff that grows with *perceived* contention (failed `test_and_set`s). Don't let a long critical section blow it up.

### Anderson queueing lock
```c
init:   flags[0] = has_lock; flags[1..p-1] = must_wait; queuelast = 0;
lock:   myplace = read_and_increment(queuelast) % p;
        while (flags[myplace] == must_wait);   // spin on own slot
        flags[myplace] = must_wait;            // reset for reuse
unlock: flags[(myplace + 1) % p] = has_lock;   // hand off to next
```
Needs CC, an atomic `read_and_increment`, **each flag on its own cache line**, and O(p) space per lock.

## Performance results (Anderson)
![Spinlock performance](../images/Pasted%20image%2020221105223723.png)
*(Spin-on-read and queue have their colors swapped in the legend.)*

| | High load (many CPUs) | Light load |
|---|---|---|
| Best | **Queue** | **Test-and-test-and-set** (low latency) |
| Delay variants | **Static > dynamic**; delay after reference > after release | **Dynamic > static** |
| Worst | Test-and-test-and-set | Queue (`read_and_increment` latency) |

**Lesson:** there's no single best design; it depends on the workload.
