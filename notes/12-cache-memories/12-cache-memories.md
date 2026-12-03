# Cache Memories

## Introduction: Why Should You Care About Hardware-Managed Caches?

In modern computer architectures, **cache memory is managed entirely and automatically by hardware**. The Instruction Set Architecture (ISA) does not provide machine instructions such as "load this variable into the L1 cache" or "flush this cache line." From the programmer's perspective, the cache is invisible.

Since the hardware handles everything behind the scenes, why should software engineers — or anyone new to the field — bother learning how caches work?

The answer lies in a **massive performance gap**. CPUs execute instructions at extremely high speeds, whereas main memory (DRAM) accesses are comparatively slow — often by two orders of magnitude. If a program's memory access pattern violates the rules by which caches operate, the CPU will waste most of its time stalled, waiting for data to arrive from main memory. Conversely, if you understand how caches are organized, small changes to loop ordering or data access patterns can **speed up your program several-fold — or even by orders of magnitude — without changing its asymptotic time complexity**.

This is the core value of studying computer systems: **understanding the underlying hardware mechanisms so that you can write "cache-friendly" code that works with the hardware rather than against it.**

---

## 1. The Memory Hierarchy and the Principle of Locality

### 1.1 Trade-offs in the Memory Pyramid

In hardware manufacturing, **large capacity** and **high speed** are fundamentally at odds: faster storage technologies cost significantly more per byte and occupy more physical die area. To bridge this gap, computer systems are organized as a **memory hierarchy**:

- **Closer to the apex**: Smaller capacity, faster access times, and higher cost per byte (e.g., CPU registers, SRAM caches).
- **Closer to the base**: Larger capacity, slower access times, and lower cost per byte (e.g., DRAM main memory, local disks, network storage).

| Level | Name | Typical Storage Technology | Typical Access Latency (Approx.) | Managed By & Transfer Unit |
| :--- | :--- | :--- | :--- | :--- |
| **L0** | Registers | On-chip CPU flip-flops | 1 clock cycle | Compiler; stores words |
| **L1** | L1 Cache | On-chip SRAM | ≈ 4 clock cycles | Hardware; stores cache lines |
| **L2** | L2 Cache | On-chip SRAM | ≈ 10 clock cycles | Hardware; stores cache lines |
| **L3** | L3 Cache | On-chip SRAM (shared across cores) | ≈ 40–75 clock cycles | Hardware; stores cache lines |
| **L4** | Main Memory | Off-chip DRAM | ≈ 100–200 clock cycles | OS + Hardware; stores disk blocks/pages |
| **L5** | Local Secondary Storage | HDD / SSD | Millions of clock cycles | OS file system; stores files |
| **L6** | Remote Secondary Storage | Distributed file / Web servers | Tens to hundreds of millions of cycles | Network protocols & distributed systems; messages / blocks / files |

### 1.2 Why Does the Pyramid Work? — The Principle of Locality

Every level in the hierarchy effectively acts as a **cache for the level immediately below it** (e.g., L1 caches data from L2; L4 main memory caches data from L5 disk). This architecture achieves speeds close to the apex at a cost close to the base because well-written programs exhibit the **principle of locality**:

1. **Temporal locality**: If a program references a particular memory location once, it is **likely to reference that exact same location again in the near future** (e.g., loop counters and accumulator variables).
2. **Spatial locality**: If a program references a particular memory location, it is **likely to reference nearby memory locations in the near future** (e.g., iterating sequentially through an array or executing sequential instructions).

These two principles are the foundation upon which every cache design decision rests. Keep them in mind as we explore the hardware mechanisms that exploit them.

---

## 2. Basic Cache Concepts and the $(S, E, B)$ Hardware Model

### 2.1 Core Cache Mechanisms

- **Data is transferred in "blocks"**: Main memory is logically partitioned into fixed-size, contiguous chunks of bytes (e.g., 64 bytes per block). Data transfers between cache and main memory **do not happen byte-by-byte; instead, entire blocks are copied at once**.
    - *Rationale*: Since fetching from main memory incurs a massive latency penalty, we might as well bring along the target data's immediate neighbors. Subsequent accesses to adjacent data will then hit directly in the cache, amortizing the initial trip to main memory (exploiting **spatial locality**).
- **Hits and misses**: When the CPU needs to read data at memory address $A$, it first checks the cache for the block containing address $A$:
    - **Cache hit**: The target block is already in the cache. The cache delivers the data directly to the CPU register with minimal latency.
    - **Cache miss**: The target block is not in the cache. The cache must fetch the entire block containing address $A$ from main memory. If the cache is full, an existing block must be **evicted** according to a replacement policy.

```
+-------------------------------------------------------+
| CPU Chip                                              |
|  +--------------+      +---------------+      +-----+ |
|  | Cache Memory | <==> | Register File | <==> | ALU | |
|  +--------------+      +---------------+      +-----+ |
|         ^                      ^                      |
|         |                      |                      |
|         v                      v                      |
|  +-------------------------------------------------+  |
|  |                  Bus Interface                  |  |
|  +-------------------------------------------------+  |
+---------------------------^---------------------------+
                            | System Bus
                            v
                    +---------------+
                    |  I/O Bridge   |
                    +---------------+
                            ^
                            | Memory Bus
                            v
                    +---------------+
                    |  Main Memory  |
                    |    (DRAM)     |
                    +---------------+
```

### 2.2 General Hardware Organization: The $(S, E, B)$ Model

Because hardware circuits must complete a lookup in just a few clock cycles, caches cannot use complex software data structures such as hash tables or red-black trees. Instead, a cache is organized as a rigid two-dimensional array of slots, precisely characterized by three parameters: $(S, E, B)$:

- **$S = 2^s$ (number of sets)**: The cache is divided into $S$ **cache sets**, where $s$ is the number of address bits used to index the set.
- **$E = 2^e$ (associativity)**: Each set consists of $E$ **cache lines**.
- **$B = 2^b$ (block size)**: Each cache line stores a data block of $B$ bytes, where $b$ is the number of address bits used to locate a byte within the block.

Thus, the **total effective data capacity $C$** of the cache (excluding metadata overhead) is:

$$C = S \times E \times B \quad (\text{bytes})$$

### 2.3 Anatomy of a Cache Line

It is important to distinguish between a **"line"** and a **"block"**: a **block** refers strictly to the payload of data bytes, whereas a **line** is the physical storage container in the cache that holds both the data block and the hardware management metadata:

```
+-----------+---------------+---------------------------------------+
| Valid Bit |   Tag Bits    |         Data Block (B bytes)          |
|  (1 bit)  |   (t bits)    |  [ Byte 0 | Byte 1 | ... | Byte B-1 ] |
+-----------+---------------+---------------------------------------+
|<--------------------------- 1 Cache Line ------------------------>|
```

1. **Valid bit ($v$)**: 1 bit indicating whether the line contains meaningful data. When a computer first powers on, SRAM flip-flops hold random 0s and 1s, so all lines initialize with $v = 0$ ("empty/invalid"). Only after loading a valid block from main memory does the hardware set $v = 1$.
2. **Tag bits ($t$ bits)**: Because main memory is much larger than the cache, many different memory blocks map to the same cache set. The tag acts as the upper-bit "ID badge" of a memory block, uniquely identifying which main memory block currently occupies that cache line.
3. **Data block ($B$ bytes)**: Holds the actual copy of the data fetched from main memory.

---

## 3. Cache Read Flow: How Hardware Locates a Byte

Suppose a computer uses $m$-bit memory addresses (e.g., $m = 64$ on a 64-bit machine). When the CPU executes a load instruction, the cache hardware partitions the $m$-bit address into three distinct bit fields:

```
|<-------------- t bits -------------->|<-- s bits -->|<-- b bits -->|
+--------------------------------------+--------------+--------------+
|                 Tag                  |  Set Index   | Block Offset |
+--------------------------------------+--------------+--------------+
|<----------------------------- m bits ----------------------------->|
```

The bit widths satisfy: $t + s + b = m$.

> **A classic beginner question: Why are the "set index" bits in the middle rather than at the most significant (leftmost) end?**
> This is a brilliant hardware design choice! If the set index were placed in the highest-order bits, a large contiguous chunk of memory addresses would all map to the exact same cache set. Iterating sequentially through an array would cause severe cache thrashing and destroy **spatial locality**. Placing the set index in the middle ensures that adjacent memory blocks are hashed evenly across different cache sets, maximizing utilization of the entire cache!

The cache hardware performs a **cache read** in three strict steps:

1. **Step 1: Set selection**
   The hardware extracts the middle **$s$ bits (set index)**, interprets them as an unsigned integer, and selects the corresponding cache set. All other sets are ignored.
2. **Step 2: Line matching**
   Within the selected set, the hardware **searches all $E$ cache lines in parallel**, checking whether any line simultaneously satisfies both conditions:
   - The line's valid bit is set: **$v == 1$**;
   - The line's tag matches the address tag: **$\text{Line.Tag} == \text{Address.Tag}$**.
   - If such a line is found, we have a **cache hit**!
   - If no line in the set satisfies both conditions, we have a **cache miss**.
3. **Step 3: Word extraction (on hit) or line replacement (on miss)**
   - **On a hit**: The hardware uses the lowest **$b$ bits (block offset)** as a byte offset into the data block, extracts the requested word (e.g., a 4-byte `int`), and delivers it to the CPU register.
   - **On a miss**: The hardware stalls the current instruction and requests the entire $B$-byte block containing the address from the next lower level in the hierarchy (e.g., L2 cache or main memory). Once the block arrives, it is written into one of the lines in the selected set (updating the line's $\text{Tag}$ to the new address tag and setting $v = 1$), and the requested data is forwarded to the CPU.

This three-step process is the heartbeat of every cache lookup. Understanding it deeply will make the following sections on mapping policies and performance much easier to grasp.

---

## 4. Three Cache Mapping Policies and Conflict Evolution

Caches are categorized into three structural classes based on $E$ (the number of lines per set, or associativity). Understanding their evolution comes down to balancing **hardware complexity** against **conflict misses**.

### 4.1 Direct-Mapped Cache ($E = 1$)

- **Structure**: Each set contains **only 1 cache line ($E = 1$)**. Consequently, every block in main memory maps to **one unique, fixed location** in the cache.
- **Pros**: Extremely simple hardware circuitry and the fastest hit time (only 1 tag comparison is needed once the set is selected).
- **Fatal flaw — conflict misses**: Even if the rest of the cache is completely empty, if a program alternates between accessing two memory blocks that happen to map to the same set, they will continuously evict each other ("musical chairs"), causing repeated misses.

#### 🔍 Walkthrough: "Thrashing" in a Direct-Mapped Cache

Consider a tiny pedagogical system with a **16-byte address space** ($m = 4$-bit addresses), block size $B = 2$ bytes ($b = 1$ bit), $S = 4$ sets ($s = 2$ bits), and $E = 1$ line per set (leaving $t = 4 - 2 - 1 = 1$ tag bit), giving a **total cache capacity** of $C = S \times E \times B = 4 \times 1 \times 2 = 8$ bytes.
Initially, the cache is cold (all $v = 0$). Suppose the CPU reads 1 byte at a time from the following address sequence: **`0, 1, 7, 8, 0`**.

| Address | Binary Split `[t \| s \| b]` | Target Set | Lookup Process & Result | Cache Set State Update |
| :---: | :---: | :---: | :--- | :--- |
| **0** | `[0 \| 00 \| 0]` | Set 0 | Set 0 has $v=0$ → **Miss**. Load block `M[0-1]` | Set 0: `v=1, tag=0, M[0-1]` |
| **1** | `[0 \| 00 \| 1]` | Set 0 | Set 0 has $v=1$ and `tag(0)==0` → **Hit**! Read offset 1 | Unchanged |
| **7** | `[0 \| 11 \| 1]` | Set 3 | Set 3 has $v=0$ → **Miss**. Load block `M[6-7]` | Set 3: `v=1, tag=0, M[6-7]` |
| **8** | `[1 \| 00 \| 0]` | Set 0 | Set 0 has $v=1$ but `tag(0)!=1` → **Miss**! Evict `M[0-1]`, load `M[8-9]` | Set 0: `v=1, tag=1, M[8-9]` |
| **0** | `[0 \| 00 \| 0]` | Set 0 | Set 0 has `tag(1)!=0` → **Miss**! Reload `M[0-1]` | Set 0: `v=1, tag=0, M[0-1]` |

> **Observation**: Sets 1 and 2 sit completely empty, yet addresses `0` and `8` repeatedly evict each other in Set 0 because both share the set index `00`. This is a classic **conflict miss**.

### 4.2 $E$-Way Set-Associative Cache ($1 < E < C/B$)

- **Structure**: To mitigate conflict misses, each set holds **$E$ cache lines** (commonly $E = 2, 4, 8, \text{or } 16$). A memory block still maps to one specific set, but it can reside in any of the $E$ slots within that set.
- **Lookup and replacement**: After selecting the set, hardware circuits must **compare all $E$ tags and valid bits in parallel**. On a miss:
    - If an empty line ($v = 0$) exists in the set, the new block is placed there;
    - If all $E$ lines are occupied, a **replacement policy** selects a "victim" line to overwrite:
        - **LRU (Least Recently Used)**: Evicts the line that has gone the longest without being accessed — an application of temporal locality in reverse. This requires extra state bits per line to track access history.
        - **Random**: Selects a victim line at random, offering the simplest hardware implementation.

#### 🔍 Comparative Walkthrough: How a 2-Way Set-Associative Cache ($E = 2$) Resolves Conflicts

Keep the **total cache capacity** at $C = S \times E \times B = 2 \times 2 \times 2 = 8$ bytes (within the same 16-byte address space) and block size $B = 2$ bytes, reorganizing the cache into $S = 2$ sets ($s = 1$ bit) with $E = 2$ lines per set (leaving $t = 4 - 1 - 1 = 2$ tag bits). Run the exact same address sequence **`0, 1, 7, 8, 0`**:

1. **Read `0` (`[00 | 0 | 0]`)**: Maps to Set 0 → **Miss**, placed in Set 0, Line 0 (`tag=00, M[0-1]`).
2. **Read `1` (`[00 | 0 | 1]`)**: Maps to Set 0 → **Hit**!
3. **Read `7` (`[01 | 1 | 1]`)**: Maps to Set 1 → **Miss**, placed in Set 1, Line 0 (`tag=01, M[6-7]`).
4. **Read `8` (`[10 | 0 | 0]`)**: Maps to Set 0 → **Miss**. Set 0 still has a second empty line! It goes straight into Line 1 (`tag=10, M[8-9]`) **without evicting `M[0-1]`**.
5. **Read `0` (`[00 | 0 | 0]`)**: Maps to Set 0, checks both lines in parallel, matches Line 0 → **Hit**! The conflict miss is eliminated.

### 4.3 Fully Associative Cache ($S = 1, E = C/B$)

- **Structure**: The entire cache consists of a single giant set ($S = 1$), meaning all cache lines reside in that one set ($s = 0$, so there are no set index bits in the address). Any memory block can be stored in any cache line, completely eliminating conflict misses.
- **Limitations**: Every lookup requires comparing tags across **every single line in the cache** simultaneously, making comparator circuitry expensive and power-hungry. Consequently, **hardware caches are rarely fully associative** (except for very small caches such as TLBs). However, **virtual memory systems** (where DRAM caches disk pages and a miss costs millions of cycles) implement full associativity via OS-managed page tables.

---

## 5. Cache Write Policies: Maintaining Data Consistency

Read operations do not alter data, whereas **write operations** modify the cached copy, introducing the challenge of keeping the cache and main memory **consistent**. Hardware designers must answer two key questions:

### 5.1 What Happens on a Write-Hit? (Target Block Is Already in Cache)

1. **Write-through**: Updates the cache line and **immediately** writes the modified block back to main memory.
    - *Trade-offs*: Simple logic and main memory is always up-to-date, but every single write generates slow memory bus traffic, consuming bandwidth and hurting performance.
2. **Write-back**: Updates only the cache line, **deferring the write to main memory until the modified line is eventually evicted** from the cache.
    - *Hardware overhead*: To avoid wasting bandwidth writing back unmodified ("clean") blocks upon eviction, each cache line includes an extra **dirty bit**. Writing to a line sets its dirty bit to 1. When a line is evicted, the hardware checks the dirty bit: if 1, it writes the block back to main memory; if 0, it simply overwrites the line. Modern CPUs overwhelmingly use write-back to maximize performance.

### 5.2 What Happens on a Write-Miss? (Target Block Is Not in Cache)

1. **Write-allocate**: Loads the corresponding block from main memory into the cache first (just like a read miss), and then updates the cached copy. If the program exhibits locality and continues reading or writing to that block, subsequent accesses will hit.
2. **No-write-allocate**: Bypasses the cache and writes directly to main memory without loading the block into the cache.

### 5.3 Common Pairings in Practice

- **Write-through + no-write-allocate**: Since writes go straight to main memory anyway, there is little benefit to allocating a cache line on a write miss.
- **Write-back + write-allocate** (**the standard for modern CPUs**): On a write miss, the block is loaded into the cache so that subsequent reads and writes happen at cache speed, drastically reducing main memory traffic. As a programmer, you can safely assume this pairing as your default mental model.

---

## 6. Modern Processor Case Study: Intel Core i7 Cache Hierarchy

Using a classic Intel Core i7 processor package as an example, real-world multicore systems typically employ a three-level cache hierarchy:

```
+-------------------------------------------------------------------+
| Processor Package                                                 |
|                                                                   |
|  +---------------------------+     +---------------------------+  |
|  | Core 0                    |     | Core 3                    |  |
|  |  +---------------------+  |     |  +---------------------+  |  |
|  |  |      Registers      |  |     |  |      Registers      |  |  |
|  |  +---------------------+  |     |  +---------------------+  |  |
|  |      ^             ^      |     |      ^             ^      |  |
|  |      v             v      |     |      v             v      |  |
|  |  +--------+   +--------+  |     |  +--------+   +--------+  |  |
|  |  |L1 d-cache| |L1 i-cache|  ... |  |L1 d-cache| |L1 i-cache|  |  |
|  |  | (32KB) |   | (32KB) |  |     |  | (32KB) |   | (32KB) |  |  |
|  |  +--------+   +--------+  |     |  +--------+   +--------+  |  |
|  |      ^             ^      |     |      ^             ^      |  |
|  |      +------+------+      |     |      +------+------+      |  |
|  |             v             |     |             v             |  |
|  |  +---------------------+  |     |  +---------------------+  |  |
|  |  |  L2 Unified Cache   |  |     |  |  L2 Unified Cache   |  |  |
|  |  |      (256 KB)       |  |     |  |      (256 KB)       |  |  |
|  |  +---------------------+  |     |  +---------------------+  |  |
|  +-------------^-------------+     +-------------^-------------+  |
|                |                                 |                |
|                +----------------+----------------+                |
|                                 v                                 |
|  +-------------------------------------------------------------+  |
|  |           L3 Unified Cache (8 MB, shared by all cores)      |  |
|  +-------------------------------------------------------------+  |
+---------------------------------^---------------------------------+
                                  |
                                  v
                        +-------------------+
                        | Main Memory (DRAM)|
                        +-------------------+
```

- **L1 instruction cache (i-cache) & L1 data cache (d-cache)**: Private to each core, 32 KB each, 8-way set associative, with a **4-cycle** access latency. Separating instructions and data allows the CPU to fetch instructions and read/write data simultaneously without contention.
- **L2 unified cache**: Private to each core, 256 KB, 8-way set associative, with a roughly **10-cycle** access latency. "Unified" means it stores both instructions and data.
- **L3 unified cache**: Shared across all cores on the die, 8 MB, 16-way set associative, with a roughly **40–75-cycle** access latency.
- **Uniform block size**: Every cache level uses a block size of **$B = 64$ bytes**.

---

## 7. Cache Performance Metrics and Sensitivity Analysis

Three core metrics define cache system performance:

1. **Miss rate**: The fraction of memory references that fail to find their target block in the cache:
   $$\text{Miss Rate} = \frac{\text{Misses}}{\text{Accesses}} = 1 - \text{Hit Rate}$$
   *Typical values*: 3%–10% for L1 caches, and often under 1% for larger L2 caches.
2. **Hit time**: The time (in clock cycles) required to deliver a word to the CPU on a cache hit, including set selection and tag comparison.
3. **Miss penalty**: The **additional** time required to fetch a block from a lower level of memory due to a cache miss (typically 50–200 cycles for main memory).

From these, we derive the **Average Memory Access Time (AMAT)**:
$$\text{AMAT} = \text{Hit Time} + \text{Miss Rate} \times \text{Miss Penalty}$$

### 💡 Striking Sensitivity Math: Why a 99% Hit Rate Is Twice as Fast as 97%

Assume a system has $\text{Hit Time} = 1$ cycle and $\text{Miss Penalty} = 100$ cycles:
- At a **97% hit rate** ($\text{Miss Rate} = 3\%$):
  $$\text{AMAT} = 1 + 0.03 \times 100 = 4 \text{ cycles}$$
- Improving the hit rate by just 2% to **99%** ($\text{Miss Rate} = 1\%$):
  $$\text{AMAT} = 1 + 0.01 \times 100 = 2 \text{ cycles}$$

**Takeaway**: A seemingly tiny 2% bump in hit rate **cuts average memory access time in half (doubling performance)**! This is why computer architects obsess over *miss rate* rather than *hit rate* — even a slight increase in miss rate, multiplied by a massive main memory penalty, causes severe performance degradation.

---

## 8. The Memory Mountain: A System's Performance "Fingerprint"

To visualize how temporal and spatial locality govern real-world memory bandwidth, researchers at CMU developed the **Memory Mountain** (featured on the cover of the CSAPP textbook).

### 8.1 How the Memory Mountain Is Measured

The metric is **read throughput (or bandwidth)**, measured in megabytes per second (MB/s). A benchmark function `test(int elems, int stride)` scans the first `elems` elements of a large array `data` using a fixed step size `stride` (calling `test` once to warm up the cache, and a second time to record timings):

```c
long data[MAXELEMS]; /* Global array to traverse */

/* Scan first 'elems' elements with step 'stride', using 4x4 loop unrolling
   to eliminate CPU pipeline execution bottlenecks */
int test(int elems, int stride) {
    long i, sx2 = stride * 2, sx3 = stride * 3, sx4 = stride * 4;
    long acc0 = 0, acc1 = 0, acc2 = 0, acc3 = 0;
    long length = elems, limit = length - sx4;

    for (i = 0; i < limit; i += sx4) {
        acc0 = acc0 + data[i];
        acc1 = acc1 + data[i + stride];
        acc2 = acc2 + data[i + sx2];
        acc3 = acc3 + data[i + sx3];
    }
    for (; i < length; i++) {
        acc0 = acc0 + data[i * stride];
    }
    return ((acc0 + acc1) + (acc2 + acc3));
}
```

### 8.2 Three Topological Features of the Memory Mountain

Plotting read throughput (MB/s) as a 3D surface against **working set size (`Size`)** and **access stride (`Stride`)** reveals three distinct features:

1. **Ridges of temporal locality**: Moving along the `Size` axis reveals four distinct plateaus corresponding to **L1, L2, L3, and main memory**. When `Size` is under 32 KB, the entire working set stays resident in L1, yielding throughput up to 14,000 MB/s. Once `Size` exceeds 32 KB, data spills into L2 and throughput drops sharply; past 8 MB, it plunges into the main memory valley at under 1,000 MB/s.
2. **Slopes of spatial locality**: Moving along the `Stride` axis for a fixed working set size, throughput slopes downward as `stride` increases from 1. Larger strides use fewer elements from each 64-byte block fetched into the cache. Once `stride` reaches or exceeds the block size (8 `long`s = 64 bytes), every single access triggers a cache miss and the slope flattens out at the bottom.
3. **Hardware prefetching ridge**: Along the `stride = 1` edge, throughput remains remarkably high even when the working set size far exceeds L1 and L2 capacities. Modern CPUs include **hardware prefetchers** that detect sequential `stride = 1` access patterns and **proactively fetch** upcoming blocks from L3 into L2 and L1 before the CPU even asks for them.

> **Programmer's mission**: Structure your code to push your program's execution out of the main memory valley and onto the L1 peaks!

---

## 9. Writing Cache-Friendly Code: From Theory to Practice

Armed with an understanding of cache mechanics, follow three golden rules to write high-performance code:

1. **Make the common case fast**: Programs typically spend 90% of their runtime in 10% of the code — specifically inside **innermost loops**. Focus your optimization efforts on minimizing cache misses in those inner loops.
2. **Maximize temporal locality**: Once data is loaded into the cache, reuse it as many times as possible before it gets evicted. Additionally, frequently accessed local variables (such as accumulators) are typically placed by the compiler directly into **L0 registers** (zero cache misses).
3. **Maximize spatial locality**: Traverse arrays sequentially using **stride-1** access patterns whenever possible.

### ⚠️ Common Pitfall: 2D Array Memory Layout in C

C stores multidimensional arrays in **row-major order** — all elements of row 0 are laid out contiguously in memory, followed immediately by row 1, and so on.

Suppose a cache block holds $B = 32$ bytes, and array elements are `double`s (8 bytes each), meaning each cache block holds $32 / 8 = 4$ contiguous elements:

```c
double a[N][N];

/* ✅ Approach 1: Row-wise traversal (Stride-1 sequential access, great spatial locality) */
for (int i = 0; i < N; i++) {
    for (int j = 0; j < N; j++) {
        sum += a[i][j]; // Each miss loads 4 doubles, yielding 3 hits! Miss Rate = 1/4 = 25%
    }
}

/* ❌ Approach 2: Column-wise traversal (Stride-N strided access, poor spatial locality) */
for (int j = 0; j < N; j++) {
    for (int i = 0; i < N; i++) {
        sum += a[i][j]; // Jumps across an entire row each step; for large N, every access misses! Miss Rate = 100%
    }
}
```

---

## 10. Case Study 1: Matrix Multiplication Loop Reordering (Optimizing Spatial Locality)

Consider multiplying two $N \times N$ matrices of `double`s (8 bytes each): $C = A \times B$.
**Assumptions**: Cache block size $B = 32$ bytes (4 `double`s per block), and matrix dimension $N$ is large enough that multiple rows cannot fit in the cache simultaneously.

Matrix multiplication involves three nested loops (`i`, `j`, `k`). Mathematically, all $3! = 6$ permutations of these loops produce the exact same result, yet their memory access patterns and execution speeds differ dramatically.

### 10.1 Line-by-Line Analysis of the Three Loop Classes

#### Class 1: `ijk` and `jik` (The Textbook Standard)

```c
/* ijk version */
for (i = 0; i < n; i++) {
    for (j = 0; j < n; j++) {
        sum = 0.0;
        for (k = 0; k < n; k++) {
            sum += a[i][k] * b[k][j];
        }
        c[i][j] = sum;
    }
}
```

- **Inner loop (`k`) analysis**:
    - `sum`: Held in a register → **0 memory accesses, 0 misses**.
    - `a[i][k]`: `i` is fixed while `k` increments by 1 → **row-wise sequential access** (stride-1), triggering 1 miss every 4 iterations (**0.25 misses/iteration**).
    - `b[k][j]`: `j` is fixed while `k` increments by 1 → **column-wise strided access** (stride-N), jumping rows on every step (**1.0 miss/iteration**).
- **Total**: $0.25 + 1.0 = \mathbf{1.25}$ **misses per inner-loop iteration**.

#### Class 2: `kij` and `ikj` (Loop Reordering Eliminates Column Accesses!)

```c
/* kij version */
for (k = 0; k < n; k++) {
    for (i = 0; i < n; i++) {
        r = a[i][k]; // Hoisted into a register for reuse
        for (j = 0; j < n; j++) {
            c[i][j] += r * b[k][j];
        }
    }
}
```

- **Inner loop (`j`) analysis**:
    - `r`: Held in a register → **0 misses**.
    - `b[k][j]`: `k` is fixed while `j` increments by 1 → **row-wise sequential access** (**0.25 misses/iteration**).
    - `c[i][j]`: `i` is fixed while `j` increments by 1 → **row-wise sequential access** (**0.25 misses/iteration**).
- **Total**: $0.25 + 0.25 = \mathbf{0.5}$ **misses per inner-loop iteration**!
- *Note*: `kij` introduces a memory store (`c[i][j] += ...`) inside the inner loop. Does that slow it down? **No.** Modern hardware buffers stores asynchronously via write buffers so the CPU does not stall, whereas a read (load) miss forces the CPU to stall until data arrives. Cutting load misses far outweighs the cost of an extra store.

#### Class 3: `jki` and `kji` (The Anti-Pattern: Double Column Access)

```c
/* jki version */
for (j = 0; j < n; j++) {
    for (k = 0; k < n; k++) {
        r = b[k][j];
        for (i = 0; i < n; i++) {
            c[i][j] += a[i][k] * r;
        }
    }
}
```

- **Inner loop (`i`) analysis**: Both `a[i][k]` and `c[i][j]` are accessed **column-wise**, incurring 1.0 miss each for a staggering **2.0 misses per iteration**!

### 10.2 Side-by-Side Comparison of All 6 Permutations

| Loop Order | Inner Loop Access Pattern (A / B / C) | Inner Loop Memory Ops | Avg. Misses / Inner Iter | Measured Performance (Cycles/Iter for Large $N$) |
| :--- | :--- | :---: | :---: | :---: |
| **`kij` / `ikj`** | A fixed, **B row-wise, C row-wise** | 2 Loads, 1 Store | **0.50** | **Best (≈ 2 cycles)** |
| **`ijk` / `jik`** | **A row-wise**, B col-wise, C fixed | 2 Loads, 0 Stores | **1.25** | Moderate (≈ 20–25 cycles) |
| **`jki` / `kji`** | A col-wise, B fixed, C col-wise | 2 Loads, 1 Store | **2.00** | **Worst (≈ 60–70 cycles)** |

> **Key insight**: Simply reordering three `for` loops yields a **more than 30× speedup**! However, loop reordering only optimizes **spatial locality**. When $N$ becomes very large, rows are evicted from the cache long before they are needed again, leaving **temporal locality** untapped.

---

## 11. Case Study 2: Blocked Matrix Multiplication (Optimizing Temporal Locality)

### 11.1 Why Matrix Multiplication Has Inherent Temporal Locality

Compare the data footprint versus computation count for $N \times N$ matrix multiplication:
- **Total data size**: $3N^2$ elements across three matrices ($O(N^2)$ space).
- **Total operations**: $N^3$ multiply-adds ($O(N^3)$ time).

This means **every matrix element is reused $O(N)$ times on average**!
Yet in standard row-by-column multiplication (assuming a 64-byte cache block holding 8 `double`s), computing `c[0][0]` scans row 0 of $A$ ($N/8$ misses) and column 0 of $B$ ($N$ misses), totaling $\frac{9}{8}N$ misses. By the time we move to the next row to compute `c[1][0]`, column 0 of $B$ has already been evicted from the cache (for large $N$), forcing another $\frac{9}{8}N$ misses! Across all $N^2$ output elements, total misses reach:
$$\text{Total Misses (Unblocked)} = \frac{9}{8}N \times N^2 = \frac{9}{8}N^3$$

### 11.2 The Core Idea of Blocking (Tiling)

Since entire rows and columns do not fit in the cache, we **partition each matrix into smaller $b \times b$ square sub-matrices (tiles)**.

We load one $b \times b$ tile of $A$ and one $b \times b$ tile of $B$ (where $b$ is the blocking factor, distinct from cache line/block size $B$) so that they **fit entirely inside the cache**, perform all multiply-add operations between those two sub-matrices while they are hot in the cache, and only then move on to the next pair of tiles. Each loaded element is reused $b$ times before eviction, fully exploiting **temporal locality**.

```
Matrix C (N x N)       Matrix A (N x N)           Matrix B (N x N)
+---------------+      +---+---+---+---+---+      +---+---+---+---+---+
|               |      |BxB|BxB|BxB|BxB|BxB|      |   |BxB|   |   |   |
|   +---+       |      +---+---+---+---+---+      +---+---+---+---+---+
|   |BxB|       |  =   |   |   |   |   |   |  *   |   |BxB|   |   |   |
|   +---+       |      |   |   |   |   |   |      +---+---+---+---+---+
|               |      |   |   |   |   |   |      |   |BxB|   |   |   |
+---------------+      +---+---+---+---+---+      +---+---+---+---+---+
  Update one BxB         Multiply a block-row       by a block-column
  sub-matrix of C        of A                       of B
```

### 11.3 Blocked Matrix Multiplication Code (6 Nested Loops)

```c
/* Blocked matrix multiplication: assumes 'b' (tile size) is defined (e.g., macro/const) and n is a multiple of b */
void mmm_blocked(double *a, double *b, double *c, int n) {
    int i, j, k, i1, j1, k1;
    
    /* Outer 3 loops: step across b x b tiles */
    for (i = 0; i < n; i += b) {
        for (j = 0; j < n; j += b) {
            for (k = 0; k < n; k += b) {
                
                /* Inner 3 loops: perform mini matrix-multiply inside the cache */
                for (i1 = i; i1 < i + b; i1++) {
                    for (j1 = j; j1 < j + b; j1++) {
                        for (k1 = k; k1 < k + b; k1++) {
                            c[i1 * n + j1] += a[i1 * n + k1] * b[k1 * n + j1];
                        }
                    }
                }
                
            }
        }
    }
}
```

### 11.4 Quantitative Miss Comparison: Unblocked vs. Blocked

Assume each cache line holds 8 `double`s (64 bytes) and total cache capacity is $C$ (measured in `double`s):
1. **Capacity constraint**: To ensure that the active tiles of $A$, $B$, and $C$ **all reside in the cache simultaneously** without evicting one another, we must satisfy:
   $$3b^2 < C$$
2. **Miss count derivation**:
    - Loading one $b \times b$ tile ($b^2$ elements) incurs $b^2 / 8$ cache misses.
    - Computing one $b \times b$ result tile of $C$ requires iterating over $N/b$ tiles of $A$ and $N/b$ tiles of $B$ ($2N/b$ tiles total), yielding:
      $$\frac{2N}{b} \times \frac{b^2}{8} = \frac{Nb}{4} \text{ misses per output tile}$$
    - Since $C$ contains $(N/b)^2$ tiles in total, the overall miss count is:
      $$\text{Total Misses (Blocked)} = \frac{Nb}{4} \times \left(\frac{N}{b}\right)^2 = \frac{N^3}{4b}$$

### 📊 Dramatic Reduction in Cache Misses

- **Unblocked code**: $\frac{9}{8} N^3$ misses
- **Blocked code**: $\frac{1}{4b} N^3$ misses

While both remain $O(N^3)$ in arithmetic operations, blocking shrinks the leading constant on memory misses from $\frac{9}{8}$ down to $\frac{1}{4b}$! If the cache accommodates a tile size of $b = 32$, total cache misses drop by a factor of $\frac{9/8}{1/(4 \times 32)} = \mathbf{144\times}$! This also explains why larger $b$ is not always better: once $3b^2$ exceeds the cache capacity $C$, the tiles begin evicting each other inside the cache and the speedup vanishes.

---

## 12. Summary

1. **Hardware-transparent, performance-visible**: Caches are managed automatically by hardware, yet your memory access patterns dictate hit rates. Because main memory misses cost hundreds of cycles, even tiny increases in miss rate cause steep performance drops.
2. **Address decomposition & lookup**: Physical addresses split into `[Tag | Set Index | Block Offset]`. The set index selects the set, the tag and valid bit ($v = 1$) confirm a hit, and the block offset extracts the target byte.
3. **Associativity & write policies**: Direct-mapped caches ($E = 1$) suffer from conflict misses; set-associative caches ($E > 1$) mitigate conflicts using multi-line sets and replacement policies such as LRU. Modern CPUs predominantly pair **write-back (with a dirty bit) + write-allocate**.
4. **The programmer's two-pronged optimization strategy**:
    - **Loop reordering**: Align inner loops with C's row-major memory layout to achieve **stride-1 sequential accesses**, maximizing **spatial locality** (and engaging hardware prefetchers).
    - **Blocking (tiling)**: Partition large datasets into working-set tiles that fit comfortably inside the cache ($< C$), completing all reuses before eviction to maximize **temporal locality**.

> **Rules of thumb to remember**:
> - **Temporal locality**: Once you bring data into the cache, reuse it as many times as possible while it is still hot.
> - **Spatial locality**: Walk through arrays and memory contiguously in stride-1 order.
