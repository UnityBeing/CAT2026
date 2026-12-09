# CAT2026
"32-bit Compatibility Mode fix for hybrid CPU E-core scheduling. Aiseesoft + Numba/OpenMP thread pools."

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
   
