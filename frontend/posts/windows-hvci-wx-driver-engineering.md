---
title: Windows Kernel Engineering Under HVCI — W^X, Pool NX, and Safe Ring-0 Telemetry
date: 2026-08-24
tags: [kernel, windows, security]
excerpt: Designing Windows kernel drivers that coexist cleanly with Hypervisor-Protected Code Integrity (HVCI), non-executable pool allocations, and strict IOCTL boundary validation.
---

Modern Windows 11 systems enforce **Virtualization-Based Security (VBS)** and **Hypervisor-Protected Code Integrity (HVCI)** by default. Under HVCI, the hypervisor controls Second-Level Address Translation (SLAT / Intel EPT / AMD NPT) permissions, stripping executable rights from writable kernel pages at the hardware page-table layer regardless of what Ring-0 PTEs request.

Drivers written with legacy assumptions — RWX `NonPagedPoolExecute` allocations, inline self-modifying trampolines, or unchecked user-mode pointers in `METHOD_NEITHER` IOCTLs — either fail WHQL/HVCI compatibility checks outright or introduce exploitable Ring-0 primitives.

## 1. Strict `W^X` Compliance in Kernel Sections and Pool Allocations

Under HVCI, every PE section in a `.sys` binary and every dynamic pool allocation must satisfy **`W^X` (Write XOR Execute)**:

- **Pool Allocations**: Replace all legacy `NonPagedPool` (`0`) constants with **`POOL_FLAG_NON_PAGED`** (`ExAllocatePool2`), which defaults to **Non-Executable (NX)** memory. Never request `POOL_FLAG_NON_PAGED_EXECUTE`.
- **PE Section Attributes**: Ensure `.data`, `.rdata`, and custom global sections never combine `IMAGE_SCN_MEM_WRITE` with `IMAGE_SCN_MEM_EXECUTE`. Read-only dispatch tables should reside in `.rdata` (or `PAGECONST`) so SLAT maps them non-writable after driver load.
- **Discardable Initialization**: Mark `DriverEntry` with `ALLOC_PRAGMA(INIT)` so initialization code is unmapped completely once initialization finishes.

## 2. Lock-Free / Bounded Ring-Buffer Telemetry Across `METHOD_BUFFERED` IOCTLs

When building kernel telemetry PoCs (such as `PsSetCreateProcessNotifyRoutineEx`, `ObRegisterCallbacks`, or `FltRegisterFilter` minifilter callbacks), callbacks execute at arbitrary thread contexts or elevated IRQL (`PASSIVE_LEVEL` up to `APC_LEVEL` / `DISPATCH_LEVEL` depending on callback class):

1. **Never Trust User Buffers Inline**: Prefer **`METHOD_BUFFERED`** IOCTLs where the I/O Manager allocates a kernel system buffer (`Irp->AssociatedIrp.SystemBuffer`) and validates `InputBufferLength` / `OutputBufferLength` prior to dispatch.
2. **Fixed-Size Ring Buffers with Drop Counters**: Instead of unbounded `ExAllocatePool2` allocations on every process-creation burst (which enables local unprivileged pool-exhaustion DoS), use a pre-allocated ring buffer guarded by a queued spinlock (`KeAcquireInStackQueuedSpinLock`) with an explicit `dropped_events` atomic counter when the user-mode consumer lags behind.
3. **Strict ACLs on Device Objects**: Create control devices via `IoCreateDeviceSecure` (`wdmsec.lib`) using an explicit SDDL string such as `D:P(A;;GA;;;SY)(A;;GA;;;BA)` (restricting `CreateFile` exclusively to `SYSTEM` and built-in Administrators) rather than plain `IoCreateDevice`, which otherwise leaves `\Device\...` open to unprivileged `Everyone` handles unless the symbolic link or device security descriptor is locked down.
