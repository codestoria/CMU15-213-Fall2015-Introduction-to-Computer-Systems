# Dynamic Memory Allocation: Basic Concepts and Implicit Free Lists

## 1. Introduction: Why Do We Need Dynamic Memory Allocation?

When writing software, we frequently encounter situations where the amount of memory a program needs cannot be determined until the program actually runs. For example, you might be reading an input file of unknown length or building a graph whose size depends on real-time user data.

A naive workaround is to hardcode a massive static array at compile time (e.g., `int data[1000000]`). However, this approach introduces two severe problems:
- **Wasted Resources:** If the actual input only contains 10 elements, 999,990 integers of memory sit idle and unavailable to other parts of the program.
- **Fragility:** If the input ever exceeds the hardcoded limit of 1,000,000 elements, the program either crashes or corrupts memory.

To solve this, programmers use **dynamic memory allocators** (such as `malloc` in C) to acquire and release virtual memory dynamically at **runtime**.

### Where Does This Memory Come From?

A dynamic memory allocator manages a specific region of a process's virtual address space known as the **heap**.

```text
+-----------------------------------+  High Addresses
|            User Stack             |  (Grows downward)
+-----------------------------------+
|                 |                 |
|                 v                 |
|                                   |
|                 ^                 |
|                 |                 |
+-----------------------------------+  <-- brk (Top of heap)
|          Heap (via malloc)        |  (Grows upward)
+-----------------------------------+
|     Uninitialized Data (.bss)     |
+-----------------------------------+
|      Initialized Data (.data)     |
+-----------------------------------+
|       Program Text (.text)        |
+-----------------------------------+  Low Addresses
```

For every running process, the operating system kernel maintains a pointer variable named `brk` (short for "break") that marks the top of the heap. The allocator views the heap as a collection of variable-sized **blocks**. Each block is a contiguous chunk of virtual memory that is in one of two states:
- **Allocated:** Currently reserved for and actively used by the application.
- **Free:** Available for future allocation requests.

### Two Types of Allocators

1. **Explicit Allocators:** The application must explicitly request memory *and* explicitly release it when finished.
   - *Examples:* `malloc` and `free` in C; `new` and `delete` in C++.
2. **Implicit Allocators (Garbage Collectors):** The application explicitly allocates memory, but the runtime environment automatically detects when a block is no longer reachable by the program and reclaims it behind the scenes.
   - *Examples:* Java, Python, Go, Lisp, and ML.

In this guide, we focus on **explicit memory allocation** in C to understand how memory allocators are engineered from the ground up.

---

## 2. The C `malloc` Package

The C standard library (`<stdlib.h>`) provides an explicit allocator through the following core functions:

- `void *malloc(size_t size)`:
  - **On success:** Returns a generic pointer (`void *`) to a memory block of *at least* `size` bytes. To prevent hardware alignment faults when storing multi-byte data types (such as `double` or 64-bit pointers), the returned address is strictly aligned to an **8-byte boundary** on 32-bit systems (x86) or a **16-byte boundary** on 64-bit systems (x86-64).
  - **Zero-size edge case:** If `size == 0`, the C standard leaves the result implementation-defined — `malloc` may return `NULL` or a unique pointer that can be safely passed to `free`.
  - **On failure:** If the system runs out of virtual memory, `malloc` returns `NULL` (`0`) and sets the global error variable `errno`.
- `void free(void *p)`:
  - Returns the block pointed to by `p` back to the pool of free memory.
  - **Strict Requirement:** The pointer `p` *must* be the exact pointer returned by a previous call to `malloc`, `calloc`, or `realloc`. Passing an offset pointer (e.g., `p + 1`) or freeing the same pointer twice causes undefined behavior and often corrupts the heap.
- **Related Functions:**
  - `calloc`: Allocates memory like `malloc`, but initializes every byte in the payload to zero.
  - `realloc`: Resizes a previously allocated block (either expanding or shrinking it, moving the data to a new block if adjacent space is unavailable).
  - `sbrk`: A low-level system interface used *internally* by the allocator to grow or shrink the heap by moving the kernel's `brk` pointer. Applications should never call `sbrk` directly alongside `malloc`.

### Practical C Example

```c
#include <stdio.h>
#include <stdlib.h>

void process_array(int n) {
    int i, *p;

    /* 1. Request a block of n integers (size must be specified in bytes) */
    p = (int *) malloc(n * sizeof(int));

    /* 2. Always verify that allocation succeeded before dereferencing */
    if (p == NULL) {
        perror("malloc failed");
        exit(1);
    }

    /* 3. Use the allocated memory block just like a standard array */
    for (i = 0; i < n; i++) {
        p[i] = i * 10;
    }

    /* 4. Explicitly return the block to the heap when finished */
    free(p);
}
```

---

## 3. Visual Model and Allocator Constraints

To analyze how an allocator operates internally, we use a simplified visual model throughout this guide:
- **Word-Addressed Memory:** Each square represents 1 **word** (4 bytes, the size of a standard `int`).
- **Color Coding:** Shaded squares represent **allocated words**, and white squares represent **free words**.

Consider how a 16-word heap evolves across a sequence of `malloc` and `free` calls:

```text
Initial Heap (16 free words):
[ ][ ][ ][ ][ ][ ][ ][ ][ ][ ][ ][ ][ ][ ][ ][ ]

1. p1 = malloc(4)  --> Allocates 4 words
[A][A][A][A][ ][ ][ ][ ][ ][ ][ ][ ][ ][ ][ ][ ]
 ^p1

2. p2 = malloc(5)  --> Allocates 5 words
[A][A][A][A][B][B][B][B][B][ ][ ][ ][ ][ ][ ][ ]
             ^p2

3. p3 = malloc(6)  --> Allocates 6 words
[A][A][A][A][B][B][B][B][B][C][C][C][C][C][C][ ]
                            ^p3

4. free(p2)        --> Releases the 5-word block B
[A][A][A][A][ ][ ][ ][ ][ ][C][C][C][C][C][C][ ]

5. p4 = malloc(2)  --> Places 2-word block D inside the freed space
[A][A][A][A][D][D][ ][ ][ ][C][C][C][C][C][C][ ]
             ^p4
```

### Why Is Writing an Allocator Challenging?

Designing a high-performance allocator is difficult because it must satisfy strict operational constraints:
- **Arbitrary Request Sequences:** Applications can issue any interleaved sequence of `malloc` and `free` requests. The allocator cannot predict the size or order of future requests.
- **Immediate Response:** When `malloc` is called, the allocator must find a block and return immediately. It cannot buffer or reorder requests to find an optimal packing strategy.
- **Free Memory Only:** New blocks can only be carved out of currently free memory.
- **Strict Alignment:** Every returned payload address must satisfy hardware alignment requirements (8-byte or 16-byte boundaries).
- **No Compaction Allowed:** Once a block is allocated, the allocator **cannot move it**. Because C exposes raw memory addresses via pointers, relocating an allocated block would break every pointer referencing that block in the application. Consequently, the allocator cannot slide allocated blocks together to eliminate gaps.

---

## 4. Performance Goals: Speed vs. Space

Under these constraints, an allocator strives to maximize two inherently conflicting metrics: **Throughput** and **Peak Memory Utilization**.

### 1. Throughput

Throughput measures speed — specifically, the number of completed requests (`malloc` and `free` calls) per unit of time.
- *Example:* If an allocator processes $5,000$ `malloc` calls and $5,000$ `free` calls in $10$ seconds, its throughput is:
  $$\text{Throughput} = \frac{10,000 \text{ operations}}{10 \text{ seconds}} = 1,000 \text{ operations/second}$$

### 2. Peak Memory Utilization

Peak memory utilization measures space efficiency — how effectively the allocator uses the heap without unnecessarily requesting more virtual memory via `sbrk`. Given a sequence of $n$ requests $R_0, R_1, \dots, R_k, \dots, R_{n-1}$:
- **Payload ($P_k$):** When an application calls `malloc(p)`, the resulting block carries a **payload** of $p$ bytes. The **aggregate payload** $P_k$ is the sum of the payloads of all *currently allocated* blocks after request $R_k$ finishes.
- **Heap Size ($H_k$):** The total size of the heap after request $R_k$. For simplicity, we assume $H_k$ is monotonically non-decreasing (the heap grows via `sbrk` but never shrinks).
- **Peak Memory Utilization ($U_k$):** The ratio of the highest aggregate payload observed up to step $k$ divided by the current heap size:
  $$U_k = \frac{\max_{i \le k} P_i}{H_k}$$

Ideally, $U_k = 1.0$ ($100\%$), meaning every byte in the heap holds application payload. In practice, $U_k < 1.0$ due to **fragmentation**.

---

## 5. Fragmentation: The Enemy of Memory Utilization

Fragmentation occurs when free or allocated memory is wasted and cannot be used to satisfy payload requests. There are two distinct types of fragmentation:

### Internal Fragmentation

Internal fragmentation happens *inside* an allocated block when the total block size is larger than the requested payload.

```text
|<------------------ Total Block Size ------------------>|
+---------------+------------------------+---------------+
|    Header     |        Payload         |    Padding    |
|  (Overhead)   |     (Usable Data)      |  (Alignment)  |
+---------------+------------------------+---------------+
|<-- Internal ->|                        |<-- Internal ->|
  Fragmentation                            Fragmentation
```

- **Why it happens:**
  - **Allocator Metadata:** Every block requires internal bookkeeping data (such as a size header).
  - **Alignment Padding:** If an application calls `malloc(2)` on a 16-byte aligned system, the allocator must reserve at least 16 bytes so the next block remains aligned, leaving up to 14 bytes unused inside the block.
  - **Policy Decisions:** An allocator may intentionally hand out a slightly larger block than requested to avoid leaving behind an unusable sliver of free memory.
- **Predictability:** Easy to measure, because it depends strictly on the history of *past* requests.

### External Fragmentation

External fragmentation happens when there is enough *total* free memory across the heap to satisfy a request, but **no single contiguous free block** is large enough.

Look back at step 4 of our visual example:
```text
[A][A][A][A][ ][ ][ ][ ][ ][C][C][C][C][C][C][ ]
             |<-- 5 words ->|                 |<-1->|
```
There are $5 + 1 = 6$ free words in total. However, if the application calls `malloc(6)`, the request cannot be satisfied because the free space is split into two non-adjacent pieces. The allocator is forced to expand the heap using `sbrk`.
- **Predictability:** Difficult to measure or predict, because whether a fragmented heap causes a failure depends on the sizes of *future* requests.

---

## 6. Core Implementation Issues & The Implicit Free List

To build an explicit allocator, we must solve five fundamental design problems:
1. **Freeing:** How does `free(p)` know how many bytes to release when it is only given a pointer `p`?
2. **Tracking:** How does the allocator keep track of all free blocks across the heap?
3. **Splitting:** What happens to the leftover space when an allocation is smaller than the free block chosen to hold it?
4. **Placement:** When multiple free blocks are large enough, which one should the allocator choose?
5. **Coalescing:** How does the allocator merge adjacent free blocks when memory is freed?

Let's answer each question by constructing the simplest allocator architecture: the **Implicit Free List**.

### Issue 1: Knowing How Much to Free (Block Headers)

Because `free(p)` receives only a memory address, the allocator must record the size of every block inside the heap itself. The standard technique is to prepend a 1-word **header** immediately before the payload.

```text
             p0 (returned to application)
             |
             v
+------------+------------+------------+------------+------------+
|     5      |  Payload   |  Payload   |  Payload   |  Payload   |
+------------+------------+------------+------------+------------+
  Header (1w)  |<------------------ 4 words ------------------->|
|<----------------------- Total Block Size = 5 ----------------->|
```

When `free(p0)` is called, the allocator reads the word at `p0 - 1` (value `5`), immediately determining that the entire 5-word block should be marked free.

### Issue 2: Tracking Free Blocks (The Implicit Free List)

Instead of maintaining a separate linked list of pointers to free blocks, we can treat the sequence of *all* blocks in the heap (both allocated and free) as an **implicit free list**.

#### The Alignment Bit-Packing Trick

Each block header needs to store two pieces of information: the **block size** and its **allocation status** (allocated or free). Using two separate words would double our header overhead. Instead, we exploit memory alignment:
- Because every block must be aligned to an 8-byte (or 16-byte) boundary, its total size is always a multiple of 8 (or 16).
- In binary, any multiple of 8 ends in `000` (e.g., $8_{10} = 1000_2$, $16_{10} = 10000_2$). Thus, the lowest 3 bits of the size are **always zero**.
- Rather than wasting these zero bits, we use the least significant bit (bit 0) as an **allocated flag (`a`)**:
  - `a = 1`: Block is allocated.
  - `a = 0`: Block is free.

```text
31                                   3  2  1  0
+-------------------------------------+--+--+--+
|            Block Size               | 0| 0| a|  <-- 1-word Header
+-------------------------------------+--+--+--+
|                                              |
|                   Payload                    |
|                                              |
+----------------------------------------------+
|              Optional Padding                |
+----------------------------------------------+
```

To extract the true block size, the allocator masks out the low status bits using a bitwise AND (`header & ~0x7` for 8-byte alignment, or `header & -2` in our simplified 1-bit word model).

#### Traversing the Heap

Starting from the first block in the heap, the allocator reads the header, masks out the `a` bit to get the size, and adds that size to the current address to jump directly to the next block's header.

```text
Start of heap (8-byte aligned layout, 1 word = 4 bytes)
+--------+--------+--------+--------+--------+--------+--------+--------+--------+--------+--------+
| Unused |  8/0   |        |  16/1  |        |        |        |  32/0  |  ...   |  16/1  |  0/1   |
+--------+--------+--------+--------+--------+--------+--------+--------+--------+--------+--------+
          ^                 ^                                   ^                 ^        ^
          |--- +8 bytes --->|----------- +16 bytes ------------>|--- +32 bytes -->|        |
                                                                                      Epilogue Block
```

Two special boundary structures make this layout work cleanly:
- **Initial Alignment Padding (`Unused`):** On an 8-byte aligned system with 4-byte words, the first payload must start at an address divisible by 8 (e.g., offset 8). Placing a 4-byte unused padding word at offset 0 puts the first block's header at offset 4, aligning its payload neatly at offset 8.
- **Epilogue Block (`0/1`):** The heap ends with a zero-size allocated block (`Size = 0, a = 1`). This sentinel block signals the end of the heap during traversal and simplifies edge cases during coalescing.

### Issue 3: Placement Policies (Finding a Free Block)

When `malloc(len)` is called, the allocator searches the implicit list for a free block (`a == 0`) whose size is at least the required block size. Three standard placement policies exist:

1. **First Fit:**
   - Starts at the beginning of the heap and selects the *first* free block that fits.
   - *Code walkthrough (word-addressed model):*
     ```c
     ptr p = start;
     while ((p < end) &&               /* Have not reached epilogue */
            ((*p & 1) ||               /* Block is already allocated */
             (*p < needed_size))) {    /* Block is too small */
         p = p + (*p & -2);            /* Jump to next block header */
     }
     ```
   - *Trade-offs:* Simple and fast when large free blocks are near the start, but requires $O(N)$ linear time in the worst case (scanning all allocated and free blocks). Over time, it tends to accumulate tiny free "splinters" near the front of the heap, slowing down subsequent searches.
2. **Next Fit:**
   - Identical to First Fit, except each search begins where the *previous* search ended rather than restarting at the beginning of the heap.
   - *Trade-offs:* Often faster than First Fit because it skips past accumulated splinters at the front of the heap. However, empirical research shows it typically suffers from worse external fragmentation.
3. **Best Fit:**
   - Scans the entire heap and chooses the free block that fits with the *smallest* leftover remainder.
   - *Trade-offs:* Minimizes wasted space and generally achieves the highest memory utilization, but sacrifices throughput because it must inspect every block on every `malloc` call.

### Issue 4: Splitting Free Blocks

Suppose the allocator selects a 6-word free block to satisfy a request that only needs 4 words (including header). Assigning the entire 6-word block would create 2 words of internal fragmentation.

Instead, the allocator **splits** the block into two smaller blocks: an allocated block of size 4 (`4/1`) and a new free block of size 2 (`2/0`).

```text
Before allocation (6-word free block):
+-------+-------+-------+-------+-------+-------+
|  6/0  |       |       |       |       |       |
+-------+-------+-------+-------+-------+-------+
 ^p

After addblock(p, 4) splits the block:
+-------+-------+-------+-------+-------+-------+
|  4/1  | Data  | Data  | Data  |  2/0  |       |
+-------+-------+-------+-------+-------+-------+
 ^allocated block (size 4)       ^new free block (size 2)
```

```c
/* Word-addressed model: `p` points to a free block header, and `len` is in words. */
void addblock(ptr p, int len) {
    int newsize = ((len + 1) >> 1) << 1;      /* Round up to even words for alignment */
    int oldsize = *p & -2;                    /* Extract current free block size (words) */
    *p = newsize | 1;                         /* Mark new block as allocated (a = 1) */
    if (newsize < oldsize) {
        *(p + newsize) = (oldsize - newsize) & -2;  /* Create free block header (a = 0) */
    }
}
```
*(Note: Production allocators enforce a **minimum block size** — such as 16 bytes on 64-bit systems — and only split a block if the leftover remainder is at least that minimum size.)*

### Issue 5: Freeing and Coalescing (Boundary Tags)

When `free(p)` is called, simply clearing the allocated flag (`*p = *p & -2`) causes a serious bug known as **false fragmentation**.

Suppose a 4-word block adjacent to a 2-word free block is freed:
```text
+-------+-------+-------+-------+-------+-------+
|  4/0  |       |       |       |  2/0  |       |
+-------+-------+-------+-------+-------+-------+
```
Although 6 contiguous words are now free, a subsequent call to `malloc(5)` will fail because the allocator sees two separate blocks of size 4 and size 2!

To prevent false fragmentation, the allocator must **coalesce** (merge) any newly freed block with adjacent free blocks.

#### The Problem with Merging Backward

- **Checking the *next* block is $O(1)$:** From the current block header `p`, we compute `next = p + (*p & -2)`. If `(*next & 1) == 0`, we merge them by adding `*next` to `*p`.
- **Checking the *previous* block is $O(N)$ without help:** Because headers only tell us how far forward to jump, there is no way to locate the previous block's header without traversing the entire heap from the start.

#### Knuth's Boundary Tags

In 1973, Donald Knuth solved this problem by introducing **Boundary Tags**. By replicating the 1-word header at the very end of each block as a **footer**, the allocator can inspect the block immediately *before* `p` in **$O(1)$ constant time** simply by reading `*(p - 1)`.

```text
+----------------------------------------------+
|            Block Size               | 0| 0| a|  <-- Header (1 word)
+----------------------------------------------+
|                                              |
|             Payload and Padding              |
|                                              |
+----------------------------------------------+
|            Block Size               | 0| 0| a|  <-- Footer / Boundary Tag (1 word)
+----------------------------------------------+
```

#### The Four Cases of Constant-Time Coalescing

When freeing a block of size $n$ situated between a previous block of size $m_1$ and a next block of size $m_2$ (using the word-addressed model where headers/footers store `size | alloc_flag`), there are four possible cases:

- **Case 1: Previous block is allocated (`1`), next block is allocated (`1`)**
  - Neither neighbor can be merged. Simply clear the current block's allocated bit (`a = 0`), keeping its size $n$.
- **Case 2: Previous block is allocated (`1`), next block is free (`0`)**
  - Merge the current block with the next block. Set the current block's header and the next block's footer to $(n + m_2) \mid 0$.
- **Case 3: Previous block is free (`0`), next block is allocated (`1`)**
  - Merge the previous block with the current block. Set the previous block's header and the current block's footer to $(m_1 + n) \mid 0$.
- **Case 4: Previous block is free (`0`), next block is free (`0`)**
  - Merge all three blocks into one. Set the previous block's header and the next block's footer to $(m_1 + n + m_2) \mid 0$.

#### Optimizing Boundary Tags: Eliminating Footers in Allocated Blocks

While boundary tags enable $O(1)$ coalescing, adding a footer to *every* block increases internal fragmentation — especially when allocating many small objects.

We can eliminate this overhead by observing **when a footer is actually used**:
- A block's footer is *only* read when that block is **free** (`a = 0`) and its neighbor needs to merge with it.
- If a block is **allocated** (`a = 1`), it will never be coalesced, so its footer is never read.

Therefore, we can store the **previous block's allocation status** in one of the unused alignment bits of the *current* block's header (for example, bit 1: `prev_alloc`):
- **Allocated blocks** only have a **header** (no footer), giving the application an extra word of usable payload space.
- **Free blocks** retain both a **header and a footer**, allowing adjacent blocks to coalesce with them in $O(1)$ time.

---

## 7. Summary of Allocator Policies & Implicit Lists

### Summary of Key Allocator Policies

Designing an allocator involves balancing three primary policies:
- **Placement Policy:** First-fit, Next-fit, or Best-fit. Trades off search speed (throughput) against memory utilization (fragmentation).
- **Splitting Policy:** Defines the minimum block size threshold required before splitting a free block, preventing tiny, unusable splinters.
- **Coalescing Policy:**
  - *Immediate Coalescing:* Merges adjacent free blocks on every `free()` call ($O(1)$ time with boundary tags).
  - *Deferred Coalescing:* Postpones merging until a `malloc()` request fails or fragmentation reaches a threshold, avoiding repeated merge-and-split cycles at the cost of extra implementation complexity.

### Evaluating Implicit Free Lists

- **Implementation:** Simple and minimal metadata overhead.
- **Allocation Cost:** $O(N)$ linear time in the total number of blocks (allocated and free) in the worst case.
- **Free Cost:** $O(1)$ constant time in the worst case (even with bidirectional coalescing).
- **Practical Takeaway:** Because `malloc` must scan past allocated blocks, implicit free lists are too slow for general-purpose allocators managing large heaps. However, they are effective in specialized systems with small heaps, and the techniques they introduce — **headers, alignment bit-packing, splitting, and boundary-tag coalescing** — form the core foundation for advanced allocators like Explicit Free Lists and Segregated Free Lists.
