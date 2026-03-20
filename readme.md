# Multiprogramming OS Simulation 🖥️

A simulation of a multiprogramming operating system implemented in C, built in two phases. The project simulates core OS concepts including memory management, process control, virtual memory with paging, and interrupt handling.

---

## Overview

This project simulates how an operating system manages multiple programs by implementing:

- **Phase 1** — Single program execution with basic instruction set simulation
- **Phase 2** — Full multiprogramming with virtual memory, paging, process control blocks, and interrupt handling

---

## Phase 1 — Basic OS Simulation

### What it does

- Loads a program from an input file into simulated memory
- Executes instructions using a simulated CPU with registers
- Handles basic I/O operations (read and write)
- Simulates memory as a 100×4 character array

### Memory Layout

```
memory[100][4]  — 100 memory locations, each 4 characters wide
buffer[40]      — Input/output buffer
ir[4]           — Instruction Register
r[4]            — General Purpose Register
ic              — Instruction Counter
```

### Instruction Set

| Instruction | Description |
|---|---|
| `GD XX` | Get Data — reads input into memory location XX |
| `PD XX` | Print Data — writes memory location XX to output |
| `LR XX` | Load Register — loads memory[XX] into register R |
| `SR XX` | Store Register — stores register R into memory[XX] |
| `CR XX` | Compare Register — compares R with memory[XX], sets flag C |
| `BT XX` | Branch if True — jumps to instruction XX if C is true |
| `H` | Halt — terminates program execution |

### Control Cards

| Card | Description |
|---|---|
| `$AMJ` | Start of Job — initializes memory |
| `$DTA` | Start of Data — begins program execution |
| `$END` | End of Job |

### How to Run

```bash
# compile
gcc phase1.c -o phase1

# create input file in.txt with your program
# run
./phase1

# output is written to output.txt
```

### Input File Format (`in.txt`)

```
$AMJ
GD00
LR00
SR01
PD01
H
$DTA
HelloWorld
$END
```

---

## Phase 2 — Multiprogramming with Virtual Memory

### What it does

- Implements **virtual memory with paging**
- Uses a **Process Control Block (PCB)** to track job metadata
- Handles **page faults** with dynamic frame allocation
- Implements **interrupt handling** — Time Limit, Line Limit, OpCode errors, Page Faults
- Supports multiple jobs with error isolation

### Memory Layout

```
memory[300][4]  — Expanded memory (300 locations × 4 chars)
frame[30][2]    — Frame table — maps virtual to physical frames
state[30]       — Frame allocation state (0 = free, 1 = allocated)
ptr             — Page Table Register — points to page table in memory
```

### Process Control Block (PCB)

```c
struct processcontrolblock {
    int jobid;   // Job ID from $AMJ card
    int ttl;     // Time To Live — max instructions allowed
    int tll;     // Time Line Limit — max output lines allowed
    int ttc;     // Time To Completion — instructions executed so far
    int llc;     // Line Limit Counter — lines printed so far
}
```

### Virtual Memory & Paging

- Each job gets a **page table** allocated in memory
- Pages are **10 words** each
- Frames are allocated **on demand** (lazy allocation)
- **Page fault** occurs when a page is accessed that has no frame allocated
- On page fault — a new frame is allocated and the page table is updated

```
Virtual Address → Page Table Lookup → Physical Frame → Real Address
VA = page number (VA/10) + offset (VA%10)
RA = frame number * 10 + offset
```

### Interrupt System

| Interrupt | Code | Cause |
|---|---|---|
| SI = 1 | Read | `GD` instruction executed |
| SI = 2 | Write | `PD` instruction executed |
| SI = 3 | Halt | `H` instruction executed |
| TI = 2 | Timer | Time Limit Exceeded |
| PI = 1 | OpCode | Invalid instruction |
| PI = 2 | Operand | Invalid operand |
| PI = 3 | Page Fault | Page not in memory |

### Error Codes in Output

| Code | Meaning |
|---|---|
| 0 | No Error — normal termination |
| 1 | Out of Data |
| 2 | Line Limit Exceeded |
| 3 | Time Limit Exceeded |
| 4 | OpCode Error |
| 5 | Operand Error |
| 6 | Invalid Page Fault |

### Control Cards (Phase 2)

```
$AMJjjjjttttsssss   — Start Job (jobid=jjjj, ttl=tttt, tll=ssss)
$DTA                — Start Data / Begin Execution
$END                — End of Job
```

### How to Run

```bash
# compile
gcc phase2.c -o phase2

# create input file in2.txt
# run
./phase2

# output is written to output2.txt
```

### Input File Format (`in2.txt`)

```
$AMJ00010050005
GD00
LR00
CR01
BT05
PD02
H
$DTA
Hello
$END
```

---

## Project Structure

```
OS-Simulation/
├── phase1.c       — Phase 1 source code
├── phase2.c       — Phase 2 source code
├── in.txt         — Input file for Phase 1
├── in2.txt        — Input file for Phase 2
├── output.txt     — Output from Phase 1
├── output2.txt    — Output from Phase 2
└── README.md
```

---

## Key Concepts Demonstrated

- **Multiprogramming** — multiple jobs loaded and managed by OS
- **Virtual Memory** — programs use virtual addresses, OS translates to physical
- **Demand Paging** — pages allocated only when accessed
- **Process Control Block** — OS tracks each job's state and limits
- **Interrupt Driven I/O** — SI, TI, PI interrupts trigger OS intervention
- **Memory Protection** — each job isolated in its own address space
- **Error Handling** — graceful termination with error codes on exceptions

---

## Differences Between Phase 1 and Phase 2

| Feature | Phase 1 | Phase 2 |
|---|---|---|
| Memory size | 100 × 4 | 300 × 4 |
| Virtual memory | No | Yes — paging |
| Page table | No | Yes — 10 entries per job |
| PCB | No | Yes |
| Time limit | No | Yes — TTL |
| Line limit | No | Yes — TLL |
| Interrupts | Basic SI only | SI + TI + PI |
| Error handling | None | Full error codes |
| Frame allocation | None | Dynamic — `allocate()` |
| Multiple jobs | No | Yes |

---

## How the Simulation Works

```
Load Phase:
    Read $AMJ   → initialize PCB, allocate page table
    Read code   → allocate frames, load into physical memory
    Read $DTA   → start execution

Execute Phase:
    IC (virtual) → address() → RA (real address)
    Fetch instruction from memory[RA]
    Decode and execute instruction
    simulation() checks time/line limits after each instruction

    On interrupt:
        SI=1 → read()
        SI=2 → write()
        SI=3 → terminate(0)
        TI=2 → terminate(3)
        PI=1 → terminate(4)
        PI=2 → terminate(5)
        PI=3 → page fault handler → allocate frame → retry

Terminate:
    Write error info to output
    Print IR, jobid, TTL, TTC, TLL, LLC
    Reset state for next job
```

---

## Requirements

- GCC compiler
- Standard C libraries — `stdio.h`, `stdlib.h`, `string.h`, `stdbool.h`

---

## Author

**Tanvi Pokale**
