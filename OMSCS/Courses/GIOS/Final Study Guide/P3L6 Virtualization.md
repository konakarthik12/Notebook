---
tags: OMSCS, GIOS, Virtualization, StudyGuide
---
# P3L6 Virtualization — Condensed

> **TL;DR:** A VMM (hypervisor) runs isolated, efficient duplicates of the machine. The classic approach is trap-and-emulate, but pre-2005 x86 had 17 privileged instructions that failed silently. The fixes were **binary translation** (VMware, unmodified guest) or **paravirtualization** (Xen, modified guest), and then hardware support (Intel VT / AMD-V). Memory uses **shadow page tables** (or EPT). Devices use pass-through, hypervisor-direct or split-driver models.
>
> Full notes: [P3L6 Virtualization](../P3L6%20Virtualization.md)

## Definition (Popek & Goldberg)
A **virtual machine** is an *efficient, isolated duplicate* of the real machine, run by a **VMM** that provides:
1. **Fidelity:** an environment essentially identical to the real machine.
2. **Performance:** at most a minor slowdown.
3. **Safety & isolation:** the VMM fully controls resources.

Not virtualization: the JVM (a language runtime), Game Boy emulators (emulation), Docker (OS-level isolation).

**Why virtualize?** Consolidation (cost, utilization, manageability), migration (availability), security, debugging, legacy OS support.

## Models

| | **Bare-metal / Type 1** | **Hosted / Type 2** |
|---|---|---|
| Who owns the hardware | The hypervisor | The host OS |
| Drivers | A privileged service VM (Xen **dom0**; guests are domU) or the VMM itself (ESX) | The host OS |
| Examples | Xen/XenServer, VMware ESX, Hyper-V | **KVM** (Linux module + QEMU), VirtualBox, VMware Fusion/Player |

## Protection levels (x86)
- Without VT: 4 rings. Apps in ring 3, guest OS in **ring 1**, hypervisor in **ring 0**.
- With VT: **root** mode (hypervisor, ring 0) and **non-root** mode (guest OS ring 0, apps ring 3). Mode switches are **VMexit** and **VMentry**.

![Rings](../images/Pasted%20image%2020221108204550.png)

## CPU virtualization
- **Trap-and-emulate:** guest instructions run natively. Privileged ones trap to the hypervisor, which **emulates** legal ones and kills the VM on illegal ones.
- **The x86 problem (pre-2005):** **17 privileged instructions fail silently in ring 1** instead of trapping (e.g. `POPF`/`PUSHF` on the interrupt-enable flag). Neither the guest nor the hypervisor knows anything went wrong.

| | **Binary translation** (VMware, Rosenblum) | **Paravirtualization** (Xen) |
|---|---|---|
| Goal | **Full virtualization**: guest OS unmodified | **Performance**: guest OS modified |
| How | Dynamically inspect code blocks and rewrite the bad instructions; run the rest natively. Cache translated blocks, and translate only kernel code | The guest knows it's virtualized and makes **hypercalls** (like syscalls to the VMM) |

## Memory virtualization
Three address types: **virtual (VA) → "physical" (PA, guest-visible) → machine (MA, real)**.
- **Option 1, two separate tables** (guest VA→PA, hypervisor PA→MA): too slow, because the guest table walk is in software.
- **Option 2, shadow page table:** the hypervisor keeps a **VA→MA** table that the hardware MMU uses directly. It write-protects the guest page table to catch updates and invalidates on context switch.
- **Paravirtualized:** the guest registers its page tables with the hypervisor and can **batch** updates. It doesn't need contiguous memory starting at 0.
- Modern hardware (extended/nested page tables, tagged TLBs) removes most of this overhead.

## Device virtualization
Devices are hard because there's huge diversity and no standard interface.

| Model | How | ✅ | ❌ |
|---|---|---|---|
| **Pass-through** | The VMM sets permissions, then the VM accesses the device directly (registers, BARs) | Fastest | Hard to share; ties the VM to that exact hardware → hard to migrate |
| **Hypervisor-direct** (ESX) | The VMM intercepts all accesses and runs them through its own I/O stack and drivers | Decoupled; easy sharing and migration | Added latency; drivers must integrate with the hypervisor |
| **Split-device driver** (Xen) | A **front-end** driver in the guest talks to a **back-end** driver in the service VM/host | No emulation overhead; good sharing | Guest must be modified (paravirtualization only) |

![Split device driver](../images/Pasted%20image%2020221108213504.png)

## Hardware support (Intel VT / AMD Pacifica, ~2005)
- Closes the x86 holes; adds **root/non-root** modes.
- **VMCS** (VM control structure, per vCPU, walked by hardware).
- **Extended page tables**, and a **TLB tagged with VM IDs** (no flush when switching VMs).
- **Multiqueue devices** (one logical interface per VM) and interrupt routing to specific VMs.
- Security and management support, plus new instructions for all of the above.
