# Single-Cycle RISC-V Processor on the Basys 3 (CA Lab Course Project)

EE/CE 321L/371L Computer Architecture Lab, Section T1, Habib University
Instructor: Muddassir Ali Siddiqui
Group: S.M. Hussain Shah (ss11677), Muhammad Sudaif (ms11563)

The Lab 11 single-cycle RV32I processor, extended for the course project and run on the
Basys 3 FPGA with a 1 MHz processor clock. All visible delays are assembly delay loops.

**New instructions:** `lh`/`lhu` with `sh`, `blt`, `jal` (plus `jalr` so procedures can return).
**Full instruction set (17):** add, sub, sll, srl, xor, or, and, addi, lw, lh, lhu, sw, sh, beq, blt, jal, jalr.

## Folders

| Folder | Contents |
|---|---|
| `RTL/` | Processor modules. `TopLevelProcessor.v` is the processor; `TopLevelProcessor_fpga.v` is the board wrapper (clock divider + processor). |
| `TB/` | Testbenches: `TopLevelProcessor_tb.v` (every instruction), `countdown_tb.v` (Task 1), `task2a_tb.v` (Task 2a/2b), `PCUpdate_tb.v` (PC update and immediates). |
| `Constraints/` | `TopLevelProcessor.xdc`: Basys 3 pins, 100 MHz clock, generated 1 MHz processor clock. |
| `Assembly/` | Programs and their machine code: `program.s` (Task 1, Lab 10 countdown FSM), `task2a.s` (Task 2a/2b, recursive factorial), `test.s` (instruction test). |
| `Report/` | Project report (PDF). |

## Memory map

| Address (bytes) | Device |
|---|---|
| 0 - 511 | Data memory (stack starts at 512 and grows down) |
| 512 | LED register (write with `sw`) |
| 768 | Switches (read with `lw`) |

## Running in Vivado

1. Design sources: everything in `RTL/` plus the `.mem` files in `Assembly/`. Constraints: `Constraints/TopLevelProcessor.xdc`. Simulation sources: `TB/`.
2. Top module: `TopLevelProcessor_fpga`. Part: `xc7a35tcpg236-1`.
3. Choose the program in `TopLevelProcessor_fpga.v` with `MEM_FILE("program.mem")` (Task 1) or `MEM_FILE("task2a.mem")` (Task 2b), then generate the bitstream.
4. Board: BTNC is reset. Task 1: set a value on the switches and the LEDs count it down once per second. Task 2b: the LEDs show `(n << 13) | n!` for n = 1..7, one per second.

The testbenches load the program with `$readmemh` and shorten the one-second delay so that the simulation finishes quickly.
