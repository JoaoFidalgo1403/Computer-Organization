# Computer Organization: Cache Simulator

Project for the **Computer Organization (OC)** course at Instituto Superior Técnico, 2023/2024.

A memory hierarchy simulator written in **C**. It models the caches between a processor and main memory (DRAM), moves real data between levels, and counts the **cycles** each access costs, so the effect of each design choice on performance can be measured. It was built in three stages, each in its own folder.

## Course Objectives

- Get an up-to-date, complete view of computer architecture at the level of its components: processors, memory and input/output
- Understand the constraints on how computer systems evolve
- Evaluate program optimisations against the underlying architecture, using performance metrics

## The Three Stages

| Folder | Hierarchy | Organisation |
|---|---|---|
| `L1/` | L1 → DRAM | L1 is **direct-mapped** |
| `L2/` | L1 → L2 → DRAM | L1 and L2 are both **direct-mapped** |
| `2wayL2/` | L1 → L2 → DRAM | L1 is direct-mapped, L2 is **2-way set-associative** with **LRU** replacement |

All three use a **write-back** policy: writes only update the cache and mark the line as *dirty*, and a dirty block is written to the next level only when it gets evicted. Each address is split into **tag**, **index** and **offset** bits to find its line (or set) and the byte within the block.

## Parameters

| | Size | Read | Write |
|---|---|---|---|
| Block | 64 bytes (16 words of 4 bytes) | | |
| L1 cache | 16 KB (256 lines) | 1 cycle | 1 cycle |
| L2 cache | 32 KB (512 lines, or 256 sets of 2 in `2wayL2`) | 10 cycles | 5 cycles |
| DRAM | 64 KB | 100 cycles | 50 cycles |

These are set in each folder's `Cache.h`.

**Example:** in the L1 + L2 hierarchy, reading a word for the first time misses both caches and costs **111 cycles** (DRAM, then L2, then L1). Reading another word from the same block hits L1 and costs **1 cycle**. If the block is later evicted from L1 but still in L2, bringing it back costs **11 cycles**.

## Interface

Each stage exposes the same small API, so a test program can run the same accesses against any hierarchy:

```c
initCache();                  // empty all caches
resetTime();                  // reset the cycle counter
read(address, data);          // read a 4-byte word
write(address, data);         // write a 4-byte word
uint32_t cycles = getTime();  // cycles spent since the last reset
```

## Building

Each folder has a Makefile that compiles the cache together with `SimpleProgram.c`, the test program provided by the course (not included here). To build with your own test program, place it in the folder as `SimpleProgram.c` and run:

```bash
cd 2wayL2
make
```

## Repository Structure

```
L1/       # L1 only
L2/       # L1 + direct-mapped L2
2wayL2/   # L1 + 2-way set-associative L2 with LRU
```

Each folder contains the simulator (`*.c`, `*.h`), the parameters (`Cache.h`) and a `Makefile`.

## Authors

- João Fidalgo
- João Rocha
- José Lopes
