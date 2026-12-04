# Program Performance Optimization

In everyday programming, we usually focus first on **correctness** and **algorithmic complexity**. In real-world systems, however, even after choosing a solid algorithm, differences in how code is written, how the compiler behaves, and how underlying hardware executes instructions can still produce speedups — or slowdowns — of several times or even tens of times.

This tutorial helps beginners build a **self-contained** mental model of performance optimization: not only knowing *how* to modify code ("knowing what"), but also understanding *why* a change works, *why* the compiler didn't do it automatically, and *what actually happens inside the hardware* ("knowing why").

---

## 1. Core Concepts and a Layered Perspective on Performance Optimization

### 1.1 Why Constant Factors Matter Alongside Big- $O$ Complexity

In algorithm analysis, we commonly use asymptotic complexity (such as $O(N) \text{ vs. } O(N \log N)$) to describe growth trends as input size increases. Asymptotic complexity often dominates for sufficiently large data sizes, yet **constant factors** are just as important to keep in mind:
- Differences in code expression or memory access patterns alone can cause up to a **10x** performance gap (or even more under specific vectorization optimizations).
- Performance optimization requires a **multi-layered** view: algorithms, data structures, function calls, loop structure, and how the program is compiled and executed on modern processors and memory systems.
- Optimization should **not sacrifice modularity, readability, or generality** — avoid making code hard to maintain just to save a few instructions, and avoid tightly coupling code to a specific processor generation unless there is a clear, controllable performance payoff.

### 1.2 Layered Optimization Strategy: "Help the Compiler" First, Then "Align with the Hardware"

Effective performance optimization typically follows a clear, layered progression:
1. **Eliminate obvious inefficiencies and hidden algorithmic traps**: Avoid code that looks harmless on the surface but hides high complexity (such as repeatedly scanning a string inside a loop condition).
2. **Write "compiler-friendly" code**: Understand what optimizing compilers can and cannot do, steer clear of "optimization blockers," and let the compiler translate high-level code into high-quality machine instructions smoothly.
3. **Exploit hardware parallelism and control-flow efficiency**: After removing basic redundancies, organize computations around modern processor features like superscalar execution, pipelining, and branch prediction.

### 1.3 Capabilities and Boundaries of Optimizing Compilers

Modern optimizing compilers (such as `gcc` with `-O1` or `-O2`) are very good at low-level mechanical transformations:
- **What compilers do well**: Register allocation, instruction selection and scheduling (reordering instructions to reduce stalls), dead-code elimination, local common subexpression elimination, and replacing constant multiplications/divisions with shifts or additions.
- **What compilers usually do not do**: They generally **do not improve an algorithm's asymptotic complexity** for you (for example, turning an $O(N^2)$ algorithm into $O(N)$).

Why does a compiler sometimes seem to spot an optimization opportunity yet leave the code untouched? Because it is bound by strict **correctness guarantees** and **incomplete information**:
- **The golden rule — never change observable program behavior**: An optimized program must produce the same observable behavior as the unoptimized program for all valid inputs (unless non-standard or relaxed rules are explicitly enabled). Even if a "hazardous case" rarely happens on typical inputs, if it could change behavior in an edge or pathological case, the compiler must stay conservative.
- **Limited analysis scope**: Whole-program analysis across many files is expensive. Most classic optimizations focus on a single function; newer versions of `gcc` can perform some interprocedural analysis within a single file, but calls across separate translation units still lack full visibility.
- **Insufficient static information**: At compile time, the compiler does not see full runtime inputs or the exact runtime behavior of certain external symbols or dynamic libraries. When facing uncertainty, the compiler's safe fallback is **not to optimize**.

Among all constraints, two issues most frequently stymie compilers and are known as **optimization blockers**:
1. **Procedure calls with potential side effects**
2. **Memory aliasing**

---

## 2. General Foundational Optimizations: Eliminating Redundant and Costly Work

The optimizations below are foundational techniques that are usually worthwhile regardless of compiler or processor. In many cases, the compiler performs part of this work automatically, but understanding the mechanics helps you write cleaner code that does not block optimization.

### 2.1 Code Motion

**Motivation and definition**: If a computation **produces the exact same result on every iteration** of a loop, recomputing it inside the loop is pure waste. **Code motion** moves such computations outside the loop so they run once, and the loop reuses the result.

#### Example A: Precomputing a 2D Row Index

Suppose we write elements from a 1D array `b` into row `i` of a 2D matrix `a` (stored in row-major order with `n` elements per row):

```c
/* Before optimization: n * i is computed on every inner iteration */
void set_row_v1(double *a, double *b, long i, long n) {
    long j;
    for (j = 0; j < n; j++) {
        a[n * i + j] = b[j];
    }
}

/* After optimization: hoist the loop-invariant expression n * i outside the loop */
void set_row_v2(double *a, double *b, long i, long n) {
    long j;
    long ni = n * i;
    for (j = 0; j < n; j++) {
        a[ni + j] = b[j];
    }
}
```

In this loop, `n` and `i` do not change during the `j` loop, making `n * i` **loop-invariant**. At `-O1` and higher, `gcc` can typically recognize this array access pattern and perform similar code motion.

#### Example B: Classic Pitfall — Calling `strlen` in a Loop Condition Causing an $O(N^2)$ Disaster

Beginners often write a function like the following to convert uppercase letters in a string to lowercase:

```c
/* Hidden performance trap: calls strlen(s) on every iteration */
void lower1(char *s) {
    size_t i;
    for (i = 0; i < strlen(s); i++) {
        if (s[i] >= 'A' && s[i] <= 'Z') {
            s[i] -= ('A' - 'a');
        }
    }
}
```

**Cause-and-effect analysis**:
- In C, strings end with a null terminator `'\0'`. The only way for `strlen(s)` to determine string length is to scan from the beginning until it hits `'\0'`, giving a single `strlen` call linear time complexity $O(N)$.
- In the `for` loop, the test condition `i < strlen(s)` **runs on every iteration**. For a string of length $N$, the loop runs about $N$ times, calling `strlen` roughly $N$ times over scan lengths of about $N, N-1, \dots, 1$. The total number of operations is roughly $\frac{N(N+1)}{2}$, degrading the time complexity to **$O(N^2)$**!
- When $N = 500{,}000$ (just half a million characters), execution can take hundreds of seconds; moving `strlen(s)` outside the loop reduces complexity to **$O(N)$**, typically finishing in a fraction of a second.

```c
/* Optimized: hoist strlen outside the loop to avoid repeated linear scans */
void lower2(char *s) {
    size_t i;
    size_t len = strlen(s);
    for (i = 0; i < len; i++) {
        if (s[i] >= 'A' && s[i] <= 'Z') {
            s[i] -= ('A' - 'a');
        }
    }
}
```

**Why doesn't the compiler automatically hoist `strlen(s)` out of the loop?**
1. **Function calls are treated as "black boxes"**: Compilers generally assume a called function might have **side effects** (such as modifying global state or counters) or depend on external state so repeated calls return different values. Even if the loop body only changes letter case in `s[i]` and not `'\0'`, the compiler cannot easily rule out side effects or custom `strlen` behavior.
2. **Linking and symbol-interposition uncertainty**: C programs are compiled across separate translation units and linked together, and symbols can sometimes be overridden or dynamically bound. The compiler cannot safely assume a call is free of side effects.

> **Practical tip**: For short functions in the same file, enabling `-O1` may let the compiler see inside via **inlining**. For calls across files or functions with potential side effects / black-box semantics, **explicitly applying code motion** is much more reliable.

### 2.2 Strength Reduction

**Motivation and definition**: Different arithmetic operations have different hardware costs (for example, division and multiplication are typically heavier than addition and bit shifts). **Strength reduction** replaces more expensive operations with cheaper equivalents.

- **Constant multiplication/division to shifts and additions**: Multiplying by $16$ ($2^4$), for instance, corresponds to a left shift by 4 bits (`x << 4`). Compilers routinely perform such replacements for constant factors.
- **Turning a loop's multiplication sequence into iterative additions**: When traversing an entire $n \times n$ matrix row by row, the starting offset of each row is $0, n, 2n, 3n, \dots$. Instead of multiplying `n * i` on every outer iteration, we can initialize `ni = 0` and add `ni += n` at the end of each outer iteration:

```c
/* Convert the outer loop's multiplication sequence into iterative addition */
long ni = 0;
for (i = 0; i < n; i++) {
    for (j = 0; j < n; j++) {
        a[ni + j] = b[j];
    }
    ni += n;
}
```

Because `i` increments by `1` each time, `n * i` advances by a fixed stride `n`, making addition a clean and efficient alternative in many contexts.

### 2.3 Common Subexpression Elimination

**Motivation and definition**: If part of an expression is evaluated multiple times and the relevant variables have not changed in between, we can compute it once into a temporary variable and reuse it instead of repeating the work.

**Example: Summing the four neighbors of a pixel in a 2D grid**
Suppose a 2D grid of width `n` is flattened into a 1D array `val` in row-major order, and our current position is `(i, j)`:

```c
/* Style 1: write all four indices directly, which can invite repeated multiplications */
long up    = val[(i - 1) * n + j];
long down  = val[(i + 1) * n + j];
long left  = val[i * n + j - 1];
long right = val[i * n + j + 1];
long sum   = up + down + left + right;

/* Style 2: compute the common subexpression i * n + j once, then offset by n or 1 */
long inj   = i * n + j;
long up    = val[inj - n];
long down  = val[inj + n];
long left  = val[inj - 1];
long right = val[inj + 1];
long sum   = up + down + left + right;
```

**Cause and effect**: In the original version, if the compiler does not fold `(i - 1) * n`, `(i + 1) * n`, and `i * n` together, it may emit multiple multiplications. Factoring out `inj = i * n + j` makes the intent clearer and helps the compiler keep a single core multiplication while locating neighbors via simple additions and subtractions.

---

## 3. Optimization Blocker 1: Memory Aliasing

### 3.1 What Is Memory Aliasing?

**Memory aliasing** occurs when **two or more pointers (or memory reference expressions) point to the same memory address**.

Because C allows flexible pointer arithmetic and direct memory access, memory aliasing happens easily. If a compiler cannot prove that two pointers do not overlap, it must assume **they might alias**.

### 3.2 How Aliasing Slows Down a Loop: The `sum_rows1` Case

Consider this function, which computes the sum of each row of an $n \times n$ matrix `a` and stores the results in a 1D array `b`:

```c
/* Without eliminating memory aliasing: the inner loop reads and writes b[i] repeatedly */
void sum_rows1(double *a, double *b, long n) {
    long i, j;
    for (i = 0; i < n; i++) {
        b[i] = 0;
        for (j = 0; j < n; j++) {
            b[i] += a[i * n + j];
        }
    }
}
```

**Why can't the inner loop simply accumulate in a register and write back to `b[i]` at the end?**
Suppose `n = 3`, `a` has 9 elements `{0, 1, 2, 4, 8, 16, 32, 64, 128}`, and `b` points to `a + 3` (so `b[0]` aliases `a[3]`). When `i = 0`, the inner loop only reads `a[0..2]` and writes `b[0] = 3` (overwriting `a[3]`); then on the next row (`i = 1, j = 0`), reading `a[1 * 3 + 0]` (`a[3]`) sees `3` instead of the original `4`, changing the final result!

To strictly preserve C semantics, the compiler cannot safely keep the running sum in a register and skip memory writes; instead, it performs memory reads and writes on `b[i]` on every inner iteration, adding extra memory traffic.

### 3.3 Solution: Accumulate in a Local Temporary Variable

If we introduce an explicit local variable `val` to accumulate inside the loop and assign it to `b[i]` once the inner loop finishes:

```c
/* Optimized: accumulate into local variable val (kept in a register) */
void sum_rows2(double *a, double *b, long n) {
    long i, j;
    for (i = 0; i < n; i++) {
        double val = 0;
        for (j = 0; j < n; j++) {
            val += a[i * n + j];
        }
        b[i] = val;
    }
}
```

**Why does this work?**
The local variable `val` is not shared via external pointer aliases, so the compiler can confidently keep `val` in a CPU register across iterations. The inner loop only reads matrix elements and updates the register, writing the final value to `b[i]` once at the end and significantly reducing inner-loop memory writes.

---

## 4. Modern CPUs and Instruction-Level Parallelism (ILP)

Once obvious redundant work and memory write-back bottlenecks are removed, can the program go even faster? Answering that requires understanding how modern processors execute instructions.

### 4.1 Performance Metric: CPE (Cycles Per Element)

When analyzing loops or array/vector routines, measuring time in seconds is often less intuitive because it depends on clock speed (such as 2 GHz vs. 3 GHz). In low-level tuning, we often track **CPE (Cycles Per Element)** — clock cycles spent per element processed.

For a linear workload of size $n$, total execution time in clock cycles can be approximated as:

$$T = \text{CPE} \times n + \text{Overhead}$$

where:
- $\text{Overhead}$ is fixed work independent of input size $n$ (such as loop setup and function prologue/epilogue);
- $\text{CPE}$ is the linear slope with respect to $n$, representing the average number of clock cycles required for each additional element. A lower $\text{CPE}$ means higher loop throughput efficiency.

### 4.2 Superscalar Processors and Pipelined Functional Units

Modern processors (mainstream x86 designs since the mid-to-late 1990s and most contemporary CPUs) widely use **superscalar** and **out-of-order execution** architectures:
- **Superscalar**: The processor can issue and execute multiple instructions in a single clock cycle.
- **Dynamic scheduling / out-of-order execution**: The instruction control unit fetches and decodes instructions ahead, identifies operations that do not depend on one another, dispatches them early to free functional units, and retires results in program order — extracting **instruction-level parallelism (ILP)**.
- **Pipelining**: Many functional units (such as integer multipliers and floating-point units) are divided into pipeline stages. Much like an assembly line, as one operation moves into stage 2, a new operation can enter stage 1, overlapping work across cycles.

### 4.3 Two Hardware Performance Bounds: Latency Bound and Throughput Bound

Hardware capabilities set two fundamental ceilings on loop performance:

1. **Latency bound**:
   The number of clock cycles from when an instruction starts executing until its result is ready is its **latency**. If a loop has a **serial data-dependency chain** — where iteration $k$ must wait for the result of iteration $k-1$ before starting — each iteration takes at least the full latency, capping performance at the latency bound.
2. **Throughput bound**:
   The maximum number of instructions of a given class the hardware can start per clock cycle (determined by functional unit count and issue width; when expressed in "cycles per element," if at most $U$ such operations can execute per cycle, the throughput bound is roughly $\frac{1}{U}$ cycles/element). This is a hardware resource ceiling that cannot be exceeded even with zero data dependencies.

Consider a classic vector reduction benchmark (summing `+` or multiplying `*` an array of length $n$ across types like `int`, `long`, `float`, and `double`):
- An unoptimized wrapper calling functions and checking bounds on every iteration might take around **20 cycles/element**;
- Enabling `-O1` can bring it down to roughly **10 cycles/element**;
- After removing per-iteration function calls, eliminating redundant bounds checks, and accumulating in a local variable (the `combine4` approach), many operations quickly approach their **latency bound** (for example, on typical test hardware, a single serial dependency chain takes about 1 cycle/element for a latency-1 operation, ~3 cycles for latency-3, and ~5 cycles for latency-5).

### 4.4 Loop Transformations: Breaking Dependency Chains to Approach the Throughput Bound

Once a loop hits the latency bound, how can we push $\text{CPE}$ lower? The key is **breaking serial data-dependency chains** so multiple functional units stay busy at once.

#### (1) Loop Unrolling

Process multiple elements per loop iteration (for example, stride 2 handling `d[i]` and `d[i+1]`), followed by a cleanup loop for any remaining elements fewer than the unroll factor.

- **Benefits**: Reduces loop index increments, branch tests, and jumps, lowering loop control overhead.
- **Limitations**: If the accumulation remains strictly serial (such as combining `x` with `d[i]`, then combining that result with `d[i+1]`), **the data-dependency chain is still a single line**, so **plain loop unrolling usually cannot break past the latency bound**.

#### (2) Reassociation

Changing parenthesization alters the structure of the data-dependency graph. For instance, on each iteration we might first compute `d[i] OP d[i+1]` and then combine it with the accumulator `x`:

```c
/* Illustration: change associativity so adjacent pairs can be combined earlier in parallel */
x = x OP (d[i] OP d[i + 1]);
```

- **A crucial difference between integer and floating-point arithmetic**:
  - Integer addition and multiplication are associative modulo $2^w$, so changing grouping generally does not alter the mathematical result;
  - **Floating-point arithmetic is not strictly associative**! Because floating-point significands have finite precision, each operation can introduce **rounding error**, and different grouping orders can even differ in overflow or underflow — so `(a + b) + c` and `a + (b + c)` can produce slightly different results.
  - For this reason, **compilers do not reassociate floating-point expressions by default**; if you use reassociation on floating-point code, you must verify that rounding differences are acceptable for your accuracy requirements.

#### (3) Separate Accumulators

Using **$K$ independent accumulator variables** (such as `acc0` and `acc1`) inside a loop unrolled by a factor of **$L$** (typically with $L$ a multiple of $K$) is a straightforward and effective way to break serial dependency chains. Each accumulator forms its own dependency chain, and we combine them once the loop finishes.

```c
/* Illustration: 2 separate accumulators (K=2), unrolled by 2 elements per iteration (L=2).
 * Assumes length >= 0 and OP is an associative/commutative reduction (such as + or *). */
data_t acc0 = IDENT;
data_t acc1 = IDENT;
long i;
long limit = length - 1;

for (i = 0; i < limit; i += 2) {
    acc0 = acc0 OP d[i];
    acc1 = acc1 OP d[i + 1];
}
/* Handle any trailing element */
for (; i < length; i++) {
    acc0 = acc0 OP d[i];
}
*dest = acc0 OP acc1;
```

**Why does this work?**
Because `acc0` and `acc1` do not depend on each other, the hardware can interleave both dependency chains across pipelines and functional units, amortizing a single chain's latency across parallel chains and driving $\text{CPE}$ from the latency bound down toward the **throughput bound**.

**Generalization and practical caveats**:
- You can generalize to unroll factor $L$ and $K$ parallel accumulators (with $L$ a multiple of $K$).
- **Diminishing returns and upper limits**: Once $K$ is large enough to saturate the execution units, increasing $K$ or $L$ further will not beat the hardware throughput bound and may increase register pressure or code size.
- **Short-array overhead**: Loop setup and cleanup code can add overhead when arrays are very short.

#### (4) SIMD Vector Instructions (e.g., AVX2)

Separate accumulators are still **scalar** optimizations — each arithmetic instruction operates on one data element at a time. Modern x86 processors also provide wide vector registers (such as 256-bit `YMM` registers in AVX2, or even wider vector registers). With **SIMD (Single Instruction, Multiple Data)** instructions, **a single instruction performs the same operation on multiple data elements simultaneously** (such as adding or multiplying multiple single- or double-precision floats at once).

- **Advantages**: Can push $\text{CPE}$ below the scalar throughput bound, delivering major speedups in image processing, audio/video, signal processing, and scientific computing.
- **Trade-offs**: Hand-written vector intrinsics or target-specific vector extensions reduce **portability and readability** and require instruction-set support on the target CPU.

---

## 5. Branches and Branch Prediction

Loops contain not only arithmetic but also control-flow jumps. Conditional branches are another major performance hazard in pipelined processors.

### 5.1 The Challenge of Branches

The instruction control unit fetches and decodes instructions ahead from the instruction cache to keep execution units fed. When it encounters a **conditional branch** (such as a loop termination check or an `if` condition), it cannot know with certainty before the condition resolves whether execution will take the jump (**branch taken**) or fall through to the next instruction (**branch not-taken**).

### 5.2 Branch Prediction and the Cost of Misprediction

Modern processors rely on **branch prediction** and **speculative execution**:
- The processor guesses a branch direction based on historical patterns, fetches and executes instructions along that guessed path, and holds changes back from permanent architectural commit until verified.
- **Correct prediction**: Little or no penalty; the pipeline keeps flowing smoothly.
- **Branch misprediction**: When the guess turns out wrong, the processor must **invalidate/flush** speculatively executed instructions and pending updates along the wrong path, roll state back to the recovery point, and refill the pipeline from the right path. Flushing and refilling the pipeline costs multiple cycles and can create a noticeable bottleneck.

### 5.3 Common Scenarios and Mitigation Ideas

- **Final loop iterations**: In a loop, early iterations usually predict "stay in the loop" accurately, while exiting the loop at the end often triggers a misprediction.
- **Reducing unpredictable branches**: Avoid hard-to-predict branches inside hot loops when data is random or erratic. In certain cases, compilers or branchless coding idioms — such as **conditional moves** — can replace conditional jumps and avoid frequent pipeline flushes.

---

## 6. Practical Checklist for High-Performance Programming

To wrap up, here is a concise checklist you can apply in everyday engineering:

1. **Use compiler optimizations wisely and protect algorithmic complexity**: Enable appropriate optimization flags (such as `-O1` or `-O2`), and first make sure your algorithms and data structures do not hide high complexity (such as repeatedly calling a linear scan inside a loop).
2. **Write compiler-friendly code and avoid optimization blockers**:
   - Watch out for potential side effects and repeated function calls; hoist loop-invariant work and unnecessary calls out of loops.
   - Accumulate in **local temporary variables** inside loops to reduce repeated memory reads and writes caused by memory aliasing.
3. **Focus on innermost loops (hotspots)**: Programs typically spend most of their time in innermost loops, so prioritize optimization effort where execution concentrates.
4. **Exploit ILP and treat floating-point reassociation carefully**: Use loop unrolling and separate accumulators to break serial dependency chains; if reassociating floating-point operations, verify that rounding error and numerical stability remain within acceptable bounds.
5. **Minimize unpredictable branches and mind memory locality**: Avoid unpredictable branches in hot loops; in addition to computation and control flow, **cache locality** is a critical factor in real-world speed (which we will explore further in topics on memory hierarchies and caches).
6. **Use machine-specific optimizations judiciously**: Low-level techniques like SIMD vector instructions can offer huge speedups at the cost of some portability and simplicity — use them when profiling shows a real bottleneck and the payoff is clear.
