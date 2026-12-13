---
tags: OMSCS, GIOS, DFS, StudyGuide
---
# P4L2 Distributed File Systems — Condensed

> **TL;DR:** A DFS hides remote storage behind the VFS. The practical design is **caching on the client plus coherence with the server**, which needs a *stateful* server. The key question is sharing semantics (UNIX, session, periodic, immutable, transactional). NFS uses session-like semantics with periodic checks and leases. Sprite used workload traces to choose **write-back every 30 s, no directory caching, and disable caching on concurrent writes**.
>
> Full notes: [P4L2 Distributed File Systems (DFS)](../P4L2%20Distributed%20File%20Systems%20%28DFS%29.md)

## DFS models
- Client and server on different machines
- Servers **replicated** (all files on each), **partitioned** (a subset on each), or both
- **Peer**-like: every node stores and serves files

## Remote access spectrum

| | **Upload/download** (FTP, SVN) | **True remote access** | **Practical compromise** |
|---|---|---|---|
| How | Fetch the whole file, work locally, upload it back | Every op goes to the server | Clients **cache blocks** and must notify/check the server |
| ✅ | Fast local ops | Centralized → easy consistency | Low latency, scalable, server still in control |
| ❌ | Whole-file transfer for tiny changes; server loses control | Network cost on every op; poor scalability | More complex clients and server |

## Stateless vs. stateful server

| **Stateless** | **Stateful** |
|---|---|
| Every request is self-contained (more bytes per request) | Tracks who caches or has open what |
| **Can't** support caching or coherence | Supports caching, locking, incremental ops |
| Crash → just restart | Crash → needs checkpointing/recovery |
| No server memory/CPU for state | Overhead to maintain state and consistency |

## Caching & coherence
Files can be cached in client memory, on the client's disk, or in the server's buffer cache.
**SMP** coherence: write-invalidate or write-update, **on every write**. **DFS** coherence: client- or server-driven, **on demand, periodically, or on open**. Per-write coherence would be too expensive.

## Sharing semantics

| Semantics | Rule | Notes |
|---|---|---|
| **UNIX** | Every write is visible immediately | Ideal, but impractical in a DFS |
| **Session** | Write back on `close()`, refresh on `open()` | Easy to reason about, but long windows of inconsistency |
| **Periodic** | Write back and invalidate periodically; **leases** (not exclusive locks); `flush`/`sync` API | Bounds how stale data can get |
| **Immutable** | Never modify; create new versions | |
| **Transactions** | All changes are atomic | |

Since directories are shared and changed differently from files, **optimize for the common case** and use **different policies for files and directories** (e.g. session semantics for files, UNIX semantics for dirs).

## Replication vs. partitioning

| **Replication** | **Partitioning** |
|---|---|
| Every node has all files | Each node has a subset |
| Load balancing, availability, fault tolerance | Scales with FS size; single-file writes are simple |
| Writes are complex (synchronous to all, or write one and propagate); replicas must reconcile (e.g. voting) | A node failure loses that portion; hot spots make load balancing hard |

## NFS
![NFS](../images/Pasted%20image%2020221203134410.png)

- `open` → the server returns a **file handle** that the client sends with every request. If the file is deleted, the handle goes **stale**.
- **NFSv3 is stateless; NFSv4 is stateful.**
- **Caching:** session-like (flush on close, check on open) plus **periodic checks: 3 s for files, 30 s for directories**. NFSv4 adds **delegation** (the client owns the file for a while, so no checks are needed).
- **Locking:** **lease-based** with expiry; the client must release or renew. NFSv4 adds **share reservations** (reader/writer).

## Sprite DFS (Nelson et al.)
**Trace findings:**
- 33% of accesses are writes
- 75% of files are open < 0.5 s, 90% < 10 s
- 20–30% of new data is deleted within 30 s, 50% within 5 min
- **Concurrent sharing is rare**

**Conclusions:**
- Caching is good, but **write-through isn't enough**
- Session semantics cost too much; write-back on close isn't needed
- Don't *optimize* for concurrent sharing, but still *support* it

**Design:**
- **Write-back caching:** every 30 s, flush blocks that haven't been modified for 30 s
- **Every `open` goes to the server**
- **Directories are not cached**
- **Concurrent write sharing → caching is disabled** for that file

**Per-file state:**
- Client: cached?, cached blocks, a timer per dirty block, version
- Server: readers, writer, version, cacheable?

| Scenario | What happens |
|---|---|
| **Sequential** write sharing (W₂ opens after W₁ closes) | The server pulls W₁'s dirty blocks and bumps the version; W₂ can cache |
| **Concurrent** write sharing (W₃ opens while W₂ has it open) | The server pulls W₂'s dirty blocks and **disables caching for everyone**; the server mediates all access until a close makes the file cacheable again |
