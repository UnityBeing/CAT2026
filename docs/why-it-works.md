# Why 32-bit Compat Mode Changes Thread Scheduling

## The mechanism

When a 32-bit process runs under a Windows compatibility shim
(e.g., "Windows 7 mode"), the Windows scheduler applies a different
default CPU affinity mask to that process's thread pool.

In native 64-bit mode on a hybrid CPU:
- The OS reports 16 P-cores + 4 E-cores
- Numba/OpenMP reads the "preferred" core count = P-core count (16)
- Thread pool spawns 16 threads on cores 0–15
- E-cores (16–23) idle

Under 32-bit compatibility mode:
- The 32-bit subsystem has a simpler CPU topology view
- The affinity mask defaults to ALL logical processors (0–23)
- Numba/OpenMP reads the full logical count (24)
- Thread pool spawns 24 threads across all cores
- E-cores active

## Why it's not a "fix" in the traditional sense

No thread is injected. No pool is resized. The app's code is
unchanged. The only thing that changes is the **default affinity
mask** the OS applies to the process at creation time.

The app asks "how many cores can I use?" The OS, under the 32-bit
compat context, answers "all 24" instead of "16."

## Why 64-bit ACT doesn't work

The 64-bit Compatibility Administrator creates a 64-bit SDB.
Windows only applies a 64-bit SDB to 64-bit processes.
Aiseesoft is 32-bit. It needs the 32-bit SDB from the 32-bit ACT.

## Limitations

- Only works for 32-bit apps
- Only works on hybrid CPUs (12th gen+)
- The compat mode may affect other behavior (DPI, file virtualization)
- Not a permanent OS change — the SDB is per-application   
