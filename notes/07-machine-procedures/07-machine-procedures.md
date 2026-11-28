# Machine-Level Programming III: Procedures

In high-level programming languages, we routinely break code down into short, concise "procedures" — known as **functions** in C or **methods** in object-oriented languages. However, from the perspective of machine instructions, there is no high-level abstraction of a "function"; everything is just a linear sequence of instructions and a byte-array-like memory space.

To enable two independently compiled code modules to call one another, pass arguments, and return safely, the system relies not only on foundational instructions provided by the CPU hardware, but more critically on a set of rules agreed upon by both hardware and software: the **ABI (Application Binary Interface)**. This tutorial pops the hood on procedure calls, revealing how hardware instructions and software conventions work together with precision.

---

## 1. Three Core Problems Procedure Calls Must Solve

Suppose procedure `P` is currently executing, calls procedure `Q(x)` midway through, and once `Q` finishes, execution must resume back inside `P`. To make this happen, the underlying system must solve three fundamental problems:

1. **Passing Control**: How does execution jump from `P` to the entry point of `Q`? And when `Q` hits a `return`, how does it jump back precisely to the **instruction immediately following the call site** in `P` (rather than the start of `P` or some arbitrary location)?
2. **Passing Data**: How does `P` pass the argument `x` to `Q`, and how does `Q` pass its computed return value back to `P`?
3. **Managing Local Data**: While executing, `Q` may need to allocate local storage (such as local arrays or variables whose addresses are taken). Where is this memory allocated, and how do we ensure it is immediately reclaimed when `Q` returns to prevent memory leaks?

> **x86-64's Core Design Philosophy: Allocate on Demand, Minimal Overhead**
> Good programming style encourages decomposing logic into many small functions, making function calls extraordinarily frequent. To minimize call overhead, x86-64 avoids forcing a rigid, heavyweight template onto every call. If a function needs no local variables, no stack memory is allocated; if there are only a few arguments, they are passed directly via registers. **Do only what is strictly necessary**, saving work wherever possible.

---

## 2. The Infrastructure: The x86-64 Runtime Stack

### 2.1 Why a Stack?

If you observe the lifecycle of function calls, a clear pattern emerges: if `P` calls `Q`, `Q` is guaranteed to finish and return before `P` does. This "last-called, first-returned" chronology aligns seamlessly with the **Last-In, First-Out (LIFO)** nature of a stack data structure. Consequently, computers use a **runtime stack** to manage procedure call states.

### 2.2 Stack Memory Layout and Direction

From a machine-level perspective, the stack is not a special hardware chip — it is simply an ordinary region of main memory (DRAM). However, in the x86-64 architecture, it follows two counterintuitive yet vital conventions:
- **Grows Toward Lower Addresses**: The "bottom" of the stack sits at a high memory address. As data is pushed onto the stack, it extends downward toward lower addresses, meaning the active "top" of the stack actually resides at the **lowest memory address**.
- **The Stack Pointer `%rsp`**: The CPU dedicates register `%rsp` to hold the **memory address of the current top element** of the stack.

> **Visualizing the Stack**: When drawing stack diagrams, we conventionally place high addresses at the top (the stack bottom) and low addresses at the bottom (the stack top). Therefore, "pushing" extends the stack downward in diagrams — corresponding to **decrementing** `%rsp` — while "popping" shrinks it upward, corresponding to **incrementing** `%rsp`.

### 2.3 Push and Pop Instructions

x86-64 provides two dedicated instructions for stack manipulation (the `q` suffix stands for quadword, meaning 8-byte/64-bit data; in 64-bit mode, stack pushes and pops must occur in 8-byte increments):

1. **`pushq Src` (Push onto stack)**
   - Step 1: Read the value from the source operand `Src` (which can be a register or an immediate value).
   - Step 2: **Decrement `%rsp` by 8**, carving out 8 bytes of new space toward lower addresses.
   - Step 3: Write the read value into the new memory address currently pointed to by `%rsp`.
2. **`popq Dest` (Pop from stack)**
   - Step 1: Read 8 bytes of data from the memory address currently pointed to by `%rsp`.
   - Step 2: **Increment `%rsp` by 8**, reclaiming those 8 bytes of space.
   - Step 3: Store the read data into the destination register `Dest`.

> **Under the Hood: Logical Deallocation vs. Physical Erasure**
> When executing `popq`, the hardware does not zero out the old data in memory — it simply moves `%rsp` up by 8 bytes. Once the stack pointer moves past that region, that memory is no longer considered part of the active stack, and subsequent push operations will simply overwrite it.

---

## 3. Control Transfer: How `call` and `ret` Work Together

The core principle of control transfer is simple: **before jumping to execute a subroutine, you must leave a breadcrumb trail back home on the stack**. This breadcrumb is the **Return Address** — the memory address of the instruction immediately following the `call` instruction.

- **`call Label` (Procedure Call)**:
  1. Pushes the **return address** onto the stack (equivalent to decrementing `%rsp` by 8 and writing the return address to the top of the stack).
  2. Updates the instruction pointer register `%rip` (the program counter) to point to the first instruction of the target function `Label`.
- **`ret` (Procedure Return)**:
  1. Pops 8 bytes from the top of the stack (equivalent to reading the return address at the top of the stack and incrementing `%rsp` by 8).
  2. Loads that popped return address into `%rip`, resuming execution at the caller's next instruction.

> **Note**: In disassembled code, you may occasionally see `rep; ret` (or `repz ret`). This is a padding byte inserted by compilers to work around an old branch-prediction hardware quirk in early AMD processors. Its logical behavior is identical to a standard `ret`, so you can safely ignore the `rep;` prefix when reading assembly.

### Walkthrough: `multstore` Calling `mult2`

Let's trace the control flow and stack changes step by step using a C snippet and its disassembled output (memory addresses are simplified for demonstration):

```c
void multstore(long x, long y, long *dest) {
    long t = mult2(x, y);
    *dest = t;
}

long mult2(long a, long b) {
    long s = a * b;
    return s;
}
```

Corresponding assembly code:
```assembly
0000000000400540 <multstore>:
  400540: push   %rbx             # Save %rbx
  400541: mov    %rdx, %rbx       # Save argument dest
  400544: call   400550 <mult2>   # Call mult2(x, y)
  400549: mov    %rax, (%rbx)     # Write return value to *dest
  40054c: pop    %rbx             # Restore %rbx
  40054d: ret                     # Return

0000000000400550 <mult2>:
  400550: mov    %rdi, %rax       # Move a into %rax
  400553: imul   %rsi, %rax       # Compute a * b
  400557: ret                     # Return
```

**Execution Timeline Breakdown:**

1. **Right Before the Call**: `%rip` points to `0x400544` (the `callq` instruction). Assume the stack pointer `%rsp` is currently `0x120`.
2. **Executing `callq 400550`**:
   - The CPU knows the `callq` instruction is 5 bytes long, meaning the next instruction (the return address) sits at `0x400549`.
   - `%rsp` is decremented by 8 to `0x118`, and the return address `0x400549` is written to memory at `0x118`.
   - `%rip` is set to `0x400550`, and the CPU begins executing `mult2`.
3. **Executing Inside `mult2`**: After performing the multiplication, `%rip` advances to `0x400557` (the `retq` instruction). Throughout this time, `%rsp` remains at `0x118`.
4. **Executing `retq`**:
   - The CPU reads the return address `0x400549` from `%rsp` (`0x118`) and simultaneously increments `%rsp` by 8 back to `0x120`.
   - `%rip` is set to `0x400549`, bringing execution cleanly back to `mov %rax, (%rbx)` inside `multstore`.

---

## 4. Passing Data: Linux x86-64 ABI Rules

In legacy 32-bit systems (IA32), all function arguments had to be passed through the memory stack. On modern processors, however, accessing registers is vastly faster than accessing memory. Consequently, the Linux x86-64 ABI dictates that **registers are the primary mechanism for passing arguments and return values**.

### 4.1 Argument and Return Value Register Mapping

For integer or pointer arguments, the mapping rules are as follows:

| Item Passed | Register / Storage Location | Notes |
| :--- | :--- | :--- |
| 1st Argument | `%rdi` | Use `%edi` for 32-bit values |
| 2nd Argument | `%rsi` | Use `%esi` for 32-bit values |
| 3rd Argument | `%rdx` | Use `%edx` for 32-bit values |
| 4th Argument | `%rcx` | Use `%ecx` for 32-bit values |
| 5th Argument | `%r8` | Use `%r8d` for 32-bit values |
| 6th Argument | `%r9` | Use `%r9d` for 32-bit values |
| 7th+ Arguments | **Stack (Memory)** | Pushed onto the top of the caller's stack frame before the call (Arg 7 sits at the top) |
| **Return Value** | **`%rax`** | Use `%eax` for 32-bit return values |

Note: Floating-point arguments use a separate set of vector registers, `%xmm0`–`%xmm7`, which are omitted here for brevity.

### 4.2 The Foundation of Cross-Module Interoperability

In our earlier `multstore` example, when the compiler generated machine code for `mult2`, it simply assumed the first argument `a` was already in `%rdi`, the second argument `b` was in `%rsi`, and placed the product into `%rax`. As long as every compiler strictly adheres to this ABI standard, a function compiled from C can seamlessly call a function written in hand-coded assembly or C++.

---

## 5. Managing Memory: Stack Frames

When a function's local data cannot fit entirely in registers — or when local variables must have a valid memory address — the program carves out a dedicated region on the runtime stack for that specific call, known as a **Stack Frame**.

### 5.1 Anatomy of a Stack Frame

A complete stack frame (running from high addresses to low addresses) generally consists of the following sections (allocated on demand, so not every frame contains all of them):

```text
+-----------------------------------+  <-- High Addresses (Caller's Stack Frame)
| Arguments 7, 8, ... (Args 7+)     |  [Optional] Stored by caller if > 6 args
| Return Address                    |  Automatically pushed by call
+===================================+  <-- Current Function Stack Frame Boundary
| Saved Frame Pointer (Saved %rbp)  |  [Optional] Saved only if frame pointer is used
| Saved Registers                   |  [Optional] Follows register-saving conventions
| Local Variables                   |  [Optional] Arrays, structs, or address-taken vars
| Argument Build Area               |  [Optional] Holds Args 7+ when calling another function
+-----------------------------------+  <-- %rsp points here (Low Address, Stack Top)
```

- **The Current Role of the Frame Pointer (`%rbp`)**: Historically, compilers used `%rbp` as a fixed anchor pointing to the base of the current stack frame while `%rsp` tracked the top. In modern x86-64 code, compilers can determine the exact number of stack bytes a function needs at compile time, allowing them to access all local variables via fixed offsets from `%rsp`. As a result, **`%rbp` has become optional** and is freed up for use as a general-purpose register (it is typically only enabled in special cases where stack size cannot be determined at compile time, such as functions using **variable-length arrays**).

### 5.2 Case Study: Why Local Variables Must Live on the Stack

Consider the following `call_incr` example, which uses the address-of operator (`&`):

```c
long incr(long *p, long val) {
    long x = *p;
    long y = x + val;
    *p = y;
    return x;
}

long call_incr() {
    long v1 = 15213;
    long v2 = incr(&v1, 3000);
    return v1 + v2;
}
```

Inside `call_incr`, the address of `v1` is taken via `&v1`. Because **registers do not have memory addresses**, the compiler cannot keep `v1` in a register — it must allocate `v1` in a memory stack frame.

Let's examine the assembly generated for `call_incr`:
```assembly
call_incr:
  subq   $16, %rsp          # 1. Allocate 16 bytes on the stack (16 bytes used for alignment even though long is 8 bytes)
  movq   $15213, 8(%rsp)    # 2. Store v1 = 15213 at memory address (%rsp + 8)
  movl   $3000, %esi        # 3. Set 2nd arg val = 3000 (32-bit mov automatically zeros upper 32 bits, yielding shorter encoding)
  leaq   8(%rsp), %rdi      # 4. Compute address (%rsp + 8) and store in %rdi as 1st arg (&v1)
  call   incr               # 5. Call incr(&v1, 3000); upon return, %rax holds v2 (15213) and v1 on stack is now 18213
  addq   8(%rsp), %rax      # 6. Read updated v1 (18213) from stack and add to %rax, yielding 33426
  addq   $16, %rsp          # 7. Deallocate the 16 bytes on the stack so %rsp points back to the return address
  ret                       # 8. Pop return address and jump back to caller
```

> **Crucial Detail**: `subq $16, %rsp` and `addq $16, %rsp` must be strictly symmetrical. The `ret` instruction always assumes `%rsp` points directly to the return address; if `%rsp` isn't restored before returning, the CPU will treat ordinary stack data as an instruction address and crash immediately.

---

## 6. Register Saving Conventions (The ABI Contract)

The CPU has only 16 general-purpose registers, and every function shares this single pool of hardware resources. Imagine a scenario where function `yoo` stores an important value in `%rdx` and then calls `who`; during execution, `who` also uses `%rdx` and overwrites it. When `who` returns to `yoo`, `yoo`'s original value in `%rdx` has been clobbered!

To prevent functions from trampling on each other's data, the ABI establishes **Register Saving Conventions**, dividing registers into two camps:

1. **Caller-Saved Registers**
   - **Members**: `%rax`, `%rdi`, `%rsi`, `%rdx`, `%rcx`, `%r8`, `%r9`, `%r10`, `%r11` (9 registers in total, covering the return value, arguments, and two temporary registers).
   - **The Contract**: The callee is free to **modify these registers at will** without hesitation. Therefore, if the caller wants to preserve the values in any of these registers across a function call, **the caller must save them onto its own stack frame before executing `call`**.
2. **Callee-Saved Registers**
   - **Members**: `%rbx`, `%r12`, `%r13`, `%r14`, `%rbp` (5 registers in total).
   - **The Contract**: These registers are "protected." If the callee wants to use any of them, **it must first push their original values onto the stack at the start of the function, and pop/restore them before returning**. If the callee doesn't touch them, no action is needed.
3. **Special Register `%rsp`**: Functionally also callee-saved; the callee must guarantee that `%rsp` upon return matches its exact value upon function entry (right after `call` completed).

### Walkthrough: How `call_incr2` Preserves Data Across a Call

Let's modify `call_incr` slightly so that it takes an argument `x` and returns `x + v2` after calling `incr`:

```c
long call_incr2(long x) {
    long v1 = 15213;
    long v2 = incr(&v1, 3000);
    return x + v2;
}
```

**The Dilemma**: When entering `call_incr2`, argument `x` arrives in `%rdi`. However, to call `incr(&v1, 3000)`, we must place `&v1` into `%rdi` as the first argument, which will overwrite `x`! Yet we still need `x` for the addition after `incr` returns. Where should we stash it?

**The Solution**: Use a callee-saved register like `%rbx`! Let's look at the compiler-generated assembly:

```assembly
call_incr2:
  pushq  %rbx               # 1. Honor the contract: save the caller's original %rbx onto the stack
  subq   $16, %rsp          # 2. Allocate 16 bytes of local stack space
  movq   %rdi, %rbx         # 3. Safe keeping: move argument x into %rbx (we trust incr won't clobber %rbx)
  movq   $15213, 8(%rsp)    # 4. Initialize v1 = 15213 on the stack
  movl   $3000, %esi        # 5. Prepare 2nd argument 3000
  leaq   8(%rsp), %rdi      # 6. Prepare 1st argument &v1 (safely overwriting %rdi now)
  call   incr               # 7. Call incr; upon return, %rax = v2
  addq   %rbx, %rax         # 8. Add safely preserved x (in %rbx) to v2
  addq   $16, %rsp          # 9. Deallocate the 16 bytes of local stack space
  popq   %rbx               # 10. Fulfill the contract: restore original %rbx in reverse push order
  ret                       # 11. Return
```

Notice the strict "parentheses matching" symmetry between steps 1–2 and steps 9–10: `%rbx` was pushed first, so it must be popped last, embodying the strict LIFO discipline of the stack.

---

## 7. Putting It All Together: How Recursion Works Under the Hood

Beginners often view recursion as a mysterious form of "magic" — a function calls itself, yet local variables and arguments never collide across calls. Once you understand stack frames and register-saving conventions, you'll realize that **compilers don't need any special machinery for recursion** — it works naturally out of the box.

### Recursive Example: `pcount_r` (Population Count of 1-Bits)

```c
long pcount_r(unsigned long x) {
    if (x == 0)
        return 0;
    else
        return (x & 1) + pcount_r(x >> 1);
}
```

Its assembly code looks like this:
```assembly
pcount_r:
  movl   $0, %eax      # Pre-set return value to 0 (handles base case x == 0)
  testq  %rdi, %rdi    # Test whether argument x is 0
  je     .L6           # If x == 0, jump straight to the end and return 0
  pushq  %rbx          # Push caller's %rbx onto the stack
  movq   %rdi, %rbx    # Copy current frame's x into %rbx
  andl   $1, %ebx      # Compute current frame's (x & 1) and keep it in %rbx
  shrq   %rdi          # Logical right-shift %rdi by 1 (x >> 1) as arg for next recursive call
  call   pcount_r      # Recursively call itself!
  addq   %rbx, %rax    # After recursive call returns, add current (x & 1) to returned %rax
  popq   %rbx          # Pop and restore caller's %rbx
.L6:
  rep; ret             # Return
```

### Why Does Recursion Work Flawlessly?

1. **Every Call Gets an Independent Instantiation**: Each execution of `call pcount_r` carves out a brand-new stack frame holding that specific invocation's return address and saved `%rbx`. Even if 64 recursive calls are active simultaneously, each level's `(x & 1)` sits safely isolated in its own stack frame without interfering with any other level.
2. **A Chain of Trust**: The current frame stores `(x & 1)` in `%rbx` and confidently calls the next level of `pcount_r`. Because every level strictly executes `pushq %rbx` and `popq %rbx`, the current level's `%rbx` is guaranteed to remain intact when the recursive call returns.
3. **Mutual Recursion Works the Exact Same Way**: Even when `P` calls `Q` and `Q` calls `P` (mutual recursion), the underlying mechanism is 100% identical — no special handling is required.

> **Engineering Warning: Stack Overflow**
> Every recursive call consumes stack space. If recursion lacks a proper base case (infinite recursion) or recurses too deeply, the stack pointer `%rsp` will keep expanding toward lower addresses until it breaches the memory limit set by the OS, triggering a **Stack Overflow** exception and crashing the program. This is one of the primary reasons why performance-critical code or algorithms with unbounded depth often favor iterative loops over recursion.

---

## 8. Summary

1. **The Stack Is the Natural Backbone for Procedures**: Growing toward lower addresses (with `%rsp` pointing to the top), the stack's LIFO behavior matches the "last-called, first-returned" lifecycle of function calls.
2. **Control Transfer Relies on Stack-Stored Return Addresses**: `call` pushes the address of the next instruction onto the stack and jumps; `ret` pops that address off the top of the stack and jumps back.
3. **Data Passing Prioritizes Registers**: Under the Linux x86-64 ABI, the first 6 integer/pointer arguments use `%rdi, %rsi, %rdx, %rcx, %r8, %r9` in order, with overflow arguments passed on the stack; return values go into `%rax`.
4. **Local Memory Is Allocated on Demand**: Only variables whose addresses are taken or that don't fit in registers are placed in a stack frame. Compilers allocate space at entry via `subq $N, %rsp` and release it at exit via `addq $N, %rsp`. The `%rbp` frame pointer is reserved for special cases like variable-sized stack allocations.
5. **Register Contracts Enable Modularity**: Caller-saved registers can be freely overwritten by callees; callee-saved registers (`%rbx, %r12–%r14, %rbp`) must be pushed before modification and restored before returning.
6. **Recursion Needs No Special Hardware Support**: By isolating each call's state in its own stack frame alongside register-saving conventions, standard procedure-call mechanics effortlessly support both direct and mutual recursion.
