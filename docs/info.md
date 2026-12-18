

## Overview

Minimal Instruction Set Architecture (MISA) is, as the name suggests, a small ISA. MISA was built
from the ground up as an educational project to learn more about ISA design, computer architecture,
programming languages, and formal methods.

The instruction set architecture features:

- A 16x8 general-purpose register file with one hard-wired zero register.
- A (up to) 16x16 special register file for control and status values.
- 16 instruction mnemonics covering arithmetic and bitwise operations, memory access, special
  register access, and conditional branching.
- A (up to) 16-bit address space.
- Optional architecture extensions to provide support for system calls, external interrupts, and
  an unprivileged user mode with a basic MPU.

The project also includes a complete toolchain for binary development, including an assembler with
preprocessor support, a linker, and implementations of `ar`, `objdump`, and `nm`. Development
support is provided through a Lean4 reference model of the architecture, and a GDB-style debugger.

The main GitHub repository for this project is [JonathanUhler/MISA](https://github.com/JonathanUhler/MISA). The Tiny Tapeout repo, [JonathanUhler/ttsky-verilog-misa](https://github.com/JonathanUhler/ttsky-verilog-misa), is only used for submission and is mostly populated programmatically from the
Amaranth (hardware) and Quarto (documentation) source in the main repo.

The project is documented in detail in the [ISA and hardware manual](https://github.com/JonathanUhler/MISA/blob/main/docs/MISA--Minimal-Instruction-Set-Architecture.pdf). The hardware details from the
manual are repeated here for convenience. `misa-hw` refers to the Amaranth hardware implementation
that gets elaborated to Verilog in the Tiny Tapeout repo.

## Architecture Overview

`misa-hw` is structured into a number of hardware modules (which are children of the `Component`
class in Amaranth). They are as follows.

### `AluUnit`

Performs the arithmetic operations of the `ADD`, `ADC`, `SUB`, `SBB`, `AND`, `OR`, `XOR`, and `RRC`
instructions. Produces the 8-bit result of the given ALU operator and the new values of the `FLAGS`
special register.

| Port | Width | Direction | Purpose |
|----|----|----|----|
| `alu_op` | 4 | In | The ISA opcode of the operation to be performed. |
| `a` | 8 | In | The left-hand side operand. |
| `b` | 8 | In | The right-hand side operand. |
| `cin` | 1 | In | The adder carry-in bit (which is the previous value of `FLAGS.C`). |
| `y` | 8 | Out | The resultant. |
| `z` | 1 | Out | The new value of `FLAGS.Z` based on the operation and resultant. |
| `c` | 1 | Out | The new value of `FLAGS.C` based on the operation and resultant. |
| `n` | 1 | Out | The new value of `FLAGS.N` based on the operation and resultant. |
| `v` | 1 | Out | The new value of `FLAGS.V` based on the operation and resultant. |

### `CmpUnit`

Computes the truth values of every ISA inequality operator given the current value of the `FLAGS`
special register.

| Port | Width | Direction | Purpose |
|----|----|----|----|
| `cmp_flag` | 3 | In | The ISA comparison operator to compute. |
| `z` | 1 | In | The value of `FLAGS.Z`. |
| `c` | 1 | In | The value of `FLAGS.C`. |
| `n` | 1 | In | The value of `FLAGS.N`. |
| `v` | 1 | In | The value of `FLAGS.V`. |
| `true` | 1 | Out | Whether the comparison being evaluated is true given the flags. |

### `CsrRegFile`

The special register file, which supports up to one read and one write per cycle, plus a trap’s
record of `CAUSE` and `FAULT` through their own inputs (described below). Some registers are always
accessible through additional output ports.

| Port | Width | Direction | Purpose |
|----|----|----|----|
| `read_csr_reg` | 4 | In | The ISA encoding of the special register to read on the current cycle. |
| `write_csr_reg` | 4 | In | The ISA encoding of the special register to write on the current cycle, if `write_enable` is high. |
| `write_data` | 16 | In | Data to write to `write_csr_reg` on the current cycle, if `write_enable` is high. |
| `write_enable` | 1 | In | Whether to write `write_data` into `write_csr_reg` on the current cycle. |
| `mpu_query_addr` | 16 | In | The address to ask the memory protection unit about on the current cycle. |
| `pend_ir` | 1 | In | The value to read back as `CNTXT.PendIr`. |
| `trap_cause_data` | 16 | In | The value a trap records in `CAUSE`, if `trap_cause_enable` is high. |
| `trap_cause_enable` | 1 | In | Whether a trap records `trap_cause_data` in `CAUSE` on the current cycle. |
| `trap_fault_data` | 16 | In | The value a trap records in `FAULT`, if `trap_fault_enable` is high. |
| `trap_fault_enable` | 1 | In | Whether a trap records `trap_fault_data` in `FAULT` on the current cycle. |
| `read_data` | 16 | Out | The contents of `read_csr_reg` from the current cycle. |
| `saddr_data` | 16 | Out | The contents of the `SADDR` register on the current cycle. |
| `flags_data` | 4 | Out | The contents of the `FLAGS` register on the current cycle. |
| `extns_data` | 4 | Out | The contents of the `EXTNS` register on the current cycle. |
| `cntxt_data` | 16 | Out | The contents of the `CNTXT` register on the current cycle, with `pend_ir` as bit 2. |
| `cause_data` | 16 | Out | The contents of the `CAUSE` register on the current cycle. |
| `fault_data` | 16 | Out | The contents of the `FAULT` register on the current cycle. |
| `mpu_caps` | 3 | Out | The User Mode permissions the memory protection unit grants at `mpu_query_addr`. |

`MPUCF` is not a register of this file. It is a window onto the region registers of the `MpuUnit`,
which this file instantiates, so a read or write of `MPUCF` is served by that unit.

`CNTXT` is stored in `CsrRegFile` except for `PendIr`, which is set by the interrupt pin and so
belongs to the core’s interrupt sampler (see `MisaCore`). The `pend_ir` input is inserted as bit 2
when `CNTXT` is read. A write to `CNTXT` changes only the fields whose extensions are all enabled
under the current `EXTNS`, and never changes the `PendIr` bit.

A trap records `CAUSE` and `FAULT` through their own inputs rather than through the write port, so
it can record them in the cycle the trap is detected even when that cycle also writes another
special register. When a trap and the write port name the same register in one cycle, the trap’s
value is kept. That only happens when an instruction which writes `CAUSE` or `FAULT` completes and
its sequential increment then overflows the program counter (which faults).

### `DecoderUnit`

Decodes an instruction into all its possible components and determines whether the instruction is
legal under the current set of enabled architecture extensions.

| Port | Width | Direction | Purpose |
|----|----|----|----|
| `inst` | 16 | In | The instruction word fetched from memory. |
| `extns` | 4 | In | The current value of the `EXTNS` special register. |
| `op` | 4 | Out | The ISA opcode of the decoded instruction. |
| `n1` | 4 | Out | The third-from-highest nibble of the instruction word. |
| `n2` | 4 | Out | The second-from-highest nibble of the instruction word. |
| `n3` | 4 | Out | The highest nibble of the instruction word. |
| `imm4` | 4 | Out | The highest nibble of the instruction word. |
| `imm8` | 8 | Out | The highest byte of the instruction word. |
| `cmp` | 3 | Out | The ISA comparison flag for instruction words which use one. |
| `csr` | 4 | Out | The ISA special register for instruction words which use one. |
| `csr_user_readable` | 1 | Out | Whether `csr` is readable in User Mode. |
| `csr_user_writable` | 1 | Out | Whether `csr` is writable in User Mode. |
| `is_jmp_csr` | 1 | Out | Whether the instruction word is a `JMP` instruction with a special register target. |
| `is_syscall` | 1 | Out | Whether the instruction word is a `SYSCALL`. |
| `is_illegal` | 1 | Out | Whether the instruction word is illegal under the current set of enabled architecture extensions. |

### `GpRegFile`

The general-purpose register file, which supports up to two reads and one write per cycle.

| Port | Width | Direction | Purpose |
|----|----|----|----|
| `read_gp_reg_a` | 4 | In | The ISA encoding of the first general-purpose register to read on the current cycle. |
| `read_gp_reg_b` | 4 | In | The ISA encoding of the second general-purpose register to read on the current cycle. |
| `write_gp_reg` | 4 | In | The ISA encoding of the general-purpose register to write on the current cycle, if `write_enable` is high. |
| `write_data` | 8 | In | The data to write to `write_gp_reg` on the current cycle, if `write_enable` is high. |
| `write_enable` | 1 | In | Whether to write `write_data` to `write_gp_reg` on the current cycle. |
| `read_data_a` | 8 | Out | The value stored in `read_gp_reg_a` on the current cycle. |
| `read_data_b` | 8 | Out | The value stored in `read_gp_reg_b` on the current cycle. |

### `MpuUnit`

The memory protection unit, which the Privilege Extension requires. It holds the four region
registers that `MPUCF` is a window onto.

| Port | Width | Direction | Purpose |
|----|----|----|----|
| `write_data` | 16 | In | Contents of `MPUCF` to write to the `MPUCF.Index`th windowed MPU region register. |
| `write_enable` | 1 | In | Whether to update the `MPUCF.Index`th MPU region register with `write_data` on the current cycle. |
| `query_addr` | 16 | In | The address to report User Mode permissions for. |
| `read_data` | 16 | Out | The region register that the `MPUCF.Index` field of the last write selected, with that index as its `Index` field. |
| `query_caps` | 3 | Out | The permissions granted at `query_addr`: bit 0 = execute, bit 1 = write, bit 2 = read. |

The unit stores the index of the last write rather than a second copy of the `MPUCF` word, and
derives `read_data` from the region that index names. A read of `MPUCF` therefore cannot disagree
with the region the MPU is enforcing.

A region register holds only the `Exec`, `Write`, `Read`, `Size`, and `Base` fields of the MPU word
written to it. The `Index` field is not stored in the region, and instead `read_data` takes it from
the stored index of the last write.

An address is tested against a region by masking rather than shifting, since doing so saves area and
logic levels. An address is within a region (as checked by `misa-hw`) when `((Address >> 8) XOR Base) AND (0xFF << Size)` is zero.

### `MisaCore`

The finite state machine which coordinates instruction fetch, decode, and execution. The core also
manages other control flow behavior like jumping to addresses in the vector table, determining fault
conditions, monitoring for interrupts, etc.

The port I/O interface for the core is mostly used to interact with the on-die memory controller.
Memory bus interactions are described more in the next subsection.

| Port | Width | Direction | Purpose |
|----|----|----|----|
| `mem_ready` | 1 | In | Whether the memory controller has set `mem_read_data` in response to the last memory request. |
| `mem_read_data` | 8 | In | When `mem_ready` is high, the value of the requested byte of memory at `mem_addr`. |
| `mem_mapped` | 1 | In | Whether the implementation provides memory at `mem_addr`. |
| `mem_caps` | 3 | In | The kinds of access the memory at `mem_addr` fundamentally/physically allows (independent of MPU configuration): bit 0 = execute, bit 1 = write, bit 2 = read. |
| `interrupt` | 1 | In | An interrupt request. The core synchronizes and edge-detects this signal itself, so it may be driven asynchronously. |
| `pause` | 1 | In | While high, stop the core at its next instruction boundary (see Pausing below). Unlike `interrupt`, this signal must already be synchronous to the clock. |
| `mem_addr` | 16 | Out | The address to perform a memory transaction on when `mem_request` is set high. |
| `mem_write_data` | 8 | Out | The data to write to `mem_addr` if `mem_write_enable` is high when `mem_request` is set high. |
| `mem_write_enable` | 1 | Out | Whether the memory transaction when `mem_request` is set high shall be a write. |
| `mem_request` | 1 | Out | Whether a memory transaction on `mem_addr` is being requested on the current cycle. |
| `mem_fetch` | 1 | Out | Whether the memory transaction when `mem_request` is set high is an instruction fetch. |
| `cause_data` | 16 | Out | The current value of the `CAUSE` special register. |
| `fault_data` | 16 | Out | The current value of the `FAULT` special register. |
| `cntxt_data` | 16 | Out | The current value of the `CNTXT` special register, including the live `PendIr`. |
| `pc_data` | 16 | Out | The current program counter. |
| `boundary_data` | 1 | Out | Whether the core is at an instruction boundary on the current cycle, described below. |
| `state_data` | 5 | Out | The encoding of the state that the core’s finite state machine is currently in. |

The ports suffixed `_data` are views into certain important state, which the `TtUmMisa` top module
can mux to the output data pins (see Diagnostic Views below). They report state directly rather than
through the `CsrRegFile` read port, which would take several cycles each time the data were needed.

`boundary_data` is pulsed for exactly one cycle at the boundary of each instruction completion. It
is intended to be used for verification (i.e. running elaborated/synthesized hardware against the
`misa-spec` golden model). The active cycle is the one where the core leaves `FETCH_LO`. Pulse 0
identifies the state the reset sequence produced, and pulse $k$ reports the state after $k$
instructions. The reset sequence itself produces no pulse, and neither does a fault, system call or
interrupt entry, because none executes a new instruction. A halted core produces no further pulses,
so the last state of a run is the one held while `state_data` reports `HALTED`.

The core holds the value of `CNTXT.PendIr`, rather than `CsrRegFile`. `PendIr` is also copied into a
second flip-flop on every `boundary_data` cycle, so that a change in the middle of an instruction
which reads `CNTXT` is not reflected until the next instruction. For example, an interrupt that is
triggered in the `DECODE` stage of a `RSR CNTXT` instruction does not reflect as `PendIr = 1` in the
output of the instruction, assuming `PendIr = 0` at the instruction’s starting boundary.

The core computes the effective address of every load and store in the `DECODE` state, and keeps it
in an internal register for the execute states. `EXECUTE_LD`, `EXECUTE_ST`, and `EXECUTE_LD_STK`
address memory with that register. `EXECUTE_ST_STK` stores at the current `SADDR`, and both stack
states write the register back into `SADDR`.

#### Fault Sequence

`MisaCore` alone is responsible for determining memory fault conditions, based on the information it
has from its own internal state and whatever is given by the memory controller. The faults are
checked in the order specified by the ISA chapter:

| Rank | Fault | Decision Condition | Decision Location |
|----|----|----|----|
| 1 | PC overflow | A program counter of `0xFFFF`, or a sequential increment leaving the address range | `elaborate_fetch_lo` and `advance` |
| 2 | Address overflow | An effective address, stack address, or link register computation leaving its range | The load, store, branch, and decode states |
| 3 | Privileged access | `MpuUnit`, in User Mode only | `elaborate_access_check` |
| 4 | Unmapped address | `mem_mapped` | `elaborate_access_check` |
| 5 | Vector write | A store whose target is in `0xFFF0 - 0xFFFF` | `elaborate_access_check` |
| 6 | Invalid access | `mem_caps` | `elaborate_access_check` |

#### Trap Sequence

A fault, system call, interrupt, and reset all reach their handler through one sequence of states,
collectively termed a “trap”. The appropriate handler address is read before any logic related to
the handler entry (e.g. saving state for an interrupt), so a failed vector read has no side effects
other than discarding a pending interrupt, whose `CNTXT.PendIr` is cleared when `FETCH_LO` takes
it. A fault’s ring clear in `VECTOR_LO` is part of the fault rather than of an entry.

A fault records `CAUSE` and `FAULT`, and a system call records `CAUSE`, through the trap inputs of
`CsrRegFile` in the cycle the trap is detected, and continues at `VECTOR_LO`. An interrupt and reset
record neither. A handler address which cannot be read is itself a fault: its `CAUSE` and `FAULT`
are recorded in the cycle the read is refused, and the sequence restarts at `VECTOR_LO` with the
fault vector. If the fault vector is the one which cannot be read, the core halts instead, with
`FAULT` recording `0xFFFC`. The trap sequence is:

| State | Purpose |
|----|----|
| `VECTOR_LO` | Read the low byte of the handler address. A fault clears `CNTXT.Ring` here (under the Privilege Extension), whether or not the read succeeds. |
| `VECTOR_HI` | Read the high byte of the handler address into a buffer. On the cycle a successful interrupt vector read completes, record `RSCRATCH0` and `RSCRATCH1` in `RSCIR`. |
| `TRAP_LINK` | Record `RETSC` or `RETIR` based on the kind of trap. A fault or reset records nothing here. |
| `TRAP_ENTER` | Enter the context and set the program counter from the buffer. A system call saves `CNTXT.Ring` in `CNTXT.RingSc`, clears it, and sets `CNTXT.InSc`. An interrupt saves `CNTXT.Ring` in `CNTXT.RingIr` and `FLAGS` in `CNTXT.FlagsIr`, clears the ring bit, and sets `CNTXT.InIr`. A fault or reset writes no special register here. |

Each state writes at most one special register through the write port, so the core needs only the
one write port alongside the trap inputs. Every `CNTXT` write goes through the register file’s mask,
so a ring bit save or clear has no effect while the Privilege Extension is disabled.

The returns from a context use the same port. `JMP ALWAYS RETSC` restores `CNTXT.Ring` from
`CNTXT.RingSc`, clears `CNTXT.InSc`, and branches in `EXECUTE_JMP_CSR`. `JMP ALWAYS RETIR` takes
three states, which share the one read port and the one write port between them:

| State | Purpose |
|----|----|
| `EXECUTE_JMP_CSR` | Read `RETIR` into the program counter. |
| `EXECUTE_RETIR_HI` | Read `RSCIR`, write its high byte to `RSCRATCH0`, and restore `FLAGS` from `CNTXT.FlagsIr`. |
| `EXECUTE_RETIR_LO` | Read `RSCIR`, write its low byte to `RSCRATCH1`, restore `CNTXT.Ring` from `CNTXT.RingIr`, and clear `CNTXT.InIr`. |

#### Pausing

While `pause` is high, the core self-loops in `PAUSED` at its next instruction boundary and only
proceeds to `FETCH_LO` when `pause` is cleared. The core checks `pause` in the first cycle of
`FETCH_LO`, before every other condition in that state. Setting `pause` after that cycle takes
effect at the next `FETCH_LO`. While paused, the core makes no memory requests and produces no
`boundary_data` pulses. Pending interrupts are still latched while paused.

### `QspiController`

The memory controller, which connects the `MisaCore` memory bus to an external memory (intended to
be the Tiny Tapeout QSPI Pmod, or an equivalent model/device). The memory controller serves
single-byte transactions in quad mode.

The memory controller requires that the memory device be pre-initialized (i.e. reset, have quad mode
enabled, and have a program loaded into the memory). The memory controller is incapable of
initializing a memory itself, in order to save area and complexity in the hardware design.

The controller reads with QPI Fast Read (`0Bh`) and 4 wait cycles, as the PSRAM’s command table
specifies. The flash defaults to 2 dummy clocks for that command, so a host that boots from the
flash must also send Set Read Parameters (`C0h`) to select 4.

Further, the memory controller assumes that all 64kB of memory are mapped with inherent read, write,
and execute capabilities. This decision was also motivated by complexity (and avoiding committing to
a particular memory map in silicon). If a memory is attached which does not meet those properties,
the core will halt/fault (if a read is not served) or the transaction will be dropped (if a write is
not served).

| Port | Width | Direction | Purpose |
|----|----|----|----|
| `mem_addr` | 16 | In | The address of the requested transaction. |
| `mem_write_data` | 8 | In | The byte to write, when `mem_write_enable` is high. |
| `mem_write_enable` | 1 | In | Whether the requested transaction is a write. |
| `mem_request` | 1 | In | Whether a transaction is being requested on the current cycle. |
| `mem_fetch` | 1 | In | Whether the requested transaction is an instruction fetch, which allows the controller to prefetch. |
| `sd_i` | 4 | In | The sampled state of the four Pmod data lines. |
| `bus_granted` | 1 | In | Whether the host has granted the memory device bus to the controller. |
| `device_select` | 2 | In | Which memory device to address, as a `ChipSelect` encoding. |
| `read_delay` | 2 | In | How many clocks late to sample each read nibble, as a `ReadDelay` encoding (see Clock and Timing). |
| `tcem_preset` | 2 | In | Which tCEM preset bounds an open transaction (see Clock and Timing). |
| `mem_ready` | 1 | Out | Whether the requested transaction has completed on the current cycle. |
| `mem_read_data` | 8 | Out | When `mem_ready` is high, the byte read from `mem_addr`. |
| `mem_mapped` | 1 | Out | Constantly high: the memory device must provide memory at every address. |
| `mem_caps` | 3 | Out | Constantly read-write-execute. |
| `sck` | 1 | Out | The memory device clock. |
| `cs_n` | 3 | Out | The active-low chip selects, indexed by `ChipSelect`. |
| `sd_o` | 4 | Out | The values to drive onto the four Pmod data lines. |
| `sd_oe` | 4 | Out | Which of the four data lines to drive, as the direction varies by transfer phase. |
| `bus_claim` | 1 | Out | Whether the controller is driving the memory device bus. |
| `state_data` | 4 | Out | The encoding of the state the controller’s finite state machine is currently in. |

There are two important constraints that the controller is aware of:

1.  QSPI burst operations wrap within a 1kB page, so a burst transaction must be closed and reopened
    at memory device page boundaries. The core has no such knowledge of memory device layout, so this
    is handled entirely by the controller.
2.  The memory controller does not assume that extra hardware exists to prevent transactions which
    exceed the memory device’s tCEM time. The controller thus tracks its own open-transaction time
    against the selected tCEM preset, and will close/reopen a transaction if tCEM would expire in the
    middle of the transaction.

The QSPI controller drives `mem_ready` and `mem_read_data` from registers and not combinationally
based on the request being answered. This is slightly better for the critical path. Memory requests
from the core are addressed with a minimum of one cycle of latency (i.e. never in the same cycle
that the request was made). This includes requests served by the single-byte prefetch buffer in the
memory controller, which takes one cycle when the controller is idle. A request for the byte the
buffer is still fetching is answered one cycle after that fetch completes.

The controller only reads ahead of the core after serving an instruction fetch (with `mem_fetch`
set) or a read of the vector table at `0xFFF0 - 0xFFFF`. After those reads it keeps the burst open
and reads the next byte into the prefetch buffer, which serves `FETCH_HI` after `FETCH_LO`, the next
`FETCH_LO` while the core decodes and executes, and `VECTOR_HI` after `VECTOR_LO`. Every other read,
including every `LD` outside the vector table, is sent as its own frame which reads exactly one byte
and then closes. A data read served from the prefetch buffer also closes the burst, rather than
letting the controller read the byte after it.

The controller does not copy a request into internal registers before sending it. While it sends the
command, address, and write data, it reads `mem_addr` and `mem_write_data` one nibble ahead into a
4-bit output register, which relies on the master holding the request unchanged until `mem_ready` is
set (see Memory Bus Architecture).

### `TtUmMisa`

The Tiny Tapeout top level, which instantiates one `MisaCore` and one `QspiController`, connects
their memory buses, and maps everything else onto the package pins. The port names, widths, and
directions are fixed by the shuttle, which instantiates this module by name, and are described under
Tiny Tapeout Pin Assignments below.

While `rst_n` is low, the top latches the four Pmod data lines into a settings register every clock,
and the register drives the controller’s `read_delay` and `tcem_preset` inputs (see Boot Process).
The register is not reset, and keeps the value it latched last until the next reset.

| Port | Width | Direction | Purpose |
|----|----|----|----|
| `ui_in` | 8 | In | The dedicated input pins. |
| `uio_in` | 8 | In | The sampled state of the bidirectional pins. |
| `ena` | 1 | In | Held high by the shuttle whenever the design is powered. Carries no information and is unused. |
| `clk` | 1 | In | The clock. |
| `rst_n` | 1 | In | The active-low reset. |
| `uo_out` | 8 | Out | The dedicated output pins. |
| `uio_out` | 8 | Out | The values to drive onto the bidirectional pins. |
| `uio_oe` | 8 | Out | Which bidirectional pins to drive, active high, where 0 is an input and 1 an output. |

## Memory Bus Architecture

The `MisaCore` state machine relies on a separate memory controller component, and uses a
controller-agnostic memory handshake to read and write data in single-byte transactions. The process
for each kind of memory transaction is shown below. In both cases, `MisaCore` is the master that
initiates memory transactions, and the attached controller responds.

Memory transactions are driven combinationally, and thus only apply for the cycle(s) in which a
state making a memory transaction is active. Memory-related states in the core will self-loop until
the memory controller responds to the request.

Two of the memory usage faults, “Unmapped address” and “Invalid access”, describe the properties of
memory itself, but those fault conditions are still determined by the core based on what information
it’s given by the memory controller.

### Memory Read Diagram

![](info_files/figure-commonmark/cell-2-output-1.svg)

The core begins a read transaction by setting `mem_addr` with the absolute read address, clearing
`mem_write_enable`, setting `mem_fetch` if the read is an instruction fetch (`FETCH_LO` or
`FETCH_HI`) and clearing it otherwise, and setting `mem_request` in the same cycle. The controller
takes zero or more cycles to respond, during which the core cannot change the controller inputs. The
controller responds to the transaction by setting `mem_ready` for exactly one cycle, and setting
`mem_read_data` with the requested byte in that same cycle. `mem_read_data` is only valid while
`mem_ready` is set. The core copies the byte on the clock edge that ends that cycle and leaves the
state that made the request, which ends the transaction. The controller clears `mem_ready` on that
same edge (after having set it for a single cycle) without necessarily waiting for `mem_request` to
clear.

The diagram shows a read whose following state does not access memory, so `mem_request` happens to
also clear after the transaction. When the following state does access memory, `mem_request` stays
set, as shown in the multi-transaction diagram below.

The core checks each memory access for faults in the same cycle that it sets `mem_addr`, using the
`mem_mapped` and `mem_caps` signals from the controller. If the access faults, the core never sets
`mem_request`, and instead begins handling the fault at the end of that cycle instead, so the
controller sees `mem_addr` for one cycle without a request. Because `mem_request` depends on
`mem_mapped` and `mem_caps`, the controller must set them from `mem_addr` alone, whether or not a
request is actual made.

### Memory Write Diagram

![](info_files/figure-commonmark/cell-3-output-1.svg)

The core begins a write transaction by setting `mem_addr` and `mem_write_data` with the desired
values, setting `mem_write_enable`, clearing `mem_fetch`, and setting `mem_request`. Like read
transactions, the controller inputs are all set in the same cycle, and must not change until the
transaction is complete. The controller sets `mem_ready` for exactly one cycle once it no longer
needs `mem_addr` and `mem_write_data`, because the core may change them in the next cycle. No read
data is returned. As with a read, the core leaves the state that made the request on the clock edge
that ends the `mem_ready` cycle.

`QspiController` sets `mem_ready` in the cycle that it clocks the last nibble of the byte out to the
memory device. The device does not acknowledge writes, so `mem_ready` does not confirm that the
write succeeded, but does confirm that it was at least attempted by the controller.

The core checks a write for faults in the same way as a read.

### Multi-Transaction Diagram

When the state after a transaction also accesses memory, the core does not clear `mem_request`
between the two transactions. Instead, in the cycle after `mem_ready`, it simply sets the next
transaction’s `mem_addr`, `mem_write_enable`, `mem_fetch`, and (for writes) `mem_write_data`. The
diagram below shows a store of the byte D to address A in `EXECUTE_ST`, followed by both bytes of
the next instruction fetch from addresses B and C in `FETCH_LO` and `FETCH_HI`. `mem_request` only
clears after the third transaction, because the core then moves to `DECODE`, which does not access
memory.

![](info_files/figure-commonmark/cell-4-output-1.svg)

### External Memory Bus

The description above covers the internal bus shared by the core and on-die memory controller. A
separate bus protocol is used by the controller to interface with the external memory device. For
more information on that bus, refer to the `QspiController` architecture overview and the boot
process for how the memory device is programmed and granted to the QSPI controller.

## Tiny Tapeout Pin Assignments

The bidirectional pins are entirely consumed by the Pmod, whose pinout is fixed by the board. Note
that the data lines are not contiguous (SD2 and SD3 sit above the clock rather than beside SD0 and
SD1):

| Pin      | Pmod Signal | Driver                   |
|----------|-------------|--------------------------|
| `uio[0]` | CS0, flash  | `cs_n[ChipSelect.FLASH]` |
| `uio[1]` | SD0         | `sd_o[0]` / `sd_i[0]`    |
| `uio[2]` | SD1         | `sd_o[1]` / `sd_i[1]`    |
| `uio[3]` | SCK         | `sck`                    |
| `uio[4]` | SD2         | `sd_o[2]` / `sd_i[2]`    |
| `uio[5]` | SD3         | `sd_o[3]` / `sd_i[3]`    |
| `uio[6]` | CS1, RAM A  | `cs_n[ChipSelect.RAM_A]` |
| `uio[7]` | CS2, RAM B  | `cs_n[ChipSelect.RAM_B]` |

The input-only pins are used for interrupt requests, the bus grant, selecting the Pmod device to
address, a selector for which diagnostic view appears on the output-only pins, and pausing the core:

| Pin | Purpose |
|----|----|
| `ui_in[0]` | The active-high interrupt request. |
| `ui_in[1]` | The memory device bus grant, described under Boot Process. |
| `ui_in[3:2]` | The memory device to address: 00 = RAM A, 01 = RAM B, 10 = flash, 11 = RAM A (again). |
| `ui_in[6:4]` | Which diagnostic view to present on `uo_out`. |
| `ui_in[7]` | The active-high pause request, described under Boot Process. |

### Memory Settings

While `rst_n` is low, the data lines carry the memory settings instead, which `TtUmMisa` latches:

| Lines   | Setting                                                 |
|---------|---------------------------------------------------------|
| SD1:SD0 | `read_delay`, encoded as described under Read Sampling. |
| SD3:SD2 | `tcem_preset`, encoded as described under tCEM Presets. |

Leaving every data line low selects a one clock read delay and the 18 period tCEM preset, which work
at any clock from 4.5 MHz up to the limit of the Tiny Tapeout pads, at the cost of performance.

### Diagnostic Views

`uo_out` is one byte of a view selected by `ui_in[6:4]`.

**`CORE_STATUS`**: Information about the core’s state machine state and contexts.

![](info_files/figure-commonmark/cell-5-output-1.svg)

**`CAUSE_LO`**: The low byte of the `CAUSE` register.

![](info_files/figure-commonmark/cell-6-output-1.svg)

**`CAUSE_HI`**: The high byte of the `CAUSE` register.

![](info_files/figure-commonmark/cell-7-output-1.svg)

**`MEMORY_STATUS`**: Information about the memory controller, and the raw `CNTXT.Ring` bit.

![](info_files/figure-commonmark/cell-8-output-1.svg)

**`PC_LO`**: The low byte of the program counter.

![](info_files/figure-commonmark/cell-9-output-1.svg)

**`PC_HI`**: The high byte of the program counter.

![](info_files/figure-commonmark/cell-10-output-1.svg)

**`FAULT_LO`**: The low byte of the `FAULT` register.

![](info_files/figure-commonmark/cell-11-output-1.svg)

**`FAULT_HI`**: The high byte of the `FAULT` register.

![](info_files/figure-commonmark/cell-12-output-1.svg)

The state fields for the core and memory controller report raw state encodings. Amaranth does not
accept an int enumeration for `FSM`, and may auto-assign encodings in unexpected ways. The encodings
are fixed by `CORE_STATE_CODES` and `QSPI_STATE_CODES` respectively. An assertion checks that each
table enumerates every state of its machine correctly. Yosys synthesis also preserves these
encodings.

`MisaCore.state_data`:

| Code | State              |
|------|--------------------|
| 0    | `VECTOR_LO`        |
| 1    | `VECTOR_HI`        |
| 2    | `FETCH_LO`         |
| 3    | `FETCH_HI`         |
| 4    | `DECODE`           |
| 5    | `EXECUTE_ALU`      |
| 6    | `EXECUTE_SET`      |
| 7    | `EXECUTE_LD`       |
| 8    | `EXECUTE_LD_STK`   |
| 9    | `EXECUTE_ST_DATA`  |
| 10   | `EXECUTE_ST`       |
| 11   | `EXECUTE_ST_STK`   |
| 12   | `EXECUTE_RSR_HI`   |
| 13   | `EXECUTE_RSR_LO`   |
| 14   | `EXECUTE_WSR`      |
| 15   | `EXECUTE_BRANCH`   |
| 16   | `EXECUTE_JMP_CSR`  |
| 17   | `EXECUTE_RETIR_HI` |
| 18   | `EXECUTE_RETIR_LO` |
| 19   | `EXECUTE_HALT`     |
| 20   | `HALTED`           |
| 21   | `TRAP_LINK`        |
| 22   | `TRAP_ENTER`       |
| 23   | `PAUSED`           |

`QspiController.state_data`:

| Code | State          |
|------|----------------|
| 0    | `BUS_RELEASED` |
| 1    | `IDLE`         |
| 2    | `CLOSE`        |
| 3    | `CMD`          |
| 4    | `ADDR`         |
| 5    | `WAIT`         |
| 6    | `READ_DATA`    |
| 7    | `LOOKAHEAD`    |
| 8    | `WRITE_DATA`   |

## Clock and Timing

The `misa-hw` design takes a single clock input through the Tiny Tapeout top-level `clk` signal.
All of the synchronous logic in the design uses that clock signal. This section describes the
minimum and maximum clock speeds that the design can operate at, and estimated performance
measurements at different clock configurations.

### Clock Speed Constraints

The `misa-hw` design is intended for use with the APS6404L-3SQR PSRAM chips on the Tiny Tapeout QSPI
Pmod. Those memories have a $t_{CEM}$ time of 8 microseconds at standard grade temperatures, and are
driven at half of the design’s clock speed, which in combination sets the minimum safe clock speed
for the design.

The memory controller can operate at one of four possible $t_{CEM}$ period presets (which sets the
maximum number of SCK clock periods per $t_{CEM}$ period, assuming some minimum design clock speed).
Those presets are selected before the design is brought out of reset, and presist until the next
reset (see Boot Process for more information on when and how to select a preset). The following
presets are available:

| `tcem_preset` | SCK Periods | Minimum Safe Clock (MHz) |
|---------------|-------------|--------------------------|
| `00`          | 18          | 4.5                      |
| `01`          | 48          | 12                       |
| `10`          | 100         | 25                       |
| `11`          | 200         | 50                       |

The slowest possible clock that the design can safely operate at with the recommended PSRAM memories
is 4.5 MHz. Lower clock speeds may not meet $t_{CEM}$ timing, and may result in memory loss. Faster
clock speeds are always safe in terms of memory integrity, and the primary impact of choosing a
`tcem_preset` that is slower than the provided clock is higher CPI.

The maximum clock speed that the design can operate at is set in part by the speed at which signals
can reach the attacked memory through the design’s I/O pads. Because that delay may vary slightly
between shuttles, a second reset-time configuration is provided to add delay to the memory
controller’s read process. The following options are available:

| `read_delay` | Sample Point | Maximum Safe Delay (SCK Cycles) |
|----|----|----|
| `00` | 1 cycle late, as the controller lowers SCK next | Less than 2 |
| `01` | 2 cycles late | Between 1 and 3 |
| `10` | 3 cycles late | Between 2 and 4 |
| `11` | Not delayed, as the controller raises SCK next | Less than 1 |

The read delay determines when the memory controller latches the read nibble, in a number of SCK
cycles relative to when SCK was initially raised. A longer read delay will cause the memory
controller to wait for more SCK cycles before latching the read nibble. Setting `read_delay` does
not affect $t_{CEM}$ management.

### Instruction Performance

When the recommended PSRAM memories are used, and are capable of performing at half of the design’s
clock speed, programmers can expect the following performance from `misa-hw`. All instruction
measurements are in cycles-per-instruction.

The “General” column covers `ADD`, `ADC`, `SUB`, `SBB`, `AND`, `OR`, `XOR`, `RRC`, `SET`, and
`WSR`. “Br. T” applies to both `JMP` and `JAL` when the branch is taken, and “Br. NT” applies to
both when the branch is not taken (which is the same as a general instruction). The stack variants
of `LD` and `ST` perform the same or marginally better than the random-access variants.

| Clock   | Read Delay | General | `LD`  | `ST`  | `RSR` | Br. T | Br. NT |
|---------|------------|---------|-------|-------|-------|-------|--------|
| 4.5 MHz | +0 cycles  | 36.00   | 68.00 | 60.00 | 38.00 | 36.00 | 36.00  |
| 4.5 MHz | +1 cycles  | 38.00   | 68.00 | 62.00 | 38.00 | 38.00 | 38.00  |
| 4.5 MHz | +2 cycles  | 38.00   | 70.00 | 62.00 | 40.00 | 38.00 | 38.00  |
| 4.5 MHz | +3 cycles  | 40.00   | 70.00 | 64.00 | 40.00 | 40.00 | 40.00  |
| 12 MHz  | +0 cycles  | 13.71   | 76.00 | 68.00 | 13.71 | 44.00 | 13.71  |
| 12 MHz  | +1 cycles  | 15.86   | 72.00 | 70.00 | 15.86 | 46.00 | 15.86  |
| 12 MHz  | +2 cycles  | 15.86   | 80.00 | 72.00 | 15.86 | 48.00 | 15.86  |
| 12 MHz  | +3 cycles  | 20.00   | 74.00 | 74.00 | 20.00 | 50.00 | 20.00  |
| 25 MHz  | +0 cycles  | 12.00   | 76.00 | 68.00 | 12.00 | 44.00 | 12.00  |
| 25 MHz  | +1 cycles  | 13.86   | 72.00 | 70.00 | 13.93 | 46.00 | 13.86  |
| 25 MHz  | +2 cycles  | 13.93   | 80.00 | 72.00 | 13.93 | 48.00 | 13.93  |
| 25 MHz  | +3 cycles  | 15.93   | 74.00 | 74.00 | 16.00 | 50.00 | 15.93  |
| 50 MHz  | +0 cycles  | 10.50   | 76.00 | 68.00 | 10.50 | 44.00 | 10.50  |
| 50 MHz  | +1 cycles  | 13.00   | 72.00 | 70.00 | 13.07 | 46.00 | 13.00  |
| 50 MHz  | +2 cycles  | 13.07   | 80.00 | 72.00 | 13.07 | 48.00 | 13.07  |
| 50 MHz  | +3 cycles  | 14.93   | 74.00 | 74.00 | 14.93 | 50.00 | 14.93  |

The different kinds of traps to the vector table addresses take the following numbers of cycles.
“Prefetch” traps cover taking interrupts under the Interrupt Extension and the “PC overflow” fault.
“Decode” traps cover the faults for “Illegal instruction”, “Privileged instruction”, “Improper
return context”, “Conditional context return”, “Improper system call”, and the execution of
`SYSCALL` under the System Call Extension. “Execute” traps cover the faults for “Address overflow”,
“Privileged access”, and “Vector write”.

| Clock   | Read Delay | Prefetch Trap | Decode Trap | Execute Trap |
|---------|------------|---------------|-------------|--------------|
| 4.5 MHz | +0 cycles  | 66            | 72          | 72           |
| 4.5 MHz | +1 cycles  | 68            | 74          | 76           |
| 4.5 MHz | +2 cycles  | 70            | 76          | 76           |
| 4.5 MHz | +3 cycles  | 72            | 78          | 80           |
| 12 MHz  | +0 cycles  | 79            | 88          | 88           |
| 12 MHz  | +1 cycles  | 81            | 86          | 92           |
| 12 MHz  | +2 cycles  | 85            | 96          | 96           |
| 12 MHz  | +3 cycles  | 87            | 92          | 100          |
| 25 MHz  | +0 cycles  | 79            | 88          | 88           |
| 25 MHz  | +1 cycles  | 81            | 86          | 92           |
| 25 MHz  | +2 cycles  | 85            | 98          | 96           |
| 25 MHz  | +3 cycles  | 89            | 92          | 100          |
| 50 MHz  | +0 cycles  | 79            | 88          | 88           |
| 50 MHz  | +1 cycles  | 81            | 86          | 92           |
| 50 MHz  | +2 cycles  | 85            | 96          | 96           |
| 50 MHz  | +3 cycles  | 89            | 92          | 100          |

Returning from a system call or interrupt context (under the respective architectural extension)
takes the following number of cycles.

| Clock   | Read Delay | `RETS` | `RETI` |
|---------|------------|--------|--------|
| 4.5 MHz | +0 cycles  | 36     | 38     |
| 4.5 MHz | +1 cycles  | 38     | 40     |
| 4.5 MHz | +2 cycles  | 38     | 40     |
| 4.5 MHz | +3 cycles  | 40     | 42     |
| 12 MHz  | +0 cycles  | 44     | 44     |
| 12 MHz  | +1 cycles  | 46     | 46     |
| 12 MHz  | +2 cycles  | 48     | 48     |
| 12 MHz  | +3 cycles  | 50     | 50     |
| 25 MHz  | +0 cycles  | 44     | 44     |
| 25 MHz  | +1 cycles  | 46     | 46     |
| 25 MHz  | +2 cycles  | 48     | 48     |
| 25 MHz  | +3 cycles  | 50     | 50     |
| 50 MHz  | +0 cycles  | 44     | 44     |
| 50 MHz  | +1 cycles  | 46     | 46     |
| 50 MHz  | +2 cycles  | 48     | 48     |
| 50 MHz  | +3 cycles  | 50     | 50     |

## Boot Process

`misa-hw` has several mandatory and optional initialization steps before it can begin running
programs, which are mostly related to how the design interfaces with external memory.

The recommended PSRAM memory is volatile and contains no boot ROM, so the host on the Tiny Tapeout
demonstration board is responsible for placing a program into memory before releasing the memory bus
to the design. The host and design have shared access to the attached memory through the
bidirectional bus, so the host uses `ui_in[1]` (`bus_granted`) to grant or revoke the design’s
permission to drive the bidirectional pins.

The design itself is not capable of resetting, identifying, or otherwise configuring the memory
device. The host is responsible for initializing it, as the `QspiController` architecture section
describes.

### Booting the Design

The following steps must be performed in order to boot the design to the point where it can attempt
to load the reset vector from memory:

1.  Power is applied. The host must hold `rst_n` and `ui_in[1]` low; the host owns the memory
    bus. The memory controller stays in `BUS_RELEASED`, where it drives none of the memory bus pins
    and holds `bus_claim` low.
2.  The host initializes the memory. It resets the device, enables quad mode, and writes the program.
3.  With every chip select high, the host drives the memory settings onto the bidirectional bus (see
    Memory Settings) for at least one rising clock edge while `rst_n` is still low and `ui_in[1]` is
    still low. It then releases reset (driving `rst_n` high), keeps `ui_in[1]` low, and keeps driving
    the settings for at least one more clock.
4.  The host stops driving every bidirectional pin, and then raises `ui_in[1]` to grant the design
    access to the memory bus. Nothing drives the chip selects until the design claims the bus, so
    pull-ups must hold them high.
5.  The memory controller sees `ui_in[1]` two clocks later through a two flip-flop synchronizer. On
    the next clock it moves to `IDLE` and raises `bus_claim`, and it then serves the core’s first
    memory request to read the reset vector.

To stop the core before it runs its first instruction, hold `ui_in[7]` high throughout the steps
above (see Pausing the Core below).

The reset is synchronous, so a design that is already running keeps driving the memory bus until it
a rising clock edge with `rst_n` low occurs. To boot again, the host holds `rst_n` low for at least
one rising clock edge before it drives any memory bus pin in step 3.

### Revoking the Bus

The memory controller checks `bus_granted` every time it is idle, so the host may revoke access to
the bus at any time, for example to inspect memory. After lowering `ui_in[1]`, the host must wait
until `bus_claim` (in the `MEMORY_STATUS` diagnostic view) is low, and until `ui_in[1]` has been low
for two clocks, before it drives any memory bus pin. Until then a grant raised just before can still
be in the synchronizer, and the controller can still claim the bus. The diagnostics are driven
combinationally, so the host can set `ui_in[6:4]` and see whether the design has released the bus
without stepping the clock. To grant the bus again, the host stops driving every memory bus pin and
raises `ui_in[1]`, as in steps 4 and 5 above.

Revoking the bus does not affect the core’s state. The core simply stalls the next time it makes a
memory request, until the bus is granted again. To stop the core at an instruction boundary instead,
pause it first (see Pausing the Core) before revoking the bus. The data lines the host drives while
it holds the bus do not change the memory settings.

### Pausing the Core

The core observes `ui_in[7]` two clocks after it changes. When high, the core’s state machine stops
advancing at its next instruction boundary, as described under Pausing in the `MisaCore`
architecture section. `CORE_STATUS` reports `PAUSED` once the core has paused.

Note that a paused core is not the same as a halted core. While `ui_in[7]` is high the core’s state
machine will self-loop in `PAUSED`, but the clock otherwise continues to drive combinational logic,
which is generally limited to latching pending interrupts. The clock **should** continue to be
driven while the design still claims the memory bus in order to ensure that the memory controller
closes any open burst before the PSRAM $t_{CEM}$ expires.

To stop the clock as well:

1.  With the clock running, raise `ui_in[7]` and wait for `CORE_STATUS` to report `PAUSED` or
    `HALTED`.
2.  Lower `ui_in[1]` and wait for `bus_claim` (in `MEMORY_STATUS`) to fall. This closes an open burst
    at once, and discards the controller’s prefetched byte, so the core next reads whatever the host
    leaves in memory.
3.  Stop the clock.

To resume, start the clock, raise `ui_in[1]`, and lower `ui_in[7]`.

To run exactly one instruction from a stopped, paused core, raise `ui_in[1]` and lower `ui_in[7]`,
then step the clock until `CORE_STATUS` reports `FETCH_LO`. The controller has not yet seen
the fetch request, so every chip select is still high. Then raise `ui_in[7]` again and start the
clock. The core finishes the instruction at full speed and pauses again at the next boundary,
because the synchronizer delay is shorter than any instruction.
