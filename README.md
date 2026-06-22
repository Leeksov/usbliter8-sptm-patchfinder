# usbliter8-sptm-patchfinder

SPTM (Secure Page Table Monitor) patchfinder for iOS 26-27.

SPTM controls CTRR lockdown, page table protection, and system register locking. On iOS 27, even if iBoot is patched to skip CTRR, SPTM will re-lock it. This patchfinder prevents that.

## Usage

```
$ python3 sptm_patchfinder.py sptm.raw patched.raw

=== SPTM Patchfinder ===
[1] ctrr_lock_boot: TBNZ → B (always skip CTRR lock)
[2] cpu_lock_system_registers: MOV W0, #0; RET
[3] sptm_determine_kernel_ctrr: MOV W0, #0; RET
[4] 8 CTRR MSR instructions found
[5] 12 key functions identified

  6 patches, 12 functions found
```

## Patches

| # | Target | What it does |
|---|--------|-------------|
| 1-2 | `ctrr_lock_boot` | Force early return — CTRR stays unlocked |
| 3-4 | `cpu_lock_system_registers` | Stub — system registers stay unlocked |
| 5-6 | `sptm_determine_kernel_ctrr` | Stub — no CTRR ranges configured |

## SPTM presence

```
Chip     iOS 26.5    iOS 27.0
A12X     no SPTM     no SPTM
A13      no SPTM     SPTM ✅
A14      no SPTM     SPTM ✅
A15      SPTM ✅     SPTM ✅
A16      SPTM ✅     SPTM ✅
A17 Pro  SPTM ✅     SPTM ✅
M1       no SPTM     SPTM ✅
```

## Tested: 16/16 devices, 100% success rate

See `OFFSETS.md` for pre-computed offsets.

## Related

- [usbliter8-kernel-patchfinder](https://github.com/Leeksov/usbliter8-kernel-patchfinder)
- [usbliter8-iboot-patchfinder](https://github.com/Leeksov/usbliter8-iboot-patchfinder)
- [usbliter8-txm-patchfinder](https://github.com/Leeksov/usbliter8-txm-patchfinder)

For research purposes only. MIT License.
