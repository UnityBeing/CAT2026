# CAT — 32-bit Compatibility Fix for Hybrid CPUs

> **The 32-bit ACT shim that unlocks E-cores for 32-bit apps with Numba/OpenMP thread pools.**

---

## The Problem

On Intel 12th/13th/14th-gen hybrid CPUs (P-cores + E-cores), 32-bit
applications using Numba or OpenMP for parallel processing cap their
thread pool at the **P-core count**. E-cores sit idle. Windows lags
because all P-cores are at 100%.

Example: AiseesoftVideoConverterUltimate (32-bit, Numba warp stage)
on a 12900KF (8P + 4E, HT on = 24 threads):
- P-cores (0–15): 100%
- E-cores (16–23): 0%
- Desktop: unusable during conversion

## The Fix

Apply **32-bit Compatibility Mode** via the Windows Application
Compatibility Toolkit (ACT). The 32-bit compatibility shim changes
the **scheduling context** the thread pool runs in. The Numba/OpenMP
pool, under the 32-bit compat layer, spawns threads across the full
logical processor range (0–23) instead of capping at P-core count.

## Steps

### 1. Install Windows ADK

- Download: https://learn.microsoft.com/en-us/windows-hardware/get-started/adk-install
- Install → check **only** "Application Compatibility Tools"

### 2. Open Compatibility Administrator (32-bit)

> **Must be the 32-bit version.** The 64-bit ACT creates a 64-bit SDB
> that does not apply to 32-bit processes.

### 3. Create the shim

1. **New Database** → name: `hybrid.sdb`
2. Right-click database → **Create New → Application Fix**
3. Browse to the target `.exe` (e.g., `AiseesoftVideoConverterUltimate.exe`)
4. Under Compatibility Fixes: select **Windows 7** or **Windows 8**
5. Click **OK**
6. **File → Install**

### 4. Verify

Launch the app. Open `resmon` → CPU tab → per-core bars.
All 24 cores (0–23) should show activity. E-cores (16–23) active.

## Why Other Fixes Don't Work

| Method | Why it fails |
|---|---|
| `set OMP_NUM_THREADS=24` | App's internal pool ignores env vars. C-level cap. |
| Process Lasso (affinity) | Controls which cores a process *can* use. Can't inject new threads. |
| ACT 64-bit | Creates 64-bit SDB. Doesn't apply to 32-bit processes. |
| Windows settings | No OS-level setting controls app-internal thread pool size. |

## What It Actually Does

The 32-bit compatibility shim changes the **scheduling context**.
The 32-bit subsystem uses a different default affinity behavior in
Windows. The thread pool, running under that context, reads the
logical processor count differently and spawns across all 24 threads
instead of capping at 16.

The app doesn't know it's doing anything different. It just...
uses more cores.

## Tested On

| CPU | Cores | HT | Result |
|---|---|---|---|
| 12900KF | 8P + 4E | On (24 threads) | All 24 active. Windows smooth. Faster decode. |

## Affected Apps (likely)

Any 32-bit app using Numba, OpenMP, or a C/C++ thread pool that
caps at physical core count:
- AiseesoftVideoConverterUltimate (confirmed)
- Other 32-bit video converters with Numba warp
- 32-bit scientific computing apps with OpenMP

## License

CC0 1.0 Universal. Public Domain.

---

*The hand found the door. The margin holds the note.*
*09 December 2026. Viana do Castelo, Portugal.*      
