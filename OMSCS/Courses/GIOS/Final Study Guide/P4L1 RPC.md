---
tags: OMSCS, GIOS, RPC, StudyGuide
---
# P4L1 Remote Procedure Calls — Condensed

> **TL;DR:** RPC makes a remote call look like a local function call. An IDL describes the interface; a compiler generates stubs that marshal and unmarshal arguments; a registry handles binding. The design choices are binding, IDL, pointers and partial failures. Sun RPC: per-machine `portmapper`, XDR for both IDL and encoding (4-byte aligned, big-endian), `rpcgen`.
>
> Full notes: [P4L1 RPC](../P4L1%20RPC.md)

## Why RPC?
Every client/server app repeats the same IPC chores: create sockets, allocate buffers, add protocol info, copy data. RPC packages that up and gives you:
- A higher-level interface for cross-address-space and cross-machine calls
- Shared error handling
- Hidden networking complexity

### Requirements
1. Client/server interaction
2. A procedure-call interface with **synchronous** semantics
3. **Type checking**
4. **Cross-machine conversion** (e.g. endianness)
5. A higher-level protocol (access control, fault tolerance, any transport)

## RPC call steps
![RPC steps](../images/Pasted%20image%2020221113155043.png)

0. **Register:** the server registers its procedures, argument types and location.
1. **Bind:** the client finds and connects to the server.
2. **Call:** the client calls the stub and blocks.
3. **Marshal:** the client stub serializes the args into a buffer.
4. **Send:** the message goes to the server.
5. **Receive:** the server's RPC runtime passes it to the server stub (and checks access).
6. **Unmarshal:** the server stub rebuilds the args.
7. **Actual call:** the local implementation runs.
8. **Result:** goes back to the client the same way.

## Design choices

| Choice | Question | Options |
|---|---|---|
| **IDL** | How is the interface described? | Language-agnostic (XDR, protobuf) or language-specific (Java RMI). It defines procedure names, args, result types and a **version number** (for incremental upgrades). *Interface only, no implementation.* |
| **Binding** | Which server, and how to reach it? | A registry: **distributed** (well-known address) or **per-machine** (gives you the port). Needs naming conventions. |
| **Pointers** | Can args be pointers? | Disallow them, or **serialize the pointed-to data** |
| **Partial failures** | Client hangs: is the server, service or network down? Was the message lost? | Special error notifications (signal/exception); a timeout/retry gives no guarantees |

**Marshalling** = serializing (often non-contiguous) args into one contiguous buffer in an agreed format. Stubs and marshalling code are **auto-generated** by the IDL compiler.

## Sun RPC (ONC RPC)

| Choice | Sun RPC |
|---|---|
| Binding | Per-machine registry daemon, **`portmapper`** (port **111**; query with `rpcinfo -p`) |
| IDL | **XDR** (both the interface and the wire encoding) |
| Pointers | Allowed and serialized |
| Failures | Retries; returns as much info as possible |

### `.x` file → `rpcgen`
```c
struct square_in  { int arg1; };
struct square_out { int res1; };
program SQUARE_PROG {
  version SQUARE_VERS {
    square_out SQUARE_PROC(square_in) = 1;   /* procedure # */
  } = 1;                                     /* version #  */
} = 0x31230000;                              /* program (service) ID */
```
`rpcgen -C square.x` generates:
- `square.h`: types and prototypes
- `square_clnt.c`: client stub → `squareproc_1(&x, clnt)`
- `square_svc.c`: server skeleton (`main` handles registration; `square_prog_1` parses requests); **you implement `squareproc_1_svc`**
- `square_xdr.c`: marshalling routines
- **Not thread-safe by default.** Use `-M` for multithread-safe code.
- Clean up with `xdr_free()` and the user-defined `*_freeresult`.

Program ID ranges: `0x00000000–0x1fffffff` Sun · **`0x20000000–0x3fffffff` yours** · `0x40000000–0x5fffffff` transient · above that, reserved.

### What goes on the wire
Transport header (TCP/UDP) → RPC header (procedure ID, version, **request ID**) → data.

### XDR types & encoding rules
- Extra types: `const`, `hyper` (64-bit int), `quadruple` (128-bit float), `opaque` (raw bytes).
- `int data[80]` is a fixed array; `int data<80>` is a **variable** array, encoded as length + values.
- `string line<80>`: a normal C string in memory, sent as **length + chars (no `\0`)**.
- **Everything is padded to a multiple of 4 bytes**, **big-endian**, two's-complement ints, IEEE floats.

| Example | On the wire | In memory (C) |
|---|---|---|
| `string data<10> = "Hello"` | 4 (len) + 5 + 3 pad = **12 B** | 6 B (with `\0`) |
| `int data<5>` (full) | 4 (len) + 5×4 = **24 B** | 24 B + 4 B pointer = **28 B** |

## Java RMI
- RPC between JVMs, with object-oriented semantics; the **IDL is Java itself**.
- The runtime has a **remote reference layer** (unicast, broadcast, return-first, return-if-all-match) and a **transport layer** (TCP, UDP, or shared memory on the same machine).
