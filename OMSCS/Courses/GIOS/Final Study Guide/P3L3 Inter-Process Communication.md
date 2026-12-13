---
tags: OMSCS, GIOS, IPC, StudyGuide
---
# P3L3 Inter-Process Communication — Condensed

> **TL;DR:** Message-based IPC (pipes, message queues, sockets) is simple but pays a syscall and a copy on every operation. Shared memory is set up once, after which processes read and write directly with no syscalls, but *you* must synchronize it.
>
> Full notes: [P3L3 Inter-Process Communication](../P3L3%20Inter-Process%20Communication.md)

## Message-based vs. memory-based

| | **Message passing** | **Shared memory** |
|---|---|---|
| How | The kernel manages a channel (buffer/FIFO); processes `send`/`recv` through a port | The OS maps the same physical pages into both address spaces (at *different* VAs) |
| Cost | Every op is a syscall + data copy. A request/response takes **4 user/kernel crossings and 4 copies** | Syscalls only at setup; fewer copies |
| Sync | Handled by the kernel ✅ | **Your job** ❌ (plus protocol and buffer management) |
| Examples | Pipes (byte stream), message queues (SysV/POSIX), sockets | SysV shm, POSIX shm, `mmap`ed files, Android `ashmem` |

![Message passing](../images/Pasted%20image%2020221017201524.png)
![Shared memory](../images/Pasted%20image%2020221017202330.png)

- **Sockets:** if both processes are on the same machine, the kernel skips the full network stack.

## Copy vs. map
- **Copy:** CPU cycles to copy data into and out of the channel on every message.
- **Map:** a one-time (expensive) mapping, then cheap access. It pays off when the mapping is reused, or for one large transfer.
- Windows **LPC** uses this trade-off: copy small messages, map large ones.

## Shared memory lifecycle
1. **Create:** the OS assigns a unique key.
2. **Attach:** map it into the VA space.
3. **Detach:** unmap. *The segment still exists.*
4. **Destroy:** only when explicitly removed (or on reboot).

| | **SysV** | **POSIX** |
|---|---|---|
| Key | `ftok(path, id)` → key (same args give the same key) | Name → file descriptor (in tmpfs) |
| Create/open | `shmget(key, size, flags)` | `shm_open()` |
| Attach | `shmat(id, addr, flags)` | `mmap()` |
| Detach | `shmdt(addr)` | `munmap()` |
| Destroy | `shmctl(id, IPC_RMID, …)` | `shm_unlink()` |

CLI: `ipcs -m` lists segments; `ipcrm -m <id>` removes one.

## Synchronizing shared memory
- **Pthreads:** set `PTHREAD_PROCESS_SHARED` on the mutex and condition variable attributes, and **put the mutex and CV *inside* the shared segment.**
- **Message queues:** P1 writes the data and sends "ready"; P2 reads it and replies "ok".
- **Semaphores:** a binary semaphore works as a mutex (0 = block, 1 = decrement and go).

## Design considerations
- **How many segments?** One large segment needs an allocator to manage it; many small segments need a pool and a way to pass segment IDs (e.g. a queue).
- **What size?** Segment size = message size works for fixed sizes, but the OS caps segment size. If segment < message, transfer in **rounds** with a protocol that tracks progress.
