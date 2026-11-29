# Machine-Level Programming IV: Data

In our previous lessons, all the assembly programs we encountered operated on integers, long integers, and pointers — which in computer science are called **scalar data**. In real-world programming, however, we often need to pack and organize multiple data elements together to form **aggregate data**.

In the C programming language, aggregate data mainly takes two forms:

- **Arrays**: Store multiple data elements of the **same type** contiguously.
- **Structures (`struct`)**: Combine multiple data elements of **different types** into a single unit, accessed by field names.

From a machine-level (assembly and hardware) perspective, **the high-level concepts of "array" or "structure" do not exist at all**. All the CPU ever sees is a continuous stream of bytes in memory. The core task of a C compiler is to precisely calculate the memory offset of each element or field at compile time based on high-level type declarations, and generate the corresponding address calculation and memory-access instructions.

---

## 1. Arrays

### 1.1 Allocation and Memory Access Principles for One-Dimensional Arrays

#### Memory Allocation Rules

For an array declaration `T A[L];` (with element type `T` and length `L`), the compiler allocates a **contiguous** region in memory with a total size of:

$$\text{Total Bytes} = L \times \text{sizeof}(T)$$

Assuming the starting address of the array is $x$, the memory layouts for different base types are as follows:

- `char string[12];`: Each `char` takes 1 byte, totaling 12 bytes, with element addresses at $x, x+1, \dots, x+11$.
- `int val[5];`: Each `int` takes 4 bytes, totaling 20 bytes, with element addresses at $x, x+4, x+8, x+12, x+16$.
- `double a[3];`: Each `double` takes 8 bytes, totaling 24 bytes, with element addresses at $x, x+8, x+16$.
- `char *p[3];`: Under the x86-64 architecture, any pointer takes 8 bytes, totaling 24 bytes, with element addresses at $x, x+8, x+16$.

#### Pointer Arithmetic and Automatic Scaling

One of C's most distinctive design features is the close relationship between arrays and pointers. When an array identifier `A` appears in an expression, it typically decays implicitly into a pointer to the first element of the array (`&A[0]`), with type `T *` and value equal to the starting address $x$.

When you perform arithmetic on a pointer (such as `val + i`), **the C compiler automatically scales the offset by the size of the base type `T`**, without requiring the programmer to manually multiply by the byte count. Therefore:

$$\text{val}[i] \iff *(\text{val} + i) \iff \text{Memory Address } (x + i \times \text{sizeof}(T))$$

Using `int val[5] = {1, 5, 2, 1, 3};` (starting address $x$) as an example:

| C Expression | Expression Type | Value / Meaning | Notes |
| --- | --- | --- | --- |
| `val[4]` | `int` | `3` | Accesses the element at index 4 (i.e., the 5th element) |
| `val` | `int *` | $x$ | Decays to a pointer to the first element |
| `val + 1` | `int *` | $x + 4$ | Adding 1 to the pointer increases the actual address by $1 \times 4 = 4$ bytes |
| `&val[2]` | `int *` | $x + 8$ | Address of the element at index 2 |
| `*(val + 1)` | `int` | `5` | Equivalent to `val[1]` |
| `val + i` | `int *` | $x + 4i$ | Pointer offset by $i$ elements |
| `val[5]` | `int` | **Undefined (Out of Bounds)** | C **does not perform array bounds checking** and will directly read memory at $x+20$ |

> **Why doesn't C perform array bounds checking?**
> C was originally designed to write the Unix operating system, pursuing maximum execution efficiency and direct control over hardware. Runtime bounds checking introduces extra comparison and branch overhead. Therefore, accessing out of bounds (such as `val[5]` or a negative index `val[-1]`) at best reads garbage data, and at worst corrupts adjacent variables or triggers a segmentation fault.

#### Assembly Example: x86-64 Scaled Indexed Addressing Mode

Because array accesses are extremely frequent in programs, the x86-64 architecture specifically provides a **scaled indexed addressing mode**: `Imm(Eb, Ei, s)`, calculated using the formula:

$$\text{Effective Address} = \text{Imm} + R[E_b] + R[E_i] \times s \quad (s \in \{1, 2, 4, 8\})$$

Let's look at the correspondence between concrete C code and assembly code:

```c
#define ZLEN 5
typedef int zip_dig[ZLEN];

zip_dig cmu = {1, 5, 2, 1, 3};

int get_digit(zip_dig z, int digit) {
    return z[digit];
}
```

The corresponding x86-64 assembly code requires only a single core instruction:

```assembly
# Calling convention: %rdi = z (array base address), %rsi = digit (index)
movl (%rdi,%rsi,4), %eax    # Compute address %rdi + 4 * %rsi, read 4-byte int into %eax
```

When traversing an array in a loop, the compiler can likewise leverage this feature to generate very compact code:

```c
void zincr(zip_dig z) {
    size_t i;
    for (i = 0; i < ZLEN; i++)
        z[i]++;
}
```

```assembly
# %rdi = z
    movl    $0, %eax            # i = 0 (zero-extended into %rax as the 64-bit loop variable)
    jmp     .L3                 # Jump to loop condition test (guarded-do pattern)
.L4:                            # loop:
    addl    $1, (%rdi,%rax,4)   # Increment z[i] directly in memory (address z + 4*i)
    addq    $1, %rax            # i++
.L3:                            # middle:
    cmpq    $4, %rax            # Compare i with 4
    jbe     .L4                 # If i <= 4 (unsigned comparison), continue loop
    rep; ret
```

---

### 1.2 Multi-Dimensional Nested Arrays

#### Row-Major Ordering

When we declare a two-dimensional array `T A[R][C];` (`R` rows, `C` columns, each element of type `T` taking $K$ bytes), we can essentially view it as: **a one-dimensional array of `R` elements, where each element is itself a one-dimensional array of length `C`** (i.e., `typedef T row_t[C]; row_t A[R];`).

Because memory is addressed as a one-dimensional linear space, C uses **row-major ordering** to lay out two-dimensional arrays: it stores all elements of row `0` completely first, followed immediately by all elements of row `1`, and so on. The entire array still occupies a contiguous block of $R \times C \times K$ bytes.

```text
Low Memory Addresses -----------------------------------------------------> High Memory Addresses
[ A[0][0] ... A[0][C-1] ] [ A[1][0] ... A[1][C-1] ] ... [ A[R-1][0] ... A[R-1][C-1] ]
|<-------- Row 0 -------->| |<-------- Row 1 -------->|     |<------- Row R-1 ------->|
```

#### Address Calculation Formulas

- **Starting address of row $i$ (`A[i]`)**: Skip the first $i$ rows, where each row has $C$ elements and each element takes $K$ bytes:

$$\text{Addr}(A[i]) = A + i \times (C \times K)$$

- **Address of the element in row $i$, column $j$ (`A[i][j]`)**: Starting from the beginning of row $i$, move forward by $j$ elements:

$$\text{Addr}(A[i][j]) = A + i \times (C \times K) + j \times K = A + (i \times C + j) \times K$$

#### Assembly Example: Compile-Time Constant Optimization vs. Variable-Length Arrays (VLA)

**Case 1: Dimensions known at compile time (fixed size)**
Suppose we declare `int pgh[4][5];` ($R=4, C=5, K=4$). The address of `pgh[index][dig]` is $\text{pgh} + 4 \times (5 \times \text{index} + \text{dig})$. Because the multiplier `5` is a constant, the compiler uses faster `leaq` addition and shifting instead of expensive multiplication instructions:

```c
int get_pgh_digit(int index, int dig) {
    return pgh[index][dig];
}
```

```assembly
# %rdi = index, %rsi = dig
leaq    (%rdi,%rdi,4), %rax     # %rax = index + 4 * index = 5 * index
addl    %rax, %rsi              # %rsi = 5 * index + dig
movl    pgh(,%rsi,4), %eax      # Read memory M[pgh + 4 * (5 * index + dig)]
```

**Case 2: Dimensions determined at runtime (Variable-Length Array / VLA)**
Starting with the C99 standard, C supports variable-length arrays (VLAs), allowing dimensions to be passed at runtime as function parameters, such as `int var_ele(size_t n, int a[n][n], size_t i, size_t j)`.
Comparing the assembly code for a fixed `16x16` matrix and a dynamic `n x n` matrix clearly shows the difference in compile-time optimization:

- **Fixed `16x16` matrix ($C=16, K=4$)**: The row offset is $64i = i \times 2^6$, so the compiler completes it directly with a left shift by 6 bits (`salq $6`):
```assembly
# %rdi = a, %rsi = i, %rdx = j
salq    $6, %rsi                # %rsi = 64 * i
addq    %rsi, %rdi              # %rdi = a + 64 * i
movl    (%rdi,%rdx,4), %eax     # Return M[a + 64 * i + 4 * j]
```

- **Dynamic `n x n` matrix ($C=n, K=4$)**: Because $n$ is unknown at compile time, the compiler cannot break it down into shifts and must use the hardware multiplication instruction `imulq`:
```assembly
# Entry: %rdi = n, %rsi = a, %rdx = i, %rcx = j
imulq   %rdx, %rdi              # Overwrites %rdi with n * i (requires integer multiplication instruction)
leaq    (%rsi,%rdi,4), %rax     # %rax = a + 4 * n * i (assuming 4-byte int elements)
movl    (%rax,%rcx,4), %eax     # Return M[a + 4 * n * i + 4 * j]
```

---

### 1.3 Multi-Level Arrays (Pointer Arrays)

In C, we can also use an **array of pointers** to simulate a two-dimensional structure. Although its access syntax in C code is identical to that of a nested two-dimensional array (both written as `arr[index][digit]`), **the underlying memory layout and number of memory accesses are completely different**.

```c
zip_dig cmu = {1, 5, 2, 1, 3};
zip_dig mit = {0, 2, 1, 3, 9};
zip_dig ucb = {9, 4, 7, 2, 0};

// univ is an array containing 3 int* pointers, taking 3 * 8 = 24 bytes
int *univ[3] = {mit, cmu, ucb};

int get_univ_digit(size_t index, size_t digit) {
    return univ[index][digit];
}
```

In memory, `univ` is merely an array storing three 8-byte memory addresses, while `mit`, `cmu`, and `ucb` are stored independently in different locations in memory (they do not need to be adjacent, and rows can even have different lengths).

Therefore, executing `univ[index][digit]` requires **two memory reads**:

1. **First memory access**: Index into the pointer array `univ` using `index`, reading the starting pointer of the target row array from memory address `univ + 8 * index`.
2. **Second memory access**: Using the retrieved pointer as the base address, add the column offset `4 * digit` and access memory again to read the final `int` value.

The corresponding assembly code clearly illustrates these two steps:

```assembly
# %rdi = index, %rsi = digit
salq    $2, %rsi                # %rsi = 4 * digit
addq    univ(,%rdi,8), %rsi     # First memory access: read M[univ + 8 * index], add 4 * digit
movl    (%rsi), %eax            # Second memory access: dereference (%rsi), read final element
ret
```

#### Core Comparison: Nested Two-Dimensional Array vs. Multi-Level Pointer Array

| Comparison Dimension | Nested 2D Array (`int pgh[4][5]`) | Multi-Level Pointer Array (`int *univ[3]`) |
| --- | --- | --- |
| **Memory Layout** | Contiguous block ($4 \times 5 \times 4 = 80$ bytes) | Contiguous pointer array (24 bytes), row data scattered |
| **Address Formula** | $\text{Mem}[\text{pgh} + 20 \cdot \text{index} + 4 \cdot \text{digit}]$ | $\text{Mem}[\text{Mem}[\text{univ} + 8 \cdot \text{index}] + 4 \cdot \text{digit}]$ |
| **Number of Memory Reads** | **1** (pure arithmetic computes final address, then reads directly) | **2** (first reads row pointer, then dereferences to read element) |
| **Row Length Flexibility** | All rows must have the exact same length | Each row can point to an array of a different length (jagged array) |

---

### 1.4 Advanced Distinction: Rules for Reading Complex Pointer and Array Declarations

In C, declarations combining pointers and arrays are easily confused. The golden rule for reading such declarations is "from the inside out, following operator precedence":

1. Start reading from the variable name.
2. **Postfix operators `[]` (array) and `()` (function) have higher precedence than the prefix operator `*` (pointer)**.
3. If parentheses `()` explicitly override precedence, evaluate inside the parentheses first.

The two comparison tables below (assuming a 64-bit machine where `int` is 4 bytes and pointers are 8 bytes) clarify their **type meanings**, **memory allocation status**, and **risks of invalid dereferencing**:

#### Group 1: Combinations of One-Dimensional Arrays and Pointers

| Declaration | Meaning Analysis | Memory Allocation Status | `sizeof(An)` | `*An` Validity / Risk / `sizeof` | `**An` Validity / Risk / `sizeof` |
| --- | --- | --- | --- | --- | --- |
| `int A1[3]` | Array of 3 `int`s | Directly allocates 12 contiguous bytes | **12** (no risk) | Valid / No risk / **4** | **Compile error** (dereferencing `int`) |
| `int *A2` | Pointer to `int` | Allocates only the 8-byte pointer itself (uninitialized) | **8** (reading pointer itself is safe) | Valid / **Wild pointer risk** / **4** | **Compile error** |
| `int *A2[3]` | Array of 3 `int *` pointers (`[]` has higher precedence than `*`) | Allocates 24 bytes holding 3 uninitialized pointers | **24** (no risk) | Valid / No risk (reads 0th pointer) / **8** | Valid / **Wild pointer risk** / **4** |
| `int (*A3)[3]` | Pointer to an "array of 3 `int`s" | Allocates only the 8-byte pointer itself (uninitialized) | **8** (no risk) | Valid / **Wild pointer risk** (dereferencing yields whole array) / **12** | Valid / **Wild pointer risk** (first element of array) / **4** |
| `int (*A4[3])` | Only `A4[3]` is inside parentheses; completely equivalent to `int *A2[3]` | Allocates 24 bytes holding 3 uninitialized pointers | **24** (no risk) | Valid / No risk / **8** | Valid / **Wild pointer risk** / **4** |

> **Key Pitfall Explanations**:
> - Why is `sizeof(*A3)` equal to **12** for `int (*A3)[3]`? Because `A3` is a pointer to `int [3]`, and the operand of `sizeof` is an **unevaluated expression** whose static type is `int [3]` (12 bytes), so `sizeof(*A3)` does not actually dereference `A3` at runtime. However, **evaluating** `*A3` or `**A3` outside `sizeof` on an uninitialized pointer is undefined behavior and can cause an invalid memory reference.
> - For `int *A2[3]`, `sizeof(*A2)` is **8** because `*A2` has static type `int *` (unevaluated). Even when evaluated as a normal expression, `*A2` (`A2[0]`) only reads the stored pointer value itself rather than dereferencing it, whereas evaluating `**A2` (`*A2[0]`) dereferences that uninitialized pointer and risks a wild-pointer fault.

#### Group 2: Combinations of Two-Dimensional Arrays and Pointers

| Declaration | Meaning Analysis | `sizeof(An)` | `*An` (`sizeof` / Risk) | `**An` (`sizeof` / Risk) | `***An` (`sizeof` / Risk) |
| --- | --- | --- | --- | --- | --- |
| `int A1[3][5]` | $3 \times 5$ two-dimensional `int` array | **60** ($3\times 5\times 4$) | **20** (Row 0 array / No risk) | **4** (`A1[0][0]` / No risk) | **Compile error** (`int` cannot be dereferenced) |
| `int *A2[3][5]` | $3 \times 5$ two-dimensional pointer array | **120** ($3\times 5\times 8$) | **40** (5 pointers in Row 0 / No risk) | **8** (Pointer at Row 0, Col 0 / No risk) | **4** (**Wild pointer risk**) |
| `int (*A3)[3][5]` | Pointer to a $3 \times 5$ two-dimensional `int` array | **8** (pointer itself) | **60** (**Wild pointer risk**) | **20** (**Wild pointer risk**) | **4** (**Wild pointer risk**) |
| `int *(A4[3][5])` | Completely equivalent to `int *A2[3][5]` | **120** | **40** (No risk) | **8** (No risk) | **4** (**Wild pointer risk**) |
| `int (*A5[3])[5]` | Array of 3 pointers, each pointing to `int [5]` | **24** ($3\times 8$) | **8** (0th row pointer / No risk) | **20** (Dereferencing yields `int [5]` / **Wild pointer risk**) | **4** (**Wild pointer risk**) |

---

## 2. Structures

### 2.1 Structure Memory Allocation and Member Access

Structures allow fields of different types to be encapsulated within a **contiguous region of memory**. Regarding structure layout, compilers follow two strict rules:

1. **Fields are laid out strictly in declaration order**: A compiler **will never** automatically reorder structure fields to save space (because external interfaces and binary compatibility depend on fixed field order).
2. **Offsets are determined at compile time**: In machine code, structure variable names disappear, replaced by a base pointer to the structure (such as `%rdi`) plus a fixed byte offset computed at compile time.

Consider a structure example containing an array, an integer index, and a self-referential pointer:

```c
struct rec {
    int a[4];          // 16 bytes, offsets: 0 ~ 15
    size_t i;          // 8 bytes, offsets: 16 ~ 23
    struct rec *next;  // 8 bytes, offsets: 24 ~ 31
};                     // Total size: 32 bytes
```

The function below traverses a linked list, reads each node's `i` field, writes `val` into `a[i]`, and moves to the next node:

```c
void set_val(struct rec *r, int val) {
    while (r) {
        int i = r->i;
        r->a[i] = val;
        r = r->next;
    }
}
```

The corresponding assembly loop body shows how machine code precisely accesses each field using "base address + fixed offset":

```assembly
# %rdi = r (current structure pointer), %rsi = val
.L11:                               # loop:
    movslq  16(%rdi), %rax          # 1. Read 4-byte int r->i at offset 16, sign-extend to 8 bytes in %rax
    movl    %esi, (%rdi,%rax,4)     # 2. Array a is at offset 0; write val directly to r + 4*i
    movq    24(%rdi), %rdi          # 3. Read 8-byte pointer r->next at offset 24, update r
    testq   %rdi, %rdi              # 4. Check if r is NULL (0)
    jne     .L11                    # 5. If r != NULL, continue loop
```

---

### 2.2 Data Alignment

#### What Are the Alignment Rules?

In modern computer systems, hardware imposes restrictions on where basic data types can be stored in memory: **for a primitive data type requiring $K$ bytes, its starting memory address must be an integer multiple of $K$**.

On x86-64 Linux systems, alignment requirements for common data types are as follows (from a binary perspective, aligning to $2^m$ bytes means the lowest $m$ bits of the address must all be `0`):

| Data Type | Size ($K$ Bytes) | Alignment Requirement | Lowest Binary Bits of Address |
| --- | --- | --- | --- |
| `char` | 1 | No restriction (multiple of 1) | Any |
| `short` | 2 | Multiple of 2 | Lowest 1 bit is `0` |
| `int`, `float` | 4 | Multiple of 4 | Lowest 2 bits are `00` |
| `double`, `long`, Pointer (`T *`) | 8 | Multiple of 8 | Lowest 3 bits are `000` |
| `long double` (Linux GCC) | 16 | Multiple of 16 | Lowest 4 bits are `0000` |

#### Why Do Memory Alignment? (Hardware Motivation)

1. **Hardware bus memory-access efficiency**: The CPU memory subsystem does not read memory one byte at a time; instead, it performs bulk reads and writes on aligned **memory chunks (such as 4-byte, 8-byte, or even 64-byte cache lines)**. If an 8-byte `double` straddles the boundary between two 8-byte chunks, the hardware must issue **two** memory reads and stitch the complete value together, causing a significant performance drop.
2. **Virtual memory and exception safety**: If an unaligned datum happens to cross the boundary between two virtual memory pages, it could trigger two page faults, adding substantial complexity for the operating system. Certain strict RISC architectures (such as early SPARC or MIPS) even raise a hardware exception and crash the program on unaligned accesses; while x86-64 tolerates unaligned accesses in hardware, it incurs a performance penalty.

#### How Does the Compiler Satisfy Structure Alignment?

To guarantee alignment, the compiler inserts unused **padding bytes** into structures, consisting of two parts:

1. **Internal padding**: Ensures every individual field inside the structure meets its own alignment requirement.
2. **Trailing padding (overall alignment)**: **The alignment requirement $K_{\max}$ of the entire structure equals the largest alignment requirement among all of its fields**, and the **total byte size of the structure must be an integer multiple of $K_{\max}$**.

> **Why must a structure's total size also be a multiple of $K_{\max}$?**
> Consider declaring an array of structures `struct S2 a[10];`. If a single `struct S2` were not a multiple of $K_{\max}$ bytes, then even if `a[0]` started at an address aligned to $K_{\max}$, the adjacent `a[1]` would start at an offset, causing its field with the largest alignment requirement to lose alignment!

Let's examine a complete alignment calculation example:

```c
struct S1 {
    char c;      // 1 byte, offset 0
                 // [Internal padding: 3 bytes, offsets 1~3, so the next int is aligned to 4]
    int i[2];    // 8 bytes, offsets 4~11 (4 is a multiple of 4)
                 // [Internal padding: 4 bytes, offsets 12~15, so the next double is aligned to 8]
    double v;    // 8 bytes, offsets 16~23 (16 is a multiple of 8)
};               // Max alignment K_max = 8, total size 24 bytes (already a multiple of 8, no trailing padding needed)
```

If we change the field order (placing `double v` first):

```c
struct S2 {
    double v;    // 8 bytes, offsets 0~7
    int i[2];    // 8 bytes, offsets 8~15
    char c;      // 1 byte, offset 16
                 // [Trailing padding: 7 bytes, offsets 17~23, so total size is a multiple of K_max=8]
};               // Total size is still 24 bytes, but internal fragmentation is eliminated
```

#### Engineering Optimization Tip: Order Fields in Descending Order of Size

Because compilers do not automatically reorder fields, as a C/C++ programmer you can significantly reduce memory waste from padding by **placing larger fields at the beginning of the structure and smaller fields at the end**:

```c
// Poor layout: takes 12 bytes (wastes 6 bytes of padding)
struct S4 {
    char c;      // Offset 0 (1 byte) + 3 bytes padding
    int i;       // Offset 4 (4 bytes)
    char d;      // Offset 8 (1 byte) + 3 bytes trailing padding -> Total 12 bytes
};

// Optimized layout (large fields first): takes only 8 bytes (saves 33% memory)
struct S5 {
    int i;       // Offset 0 (4 bytes)
    char c;      // Offset 4 (1 byte)
    char d;      // Offset 5 (1 byte) + 2 bytes trailing padding -> Total 8 bytes
};
```

> **Note**: An array itself is not a primitive type; its alignment requirement depends entirely on its **element type** (for example, `int a[4]` has an alignment requirement of 4 bytes, not 16 bytes), because each CPU memory access reads or writes an individual element of the array rather than reading the entire array at once.

---

## 3. Machine-Level Implementation of Floating-Point Numbers (SSE / AVX)

### 3.1 Hardware Architecture Evolution and XMM Registers

On early x86 processors, floating-point operations relied on a coprocessor called **x87**, which used a stack-based register model that had an awkward programming model and limited efficiency, and has now been completely superseded on x86-64.

Modern x86-64 processors instead use the **SSE (Streaming SIMD Extensions)** instruction set and its subsequent extension **AVX (Advanced Vector Extensions)** to handle floating-point operations:

- **XMM register file**: The CPU provides **16** dedicated XMM registers, named `%xmm0` through `%xmm15`.
- **Register width**: Introduced with **SSE** (and carried through SSE2, SSE3, and AVX), each XMM register is **16 bytes (128 bits)** wide (AVX extends them to 256-bit YMM registers, and AVX-512 extends them to 512-bit ZMM registers, with the low 128 bits remaining backward-compatible as XMM registers).

---

### 3.2 Scalar Operations vs. SIMD Vector Parallel Operations

The 16-byte XMM registers are very flexible: the same set of registers can use only the low bits to store a single number, or pack multiple numbers together:

- **One single-precision floating-point number (`float`, 32 bits / 4 bytes)**: Uses only the low 32 bits of the register.
- **One double-precision floating-point number (`double`, 64 bits / 8 bytes)**: Uses only the low 64 bits of the register.
- **Packed data**: Can hold 4 `float`s, 2 `double`s, or 16 single-byte integers simultaneously.

This design supports two distinct modes of computation (using addition instructions as an example):

1. **Scalar instructions (instruction suffix contains `s`)**: Perform an operation on only a single pair of floating-point numbers in the lowest bits of the registers at a time.
   - `addss %xmm0, %xmm1` (Add Scalar Single-Precision): Single-precision floating-point addition.
   - `addsd %xmm0, %xmm1` (Add Scalar Double-Precision): Double-precision floating-point addition.

2. **SIMD vector instructions (Single Instruction, Multiple Data; instruction suffix contains `p` for Packed)**: A single instruction performs the same operation in parallel on **multiple sets of packed data** in the registers, greatly increasing throughput in multimedia, scientific computing, and deep learning.
   - `addps %xmm0, %xmm1` (Add Packed Single-Precision): Performs 4 pairs of `float` additions simultaneously in one instruction.
   - `addpd %xmm0, %xmm1` (Add Packed Double-Precision): Performs 2 pairs of `double` additions simultaneously in one instruction.

---

### 3.3 Floating-Point Calling Conventions and Common Instructions

In the x86-64 calling convention (System V AMD64 ABI), floating-point values and integers/pointers use **two completely separate sets of registers**:

- **Parameter passing**:
  - Floating-point arguments are passed in order through `%xmm0` ~ `%xmm7` (up to 8 arguments, with any extras passed on the stack).
  - Integer and pointer arguments are still passed through general-purpose registers `%rdi`, `%rsi`, `%rdx`, `%rcx`, `%r8`, `%r9`; **the two sets do not interfere with each other and are numbered independently**.
- **Return value**: Floating-point return values are placed in `%xmm0`.
- **Register saving convention**: All XMM registers are **caller-saved**, meaning a callee can freely modify them without saving and restoring them on the stack at function entry.

#### Assembly Examples: Pure Floating-Point Operations vs. Mixed Pointer and Floating-Point Memory Access

**Example 1: Pure floating-point addition**

```c
double dadd(double x, double y) {
    return x + y;
}
```

```assembly
# x is in %xmm0, y is in %xmm1
addsd   %xmm1, %xmm0        # %xmm0 = %xmm0 + %xmm1; result stays directly in %xmm0 as return value
ret
```

**Example 2: Mixed pointer and floating-point arguments**

```c
double dincr(double *p, double v) {
    double x = *p;
    *p = x + v;
    return x;
}
```

```assembly
# Pointer p (1st integer/pointer argument) is in %rdi
# Floating-point value v (1st floating-point argument) is in %xmm0
movsd   %xmm0, %xmm1        # Copy scalar double v to %xmm1 temporarily
movsd   (%rdi), %xmm0       # Memory read: load *p (8-byte double) into %xmm0 (as return value x)
addsd   %xmm0, %xmm1        # Compute t = x + v, store in %xmm1
movsd   %xmm1, (%rdi)       # Memory write: write t back to *p
ret                         # Return old value x in %xmm0
```

#### Characteristics of Other Common Floating-Point Operations

- **Dedicated data transfer instructions**: To move scalar floating-point values between memory and XMM registers, use `movss` (32-bit `float`) and `movsd` (64-bit `double`); to copy an entire 16-byte value between two aligned XMM registers, `movaps` or `movapd` is commonly used.
- **Zeroing operations**: To set `%xmm0` to `0.0`, compilers usually do not load a constant `0` from memory, instead using the self-XOR instruction `xorpd %xmm0, %xmm0` (or `vxorps`), which is faster and has a shorter instruction encoding.
- **Floating-point comparisons**: Use `ucomiss` (single-precision) and `ucomisd` (double-precision) for comparisons. Unlike integer comparisons, floating-point comparisons set the **parity flag (`PF`)** in addition to the carry flag (`CF`) and zero flag (`ZF`) — when either operand being compared is `NaN` (Not a Number, an unordered result), `PF` is set to `1`.

---

## 4. Summary

1. **Uniformity from the machine perspective**: At the machine level, there is no concept of arrays or structures; all aggregate data ultimately reduces to **contiguous blocks of memory bytes**. High-level indexing and member access are essentially "base address + offset" arithmetic calculations generated by the compiler at compile time.
2. **Essential differences between arrays and pointers**: An array declaration allocates a contiguous block of storage, and `sizeof(array_name)` returns the total number of bytes in the array; a pointer variable allocates only 8 bytes to hold an address, and dereferencing an uninitialized pointer causes undefined behavior.
3. **Performance differences between 2D arrays and pointer arrays**: Nested 2D arrays (`T A[R][C]`) are stored contiguously in row-major order and require only **1 memory access** to read an element; multi-level pointer arrays (`T *A[R]`) have row data scattered across memory and require **2 memory accesses** (first reading the row pointer, then reading the element).
4. **Structure alignment and space optimization**: Block-based hardware memory accesses motivate alignment rules (a primitive type of $K$ bytes must have an address that is a multiple of $K$). Because compilers do not reorder fields, placing **larger fields first and smaller fields later** effectively reduces memory wasted by padding.
5. **Modern floating-point register architecture**: x86-64 uses sixteen 16-byte XMM registers (SSE/AVX) for floating-point operations, supporting single-element scalar (`addss`/`addsd`) as well as multi-element SIMD parallel (`addps`/`addpd`) execution, while passing floating-point arguments and integer/pointer arguments in two separate sets of registers.
