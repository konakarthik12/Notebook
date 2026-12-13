---
tags: OMSCS, GIOS, Distributed, StudyGuide
---
# P4L3 Distributed Shared Memory — Condensed

> **TL;DR:** DSM pools memory across nodes so you can scale past one machine (but memory gets slower). The design choices are granularity (watch for **false sharing**), access pattern, migration vs. replication, and push vs. pull coherence. Page-based DSM uses a **home node** per page and the **MMU traps** to intercept accesses. Know the consistency models cold: **strict ⊃ sequential ⊃ causal ⊃ weak**.
>
> Full notes: [P4L3 Distributed Shared Memory](../P4L3%20Distributed%20Shared%20Memory.md)

## Peer distributed apps
Each node **owns** part of the state, runs part of the service, and is a peer. (Not pure peer-to-peer, since some nodes may do management.) Examples: big data analytics, web search, content sharing, DSM.

## DSM basics
- Each node contributes memory and serves reads and writes from other nodes, under a consistency protocol.
- ✅ Scales beyond one machine's memory, and more memory per dollar. ❌ Slower access.
- Practical thanks to low-latency interconnects such as **RDMA**.
- **Hardware DSM:** NICs turn remote accesses into messages. Expensive; used in supercomputers.
- **Software DSM:** done by the OS or the language runtime. Hybrids also exist.

## Design choices

**Sharing granularity**

| Granularity | Verdict |
|---|---|
| Cache line | Overhead too high |
| Variable | Still too fine |
| **Page** | OS-level, transparent ✅ |
| **Object** | Language runtime; no OS changes; less general |

⚠️ **False sharing:** `x` (written only by A) and `y` (written only by B) sit on the same page, so the page ping-pongs between nodes for no reason. Coarser granularity amortizes costs but makes false sharing more likely.

**Access pattern:** SRSW, MRSW, **MRMW** (most DSMs target MRMW, the general case).

**Migration vs. replication** (the goal is low latency):
- **Migration:** move the data to whoever needs it. Good for SRSW.
- **Replication:** cache copies on many nodes. More general, but needs consistency management, whose cost grows with the number of copies (so limit replicas).

**Coherence timing:** SMP-style per-write coherence is too costly, so choose:
- **Push** invalidations on write: eager, pessimistic, proactive
- **Pull** updates periodically or on demand: lazy, optimistic, reactive

## Page-based DSM architecture
![DSM architecture](../images/Pasted%20image%2020221204201254.png)

- All nodes' memory forms one page pool. A page's **address = home node ID + page frame #**.
- The **home (manager) node** tracks the page's state (who accesses or modifies it, cacheable?, locked?) and its current **owner** (which may not be the home node). It drives coherence.
- **Global map (replicated on every node):** page ID → manager node. **Per-page metadata (partitioned)** lives at the managers. The manager can be changed (on failure or rebalancing).
- Explicit replicas can be added for load balancing, performance or reliability.

**Implementation:** use the **MMU**. Invalid or protected mappings trap into the OS, which hands control to the DSM layer to send remote requests or coherence messages. Local, non-shared pages pay no overhead. Dirty bits help too. Object-level DSM does the same in software.

## Consistency models
A **consistency model** is a contract: *memory behaves correctly if software follows the rules* (ordering, update visibility, sync APIs). Notation: R_m1(x) means x was read from location m1; W_m1(x) means x was written to m1.

| Model | Guarantee |
|---|---|
| **Strict** | Every write is visible everywhere instantly, in real-time order. **Impossible in practice** (latency, reordering). |
| **Sequential** | Any interleaving is fine, but **every process sees the same interleaving**, and each process's own ops stay in program order. |
| **Causal** | **Causally related writes** (a write that depends on a value read) are seen in order by everyone. Concurrent writes can appear in any order. A single processor's writes stay in order. |
| **Weak** | Guarantees only at **sync points**: updates before a sync become visible to a process **after that process also syncs**. Variants: a single sync, sync per page/region, separate **acquire/release** (entry/exit). Less data movement, more metadata. |

### Worked examples
![Sequential consistency](../images/Pasted%20image%2020221204205355.png)
**Sequential:** P3 and P4 must agree on whether M1 or M2 changed first. If they disagree, it is **not** sequential.

![Causal violation](../images/Pasted%20image%2020221204210822.png)
**Not causal:** P2 read M1 = x and then wrote M2 = y (so y depends on x). A process that sees M2 = y must not then read M1 = 0.

![Neither causal nor sequential](../images/Pasted%20image%2020221205173337.png)
**Neither causal nor sequential:** M3 = z was written after reading M2 = y, but P4 sees M3 = z and M2 = 0.

![Weak consistency](../images/Pasted%20image%2020221205174310.png)
**Weak only:** P2 and P3 read without syncing, so they get no guarantees about M1 and M2.

**How to check a trace:**
1. Is there a single global order that every process agrees with? → sequential.
2. If not, does any process see an effect before its cause? If not → causal.
3. Without syncs, only weak applies.
