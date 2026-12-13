---
tags: OMSCS, GIOS, Memory, StudyGuide
---
# P3L2 Memory Management — Condensed

> **TL;DR:** The OS maps virtual addresses (VAs) to physical addresses (PAs) using pages (dominant) or segments. The hardware MMU and TLB do the translation; the OS does allocation and replacement. Multi-level page tables save space; the TLB hides their latency. Demand paging, copy-on-write and checkpointing are built on MMU tricks.
>
> Full notes: [P3L2 Memory Management](../P3L2%20Memory%20Management.md)

## Who does what?

| Hardware (MMU) | OS (software) |
|---|---|
| VA→PA translation, TLB caching | Decides which PAs go to which process (allocation) |
| Faults on invalid access or bad permissions | Page fault handler, replacement/swap policy |
| Register pointing to the current page table | Switches that register on a context switch |

## Paging
- Virtual **pages** and physical **page frames** are the same size. **Page tables are per process.**
- **VA = VPN + offset.** The VPN indexes the page table to get the PFN, then **PA = PFN + offset**.
- **Allocation on first touch:** a frame is allocated only when the page is first used.
- **PTE flags:** Present/valid, Dirty (written), Accessed (read/write), Protection (R/W/X).
- Invalid access → MMU **traps** → page fault handler either brings the page in from disk or raises SIGSEGV.

![Page table](../images/Pasted%20image%2020221016160259.png)

### Page table size (quiz formula)
$$\#\text{PTEs} = \frac{2^{\text{address bits}}}{\text{page size}} \qquad \text{size} = \#\text{PTEs} \times \text{PTE size}$$

- 32-bit, 4 kB pages, 4 B PTEs → 2²⁰ × 4 B = **4 MB per process**
- 64-bit, 4 kB pages, 8 B PTEs → 2⁵² × 8 B = **32 PB per process** (that's why we need multi-level tables)
- 12-bit address space, 32 B pages → 2¹²/2⁵ = **128 entries**; 512 B pages → **8 entries**

## Multi-level page tables
![Two-level address](../images/Pasted%20image%2020221016170148.png)

- The outer **page table directory** points to inner tables. Inner tables exist only for **valid** regions, so a sparse address space saves a lot of memory.
- VA = **p₁** (outer index) + **p₂** (inner index) + **d** (offset).
- ✅ Smaller tables. ❌ More memory accesses per translation (a 4-level table means 4 PT lookups + 1 data access).
- **Quiz trick:** with 12-bit addresses split 2 | 4 | 6, there are 4 inner tables of 16 PTEs each, and each inner table covers 2¹⁰ B. An unused inner region costs nothing.

## TLB
- A cache of VA→PA translations (including protection bits) inside the MMU. Temporal and spatial locality → high hit rate even when it's small.
- Example: a Core i7 has 64 data + 128 instruction entries per core, plus a 512-entry shared L2 TLB.

## Inverted & hashed page tables
- **Inverted:** one entry per *physical* frame, searched by (pid, VPN). The table is small, but lookup is a linear search.
- **Hashed:** hash the VPN into a bucket, then walk a linked list of candidates. Speeds up the inverted search.

## Segmentation
- Variable-size, contiguous segments (code, heap, stack…). An address is **selector + offset**, checked against base and limit registers.
- x86-32 supports segmentation and paging together; on x86-64, segmentation is only for backwards compatibility and paging is used.

## Page size trade-off

| Page | Offset bits | Fewer PTEs vs. 4 kB |
|---|---|---|
| 4 kB (default) | 12 | ×1 |
| 2 MB "large" | 21 | ×512 |
| 1 GB "huge" | 30 | ×262,144 *(the lecture table says ×1024)* |

Larger pages → smaller page tables and more TLB hits, but **internal fragmentation** (wasted memory).

## Allocators
- **Kernel-level** allocators handle kernel state and static process state. **User-level** allocators (`malloc`, jemalloc, tcmalloc…) manage the heap inside pages the kernel already gave the process.
- **External fragmentation:** there's enough total free memory, but it isn't contiguous.
- **Buddy allocator:** split power-of-2 chunks until the request fits; on free, merge with the "buddy" (its address differs by one bit). Merging is fast, but there's still *internal* fragmentation.
- **Slab allocator:** caches of pre-sized objects for common kernel types. Avoids both internal and external fragmentation.

## Demand paging
1. A reference to a page whose PTE has present = 0 → MMU traps to the OS.
2. The OS issues I/O to read the page from swap.
3. It places the page in a free frame (evicting one if needed).
4. It updates the PTE and restarts the instruction.

- **Pinned** pages are never swapped (needed for DMA).
- **When to evict:** memory usage above a high watermark, or CPU usage below a low watermark (page-out daemon).
- **What to evict:** LRU (access bit), and prefer **clean** pages (dirty bit). Linux uses a **second-chance** LRU (two scans).

## Copy-on-Write (COW)
On `fork`, map the child to the parent's frames and **write-protect** them. A write causes a fault, and only that page is copied. You pay only for pages that change.

## Checkpointing
- Periodically save process state for faster recovery. Naive pause-and-copy is disruptive.
- Better: write-protect, copy once, then save only **dirty pages** as incremental diffs.
- Uses: **rewind-replay debugging** and **migration** (repeat incremental checkpoints until the final pause is short).
- More frequent checkpoints → faster recovery, but higher overhead.
