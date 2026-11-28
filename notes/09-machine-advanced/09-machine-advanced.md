# Machine-Level Programming V: Advanced

> In earlier stages of machine-level programming, we abstracted memory as "a sequence of contiguous bytes" and mastered basic assembly, procedure calls, and stack frame mechanics. This section connects a complete causal chain: **memory layout → security vulnerabilities and attacks caused by out-of-bounds writes → system and compiler defenses → attacker bypass techniques (ROP) → low-level perspectives on unions and endianness**. Understanding these topics will not only help you interpret the low-level behavior of `gdb` and `objdump`, but also serve as a critical foundation for completing labs like `AttackLab` and writing safe, portable C code.

---

## 1. x86-64 Linux Process Memory Layout

### 1.1 Why Understand Memory Layout?

When writing and debugging C programs, treating memory merely as an undifferentiated array of bytes makes it hard to answer questions such as "Why do local variables live on the stack?", "Why does an out-of-bounds write sometimes cause a `Segmentation fault` while other times it does not crash immediately?", or "Why do addresses change from run to run?" Understanding how a program's virtual address space is partitioned is the first step in analyzing memory bugs and security vulnerabilities.

### 1.2 Address Space Scale: Why 47 Bits and 256 TB?

- **Nominal 64-bit vs. Effective Address Bits**:
  The x86-64 architecture nominally supports 64-bit virtual addresses (theoretically $2^{64} = 16 \times 10^{18}\text{ B}$, or $16\text{ EB}$). However, in typical current x86-64 Linux hardware and implementations, user-space virtual addresses actually use only **47** effective address bits (some architectures or kernel configurations extend this to 48 or 57 bits; lecture examples primarily use 47 bits).
- **Addressable Limit Calculation**:
  $$2^{47} = 2^7 \times 2^{40} \approx 128 \times 10^{12}\text{ B} = 128\text{ TB}$$
  Under canonical 48-bit addressing with sign extension from bit 47, user-space addresses in the lower half typically top out at `0x00007FFFFFFFFFFF`, spanning $128\text{ TB}$ ($2^{47}$ bytes; a full 48-bit address space corresponds to $256\text{ TB}$, or $2^{48}$ bytes). Actual physical memory (DRAM) is usually much smaller than this virtual address limit, so most of the virtual address space remains "unmapped (no man's land)."

### 1.3 Five Core Memory Regions

A typical x86-64 Linux process virtual address space (viewed from high addresses to low addresses) includes the following primary regions:

1. **Stack**
   - **Location and Growth Direction**: Located in the high-address region (around `0x00007F...`) and **grows toward lower addresses** (when executing `push` or allocating a stack frame, the stack pointer `%rsp` decreases).
   - **Contents**: Return addresses for function calls, saved registers, local variables, function arguments (when they cannot be passed in registers), and so on.
   - **Size Limits**: In Linux, the runtime stack typically has a size cap (a common default limit is $8\text{ MB}$, or `8192 KB`; you can check or adjust it with `ulimit -s`). If recursion is too deep or a local array is too large and exceeds this limit, a **Segmentation fault** is triggered.
2. **Heap**
   - **Location and Growth Direction**: Positioned above the data segment and below the stack, typically **growing toward higher addresses** (expanding upward as memory is dynamically allocated).
   - **Contents**: Memory dynamically allocated at runtime via `malloc()`, `calloc()`, `realloc()`, or C++ `new`.
3. **Data Segment (Data / Read-only Data)**
   - **Contents**: Statically allocated data, such as initialized or uninitialized global variables, static local variables (`static`), read-only constants, and string literals. Its lifetime spans the entire execution of the program.
4. **Text Segment (Code)**
   - **Contents**: Compiled **executable machine instructions**, typically marked **Read-only** and **Executable** to prevent the program from accidentally modifying its own instructions.
5. **Shared Libraries**
   - **Contents**: Code and data from libraries such as `libc` (containing standard library functions like `printf` and `malloc`) mapped into the address space at startup or during dynamic linking. In 64-bit dynamically linked environments, shared library mappings often appear in higher address ranges (around `0x00007f...`).

> **Key Observations and Debugging Characteristics (Based on Lecture Memory Allocation Examples)**:
> - Local variable addresses typically exhibit high-address patterns such as `0x00007ffe...`.
> - Global variables, static variables, and the text segment (such as `main` and `useless`) usually reside in lower address regions (such as `0x00400xxx` or `0x0060xxxx`, depending on whether PIE is enabled).
> - When `malloc` allocates blocks of different sizes, the allocator may use different strategies (for instance, larger blocks may be mapped via `mmap` into higher address regions, while smaller blocks are managed in the regular heap area), so addresses are not necessarily strictly increasing or contiguous.
> - **Accessing Unmapped Regions (the Middle "No Man's Land")**: Whenever an address falls into a virtual address hole that currently has no mapping, read or write operations trigger a hardware/kernel exception, manifesting as a `Segmentation fault`.

---

## 2. Buffer Overflow Vulnerabilities: From Out-of-Bounds Access to Corrupted Control Flow

### 2.1 Root Causes of the Vulnerability

Buffer overflows remain common in C/C++ programs for two core reasons:

1. **Lack of Array Bounds Checking in C**: Neither the compiler nor the hardware automatically checks whether an index `i` is out of bounds on every array access (such as `a[i]` or `buf[k]`).
2. **Unbounded Input/Copy Functions in Standard Libraries**: Certain functions know "where to write" or "until what delimiter/terminator to read," but do not know how large the destination buffer actually is.

Typical high-risk functions include:

- `gets(char *dest)`: Reads characters continuously from standard input until encountering a newline `'\n'` or `EOF`, with **no length limit parameter at all** (`gets` was officially removed in the C11 standard).
- `strcpy(char *dest, const char *src)` / `strcat(char *dest, const char *src)`: Copies or concatenates based on the source string's null terminator `'\0'` without checking the remaining capacity of `dest`.
- `scanf("%s", buf)` / `fscanf` / `sscanf`: Using `%s` without a maximum field width keeps writing until whitespace is encountered, easily exceeding `buf`'s capacity.

### 2.2 How Out-of-Bounds Access Corrupts Adjacent Data

Consider a straightforward example of an out-of-bounds array write inside a struct (corresponding to slides 7–8 of the lecture):

```c
typedef struct {
    int a[2];
    double d;
} struct_t;

double fun(int i) {
    volatile struct_t s;
    s.d = 3.14;
    s.a[i] = 1073741824;  /* 0x40000000 in hex; out-of-bounds i modifies adjacent memory */
    return s.d;
}
```

- When `i` is `0` or `1`, the write lands inside `s.a[0]` or `s.a[1]`, which is a valid access, and `s.d` remains `3.14`.
- When `i` goes out of bounds and writes into the bytes of `s.d` adjacent to `s.a`, the underlying IEEE 754 floating-point bits of `s.d` are overwritten, causing `fun` to return a corrupted `double` value whose exact result depends on endianness, struct layout, and which bits of `s.d` are clobbered (note that out-of-bounds array indexing is undefined behavior in C, so results can vary across compilers and optimization levels).
- As `i` increases further, crossing past the struct boundary and overwriting control state higher on the stack (such as saved registers or the return address) or invalid addresses, it can trigger a `Segmentation fault`.

### 2.3 The `echo()` Overflow Experiment from a Stack Frame Perspective

Now examine the classic echo function without stack protection from the lecture (corresponding to slides 11–18):

```c
void echo() {
    char buf[4];  /* Declared as only a 4-byte buffer */
    gets(buf);
    puts(buf);
}
```

In x86-64 assembly, the compiler typically allocates more stack space for `echo` than 4 bytes due to alignment and frame layout (for example, allocating a stack frame where `buf` sits with unused/padding bytes below the **8-byte return address** pushed when `echo` is called):

- **Case A: Input Fits Within the Stack Frame Below the Return Address**
  The input characters and terminating `'\0'` fill `buf` and any padding bytes below the saved return address without reaching it. When `echo` executes `ret`, it pops the intact return address and returns cleanly to the caller (such as `call_echo`).
- **Case B: Overflow Reaches the Return Address and Produces an Invalid Address**
  Once input extends past `buf` and its frame padding into the saved return address, altering its bytes can point execution to an unmapped or invalid address. When `echo` executes `ret` and jumps there, the CPU raises a **Segmentation fault**.
- **Case C: Overflow Overwrites the Return Address with a "Coincidentally Valid but Unrelated" Code Address**
  For instance, if the trailing `'\0'` overwrites only the low byte of a little-endian return address with `0x00` and lands on another valid instruction address (such as near `0x400600`), execution may jump to unrelated code that does not immediately crash — **the program appears to run normally, even though control flow was hijacked**. This highlights how memory errors can be subtle and unpredictable.

---

## 3. Code Injection Attacks and Historical Lessons

### 3.1 Attack Mechanism: Turning "Data" into "Instructions"

Because a buffer on the stack can hold arbitrary bytes and a function return pops a return address from the stack and jumps to it, an attacker can craft malicious input to carry out a **Code Injection Attack**:

1. **Construct the Payload**: Include a sequence of machine instruction bytes (**exploit code**, i.e., shellcode) in the input string, followed by padding bytes (**pad**) to precisely match the distance from the buffer's starting address `B` to the return address slot.
2. **Overwrite the Return Address**: Overwrite the originally saved return address `A` on the stack with the buffer's starting address `B`.
3. **Hijack Execution Flow**: When the callee function (such as `Q`) executes the `ret` instruction, it pops address `B` from the top of the stack into the program counter (`%rip`), and the CPU jumps to stack buffer `B` to execute the attacker's injected machine code.

### 3.2 Historical Cases and Key Terminology

- **1988 Morris Worm**: Exploited a buffer overflow vulnerability in the early Unix `fingerd` daemon when reading client arguments via `gets()`, infecting roughly 10% of hosts on the internet at the time in a short span. The incident spurred the creation of Computer Emergency Response Teams (CERT) and drove home the importance of input bounds checking.
- **1999 Instant Messaging (IM) Client Battles**: Conflicts around client compatibility and protocol countermeasures also involved exploiting buffer overflow vulnerabilities to read memory byte patterns.
- **Distinction Between a Worm and a Virus**:
  - **Worm**: Can **run independently** and actively replicate and spread to other hosts over networks or similar mechanisms.
  - **Virus**: Typically needs to **attach/infect a host program**, activating when the host program runs, and generally cannot propagate as an independent process on its own.

---

## 4. Buffer Overflow Defenses: How Defenses Are Built

To defend against buffer overflows and code injection, modern software engineering, operating systems, and compilers establish three primary lines of defense:

### 4.1 Source-Code Level: Restricting Length at the Source (Preferred)

When writing code, use safe interfaces that explicitly bound maximum read/write lengths and treat external input as untrusted:
- Replace `gets(buf)` with `fgets(buf, sizeof(buf), stdin)` (note: `fgets` reads at most `size - 1` characters and automatically appends `'\0'`, so the length argument must match the actual buffer size).
- Replace `strcpy` with `strncpy` (when using it, pay careful attention to explicit `'\0'` termination and truncation semantics in the destination buffer).
- Avoid unbounded `scanf("%s", buf)`; if using `scanf`, specify a maximum field width (such as `%15s`, leaving room for `'\0'` in `char buf[16]`), or prefer `fgets`.

### 4.2 System-Level Protections

1. **Stack Randomization and ASLR (Address Space Layout Randomization)**
   - **Motivation**: Code injection attacks generally need to know the exact address `B` of the injected instructions on the stack.
   - **Mechanism**: At program startup, a randomly sized offset space is allocated on the stack (typical random offsets can reach several megabytes). More broadly, **ASLR** also randomizes the base addresses of the stack, heap, shared libraries, and executable. Because addresses vary across runs, attackers have a much harder time reliably predicting target addresses.
2. **Non-Executable Memory / Non-Executable Stack (NX / XD)**
   - **Motivation**: Under normal execution, local variables and buffers are "data" and should not be executed as machine instructions.
   - **Mechanism**: Early x86 architectures lacked a separate execute-disable permission bit, meaning readable memory was often executable; x86-64 introduced explicit execute-permission controls (such as the NX bit). Once the stack is marked **non-executable**, even if an attacker writes machine code into a stack buffer and jumps to it, the CPU refuses to execute it and triggers an exception that terminates the process.

### 4.3 Compiler Level: Stack Canary

- **Historical Metaphor**: Derived from miners carrying canaries underground to detect toxic gases — if the canary showed distress, the miners evacuated immediately.
- **Mechanism**: With GCC stack protection enabled via `-fstack-protector` (enabled by default in modern GCC), the compiler places a randomly generated guard value (**Canary**, commonly 8 bytes on x86-64, often loaded from thread-local storage such as `%fs:0x28`) between local buffers and the saved return address in the stack frame.
- **Detection Flow**:
  1. At function entry, the canary value is written into a guard slot in the stack frame positioned between local buffers and the saved return address (at a frame-dependent offset chosen by the compiler).
  2. Before the function returns, the canary on the stack is read back and compared against the original value.
  3. If a low-to-high stack overflow overwrites the canary, the comparison fails, and the program immediately calls `__stack_chk_fail`, prints `*** stack smashing detected ***`, and aborts the process — stopping control-flow hijacking before the `ret` jump occurs.

---

## 5. Return-Oriented Programming (ROP): When the Stack Is Non-Executable and Addresses Are Randomized

### 5.1 The Attacker's Countermove

When a system enables a **non-executable stack** along with **ASLR / stack randomization**, the traditional approach of "writing new machine code onto the stack and jumping directly to it" becomes very difficult. Attackers therefore pivot to reusing **existing code with execute permissions already present in the process's address space** (such as the program's own `.text` segment or loaded shared libraries).

### 5.2 What Are Gadgets and `ret` (`0xc3`)?

- **Gadget**: A short sequence of instructions in existing executable memory of a program, typically ending with a return instruction `ret` / `retq` (whose single-byte machine code on x86/x86-64 is `0xc3`).
- **Unaligned / Repurposed Bytes**: x86-64 is a variable-length instruction set. When code addresses are known (such as non-ASLR binaries or after a memory/address leak), attackers are not restricted to normal instruction boundaries; they can sometimes jump to an **intermediate byte offset** inside an existing instruction stream, provided `0xc3` (`ret`) is reached shortly after, forming a useful micro-operation (such as moving a value between registers, performing arithmetic, or accessing memory).

### 5.3 How ROP Chains Execution Together

In **ROP (Return-Oriented Programming)**, instead of injecting new executable instructions into the stack, an attacker arranges a chain of **Gadget addresses** on the stack:

1. Overwrite the return address via a buffer overflow so it points to the start of **Gadget 1**, while placing subsequent arguments and the addresses of **Gadget 2, Gadget 3 … Gadget n** in order on the stack.
2. When the current function executes `ret`, it pops **Gadget 1**'s address and jumps there to execute.
3. After **Gadget 1** completes its small task, it executes its trailing `ret`; this `ret` pops the next address from the current stack pointer `%rsp` (the address of **Gadget 2**) and jumps to it.
4. By chaining multiple gadgets together "using `ret` as links," complex operations can be carried out without executing injected code on the stack.

> **Relationship to Defenses**:
> - ROP can bypass a **non-executable stack** and can leverage fixed-address code snippets when code base addresses are not randomized.
> - However, a **Stack Canary** can still detect stack corruption that overwrites the canary prior to the return address (assuming the overflow path passes through the canary's location and does not bypass it). In teaching labs like `AttackLab`, protection settings are typically adjusted across phases so students can safely practice both code injection and ROP.

---

## 6. Unions: Sharing Memory and Bypassing the Type System

### 6.1 Memory Allocation Differences Between `union` and `struct`

On the surface, `union` syntax resembles `struct`, but their memory layouts are fundamentally different:

- **Struct (`struct`)**: Members generally have **separate storage regions**, laid out in declaration order, with alignment padding bytes inserted between members or at the end to satisfy each member's alignment requirements.
- **Union (`union`)**: **All members share the same starting memory address**, and the compiler allocates space based on the **size of the largest member** (while accounting for overall alignment requirements). At any given moment, that memory should generally be treated as holding only one active member.

Consider `union U1` and `struct S1` from slide 39 of the lecture:

```c
union U1 {
    char c;    /* 1 byte */
    int i[2];  /* 8 bytes (two 4-byte ints) */
    double v;  /* 8 bytes */
} *up;

struct S1 {
    char c;    /* Offset +0, 1 byte, followed by 3 padding bytes to align to 4 bytes */
    int i[2];  /* Offset +4 to +11, 8 bytes */
    double v;  /* double requires 8-byte alignment on x86-64: +12 to +15 padded 4 bytes, +16 to +23 holds v */
} *sp;
```

- `union U1` typically has a size of `8` bytes (`c`, `i[0]`/`i[1]`, and `v` overlap starting at the same base address `up + 0`).
- `struct S1` under typical x86-64 alignment rules usually has a total size of `24` bytes due to padding bytes.

### 6.2 Typical Use Case: Bypassing the Type System to Inspect Underlying Bit Patterns

C's type system normally restricts how we interpret the same bits as different types, whereas a `union` offers a way to directly inspect or reuse underlying bit representations (for example, in bit-level floating-point exercises like `DataLab`):

```c
typedef union {
    float f;
    unsigned u;
} bit_float_t;

float bit2float(unsigned u) {
    bit_float_t arg;
    arg.u = u;     /* Write raw bits of a 32-bit unsigned integer into shared storage */
    return arg.f;  /* Interpret those exact same bits as an IEEE 754 float, without numeric conversion */
}

unsigned float2bit(float f) {
    bit_float_t arg;
    arg.f = f;     /* Write raw 32-bit representation of float into shared storage */
    return arg.u;  /* Interpret those exact same bits as an unsigned integer */
}
```

**Important Distinction**:
- `bit2float(u)` preserves the raw bit pattern (for example, treating the bits corresponding to `0x40490fdb` directly as a `float`);
- `(float)u` is a **type cast**, which converts the numeric integer value `u` into its nearest floating-point value (changing the bit pattern).

> **Portability Note**: Writing to one member of a `union` and reading from another to inspect low-level byte/bit representations is a low-level technique close to machine representation. If cross-type reads/writes involve strict aliasing rules or endianness differences, be clear about what you are doing so you do not write code that relies on undefined behavior or a specific hardware byte order.

---

## 7. Endianness and Union Observation Experiments

### 7.1 What Are Big-Endian and Little-Endian?

When a multi-byte data type (such as a 2-byte `short`, 4-byte `int`, or 8-byte `long`) occupies consecutive memory addresses, **endianness** determines whether the **most significant byte (MSB)** or the **least significant byte (LSB)** is stored at the lowest address:

- **Big-Endian**: The **most significant byte (MSB) is stored at the lowest memory address** (matching human left-to-right writing order from most to least significant; used by architectures such as some SPARC implementations and network byte order).
- **Little-Endian**: The **least significant byte (LSB) is stored at the lowest memory address** (used by x86 / x86-64 architectures, as well as common ARM Android/iOS configurations).
- **Bi-Endian**: Hardware or modes that can be configured between big-endian and little-endian (such as certain ARM processors).

### 7.2 Observing Endianness Differences with a Union

Look at the example from slides 42–46 of the lecture:

```c
union {
    unsigned char c[8];
    unsigned short s[4];
    unsigned int i[2];
    unsigned long l[1];
} dw;
```

Suppose we assign `dw.c[j] = 0xf0 + j` in order (so in increasing address order the bytes are `0xf0, 0xf1, 0xf2, 0xf3, 0xf4, 0xf5, 0xf6, 0xf7`):

- On a **little-endian machine (such as x86-64)**, the lower-addressed byte is the least significant byte:
  - `dw.s[0]` is formed from low address `0xf0` (LSB) and high address `0xf1` (MSB), giving the value `0xf1f0`.
  - `dw.i[0]` is formed from `0xf0, 0xf1, 0xf2, 0xf3`, giving the value `0xf3f2f1f0`.
  - The 64-bit `dw.l[0]` has the value `0xf7f6f5f4f3f2f1f0`.
- On a **big-endian machine (such as traditional SPARC/Sun architectures)**, the lower-addressed byte is the most significant byte:
  - `dw.s[0]` has the value `0xf0f1`.
  - `dw.i[0]` has the value `0xf0f1f2f3`.

**Practical Significance**: When machines with different endianness exchange multi-byte integers over a network or via binary files without byte-order conversion (such as `htonl` / `ntohl`), the receiving side reads the byte order backward, causing serious data-parsing errors.

---

## 8. Summary

| Composite Type | Memory Organization | Addressing & Access Characteristics | Potential Risks & Precautions |
| :--- | :--- | :--- | :--- |
| **Array** | Contiguous block of elements of the same type, aligned per element alignment rules | Expressions often decay to a pointer to the first element; scaled address arithmetic via index | **No bounds checking**; out-of-bounds reads/writes can corrupt adjacent memory or control flow |
| **Struct (`struct`)** | Fields organized in declaration order with separate storage regions; alignment padding inserted when needed | Accesses different field types by member name and fixed offset | Padding bytes exist; field ordering affects total size and memory efficiency |
| **Union (`union`)** | All members share the same starting memory; allocated according to largest member size and alignment | Same memory region can be viewed through different member types | Only one member should generally be treated as active at a time; watch endianness and portability when manipulating raw bits |

---

## Self-Check List

After completing this section, try answering the following questions to check your mastery:
1. Why does the stack grow toward lower addresses in an x86-64 Linux process while the heap typically grows toward higher addresses? What happens if a program accesses an unmapped address in the empty space between them?
2. Why is `gets(buf)` dangerous while `fgets(buf, sizeof(buf), stdin)` is safer? What happens if you pass the wrong size as the second argument?
3. How does a Stack Canary detect a buffer overflow? What does the program do if it detects that the canary was modified before the function returns?
4. Why can an attacker still mount a ROP attack when the stack is non-executable? Why do gadgets typically end with `ret` (`0xc3`)?
5. What is the fundamental difference between a `union` and a type cast (such as `(float)u`)? Why must you pay attention to endianness when transferring binary data across platforms?
