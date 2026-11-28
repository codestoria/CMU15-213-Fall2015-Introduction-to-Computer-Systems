# Machine-Level Programming I: Basics

> In high-level languages (such as C), we are accustomed to expressing logic using variable names, data types, pointers, arrays, and arithmetic expressions. To the processor (CPU), however, a program is simply a sequence of byte-encoded instructions and data. Understanding machine-level programming is not about learning to hand-craft complex assembly code; rather, it is about seeing clearly **how high-level language constructs map to underlying hardware state**. Mastering this layer enables you to truly understand pointers, memory layout, compiler optimizations, debugging, and even the root causes of software vulnerabilities.

---

## 1. Why Study Machine-Level Programming? The Evolution and Context of x86

### 1.1 Why Should We Care About Machine-Level Code?

In modern software development, the vast majority of programs are translated from high-level languages by a compiler (such as `gcc`). Since the compiler generates low-level code for us, why bother learning machine-level programming?
- **Breaking Open the "Black Box" of Abstraction**: Pointer dereferencing (`*p`), array indexing (`a[i]`), and function calls and returns in C all correspond to specific register operations, address calculations, and memory reads/writes under the hood. Only by reading assembly can you diagnose segmentation faults, out-of-bounds memory accesses, or surprising optimization behaviors without feeling helpless.
- **Understanding the Compiler's Perspective**: A compiler translates high-level code into an equivalent — though not necessarily "literal" — sequence of low-level instructions. Understanding this mapping helps you write cleaner code that is easier for the compiler to optimize.

### 1.2 Evolutionary Design: History and Characteristics of x86

Most modern desktop, laptop, and server processors belong to the **x86 architecture** family. Many of its "quirks" and design details stem from decades of **backward compatibility and evolutionary design**:
1. **Origin of the Name**: Intel initially released the 8086 (in 1978), followed by models such as the 80286, 80386, and 80486. Because all of these model numbers ended in `86`, the industry came to refer to the architecture collectively as **x86**.
2. **The CISC Path and "English-Like" Historical Baggage**: x86 is a **Complex Instruction Set Computer (CISC)** architecture, featuring hundreds of instructions in a wide variety of formats (covering integer, floating-point, multimedia operations, etc.). Much like the English language — which accumulated irregular rules and exceptions over centuries of evolution — x86 was not designed from scratch for minimalist symmetry. Instead, it continuously layered new features while preserving compatibility with older ones. In practice, however, compilers for Linux programs typically use only a small subset of these instructions.
3. **The Performance Battle with RISC**: In the 1980s, **Reduced Instruction Set Computer (RISC)** architectures emerged, advocating streamlined, uniform instructions that were easy to pipeline in hardware. While RISC held theoretical advantages, Intel leveraged its semiconductor manufacturing prowess and economies of scale to match or surpass many competitors in raw speed. Its relative weakness lay primarily in **low-power scenarios** — a key reason why mobile devices widely adopted **ARM** (originally Acorn RISC Machine, built on RISC principles and an IP-licensing business model).

### 1.3 Key Milestones: From 16-Bit and 32-Bit to 64-Bit and the Multicore Era

Understanding a few pivotal turning points in x86 history clarifies why today's registers and instructions look the way they do:
- **8086 (1978)**: Intel's first 16-bit microprocessor, featuring a 1 MB address space. It served as the foundation for early IBM PCs and DOS.
- **80386 (1985, IA-32)**: The first 32-bit x86 processor (known as **IA-32**, short for Intel Architecture, 32-bit). It introduced **flat addressing**, eliminating the cumbersome segmentation constraints of earlier chips and enabling personal computers to smoothly run modern operating systems like Unix and Linux.
- **The 64-Bit Showdown: Itanium (IA-64) vs. x86-64 (AMD64)**:
  - Around 2001, Intel partnered with HP to launch a brand-new 64-bit architecture called **Itanium (IA-64)**, hoping to leapfrog existing designs through aggressive hardware features and heavy reliance on compiler optimizations. However, its market adoption and backward compatibility fell short of expectations.
  - In 2003, rival **AMD** took a more pragmatic, **evolutionary approach**: smoothly extending the existing 32-bit architecture to 64 bits. They introduced **x86-64** (also known as **AMD64**), which supported 64-bit programs while remaining natively compatible with legacy 32-bit code, sparing users from having to rewrite all their software.
  - In 2004, Intel followed suit with its own compatible implementation, **EM64T** (later unified under the name Intel 64). Today, mainstream desktops, laptops, and servers have fully transitioned to **x86-64**, and modern systems courses have retired legacy IA-32 to focus exclusively on **x86-64**.
- **The Power Wall and the Multicore Era (Post-2004)**: As transistor counts surged, single-core clock frequencies (GHz) hit a severe **power and thermal wall** after reaching several gigahertz (chip power consumption approached or exceeded 100 watts, making cooling extremely difficult). Starting around 2004, processor design shifted away from relentlessly pushing single-core clock speeds toward **multicore** architectures: integrating multiple processing cores onto a single chip alongside shared caches (such as L3 Cache / LLC), integrated memory controllers (IMCs), and various I/O interfaces.

---

## 2. Core Abstractions: ISA vs. Microarchitecture and Programmer-Visible State

### 2.1 Instruction Set Architecture (ISA) vs. Microarchitecture

Before diving into specific instructions, we must distinguish between two foundational concepts in computer architecture:

| Dimension | Instruction Set Architecture (ISA) | Microarchitecture |
| :--- | :--- | :--- |
| **Definition** | The abstract processor specification and interface that assembly/machine-code programmers need to understand | The specific hardware circuit-level implementation of an ISA |
| **Primary Focus** | Available registers, instruction formats and semantics, addressing modes, and visible state | Pipeline depth, out-of-order execution, cache sizes and hierarchy, clock frequency, and power consumption |
| **Visible To** | Compiler writers, assembly programmers, reverse engineers, and debuggers | Chip hardware design engineers |
| **Typical Examples** | x86-64, ARM, RISC-V | Intel Core i7 Broadwell, or the cache and clock design of a specific core |

**Why maintain this separation?**
If low-level hardware details were exposed directly to software, every new chip generation or cache adjustment could break existing programs or force rewrites. By establishing the **ISA** as a stable contract layer, compilers only need to target a fixed instruction set specification, while chipmakers remain free to innovate on the microarchitecture to boost performance or cut power consumption without breaking ISA compatibility.

### 2.2 Hardware State Visible to the Machine-Level Programmer

When viewing program execution from the machine level, the CPU and memory expose the following core state (note that mechanisms like automatic hardware cache hits/misses and page-table mappings from virtual to physical memory are **transparent / not directly addressable** at the ISA level; they operate behind the scenes to ensure correctness and accelerate access):

```text
+-----------------------------------+           +---------------------------+
|               CPU                 |           |          Memory           |
|                                   |           |  (Byte-addressable array) |
|  +-----+    +-----------------+   | Addresses |                           |
|  | RIP |    |    Registers    | --+---------->|  - Program Code (Code)    |
|  | (PC)|    |  (16 x 64-bit)  |   |           |  - User Data (Data)       |
|  +-----+    +-----------------+   |<----------+  - Call Stack (Stack)     |
|                     Data          |           |                           |
|             +-----------------+   |           +---------------------------+
|             | Condition Codes |   |
|             +-----------------+   |
+-----------------------------------+
```

1. **Program Counter (PC) — called `%rip` in x86-64**: Holds the memory address of the **next instruction to be executed**. As the CPU executes each instruction, it updates `%rip` (either advancing sequentially or jumping to a target address).
2. **Register File**: Contains 16 general-purpose 64-bit integer registers (in addition to dedicated registers for floating-point and vector operations), used to temporarily store frequently accessed program data or addresses. Unlike memory — which is accessed via numerical addresses — registers are accessed directly via **named identifiers** (such as `%rax` and `%rdi`) and offer ultra-fast read/write speeds.
3. **Condition Code Registers**: Record status information about the **most recent arithmetic or logical operation** (for example, whether the result was zero, negative, or caused a carry or signed overflow). They serve as the basis for implementing conditional branches (such as `if` statements and loops).
4. **Memory**: From a machine-level perspective, memory can be viewed logically as a massive **byte-addressable array** storing executable machine instructions, global/static/heap data, and the runtime **stack** that supports procedure calls.

---

## 3. C Code, Assembly Code, and Machine Code: The Compilation Pipeline and Disassemblers

### 3.1 Relationship Between Machine Code and Assembly Code

- **Machine Code (Object Code)**: The raw **sequence of binary bytes** actually fetched and executed by the processor. In x86-64, instruction lengths are variable, ranging from as short as 1 byte to as long as 15 bytes.
- **Assembly Code**: The **human-readable textual representation** of machine code. There is a nearly one-to-one mapping between assembly instructions and machine instructions. Early programmers wrote assembly by hand; today, it is almost exclusively generated automatically by compilers.

### 3.2 End-to-End Pipeline from C Source to Executable

A C program typically consists of multiple source files (such as `p1.c` and `p2.c`) and may call standard or third-party libraries. Turning them into an executable file `p` involves the following stages:

```text
C Source Code (p1.c, p2.c)
       │
       ▼  Compiler (gcc -Og -S)
Assembly Code (p1.s, p2.s)        ──▶ Textual instruction sequence (with directives & symbol info)
       │
       ▼  Assembler (gcc or as)
Relocatable Object Files (p1.o, p2.o) ──▶ Binary-encoded instructions; cross-file symbols unresolved
       │
       ▼  Linker (gcc or ld)      ◀── Static libraries (.a) / Dynamic library link info
Executable Program (p)            ──▶ Merges object files & library code, resolves addresses/symbols
                                      (some dynamic libraries are loaded at startup or runtime)
```

**Why do courses and labs commonly use `gcc -Og`?**
- Without optimization flags (default `-O0`), the compiler generates large amounts of redundant memory reads and writes, producing verbose, tedious code.
- With aggressive optimizations (such as `-O2` or `-O3`), modern compilers perform heavy code reordering, function inlining, and loop transformations, making the generated assembly diverge sharply from the original C logic and easy for beginners to get lost in.
- **`-Og`** (Optimize for debugging) is an optimization level provided by modern versions of GCC: it applies reasonable baseline optimizations while keeping the code structure clean and readable, making it ideal for studying the correspondence between C and assembly.
- Additionally, **the runtime environment and target architecture must match** (e.g., a Linux x86-64 server environment): different operating systems, architectures, or GCC versions/flags can produce noticeably different assembly details.

### 3.3 "Data Types" and "Operations" in the Eyes of Assembly

While C features a rich type system, the world at the assembly level is far simpler:
- **Data Values**: Assembly recognizes only **1-, 2-, 4-, or 8-byte integers**, and **4-, 8-, or 10-byte floating-point numbers**. In machine representation, **integers carry no inherent "signed" or "unsigned" type tag** (the distinction arises from which arithmetic or branch instruction is later used to interpret those bits). **Pointers (addresses) are essentially untyped integers** stored in registers or memory.
- **Aggregate Types**: **Arrays and structs do not exist as native types at the machine level.** Instead, the compiler allocates a contiguous block of bytes in memory and simulates element or field access through address arithmetic and offsets.
- **Instruction Granularity**: A single machine instruction typically performs one small, concrete task (such as moving data, performing an addition/multiplication/bitwise operation, or altering control flow). Complex logic is achieved by combining multiple instructions.

### 3.4 Reverse-Engineering Tools: `objdump` and `gdb`

Even without `.c` source files or `.s` assembly files, as long as you have a binary object file (`.o`) or an executable, you can use a **disassembler** to translate the binary byte stream back into readable assembly instructions:
- **`objdump -d <file>`**: Disassembles the code sections of an executable or object file, displaying each instruction's memory address, raw hexadecimal machine bytes, and corresponding assembly mnemonic.
- **`gdb <executable>`**: A powerful debugger supporting single-step execution and inspection of registers and memory. Inside `gdb`, you can run `disassemble <function_name>` to disassemble a specific function, or use `x/<N>bx <address_or_symbol>` to examine `N` bytes in hexadecimal starting from a given location (`b` stands for byte, `x` stands for hex format — for example, `x/16bx main`).

> **Important Reminder**: During compilation and assembly, high-level semantic metadata such as **variable names** from the source code are stripped away at the machine-instruction level (unless extra debugging symbols are retained for a debugger). From the perspective of machine code and disassembly, data exists solely inside specific registers or memory addresses.

---

## 4. x86-64 Integer Registers and the `movq` Data Movement Instruction

### 4.1 The 16 General-Purpose 64-Bit Integer Registers

x86-64 provides **16 general-purpose 64-bit integer registers** capable of holding either integers or pointers:
- **Named Registers (8 registers, inherited and extended from earlier architectures)**: `%rax`, `%rbx`, `%rcx`, `%rdx`, `%rsi`, `%rdi`, `%rsp`, and `%rbp`.
  - Historically, these names corresponded to specific roles (such as accumulator, counter, base, source/destination index, stack pointer, and frame pointer). Today on x86-64, most general-purpose registers can be used flexibly to hold program data, **with the crucial exception of `%rsp`, which serves specifically as the stack pointer** and must not be casually used as an arbitrary scratch register. Certain instructions and calling conventions also assign conventional roles to specific registers.
- **Numbered Registers (8 registers, added in x86-64)**: `%r8`, `%r9`, `%r10`, `%r11`, `%r12`, `%r13`, `%r14`, and `%r15`. Expanding the general-purpose register set from IA-32's 8 registers to 16 dramatically reduces register pressure and minimizes costly memory reads and writes.

**How do we access different bit widths of a register?**
To maintain compatibility with legacy 16-bit (8086) and 32-bit (IA-32) code, x86-64 allows instructions to access the lower-order portions of each register:
- Starting with **`%r`** (e.g., `%rax`, `%r8`): The full **64 bits** (8 bytes, known as a **Quad word**).
- Starting with **`%e`** (for the original 8 registers, e.g., `%eax`): The lower **32 bits** (4 bytes, known as a **Double word** or **Long word**).
- Ending with **`d`** (for `%r8`–`%r15`, e.g., `%r8d`): The lower **32 bits** (4 bytes).
- Lower **16-bit** (2 bytes, **Word**, e.g., `%ax` for original registers, or `%r8w`–`%r15w` for numbered registers) and lower **8-bit** (1 byte, **Byte**, e.g., `%al` for `%rax`, `%bl` for `%rbx`, or `%r8b`–`%r15b` for numbered registers) sub-registers also exist.

### 4.2 Data Movement Instruction: `movq`

In AT&T assembly syntax, instruction suffixes indicate operand width (`q` stands for **Quad word**, i.e., **8 bytes / 64 bits**). The basic syntax of `movq` is:

```asm
movq Source, Dest    # Copy 8 bytes of data from Source to Dest
```

**Three Types of Operands:**
1. **Immediate**: Constant values written directly into the instruction, prefixed with **`$`** in AT&T syntax (e.g., `$-533`, `$0x400`). They are encoded using 1, 2, or 4 bytes and sign-extended to the target width during execution.
2. **Register**: One of the 16 64-bit registers listed above (e.g., `%rax`, `%r13`).
3. **Memory**: A contiguous 8-byte block of memory read from or written to an address specified by a register expression (in its simplest form, `(%rax)` indicates the memory location whose address is stored in `%rax`).

**Valid `movq` Combinations and Key Restrictions:**
Pairing 3 source types (Immediate, Register, Memory) with 3 destination types yields $3 \times 3 = 9$ theoretical combinations. Eliminating cases where the destination is an Immediate (3 cases) and direct Memory-to-Memory transfers (1 case) leaves **5 legal combinations**:

| Source Operand (`Source`) | Destination Operand (`Dest`) | Semantics | Intuitive C Equivalent |
| :--- | :--- | :--- | :--- |
| Immediate (`Imm`) | Register (`Reg`) | Write a constant into a register | `temp = 0x4;` |
| Immediate (`Imm`) | Memory (`Mem`) | Write a constant into a memory location | `*p = -147;` |
| Register (`Reg`) | Register (`Reg`) | Copy a value from one register to another | `temp2 = temp1;` |
| Register (`Reg`) | Memory (`Mem`) | Store a register value to memory (memory write) | `*p = temp;` |
| Memory (`Mem`) | Register (`Reg`) | Load a value from memory into a register (memory read) | `temp = *p;` |

> **Key Restriction: A single `movq` instruction cannot copy directly from memory to memory (`Mem -> Mem` is illegal).**
> This restriction simplifies hardware design, bus routing, and memory port usage: allowing both operands to reference memory would require two separate memory accesses and internal temporary buffering within a single instruction. Consequently, when moving data from one memory location to another, the compiler splits the operation into **two instructions**: first using `movq` to load the value from source memory into a register, and then using a second `movq` to store it from that register into destination memory. (Likewise, a constant immediate can never serve as a destination.)

---

## 5. Memory Addressing Modes and a Deep Dive into `swap`

### 5.1 General Addressing Formula: `D(Rb, Ri, S)`

When an operand references memory, x86-64 supports a flexible address-computation mechanism whose most general form is:

$$D(R_b, R_i, S)$$

This computes the **Effective Address** as:

$$\text{Effective Address} = \text{Reg}[R_b] + S \cdot \text{Reg}[R_i] + D$$

The rules for each component are as follows:
- **$D$ (Displacement)**: A constant offset (positive, negative, or zero), encoded as 1, 2, or 4 bytes.
- **$R_b$ (Base register)**: Any of the 16 integer registers, typically holding the starting address of a memory region or array.
- **$R_i$ (Index register)**: Any integer register **except `%rsp`**, commonly used to hold an array index or element offset.
- **$S$ (Scale factor)**: Must be **`1`**, **`2`**, **`4`**, or **`8`**.

**Why is the scale factor $S$ restricted to 1, 2, 4, or 8?**
These values correspond directly to the byte sizes of standard primitive data types: 1 byte (`char`), 2 bytes (`short`), 4 bytes (`int` / `float`), and 8 bytes (`long` / `double` / pointers). When indexing into an array whose elements are $S$ bytes wide, multiplying the index by $S$ immediately yields the exact byte offset without requiring a separate multiplication instruction.

### 5.2 Common Shorthand Forms and Examples

When components are omitted, the assembler treats missing registers as 0, a missing displacement as 0, and a missing scale factor as 1, giving rise to several common shorthand forms:
- **`(R)`**: Equivalent to `0(R, , 1)`, giving an effective address of $\text{Reg}[R]$ (commonly used for C pointer dereferencing, `*p`).
- **`D(R)`**: Equivalent to `D(R, , 1)`, giving an effective address of $\text{Reg}[R] + D$ (base plus fixed offset, commonly used for accessing struct fields or stack frame slots).
- **`(Rb, Ri)`**: Equivalent to `0(Rb, Ri, 1)`, giving an effective address of $\text{Reg}[R_b] + \text{Reg}[R_i]$.
- **`(Rb, Ri, S)`**: Equivalent to `0(Rb, Ri, S)`, giving an effective address of $\text{Reg}[R_b] + S \times \text{Reg}[R_i]$.

Suppose at a given moment `%rdx = 0xf000` and `%rcx = 0x0100`. Then:
- `0x8(%rdx)` $\rightarrow$ `0xf000 + 0x8 = 0xf008`
- `(%rdx,%rcx)` $\rightarrow$ `0xf000 + 0x0100 = 0xf100`
- `(%rdx,%rcx,4)` $\rightarrow$ `0xf000 + 4 * 0x0100 = 0xf400`
- `0x80(,%rdx,2)` $\rightarrow$ `2 * 0xf000 + 0x80 = 0x1e080`

### 5.3 Complete Walkthrough: Implementing `swap` with `movq`

Consider the following C function that swaps the values pointed to by two `long` (8-byte) pointers:

```c
void swap(long *xp, long *yp) {
    long t0 = *xp;
    long t1 = *yp;
    *xp = t1;
    *yp = t0;
}
```

Under the x86-64 calling convention, the first two integer/pointer arguments are passed in **`%rdi`** (corresponding to `xp`) and **`%rsi`** (corresponding to `yp`). The compiler generates the following assembly:

```asm
swap:
    movq (%rdi), %rax    # t0 = *xp (read 8 bytes from memory at %rdi into %rax)
    movq (%rsi), %rdx    # t1 = *yp (read 8 bytes from memory at %rsi into %rdx)
    movq %rdx, (%rdi)    # *xp = t1 (write %rdx back to memory at %rdi)
    movq %rax, (%rsi)    # *yp = t0 (write %rax back to memory at %rsi)
    ret                  # Return from procedure
```

**Step-by-Step Execution Trace (Motivation & Cause-and-Effect):**
Suppose before the call, `%rdi = 0x120`, `%rsi = 0x100`, memory address `0x120` holds `123`, and memory address `0x100` holds `456`:
1. `movq (%rdi), %rax`: Reads `123` from address `0x120` and stores it in temporary register `%rax`.
2. `movq (%rsi), %rdx`: Reads `456` from address `0x100` and stores it in temporary register `%rdx`. **Why must both values be read before writing either back?** If we wrote `456` directly into `0x120` without first saving `123`, the original value would be overwritten and lost.
3. `movq %rdx, (%rdi)`: Writes `456` into address `0x120` (now `0x120` holds `456`, and `0x100` still holds `456`).
4. `movq %rax, (%rsi)`: Writes `123` into address `0x100` (now `0x120` holds `456`, and `0x100` holds `123` — swap complete).
5. `ret`: Returns control to the caller.

---

## 6. The `leaq` Instruction: Computing Addresses and "Clever Arithmetic"

### 6.1 What `leaq` Actually Does: Computes an Address Without Reading Memory

Many beginners confuse `leaq` (Load Effective Address, Quad word) with `movq` when they first see it, because its syntax looks deceptively similar:

```asm
leaq Src, Dst    # Src is a memory addressing expression; Dst must be a register
```

However, its **actual semantics** are: **compute the effective address specified by the `Src` expression and store that computed value directly into `Dst` — without ever accessing memory at that address**.
- **Mental Model Contrast**: `movq (%rdi), %rax` means *"go to the memory address in `%rdi` and fetch the data stored there."* By contrast, `leaq 7(%rdi), %rax` means *"calculate the number `%rdi + 7` and put that result into `%rax` — do not touch memory."*

### 6.2 Two Primary Use Cases

1. **Computing Addresses**: Corresponds to taking an address in C (such as computing a pointer or array element address `&x[i]`). If `%rdi` holds the base address `x`, `%rsi` holds index `i`, and elements are 8-byte `long`s, `leaq (%rdi,%rsi,8), %rax` computes `&x[i]` in a single instruction.
2. **Compiler-Generated Fast Arithmetic**: Because the address-generation hardware already supports computing `Base + Scale * Index + Displacement`, compilers frequently repurpose `leaq` — often paired with bit shifts — to compute linear expressions of the form $x + k \times y$ ($k \in \{1, 2, 4, 8\}$) or multiplication by small constants, avoiding slower integer multiplication instructions.

**Example: The `m12` Function (Computing $x \times 12$)**
```c
long m12(long x) {
    return x * 12;
}
```
With argument `x` passed in `%rdi`, the compiler can generate:
```asm
leaq (%rdi,%rdi,2), %rax    # %rax = x + 2*x = 3*x
salq $2, %rax               # %rax = (3*x) << 2 = (3*x) * 4 = 12*x
```
Here, the compiler uses `leaq` to compute $3x$ and then uses an arithmetic left shift (`salq $2`) to multiply by $4$, neatly producing $12x$.

---

## 7. Arithmetic and Logical Instructions & A Comprehensive Example

### 7.1 Two-Operand Instructions: Operand Order and "In-Place" Updates

Most two-operand arithmetic and logical instructions follow the format:

```asm
op Src, Dest
```

Beginners must keep two essential rules in mind:
1. **Operand Order**: The first operand is the source (`Src`), and the second operand is the destination (`Dest`).
2. **Destination Also Acts as a Source (`Dest = Dest op Src`)**: This mirrors C's compound assignment operators (such as `x += y`), though **the written order of operands is the reverse of everyday intuition**.

Common two-operand instructions include:
- **Arithmetic and Shifts**:
  - `addq Src, Dest`: $\text{Dest} \leftarrow \text{Dest} + \text{Src}$
  - `subq Src, Dest`: $\text{Dest} \leftarrow \text{Dest} - \text{Src}$ (note the order: `Src` is subtracted from `Dest`)
  - `imulq Src, Dest`: $\text{Dest} \leftarrow \text{Dest} \times \text{Src}$ (signed/unsigned integer multiplication)
  - `salq Src, Dest` (or `shlq`): Left shift ($\text{Dest} \leftarrow \text{Dest} \ll \text{Src}$; arithmetic and logical left shifts are identical and fill vacated low bits with 0); shifting left by $k$ bits is equivalent to multiplying by $2^k$.
  - `sarq Src, Dest`: Arithmetic right shift ($\text{Dest} \leftarrow \text{Dest} \gg \text{Src}$), replicating the sign bit into vacated high bits (preserves sign; commonly used to approximate division by $2^k$ for signed integers, though note that arithmetic right shift rounds toward $-\infty$ for negative numbers, whereas C's `/` operator truncates toward zero).
  - `shrq Src, Dest`: Logical right shift ($\text{Dest} \leftarrow \text{Dest} \gg \text{Src}$), filling vacated high bits with 0 (used for unsigned division by $2^k$).
- **Bitwise Logical Operations**:
  - `xorq Src, Dest`: Bitwise XOR ($\text{Dest} \leftarrow \text{Dest} \oplus \text{Src}$)
  - `andq Src, Dest`: Bitwise AND ($\text{Dest} \leftarrow \text{Dest} \text{ AND } \text{Src}$)
  - `orq Src, Dest`: Bitwise OR ($\text{Dest} \leftarrow \text{Dest} \mid \text{Src}$)

### 7.2 One-Operand Instructions

One-operand instructions operate on a single destination operand (a register or memory location), performing `Dest = op(Dest)`:
- `incq Dest`: Increment by 1 ($\text{Dest} \leftarrow \text{Dest} + 1$)
- `decq Dest`: Decrement by 1 ($\text{Dest} \leftarrow \text{Dest} - 1$)
- `negq Dest`: Arithmetic negation ($\text{Dest} \leftarrow -\text{Dest}$)
- `notq Dest`: Bitwise complement ($\text{Dest} \leftarrow \sim\text{Dest}$)

### 7.3 Comprehensive Case Study: Translating and Optimizing `arith`

Examine the following C function (assuming arguments `x`, `y`, and `z` arrive in `%rdi`, `%rsi`, and `%rdx`, respectively, and the return value is placed in `%rax`):

```c
long arith(long x, long y, long z) {
    long t1 = x + y;
    long t2 = z + t1;
    long t3 = x + 4;
    long t4 = y * 48;
    long t5 = t3 + t4;
    long rval = t2 * t5;
    return rval;
}
```

Compiled with `gcc -Og`, the generated assembly looks like this:

```asm
arith:
    leaq (%rdi,%rsi), %rax      # t1 = x + y
    addq %rdx, %rax             # t2 = z + t1  (%rax now holds t2)
    leaq (%rsi,%rsi,2), %rdx    # %rdx = y + 2*y = 3*y
    salq $4, %rdx               # t4 = (3*y) << 4 = 48*y (since 3 * 16 = 48)
    leaq 4(%rdi,%rdx), %rcx     # t5 = x + t4 + 4 = (x + 4) + t4 = t3 + t4
    imulq %rcx, %rax            # rval = t2 * t5, result stored in %rax
    ret
```

**Why did the compiler generate this sequence?**
- Although the original C code specifies two multiplications (`y * 48` and `t2 * t5`), the compiler decomposes `y * 48` into `3 * y` (using `leaq`) followed by a 4-bit left shift (`salq $4`), requiring only a single `imulq` instruction for the entire function.
- Registers are also reused across different phases of execution (for example, `%rdx` initially holds argument `z`, then gets repurposed to hold `3*y` and `t4` once `t2` has been computed; `%rax` sequentially holds `t1`, `t2`, and finally the return value `rval`).
- The key to reading this kind of assembly is: **do not fixate on static variable names; instead, follow the data flow and track which intermediate value each register holds at each step**.

---

## 8. Summary

### 8.1 Core Takeaways

- **Architecture & Abstraction**: x86-64 is a 64-bit CISC architecture shaped by decades of evolutionary design and backward compatibility. The ISA decouples software from microarchitectural details, defining programmer-visible state including `%rip`, registers, condition codes, and byte-addressable memory.
- **Compilation & Inspection**: C source code passes through the compiler, assembler, and linker to become executable machine code. `gcc -Og -S` produces readable assembly for study, while `objdump -d` and `gdb` let you disassemble binaries and inspect raw bytes.
- **Data Movement & Addressing**: `movq` transfers 8-byte values among registers, immediates, and memory, but forbids direct memory-to-memory moves. General memory addressing `D(Rb, Ri, S)` computes $\text{Reg}[R_b] + S \times \text{Reg}[R_i] + D$.
- **Address Arithmetic & Computation**: `leaq` calculates effective addresses without dereferencing memory, serving both pointer arithmetic and fast linear math. Arithmetic and logical instructions follow the `op Src, Dest` (`Dest = Dest op Src`) convention, and compilers routinely combine `leaq`, shifts, and arithmetic operations to generate efficient code.

### 8.2 Common Pitfalls for Beginners

1. **Direct Memory-to-Memory `movq`**: `movq (%rdi), (%rsi)` is **illegal**. You must first load the value into a register and then store it to destination memory.
2. **Operand Order and In-Place Updates**: `subq %rax, %rdx` computes `%rdx = %rdx - %rax`, not `%rax - %rdx`. Most two-operand instructions overwrite their destination operand.
3. **Mistaking `leaq` for a Memory Access**: `leaq 8(%rdi), %rax` simply computes `%rdi + 8` and places that value into `%rax` — it **does not** read memory at address `%rdi + 8`.
4. **Addressing Scale and Index Restrictions**: The scale factor $S$ can only be `1`, `2`, `4`, or `8`, and the index register $R_i$ cannot be `%rsp`.
5. **Missing Variable Names & Compiler Transformations**: C variable names do not appear in disassembled binaries, and compilers frequently reorder operations or replace multiplications with shifts and additions. As long as the mathematical and memory semantics match, the translation is valid.
