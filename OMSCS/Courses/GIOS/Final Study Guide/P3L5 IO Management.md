---
tags: OMSCS, GIOS, I/O, StudyGuide
---
# P3L5 I/O Management — Condensed

> **TL;DR:** Devices expose control registers (command, data, status). The CPU talks to them via memory-mapped I/O or I/O ports, and learns about completion by interrupts or polling. Data moves by PIO (small transfers) or DMA (large ones). Files sit on a block device stack behind the VFS (file, inode, dentry, superblock). Inodes with indirect pointers let small inodes describe huge files.
>
> Full notes: [P3L5 IO Management](../P3L5%20IO%20Management.md)

## Devices
![Device anatomy](../images/Pasted%20image%2020221106100703.png)

- Each device has **control registers** (command, data transfer, status) plus internals (microcontroller, memory, ADCs…).
- Devices connect to the CPU over **PCIe** (successor to PCI-X and PCI) or other buses (SCSI, peripheral) through bridges.
- **Device drivers** are per device type, written by the vendor, and plug into a standard OS interface.
- **Types:** **block** (disk: random access to blocks), **character** (keyboard: get/put a char), **network** (stream of packets).
- Linux exposes devices as special files in `/dev` (`/dev/null`, `/dev/zero`, `/dev/random`, `/dev/sda*`, `/dev/tty*`).

## CPU ↔ device interaction
- **Memory-mapped I/O:** device registers appear at physical addresses (configured via Base Address Registers, BARs).
- **I/O ports:** special `in`/`out` instructions.
- **Interrupts:** the device signals the CPU. Fast notification, but costs the interrupt handling.
- **Polling:** the CPU reads the status register whenever it suits the OS. Adds delay and wastes CPU when idle (USB works this way).

## PIO vs. DMA

| | **Programmed I/O** | **Direct Memory Access** |
|---|---|---|
| Hardware | None extra | DMA controller |
| How | The CPU writes the command, then copies the data through the device registers | The CPU writes the command and gives the DMA controller a buffer address and length |
| 1.5 kB packet, 8 B registers | 1 + 188 = **189 CPU stores** | **1 store + 1 DMA configure** |
| Best for | Small or infrequent transfers | Large transfers (but DMA setup is costlier) |
| Gotcha | — | The buffer must stay in physical memory → **pin** it |

## Typical I/O path & OS bypass
User process → syscall → kernel stack (forms the packet / finds the block) → driver → device, and the result travels back up.
**OS bypass:** a user-level driver library accesses device registers directly. The OS only grants coarse permissions, and the device must **demultiplex** results across processes.

![I/O stack](../images/Pasted%20image%2020221106104943.png)

## Sync vs. async I/O
- **Synchronous:** the thread blocks and becomes runnable when the I/O completes.
- **Asynchronous:** the thread continues, and later **polls** for the result or is **notified** (interrupt/callback).

## Block device stack & VFS
Process (files) → **kernel FS** → **generic block layer** (a standard block interface) → driver → device. Use `ioctl()` to query a block device.

![Virtual File System](../images/Pasted%20image%2020221106112720.png)

The **VFS** hides multiple devices, different FS types and remote FSes behind one API.

| Abstraction | What it is |
|---|---|
| **File descriptor** | The OS handle a process uses for open/read/write/close |
| **inode** | Persistent per-file index: block list, size, permissions, device |
| **dentry** | One path component (`/`, `/users`, `/users/x`). Kept **in memory only** (the dentry cache) |
| **superblock** | FS-wide layout metadata: where inodes, data blocks and free blocks are |

**ext2:** the disk is split into **block groups**, each with a superblock, group descriptor, bitmaps (free blocks and inodes), an inode table and data blocks.

## Inodes & indirect pointers
![Inode with indirect pointers](../images/Pasted%20image%2020221106132408.png)

Pointers per block = block size ÷ pointer size.

| Pointer type | Data reachable (1 kB blocks, 4 B pointers → 256 ptrs/block) | Disk accesses per data block |
|---|---|---|
| Direct | 1 kB each | 2 |
| Single indirect | 256 × 1 kB = **256 kB** | 3 |
| Double indirect | 256² × 1 kB = **64 MB** | 4 |
| Triple indirect | 256³ × 1 kB = **16 GB** | 5 |

- **Quiz A:** 12 direct + 1 single + 1 double + 1 triple, with 1 kB blocks → 12 kB + 256 kB + 64 MB + 16 GB ≈ **16 GB** max file size.
- **Quiz B:** same layout with 8 kB blocks → 2048 ptrs/block → 96 kB + 16 MB + 32 GB + 64 TB ≈ **64 TB**.
- (These sizes are binary units: k = 1024.)
- Indirect pointers let small inodes describe big files, at the cost of slower access.

## Disk access optimizations
- **Caching/buffering:** reads and writes go to the in-memory buffer cache; flushed periodically (`fsync`).
- **I/O scheduling:** reorder requests to reduce head movement (e.g. write block 17 before 25).
- **Prefetching:** reading block 17 also reads 18 and 19 (locality).
- **Journaling:** log writes sequentially, then apply them in place later (ext3/ext4). Reduces random writes and helps crash recovery.
