# CSAPP Machine-Level Programming II: Control

> In the previous lecture, we built an initial mental model of x86-64 processor state (registers and memory) and understood how data moves and is computed at the machine level. In real programs, however, code rarely executes strictly sequentially from top to bottom—we need to make choices based on conditions (`if-else`, ternary operators), repeat logic (`do-while`, `while`, `for`), or dispatch multi-way branches (`switch`).
> Mastering machine-level **control flow** not only helps you read compiler-generated assembly code (for instance, defusing logic bombs in Bomb Lab), but also lets you understand from a hardware execution perspective (such as CPU pipelines and branch prediction) "why certain coding styles run faster, and why others hide performance pitfalls or security risks."

---

## I. Completing Processor State and x86-64 Condition Codes

In C, we don't see registers, let alone hardware status flags. From an x86-64 machine-level perspective, however, processor state includes not only general-purpose registers and memory, but also special hardware components related to **program execution location** and **the status of the most recent operation or comparison**.

### 1.1 Key State Additions: Instruction Pointer and Condition Codes

- **Instruction Pointer `%rip`**: Stores the memory address of the next machine instruction to be executed. It cannot be read or written arbitrarily like a general-purpose register, yet it determines where the program is currently executing; at its core, transferring control flow means changing the value of `%rip`.
- **Stack Pointer `%rsp`**: Points to the top of the current runtime stack, used to manage state such as function calls and local variables (which we will cover in detail in the next lecture on procedures/function calls).
- **Condition Codes**: x86-64 maintains a set of **1-bit** hardware status registers that record the "side effects" of the most recent arithmetic or logical operation. Programs usually do not read the entire condition code register directly; instead, subsequent **conditional move instructions (`setX`)** or **conditional jump instructions (`jX`)** determine behavior based on logical combinations of these flags.

### 1.2 Four Core Condition Code Flags

In control flow analysis, the four most essential 1-bit flags are as follows:

| Flag | Full Name | Trigger Condition and Meaning |
| --- | --- | --- |
| **`CF`** | Carry Flag | Used for **unsigned** arithmetic. Set to `1` when the most significant bit produces a carry or borrow (i.e., unsigned overflow occurs), and `0` otherwise. |
| **`ZF`** | Zero Flag | Set to `1` when the most recent operation produces `0`, and `0` otherwise. |
| **`SF`** | Sign Flag | Set to `1` when the most recent result is interpreted as a **signed** negative number (i.e., the most significant bit is `1`), and `0` otherwise. |
| **`OF`** | Overflow Flag | Used for **signed two's-complement** arithmetic. Set to `1` when adding or subtracting two operands of the same sign flips the sign of the result (two's-complement overflow), and `0` otherwise. |

Taking the 64-bit addition instruction `addq Src, Dest` (equivalent to computing $t = a + b$ and storing the result in `Dest`) as an example, the four flags are set according to these rules:

- `CF`: `1` when unsigned carry (overflow) occurs
- `ZF`: $t == 0$
- `SF`: $t < 0$ (interpreted as a signed two's-complement number)
- `OF`: $(a > 0 \land b > 0 \land t < 0) \lor (a < 0 \land b < 0 \land t \ge 0)$

> **Important Exception: `leaq` Does Not Modify Condition Codes**
> Although compilers frequently use `leaq` (Load Effective Address) syntactically for arithmetic (such as computing address offsets or multiplying by a constant), it is fundamentally an **address calculation instruction** in the data movement/address evaluation category and **does not set any condition codes**.

### 1.3 Explicitly Setting Condition Codes: `cmpq` and `testq`

Beyond ordinary arithmetic instructions like `addq` and `subq` that update condition codes as a byproduct of computing a result, assembly provides two specialized instructions that "only check status without altering target values":

1. **`cmpq Src2, Src1` (Compare Instruction)**
   - **Behavior**: Performs the same subtraction at the hardware level as `subq Src2, Src1`—computing $a - b$ (where $a$ is `Src1` and $b$ is `Src2`)—and sets `CF`, `ZF`, `SF`, and `OF` based on the result, **without writing the difference back to any operand**.
   - **Common Pitfall (AT&T Assembly Operand Order)**: GCC on Linux defaults to AT&T assembly syntax. For `cmpq %rsi, %rdi`, it actually compares `%rdi` against `%rsi` (equivalent to computing `%rdi - %rsi`). Pay close attention to operand order in AT&T syntax, which can read differently from casual English phrasing.
   - **Flag Semantics**:
     - `ZF`: $a == b$
     - `SF`: $(a - b) < 0$
     - `OF`: $(a > 0 \land b < 0 \land (a - b) < 0) \lor (a < 0 \land b > 0 \land (a - b) > 0)$
     - `CF`: Carry/borrow flag for unsigned comparison.

2. **`testq Src2, Src1` (Test Instruction)**
   - **Behavior**: Similar to `andq Src2, Src1`, it performs a bitwise AND $a \mathbin{\&} b$ (corresponding to the C expression `a & b`) in hardware and updates condition codes (setting `CF` and `OF` to `0`, while updating `ZF` and `SF` from the bitwise result), **without modifying the values of the operands**.
   - **Typical Usage**: Often uses one operand as a mask, or passes the same operand twice (such as `testq %rax, %rax`), to quickly check whether a value is `0` or negative (`ZF` reflects whether the result is `0`, and `SF` reflects whether the most significant bit is `1`).

---

## II. Reading Condition Codes: `setX` Instructions and Register Byte Rules

Once condition codes are set, the program needs to convert those flags into usable Boolean results (`0` or `1`) or control jumps. Let's first examine the `setX` instruction family.

### 2.1 The `setX` Instruction Family

`setX` instructions set the lowest byte of a **single-byte register** to `0` or `1` based on specific logical combinations of condition codes. Common signed and unsigned instructions include:

| Instruction | Condition Code Logical Expression | Meaning |
| --- | --- | --- |
| `sete` | `ZF` | Equal / Zero |
| `setne` | `~ZF` | Not Equal / Non-zero |
| `sets` | `SF` | Negative |
| `setns` | `~SF` | Non-negative |
| `setg` | `~(SF ^ OF) & ~ZF` | Signed Greater |
| `setge` | `~(SF ^ OF)` | Signed Greater or Equal |
| `setl` | `SF ^ OF` | Signed Less |
| `setle` | `(SF ^ OF) | ZF` | Signed Less or Equal |
| `seta` | `~CF & ~ZF` | Unsigned Above |
| `setb` | `CF` | Unsigned Below (corresponds to unsigned borrow) |

> Note: In the table above, `~` denotes bitwise/logical NOT, `^` denotes XOR, `&` denotes AND, and `|` denotes OR.

> **Why Does Signed Comparison Use `SF ^ OF`?**
> In two's-complement arithmetic, if signed overflow occurs (`OF == 1`), the original sign bit `SF` gets "flipped." Taking the XOR `SF ^ OF` cancels out the sign inversion caused by overflow, yielding the true signed ordering relationship. That is also why CSAPP emphasizes mastering two's-complement and bit-level operations.

### 2.2 Why Is `setX` Often Followed by `movzbl`? — x86-64 Byte and Doubleword Rules

x86-64 has 16 64-bit general-purpose registers (`%rax`, `%rbx`, `%rcx`, `%rdx`, `%rsi`, `%rdi`, `%rsp`, `%rbp`, and `%r8`–`%r15`), and allows accessing their lowest 8 bits individually (for example, `%al` corresponds to the lowest byte of `%rax`).

- `setX` modifies only the **lowest 1 byte** of the target single-byte register, leaving the remaining 7 bytes unchanged.
- If a function needs to return a full 64-bit integer (for example, `long gt(long x, long y)` returning its result in `%rax`), stray bits in the higher bytes beyond the lowest byte must be cleared.
- Compilers typically use `movzbl %al, %eax` (move zero-extended byte to doubleword):
  1. Zero-extends the 1 byte in `%al` into the 32-bit register `%eax` (padding the upper 24 bits with `0`; in the AT&T mnemonic `movzbl`, the suffix `b` denotes a 1-byte source operand and `l` denotes a 32-bit long/doubleword destination operand);
  2. **Special x86-64 rule**: Any write operation targeting a **32-bit register** causes the hardware to automatically **zero out the upper 32 bits of the corresponding 64-bit register**. Thus, `movzbl %al, %eax` also clears the upper 32 bits of the full 64-bit `%rax`.

Example (assuming `x` is in `%rdi`, `y` is in `%rsi`, and the return value is in `%rax`):

```asm
# long gt(long x, long y) { return x > y; }
cmpq    %rsi, %rdi    # Compare x and y (compute x - y)
setg    %al           # Set %al to 1 if x > y (signed), else 0
movzbl  %al, %eax     # Zero-extend to %eax; upper 32 bits of %rax are also zeroed, giving full 0 or 1
ret
```

---

## III. Conditional Branches and Conditional Moves: Implementing `if-else` and Conditional Expressions

When a program needs to choose between different computations based on a condition, compilers primarily have two implementation strategies: **Conditional Branch** and **Conditional Move**.

### 3.1 `jX` Conditional Jump Instructions

`jX` instructions decide whether to alter control flow based on current condition codes: if the condition holds, execution jumps to the instruction at the specified label (such as `.L4`); otherwise, execution continues sequentially with the next instruction. `jmp` is an unconditional jump. Common `jX` instructions correspond one-to-one with `setX` condition logic (such as `je`, `jne`, `jg`, `jge`, `jl`, `jle`, `ja`, and `jb`).

Labels in assembly code (such as `.L4:`) exist only during assembly to make code human-readable and help compute relative address offsets; they eventually translate into address calculations in object code.

### 3.2 Approach 1: Conditional Branch (Traditional Jump Approach)

For a general conditional expression:

```c
val = Test ? Then_Expr : Else_Expr;
```

A typical control-flow structure implemented with jumps (expressible in C-like pseudocode using `goto`) is:

```c
    if (!Test) goto Else;
    val = Then_Expr;
    goto Done;
Else:
    val = Else_Expr;
Done:
    return val;
```

- **Motivation and Characteristics**: Computes only the branch that is actually selected.
- **Potential Cost**: Modern processors use deep **pipelines** to advance multiple instructions in parallel. Upon encountering a conditional jump, the CPU must rely on **branch prediction** to guess which way execution will go. When a prediction hits, the pipeline flows smoothly; when a misprediction occurs, the CPU must flush/roll back prefetched instructions from the wrong path and refetch, typically incurring a penalty of about 15 to 20 clock cycles. When condition outcomes are hard to predict (such as randomly distributed data or values split roughly evenly between positive and negative), branch misprediction rates rise noticeably.

### 3.3 Approach 2: Conditional Move `cmovX` (Jump-Free Optimization Approach)

Since x86 processors after 1995, hardware has supported conditional move instructions `cmovX Src, Dest`: when condition `X` holds, the value of `Src` is copied into `Dest`, **with no control-flow jump at all**.

Consider computing the absolute difference `absdiff`:

```c
long absdiff(long x, long y) {
    long result;
    if (x > y)
        result = x - y;
    else
        result = y - x;
    return result;
}
```

The idea behind conditional moves is to **compute the results of both branches first, and then pick one based on the condition**:

```asm
# x in %rdi, y in %rsi, return value in %rax
absdiff:
    movq    %rdi, %rax      # result = x
    subq    %rsi, %rax      # result = x - y (Then branch result)
    movq    %rsi, %rdx      # else_val = y
    subq    %rdi, %rdx      # else_val = y - x (Else branch result)
    cmpq    %rsi, %rdi      # Compare x and y (compute x - y)
    cmovle  %rdx, %rax      # If x <= y, move else_val into result
    ret
```

(Note: In GCC, you can disable conditional moves with `-fno-if-conversion` to force traditional jump branches.)

### 3.4 Why Not Use Conditional Moves Blindly? Three Key Limitations

Although conditional moves avoid branch misprediction penalties, they **evaluate both branches**. Therefore, compilers only use them when both branches are "simple, safe, and free of side effects." Conditional moves are unsuitable in the following three situations:

1. **Expensive Computations**

   If both branches in `Test(x) ? Hard1(x) : Hard2(x)` are costly, computing both wastes substantial processing power.

2. **Risky Computations**

   For example, `p ? *p : 0`. If a conditional move were used, `*p` could be speculatively evaluated/dereferenced even when `p` is `NULL`, triggering severe exceptions such as a segmentation fault.

3. **Side Effects**

   For example, `x > 0 ? (x *= 7) : (x += 3)`. Executing both sides would modify variables twice or cause unintended state changes, breaking program semantics.

---

## IV. Machine Translation of Loops: `do-while`, `while`, and `for`

At the x86-64 hardware level, there are **no dedicated "loop instructions."** All loops at the machine level are assembled out of **labels + conditional jumps (`jX`)**. Compilers typically translate high-level loop constructs into `goto`-style low-level control flow first.

### 4.1 `do-while` Loop: The Most Direct Low-Level Match

C syntax:

```c
do {
    Body
} while (Test);
```

Corresponding `goto` form:

```c
loop:
    Body
    if (Test) goto loop;
```

- **Why is it the most fundamental?** `do-while` executes `Body` first and then checks at the end whether `Test` jumps back to `loop`. That naturally matches a jump structure of "do work first, then decide whether to do another round," so other loop forms are often rewritten or mapped into this pattern.

### 4.2 `while` Loop: Two Common Compilation Strategies

C syntax:

```c
while (Test) {
    Body
}
```

Unlike `do-while`, `while` must check `Test` **before entering the loop body for the first time**. GCC primarily uses two translation strategies across optimization levels:

1. **Jump-to-Middle (Common at `-Og` Debugging Optimization)**
   First jumps unconditionally to the test at the end of the loop, and if the condition holds, jumps back to the start of the loop body:

   ```c
       goto test;
   loop:
       Body
   test:
       if (Test) goto loop;
   ```

   - **Motivation**: At `-Og`, the code structure maps clearly to the original C code, making single-step debugging and reading assembly straightforward.

2. **Guarded `do-while` Conversion (Do-While Conversion, Common at `-O1` and Higher)**
   First guards the entire loop with a pre-condition: if the initial condition fails, skip the loop directly; otherwise enter a standard `do-while` loop:

   ```c
       if (!Test) goto done;
   loop:
       Body
       if (Test) goto loop;
   done:
   ```

   - **Motivation**: Requires only one conditional jump inside the loop body, reducing jump instructions on the main loop path and benefiting modern CPU instruction prefetching and pipelined execution.

### 4.3 `for` Loop: Rewrite as `while`, Then Apply Loop Translation Rules

C syntax:

```c
for (Init; Test; Update) {
    Body
}
```

By C semantics, it can be equivalently rewritten as a `while` loop:

```c
Init;
while (Test) {
    Body
    Update;
}
```

The compiler then converts it into `goto` / `do-while` form following `while` loop rules. In addition, when the compiler can statically prove that the initial test always holds (for example, initializing `i = 0` with loop condition `i < 32`), the optimizer may eliminate the redundant initial guard test.

### 4.4 Running Example: Counting `1` Bits in Binary (`popcount`)

Consider counting the number of `1` bits in an unsigned 64-bit integer `x` (a classic function used in CSAPP to demonstrate loop translation):

- **`do-while` version** (executes the loop body once even if the initial condition wouldn't hold; used here to illustrate `do-while` control flow):

```c
size_t popcount_do(unsigned long x) {
    size_t result = 0;
    do {
        result += x & 0x1;
        x >>= 1;
    } while (x);
    return result;
}
```

- **`while` version** (checks whether `x` is `0` first, avoiding entering the loop body when `x == 0`):

```c
size_t popcount_while(unsigned long x) {
    size_t result = 0;
    while (x) {
        result += x & 0x1;
        x >>= 1;
    }
    return result;
}
```

- **`for` version** (explicitly includes initialization, loop condition, update step, and loop body):

```c
#define WSIZE 64
size_t popcount_for(unsigned long x) {
    size_t result = 0;
    for (size_t i = 0; i < WSIZE; i++) {
        unsigned long bit = (x >> i) & 0x1;
        result += bit;
    }
    return result;
}
```

---

## V. `switch` Statements and Jump Tables

Beginners often assume `switch` is just "syntactic sugar for a long chain of `if-else if-else` statements." Underneath, however, when `switch` `case` labels are **contiguous or fairly dense integer constants**, compilers use a **jump table** to achieve near-$O(1)$ constant-time branch dispatch.

### 5.1 How a Jump Table Works

Suppose `switch (x)` has `case` values distributed over a small contiguous range (such as $0$ through $6$):

1. **Range Checking and Default Branch Filtering**

   First checks whether `x` is out of bounds (such as `x > 6`). Here is a classic **unsigned comparison trick**: when the valid range starts at `0` with a small upper bound (such as `6`) and there are no valid negative `case` labels, comparing signed `x` as an unsigned value against `6` via something like `cmpq $6, %rdi` (assuming `x` is in `%rdi`) treats negative numbers as huge unsigned integers; thus a single `ja .L8` (jump if above, unsigned) routes both negative numbers and values greater than `6` to the default branch `.L8` at once.

2. **Table Lookup and Indirect Jump**

   A jump table is essentially an array of addresses stored in the read-only data section (`.rodata`), with each entry occupying **8 bytes** (the x86-64 address width). When `x` falls within the valid range, assembly code jumps directly to the target address stored in the corresponding entry using an indirect jump instruction:

   ```asm
   jmp     *.L4(,%rdi,8)    # Jump to the target address stored in memory at .L4 + 8 * (%rdi)
   ```

This corresponds to `goto *JTab[x];` in extended C—locating the target code block in one step without checking conditions one by one.

### 5.2 How `switch` Features Appear in Assembly

Using a typical `switch_eg(long x, long y, long z)` branching structure as an example (where `.L8` is the `default` branch, `.L7` is a shared branch across multiple `case` labels, and `.L6` is the merge branch after `case` fall-through), we can see the low-level reality behind various C `switch` behaviors:

- **Missing `case` values (e.g., `case 0`, `case 4`)**: The corresponding slots in the jump table are filled with the address of the `default` label (such as `.L8`).
- **Multiple `case` labels sharing the same logic (e.g., `case 5`, `case 6`)**: Both slots in the jump table store the same code label address (such as `.L7`).
- **`case` fall-through (e.g., `case 2` without `break` falling into `case 3`)**: The compiler places shared follow-up logic at a merged label (such as `.L6`), so code for `case 2` jumps directly to `.L6` upon completion, while `case 3` initializes variables and also merges into `.L6`.

  > **Engineering Tip**: `case` fall-through is a notoriously error-prone feature in C history. If you intentionally keep fall-through logic, always document it with a comment so others don't assume a `break` was accidentally omitted.

- **Non-zero or negative starting `case` values**: Jump table array indices cannot be negative. If the minimum `case` value is not `0` (for instance, starting from a negative number or `5700`), the compiler adds or subtracts a bias offset to shift the index into a non-negative range starting at `0`.

> Note: Label names such as `.L4`, `.L6`, `.L7`, and `.L8` above are illustrative; actual label names and ordering depend on the source code and compiler version/flags.

### 5.3 When Is a Jump Table Not Used? — Sparse Cases and Decision Trees

Jump tables are fast, but they require allocating an 8-byte address for every integer slot in the range. If `case` constants span a huge range and are very sparse (for example, only two branches, `0` and `1000000`), allocating a million table entries would waste significant memory. In such cases, the compiler falls back to conditional comparisons or a **balanced decision tree (similar to a binary search structure)** to balance comparison count against space overhead.

---

## VI. Lecture Summary

1. **Low-level control-flow primitives are remarkably concise**: High-level constructs like `if-else`, ternary expressions, `do-while`, `while`, `for`, and `switch` ultimately all build on **condition codes (`CF`/`ZF`/`SF`/`OF`)** together with **conditional jumps (`jX`)**, **unconditional jumps (`jmp`)**, **conditional moves (`cmovX`)**, and **indirect jumps via jump tables**.
2. **Reading from the compiler's perspective is key**: When analyzing control flow in assembly, locate the "compare/test instructions (`cmpq`, `testq`)" first to see what is being evaluated, then check "jump or conditional move instructions" to see the control path; for loops, map them against the `do-while` or "guard + `do-while`" `goto` model to reconstruct the C logic.
3. **Hands-on verification is the best reinforcement**: Compile small C functions on Linux using `gcc -Og -S` or `gcc -O1 -S`, and inspect the generated `.s` assembly files to observe how condition codes, labels, and jump tables are laid out—building a solid foundation for Bomb Lab and performance tuning ahead.
