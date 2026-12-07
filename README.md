# WCC/wsh SAL Benchmark — AArch64 Native Results

## Overview

This archive contains the results of running the Witchcraft Compiler Collection (WCC)
`wsh testfunc()` SAL (Source Annotation Language) benchmark on an AArch64 board, demonstrating
cross-architecture portability of the fault-injection oracle for inferring function parameter
access modes (`_In_`, `_Out_`, `_Inout_`).

The benchmark was originally developed and validated on x86_64, achieving 98% accuracy
against Microsoft's SAL ground truth. It has since been reproduced on RISC-V
([wcc-sal-benchmark-riscv64](https://github.com/endrazine/wcc-sal-benchmark-riscv64)).
This archive demonstrates identical accuracy on AArch64 (Cortex-A53), confirming that the
fault-injection methodology generalises across a third instruction set architecture.

## Method

`wsh testfunc()` works by mapping function arguments to marker pages with known access
permissions, then invoking the function and observing which signals (SIGSEGV, SIGBUS) are
raised and at which addresses. By classifying the fault patterns, it infers whether each
parameter is read (`_In_`), written (`_Out_`), or both (`_Inout_`).

On AArch64 the fault oracle decodes the ESR (Exception Syndrome Register) carried in
`uc_mcontext.__reserved`: the exception class distinguishes data aborts from instruction
aborts, and the WnR (Write-not-Read) bit distinguishes a store fault from a load fault. The
faulting address is taken from `uc_mcontext.pc`. The multi-architecture support landed in WCC
commit [`93cb0da`](https://github.com/endrazine/wcc/commit/93cb0da).

Two additional fixes were required for correct results on AArch64:

1. **Symbol binding for weak aliases** — AArch64 glibc implements `memcmp`, `strchr` and
   `strrchr` as standard (STB_GLOBAL) functions with weak BSD aliases (`bcmp`, `index`,
   `rindex`) at the same address, and `strdup` as a weak alias of `__strdup`. `wsh` now reads
   each symbol's real ELF binding from the object's own `.dynsym` (via `DT_GNU_HASH` /
   `DT_HASH`) so the standard name wins over its alias, instead of the previous
   shortest-name fallback. Without this, faults were attributed to `bcmp` / `index` / `rindex`
   and the standard names were reported as not found.

2. **Reproducible fuzzing** — `testfunc()` now honours the `-s <seed>` flag, so a run can be
   reproduced deterministically.

Classification is accepted only when a `(function, argument, access)` tuple is observed at
least twice (`WSH_MIN_OBS`, default 2). A single fault observation is ambiguous: on AArch64
`memmove`'s backward copy with a NULL source faults at `n - 16`, which lands in the count
argument's page and would otherwise be misread as a pointer. Genuine pointer arguments fault
on essentially every iteration their marker is live, so the threshold removes such singletons
without affecting corroborated annotations. It is applied identically across all architectures.

## Hardware

| Field        | Value                                                        |
|--------------|--------------------------------------------------------------|
| Board        | Raspberry Pi 3 Model B+                                      |
| SoC          | Broadcom BCM2837B0                                           |
| CPU Core     | Cortex-A53 (quad-core, in-order, ARMv8-A)                   |
| Clock        | 1.4 GHz                                                      |
| RAM          | 1 GB LPDDR2 (+ 2 GB swapfile)                               |
| Page size    | 4 KiB                                                        |
| ISA          | AArch64 / ARMv8.0-A (no PAC, BTI, or MOPS)                  |
| OS           | Ubuntu 26.04.1 LTS (Server, arm64 preinstalled)             |
| Kernel       | 7.0.0-1024-raspi aarch64                                    |
| libc         | GNU C Library 2.43 (Ubuntu GLIBC 2.43-2ubuntu2.7)          |

## Results

| Metric                   | x86_64   | AArch64    |
|--------------------------|----------|------------|
| Functions tested         | 31       | 29*        |
| Parameters evaluated     | 73       | 64*        |
| Correct classifications  | 72       | 63         |
| Accuracy                 | 98%      | 98%**      |
| Read/write misclassified | 0        | 0          |
| Total TAG entries        | 2920     | 7677       |
| Iterations per function  | 80       | 10000 ×6***|

\* `bsearch` and `qsort` are excluded: they take callback function pointers rather than data
pointers, so the fault oracle does not apply.

\** 63/64 correct. The single miss is `strtok` argument 1, whose ground truth is `_Inout_`
(`readwrite`): `wsh` records the read but not the write, because `strtok`'s write only occurs
after a successful token scan, so a write fault is never the first fault. This same miss occurs
on x86_64 — it is a property of the oracle, not of the architecture. There are **zero**
read-vs-write misclassifications: every error is a missed access, never a flipped one.

\*** Each function is tested with `testfunc(f, 10000)` over 6 `wsh` invocations, each bounded by
a 20 s timeout. This deeper, timeout-bounded sampling (rather than the x86_64 baseline's fixed
80 iterations) stabilises rarely-faulting functions such as `strtol`; the per-tuple corroboration
threshold then removes sampling noise.

## Archive Contents

- `rpi3bplus-wcc-sal-aarch64.img.xz` — Compressed SD card image of the board with WCC installed
  and the benchmark results, published as a GitHub Release asset (not in the repository tree).
  Credentials and host keys scrubbed. SHA-256: `3c73a04e02052a3e8af5efd5a84a94f3d1fb1b834d6767887cfbb71bb947355b`
- `sal_bench.tgz` — Benchmark output files:
  - `arch_metadata.json` — Board and configuration metadata
  - `learnwitch.log` — Raw `wsh testfunc()` TAG output
  - `prototypes.log` — Function prototype analysis
  - `sal_bench_summary.log` — Summary with per-function breakdown
- `README.md` — This file

## Reproduction

1. Write the SD card image to a microSD card (at least 8 GB):
   ```
   xz -d rpi3bplus-wcc-sal-aarch64.img.xz
   sudo dd if=rpi3bplus-wcc-sal-aarch64.img of=/dev/sdX bs=4M status=progress
   ```
   The root filesystem grows to fill the card on first boot.
2. Boot the Raspberry Pi 3 Model B+ from the card (Ethernet; the power LED stays dark on
   Ubuntu, which is expected).
3. Run the benchmark (wsh introspects its own linked libc, so no path argument is needed):
   ```
   cd wcc-sal-tests && ./mk_sal_bench.sh
   python3 parse_learnwitch.py && python3 compare_results.py
   ```

## Citation

```bibtex
@dataset{brossard_2026_wcc_sal_aarch64,
  author    = {Brossard, Jonathan},
  title     = {{WCC/wsh SAL Benchmark: Native Fault-Injection
               Oracle Results on AArch64}},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.24946948},
  url       = {https://doi.org/10.5281/zenodo.24946948},
  note      = {Raspberry Pi 3 Model B+, Broadcom BCM2837B0, Cortex-A53 ARMv8-A}
}
```

## Related

- WCC source: https://github.com/endrazine/wcc
- Portability commit: https://github.com/endrazine/wcc/commit/93cb0da
- RISC-V results: https://github.com/endrazine/wcc-sal-benchmark-riscv64

## License

The benchmark data and SD card image are released under CC-BY-4.0.
WCC itself is licensed under the MIT license.
