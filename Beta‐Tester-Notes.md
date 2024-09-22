# Background Topics
## Programming
- [Machine code](https://en.wikipedia.org/wiki/Machine_code#:~:text=Machine%20code%20is%20a%20strictly,replaced%20with%20mnemonics%20and%20labels.) is the raw bytes executed by a CPU; pain for humans to write
- [Assembly](https://en.wikipedia.org/wiki/Assembly_language#:~:text=In%20computer%20programming%2C%20assembly%20language,the%20language%20and%20the%20architecture's) is a text representation of machine code; easy for humans to write
- Programs called [assemblers ](https://en.wikipedia.org/wiki/Assembly_language#Assembler)translates that text to machine code
- High-level languages (like C++) are translated by a compiler to assembly, and then translated to machine code
## CPUs
- Executes sequential bytes of machine code (instructions) each cycle
- Clock speed (e.g., 4GHz) refers to the number of cycles/second
- [Registers](https://en.wikipedia.org/wiki/Processor_register) are fast (access time: <1 cycle), named values easily accessible in machine code. Extremely limited number (<32 per core)
- The bitness (e.g., 64-bit) usually refers to the number of bits in a normal register
- [Main memory](https://en.wikipedia.org/wiki/Computer_memory) is slow (access time: 100s-10,000s cycles) and often difficult to access in machine code. Often 8-128GB total in a computer
- An [Instruction Set Architecture](https://en.wikipedia.org/wiki/Instruction_set_architecture) (ISA) is an abstract model of a CPU describing supported instructions, available registers, and interactions with main memory
E.g., [x86-64](https://en.wikipedia.org/wiki/X86-64) is the ISA Intel implements across its different concrete CPU hardware implementations
- Assembly language targets a particular ISA, not a specific CPU
- [Complex Instruction sets](https://en.wikipedia.org/wiki/Complex_instruction_set_computer) (CISC) perform many operations per instruction, variable byte count / instruction
  - For example: Load into register _A_ from memory address in register _X_, multiple _A_ by _B_, then add _C_
- [Reduced Instruction sets ](https://en.wikipedia.org/wiki/Reduced_instruction_set_computer)(RISC) perform one operation per instruction, fixed byte count / instruction
  - For Example: Add register A to B

# About Pep/10
- Pep/10 is the new architecture for upcoming Computer Systems, 6th edition (CS6E), with some major changes over [Pep/9](https://github.com/StanWarford/pep9suite) and [Computer Systems, 5th edition](https://computersystemsbook.com/)
  - Both have companion software to allow students to write & debug assembly language programs
  - CS6E will come with a [new IDE](https://github.com/Matthew-McRaven/Pepp) running on Win/Mac/Linux/[WASM](https://compsys-pep.com/), containing tools for Pep/10, Pep/9, and Pep/8; I can finally stop maintaining CS4/5E software 
- 16-bit CISC ISA used to teach computer architecture & assembly language to undergraduates
  - Designed for easy hand translation from C to assembly
- [Accumulator machine](https://en.m.wikipedia.org/wiki/Accumulator_(computing)#Accumulator_machines) with 1 general purpose register and 5 special registers. See register descriptions [in the Registers section](#Registers)
- Unary instructions do not access memory and only operate directly on registers
- Non-unary instructions contain a extra 16-bit operand, which is interpreted using one of [8 addressing modes](#Addressing-Modes)
- With only 1 GP register, `C` operations like `B, A = A, B` need extra temporary variables in memory
- Uses [memory-mapped IO](https://en.wikipedia.org/wiki/Memory-mapped_I/O_and_port-mapped_I/O)
  - Read and write specific memory addresses for stdin, stdout rather than accessing files

## Registers
| Register              | Short Name | Special or General? | Usage                                                                                                                      |
|-----------------------|------------|---------------------|----------------------------------------------------------------------------------------------------------------------------|
| Accumulator           | `A`        | General             | Destination register for most instructions                                                                                 |
| Index                 | `X`        | General-ish         | Offsets for some addressing modes; alternative destination register                                                        |
| Stack Pointer         | `SP`       | Special             | Contains the current stack pointer, implicitly modified by instructions `CALL` and `RET`                                   |
| Program Counter       | `PC`       | Special             | Contains the address of the next instruction to execute. Modified with control flow mnemonics like `BR`, `CALL`, and `RET` |
| Instruction Specifier | `IS`       | Special             | Contains the current opcode. Not accessible by the user                                                                    |
| Operand Specifier     | `OS`       | Special             | Contains the opcode's argument if it is non-unary. Not accessible by the user                                              |

## Addressing Modes
| Addressing Mode         | `aaa`-field | `a`-field | Letters | Operand               | Commonly used to Access...                                         |
|-------------------------|-------------|-----------|---------|-----------------------|--------------------------------------------------------------------|
| Immediate               | `000`       | `0`       | i       | OS                    | Constants                                                          |
| Direct                  | `001`       |           | d       | Mem[OS]               | Global variables                                                   |
| Indirect                | `010`       |           | n       | Mem[Mem[OS]]          | Items pointed to with a global pointer                             |
| Stack-relative          | `011`       |           | s       | Mem[SP + OS]          | Variables allocated on the stack                                   |
| Stack-relative deferred | `100`       |           | sf      | Mem[Mem[SP + OS]]     | Items pointed to with stack-allocated pointers                     |
| Indexed                 | `101`       | `1`       | x       | Mem[OS + X]           | Items in global arrays                                             |
| Stack-Indexed           | `110`       |           | sx      | Mem[SP + OS + X]      | Fields in stack-allocated structs, items in stack-allocated arrays |
| Stack-deferred indexed  | `111`       |           | sfx     | Mem[Mem[SP + OS] + X] | Fields in struct pointed to by a stack-allocated pointer           |