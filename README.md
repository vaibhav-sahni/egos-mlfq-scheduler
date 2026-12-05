# EGOS-2000: MLFQ Scheduler

A Multi-Level Feedback Queue (MLFQ) scheduler added to egos-2000, a small teaching operating system for RISC-V. Written for the Operating Systems course at IIIT Delhi (Prof. Vivek Kumar), October 2025.

## Where the original code comes from

The code in `egos-2000/` is based on [egos-2000](https://github.com/yhzhang0128/egos-2000) by Yunhao Zhang and contributors at Cornell University, MIT licensed ([`egos-2000/LICENSE`](egos-2000/LICENSE)). This copy was taken from upstream commit [`15a161d`](https://github.com/yhzhang0128/egos-2000/commit/15a161d5190c33f4b312f723cf757b8229c077e2) (24 September 2025). The upstream README is kept at [`egos-2000/README.md`](egos-2000/README.md).

## What we built

A two-person project with three parts:

| Part | Files | By |
|---|---|---|
| MLFQ scheduler | `egos-2000/grass/process.h`, `egos-2000/grass/process.c`, `egos-2000/grass/kernel.c` | Vaibhav Sahni |
| `grep` | `egos-2000/apps/user/grep.c` | Pramag Basantia, Vaibhav Sahni |
| `wcl` (counts lines, like `wc -l`) | `egos-2000/apps/user/wcl.c` | Pramag Basantia, Vaibhav Sahni |

Everything else in `egos-2000/` is upstream code, apart from small supporting edits.

Design notes: [`DESIGN.md`](DESIGN.md).

## How the scheduler works

- 5 priority levels, 0 (highest) to 4 (lowest). Every process starts at level 0.
- A process at level *i* may run for (*i* + 1) × 100 ms before it is demoted to level *i* + 1.
- The scheduler always picks the runnable process with the lowest level number, round-robin among equals.
- Every 10 seconds all processes are reset to level 0, so long-running jobs cannot starve.
- Keyboard input moves the shell back to level 0, so the system stays responsive while background jobs run.

When a process exits, the kernel prints its turnaround time, response time, CPU time, timer interrupts and final level.

## Run it

Needs the RISC-V toolchain and QEMU, as described in [`egos-2000/USAGES.md`](egos-2000/USAGES.md).

```bash
cd egos-2000
make
make qemu
```
