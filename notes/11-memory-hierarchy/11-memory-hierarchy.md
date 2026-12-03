# Memory Hierarchy

## Introduction: Breaking the Illusion of “Flat Memory”

When you first learn assembly language or high-level programming, a simplified mental model is often enough: **memory is a giant, flat array of bytes**, and the CPU can read or write any byte almost instantly by supplying an address.

Real computer hardware does not work that way. There is no single “perfect memory” that is simultaneously large, cheap, and fast enough to keep up with the CPU. Instead, real systems are built as a **pyramid-shaped memory hierarchy** made from storage technologies with very different physical properties.

This guide follows the reasoning that computer architects use:

1. **Face reality (storage technologies)**: Understand the physical principles, cost/speed trade-offs, and CPU communication mechanisms of different storage media.
2. **Identify the crisis (the CPU–memory gap)**: Recognize the severe speed imbalance caused by decades of uneven hardware evolution.
3. **Find the breakthrough (the principle of locality)**: Study the natural access patterns of real programs.
4. **Build the solution (memory hierarchy and caching)**: See how hardware properties and software behavior combine to create the illusion of a memory system that is large, fast, and inexpensive at the same time.

By the end, you should understand not only *what* the memory hierarchy is, but also *why* it exists, *how* it works, and *how* your own code can exploit it.

---

## 1. Storage Technologies: The Trade-off Between Speed, Capacity, and Cost

Computer storage falls into two broad categories:

- **Volatile memory** loses its contents when power is removed. It is typically used for CPU caches and main memory.
- **Nonvolatile memory** retains its contents without power. It is typically used for firmware and persistent storage.

No single technology is best at everything. Instead, each technology occupies a different point in the speed–capacity–cost trade-off space.

### 1.1 Random-Access Memory (RAM): SRAM vs. DRAM

Random-access memory (RAM) is the foundation of main memory and CPU caches. RAM is packaged into chips whose basic storage unit is a **cell**, which stores $1\text{ bit}$ (0 or 1). Multiple RAM chips are combined to form memory modules such as DIMMs.

RAM comes in two fundamentally different varieties: **static RAM (SRAM)** and **dynamic RAM (DRAM)**.

| Feature / Dimension | SRAM (Static RAM) | DRAM (Dynamic RAM) | Underlying Cause and System Impact |
| :--- | :--- | :--- | :--- |
| **Transistors per bit** | $4 \sim 6$ | $1$ plus $1$ tiny capacitor | SRAM circuits are complex and consume large die area; DRAM is ultra-compact with high density. |
| **Relative access time** | $1\times$ (ultra-fast, $\approx 1 \sim 4\text{ ns}$) | $10\times$ (slower, $\approx 20 \sim 60\text{ ns}$) | SRAM uses bistable flip-flop circuits with stable signals; DRAM requires time to charge and discharge capacitors. |
| **Refresh requirement** | **None** while powered | **Must be refreshed periodically** (every $\approx 10 \sim 100\text{ ms}$) | DRAM capacitors leak charge over time, and reading a capacitor depletes its charge, requiring a write-back refresh. |
| **Error correction (EDC)** | Optional; highly resistant to disturbance | **Mandatory**; sensitive to cosmic rays and interference | Tiny DRAM capacitors are easily flipped by electromagnetic noise or alpha particles, requiring error detection and correction. |
| **Relative manufacturing cost** | $100\times$ (extremely expensive) | $1\times$ (very inexpensive) | Transistor count and silicon die area directly determine manufacturing cost. |
| **Typical use cases** | **CPU caches (L1, L2, L3)** | **Main memory, graphics frame buffers** | **Play to strengths**: use small amounts of expensive SRAM close to the CPU, and large amounts of cheap DRAM for main memory. |

> **Key takeaway**: Think of SRAM as a highly paid Olympic sprinter: fast, reliable, expensive, and space-consuming. Think of DRAM as a massive workforce of low-wage workers who need water breaks every few minutes: slower, high-capacity, and cheap. Both lose all information when power is cut.

---

### 1.2 Nonvolatile Memory (ROM and Flash)

If RAM loses everything when power is turned off, where does the CPU fetch its very first instruction when you press the power button? The answer is **nonvolatile memory**. For historical reasons, these devices are collectively called **read-only memory (ROM)**, even though modern versions can often be both read and written.

Based on how they are programmed and erased, nonvolatile memories evolved through several generations:

1. **Mask ROM**: Programmed permanently at the factory using photolithographic masks; it can never be modified afterward.
2. **Programmable ROM (PROM)**: Manufactured blank; users can write data to it **once** using a special device that blows internal micro-fuses with high current.
3. **Erasable programmable ROM (EPROM)**: Has a transparent quartz window on the chip package. Shining intense ultraviolet (UV) light or X-rays through the window for several minutes erases the entire chip so it can be reprogrammed.
4. **Electrically erasable programmable ROM (EEPROM)**: Can be erased and rewritten directly on the circuit board using specific electrical signals; no UV light is required.
5. **Flash memory**: The dominant modern nonvolatile storage technology. A variant of EEPROM, Flash memory’s defining feature is **partial erasure at the block level** rather than wiping the entire chip. Physically, repeated high-voltage erasures degrade the oxide layer, causing Flash blocks to wear out after roughly **$100,000$ write/erase cycles**.

**Three primary applications of nonvolatile memory**:

- **Firmware**: Programs stored in motherboard ROMs, such as **BIOS/UEFI** executed at boot time, as well as microcode controllers inside disk drives, network cards, and GPUs.
- **Solid-state drives (SSDs) and portable storage**: Replacing spinning hard drives in USB flash drives, smartphones, tablets, laptops, and data-center servers.
- **Disk caches**: Accelerating storage-subsystem responsiveness using fast nonvolatile buffers.

---

### 1.3 How Does the CPU Talk to Main Memory? Bus Transactions

RAM chips for main memory live outside the CPU package and communicate with the processor over a motherboard **bus**.

#### What Is a Bus?

A bus is a collection of parallel wires that carry **address, data, and control signals** between computer components. Buses are typically shared among multiple devices, so only one device can transmit on the bus at any given instant.

In the classic architectural abstraction, data flows between the CPU and main memory along the path shown below:

![Classic CPU–main memory bus architecture](../../assets/figures/lectures/11-memory-hierarchy/cpu-memory-bus-architecture.png)

Modern systems often use high-speed point-to-point interconnects such as PCIe, but the logical model remains the same.

Let’s trace two concrete x86-64 assembly instructions to see how data travels across these buses.

#### 1. Memory Read Transaction (Load Operation): `movq A, %rax`

This instruction loads an 8-byte word from memory address `A` into CPU register `%rax`. Internally, the hardware executes a **three-step choreography**:

1. **CPU places the address on the bus**: The CPU drives target address `A` onto the system bus; the I/O bridge forwards it onto the memory bus.
2. **Main memory fetches the data**: The memory controller senses address `A`, reads the word `x` from the DRAM array, and places `x` onto the memory bus.
3. **CPU latches the data**: Word `x` travels back through the I/O bridge onto the system bus; the CPU bus interface reads `x` and copies it into `%rax`.

#### 2. Memory Write Transaction (Store Operation): `movq %rax, A`

This instruction stores the contents of `%rax` into memory address `A`, also in **three steps**:

1. **CPU places the address on the bus**: The CPU drives target address `A` onto the bus. Main memory reads the address and waits for the incoming data.
2. **CPU places the data on the bus**: The CPU drives data word `y` from `%rax` onto the bus.
3. **Main memory stores the data**: Main memory reads `y` from the bus and writes it into the storage cells corresponding to address `A`.

> **Crucial insight**: Why do these three bus steps matter?
>
> Inside the CPU chip, the arithmetic logic unit (ALU) connects directly to the register file, allowing register reads and writes in **1 clock cycle (sub-nanosecond)**. Accessing main memory, however, forces signals off-chip across the system bus, I/O bridge, and memory bus. As a result, a single DRAM access takes **$50 \sim 100\text{ ns}$**, which is slower than a register access by **$1 \sim 2$ orders of magnitude ($10\times \sim 100\times$)**.

---

### 1.4 Hard Disk Drives (HDDs): A Spinning Magnetic World

When we need to store hundreds of gigabytes or multiple terabytes of data, DRAM becomes prohibitively expensive and lacks persistence. For massive, nonvolatile storage, traditional systems rely on rotating **hard disk drives (HDDs)**.

#### 1. Physical Geometry of a Disk Drive

Opening an HDD reveals a precision mechanical assembly:

![Components of a hard disk drive](../../assets/figures/lectures/11-memory-hierarchy/disk-drive-components-diagram.png)

- **Platters**: Rigid disks made of glass or aluminum coated on both sides with magnetic material that encodes binary `0`s and `1`s via magnetic polarity. A drive typically contains multiple platters.
- **Surfaces**: Each platter has two recording surfaces, top and bottom.
- **Spindle**: A central shaft that spins all platters at a constant high rotational speed, typically $5400\text{ RPM}$ or $7200\text{ RPM}$.
- **Tracks**: Concentric rings etched magnetically onto each surface where data bits are recorded.
- **Sectors**: Arc-shaped segments dividing each track. A sector is the **smallest physical unit** read from or written to a disk. Historically this was $512\text{ bytes}$; today it is commonly $4096\text{ bytes}$. Sectors are separated by **gaps** containing formatting and synchronization metadata rather than user data.
- **Cylinders**: In a multi-platter drive, the collection of all tracks across all surfaces that lie at the **exact same radial distance** from the spindle, forming a virtual 3D cylinder.
- **Arms and read/write heads**: Each surface has its own read/write head mounted at the tip of an actuator arm. As the platters spin, aerodynamic lift floats the heads on an **air cushion just nanometers thick** above the surface. An **actuator** moves all arms **radially in unison**, positioning every head over the same cylinder simultaneously.

#### 2. Recording Zones and Disk Capacity Calculation

In early hard drives, every track held the exact same number of sectors. This wasted space because **outer tracks have a much larger circumference than inner tracks**, stretching the gaps between outer sectors unnecessarily.

To maximize density, modern HDDs use **multiple-zone recording**: tracks on a surface are partitioned into disjoint concentric bands called **recording zones**.

- All tracks within a given zone contain the same number of sectors, determined by the innermost track of that zone.
- Outer zones pack significantly more sectors per track than inner zones.

Consequently, total disk capacity is calculated using the **average number of sectors per track**:

$$
\mathrm{Capacity} =
\frac{\mathrm{Bytes}}{\mathrm{Sector}}
\times
\frac{\mathrm{Average\ sectors}}{\mathrm{Track}}
\times
\frac{\mathrm{Tracks}}{\mathrm{Surface}}
\times
\frac{\mathrm{Surfaces}}{\mathrm{Platter}}
\times
\frac{\mathrm{Platters}}{\mathrm{Disk}}
$$

> **Calculation example**: Consider a disk with 5 platters, 2 surfaces per platter, 20,000 tracks per surface, an average of 300 sectors per track, and 512 bytes per sector:
>
> $$
> \text{Capacity}
> = 512 \times 300 \times 20{,}000 \times 2 \times 5
> = 30{,}720{,}000{,}000\text{ bytes}
> = 30.72\text{ GB}
> $$
>
> _Note_: Storage manufacturers define units in decimal ($1\text{ GB} = 10^9\text{ bytes}$), whereas operating systems often report memory and storage using binary prefixes ($1\text{ GiB} = 2^{30}\text{ bytes}$). This is why a drive usually shows slightly less capacity in your OS than the number printed on the box.

#### 3. Anatomy of Disk Access Time

Because HDDs rely on physical mechanical movement, reading a target sector is a slow process. The average total access time $T_{\text{access}}$ consists of three components:

$$
T_{\text{access}} =
T_{\text{avg seek}}
+
T_{\text{avg rotation}}
+
T_{\text{avg transfer}}
$$

1. **Seek time ($T_{\text{avg seek}}$)**: Time required to move the actuator arm and position the read/write head over the target cylinder. Constrained by mechanical inertia, typical average seek times are **$3 \sim 9\text{ ms}$**.
2. **Rotational latency ($T_{\text{avg rotation}}$)**: Once on the target track, the time spent waiting for the platter to spin the first bit of the target sector under the head. In the worst case, the sector just passed the head, requiring a full rotation; in the best case, it is already there, giving zero latency. On average, **rotational latency equals half a revolution**:

   $$
   T_{\mathrm{avg\ rotation}} =
   \frac{1}{2}
   \times
   \frac{60\ \mathrm{seconds}}{1\ \mathrm{minute} \times \mathrm{RPM}}
   \times
   1000\ \mathrm{ms/second}
   $$

   For a $7200\text{ RPM}$ drive:

   $$
   T_{\mathrm{avg\ rotation}} =
   \frac{1}{2}
   \times
   \frac{60}{7200}
   \times 1000
   \approx 4.17\ \mathrm{ms}
   \approx 4\ \mathrm{ms}
   $$

3. **Transfer time ($T_{\text{avg transfer}}$)**: Time required to read all bits of the target sector as it passes beneath the head. This equals one rotation time divided by the average number of sectors per track:

   $$
   T_{\mathrm{avg\ transfer}} =
   \frac{60\ \mathrm{seconds}}{\mathrm{RPM}}
   \times
   \frac{1}{\mathrm{Average\ sectors\ per\ track}}
   \times
   1000\ \mathrm{ms/second}
   $$

   For a $7200\text{ RPM}$ drive with 400 sectors per track:

   $$
   T_{\mathrm{avg\ transfer}} =
   \frac{60}{7200}
   \times
   \frac{1}{400}
   \times
   1000
   \approx 0.0208\ \mathrm{ms}
   \approx 0.02\ \mathrm{ms}
   $$

> **Staggering orders of magnitude**:
>
> - Illustrative sector access time (using near-worst-case $9\text{ ms}$ seek and $\approx 4\text{ ms}$ rotation):
>
>   $$
>   T_{\text{access}}
>   \approx 9\text{ ms} + 4\text{ ms} + 0.02\text{ ms}
>   = 13.02\text{ ms}
>   $$
>
> - **Transfer time ($\approx 0.02\text{ ms}$) is practically negligible.** Roughly **$99.8\%$** ($\frac{13.00}{13.02} \approx 99.85\%$) of this disk access time is spent physically moving the arm and waiting for the platter to spin.
> - **The chasm**: SRAM takes about $4\text{ ns}$, DRAM takes about $60\text{ ns}$, and an HDD takes about $13{,}000{,}000\text{ ns}$ ($13\text{ ms}$). In order-of-magnitude terms, an HDD is roughly $10^5\times$ slower than DRAM and over $10^6\times$ slower than SRAM.

#### 4. Logical Disk Blocks and DMA Transfers

To shield the OS and CPU from complex 3D `(surface, track, sector)` geometry, modern drives include an embedded hardware/firmware chip called the **disk controller**.

- **Logical disk blocks**: The disk controller abstracts all usable physical sectors as a one-dimensional array of **logical blocks** numbered $0, 1, 2, \dots$. An internal mapping table translates each logical block number into its physical `(surface, track, sector)` coordinates.
- **Bad-sector remapping**: Each recording zone reserves hidden **spare cylinders**. If a physical sector goes bad, the controller transparently remaps its logical block to a healthy spare sector. This is another reason formatted capacity is slightly smaller than raw physical capacity.

**How does the CPU read from disk? DMA and interrupts**

Because disks are extremely slow, having the CPU sit idle waiting $10\text{ ms}$ for a disk read would waste tens of millions of clock cycles. Instead, systems use **direct memory access (DMA)** and **hardware interrupts**:

1. **CPU initiates the transfer**: The CPU writes three parameters to memory-mapped I/O ports belonging to the disk controller: **a read command, the logical block number, and the destination address in main memory**. The CPU then immediately switches to executing other tasks.
2. **Autonomous DMA transfer**: The disk controller seeks to the sector, reads the data, and **takes control of the bus** to write the data directly into main memory via the I/O bridge, with zero CPU involvement.
3. **Interrupt notification**: Once the transfer completes, the disk controller asserts a signal on an **interrupt pin** on the CPU chip. The CPU pauses its current work, handles the interrupt, and resumes the process that requested the disk data.

---

### 1.5 Solid-State Disks (SSDs): The Flash Storage Revolution

**Solid-state disks (SSDs)** eliminate platters, spindles, and moving arms entirely. They consist purely of **Flash memory chips** and a **Flash Translation Layer (FTL)**.

#### 1. Internal Organization and the “Erase-Before-Write” Rule

Externally, an SSD masquerades as a standard block device, accepting logical block read/write requests that the FTL firmware translates into physical Flash addresses.

Physically, Flash memory is organized into two levels:

- **Pages**: Typically $4\text{ KB} \sim 16\text{ KB}$ (older/legacy designs also used $512\text{ B} \sim 2\text{ KB}$); the **smallest unit that can be read or written**.
- **Blocks**: Groups of tens to hundreds of pages (e.g., $64 \sim 512$ pages depending on Flash geometry), distinct from logical disk blocks; the **smallest unit that can be erased**.

Flash imposes a strict physical constraint: **while individual pages can be read or written randomly, a page can only be written after the entire block containing it has been erased and reset to all 1s.**

- Modifying an existing page cannot be done in place. Instead, the FTL must **copy valid pages into a freshly erased block, write the updated page, and reclaim/erase the old block** (often combined with background garbage collection and wear-leveling).
- Because block erasures and extra data movement—a phenomenon known as **write amplification**—add overhead, **random writes are noticeably slower than sequential writes**. For example, an Intel SSD 730 achieves $550\text{ MB/s}$ sequential read versus $365\text{ MB/s}$ random read, and $470\text{ MB/s}$ sequential write versus $303\text{ MB/s}$ random write.

#### 2. SSD vs. HDD Comparison

| Comparison Dimension | Solid-State Disk (SSD) | Hard Disk Drive (HDD) |
| :--- | :--- | :--- |
| **Physical construction** | Pure semiconductor electronics; **no moving parts** | Precision mechanics: spinning platters and floating heads |
| **Read/write performance** | Ultra-fast: microsecond latency; up to several GB/s | Slow: millisecond latency limited by seek and rotation |
| **Power and shock resistance** | Low power, low heat, highly resistant to drops and vibration | Higher power draw; fragile, because shocks can crash heads into platters |
| **Lifespan and endurance** | About $100{,}000$ erase cycles per block, mitigated by FTL **wear-leveling** algorithms that spread writes evenly | No strict write limit, but susceptible to mechanical bearing and motor failure |
| **Cost per byte** | Higher; historically about $30\times$ HDD cost, though the gap has narrowed dramatically | Ultra-cheap; ideal for massive cold-data archiving |

---

## 2. The Emerging Crisis: The Widening CPU–Memory Gap

Looking across three decades of hardware evolution from 1985 to 2015 reveals a severe architectural imbalance known as **the CPU–memory gap**.

- **The CPU surge and the “power wall”**:
  - From 1985 to 2003, transistor scaling allowed CPU clock speeds to double every $18 \sim 24$ months, slashing single-core cycle times from $166\text{ ns}$ down to $0.30\text{ ns}$.
  - **The 2003 inflection point (the power wall)**: Dynamic chip power scales proportionally with clock frequency. Pushing frequencies higher would have turned CPUs into multi-kilowatt hotplates. Hitting the power wall, architects pivoted to **multicore parallelism** with 2, 4, 8, or more cores, pushing the **effective cycle time** (a throughput-normalized measure of compute pace across cores) down toward the $0.08\text{ ns}$ range even as raw clock frequencies leveled off.
- **Storage lags behind**:
  - **SRAM** kept pace reasonably well, dropping from $150\text{ ns}$ to about $1.3\text{ ns}$, staying within one order of magnitude of the CPU.
  - **DRAM** access times improved $10\times$, from $200\text{ ns}$ to $20\text{ ns}$, yet fell behind the CPU by **hundreds of times**, compared with near-parity in 1985.
  - **HDD** seek times improved from $75\text{ ms}$ to $3\text{ ms}$, leaving a staggering **$7 \sim 8$ order-of-magnitude ($10{,}000{,}000\times+$)** chasm between CPU and disk.

> **The core dilemma**: CPUs execute instructions at blinding speed, yet programs and data reside in sluggish DRAM and disks. Without solving this bottleneck, even the fastest processor spends most of its life stalled, “starving” for data.

---

## 3. The Key to the Solution: The Principle of Locality

Since physics prevents us from building gigabytes of cheap SRAM, our salvation lies in **the inherent behavior of computer programs**.

Computer scientists observed that well-written programs almost universally obey a powerful law called the **principle of locality**, also called **locality of reference**:

> **Programs tend to reference data and instructions at memory addresses that are equal to, or near, those they have recently referenced.**

Locality manifests in two distinct forms: temporal locality and spatial locality.

### 3.1 Temporal Locality

- **Definition**: If a memory location, whether data or instruction, is referenced once, it is likely to be **referenced again** in the near future.
- **Intuition**: If you pull a copy of _Introduction to Algorithms_ off your bookshelf to look up a formula, you will likely keep it on your desk and flip through it again a few minutes later.
- **In code**: Instructions inside a loop body, which are executed repeatedly on every iteration, and accumulator variables such as `sum`.

### 3.2 Spatial Locality

- **Definition**: If a memory location is referenced once, memory locations with **nearby addresses** are likely to be referenced in the near future.
- **Intuition**: When visiting the library to check out _CSAPP_ from Aisle 3, you are likely to browse adjacent books on computer networks or operating systems on the same shelf.
- **In code**: Sequential instruction execution, because instructions are stored contiguously in memory, and traversing an array sequentially in memory order.

---

### 3.3 Hands-On Practice: Evaluating Code Locality

Being able to **evaluate code locality at a glance and write locality-friendly code** is an essential skill for every systems-minded programmer. Let’s analyze three C functions that sum array elements.

#### Case 1: 1D Array Summation (Fundamentals)

```c
int sum_vec(int a[], int n) {
    int i, sum = 0;
    for (i = 0; i < n; i++)
        sum += a[i];
    return sum;
}
```

Let’s break down both **data references** and **instruction references**:

- **Variable `sum`**: Read and written on every loop iteration, giving **excellent temporal locality**.
- **Array `a[i]`**: Elements `a[0], a[1], a[2], ...` are stored contiguously in memory. Incrementing `i` by 1 steps forward by one element at a time. Visiting every $k$-th element is called a **stride-$k$ reference pattern**. This loop uses a **stride-1 reference pattern**, giving **excellent spatial locality**. Each element is used once, so its temporal locality is poor.
- **Loop instructions**: Stored contiguously and executed sequentially, giving spatial locality, while repeated $n$ times, giving temporal locality. The loop therefore has **strong temporal and spatial locality**.

#### Case 2: 2D Array Traversal — A Night-and-Day Difference

In C, multidimensional arrays are laid out linearly in memory in **row-major order**: all elements of row 0 are stored contiguously, followed immediately by row 1, and so on.

Compare these two functionally identical functions:

```c
// Version A: Row-major traversal (excellent spatial locality)
int sum_array_rows(int a[M][N]) {
    int i, j, sum = 0;
    for (i = 0; i < M; i++)
        for (j = 0; j < N; j++)
            sum += a[i][j];  // Access order: a[0][0], a[0][1], ..., a[0][N-1], a[1][0]...
    return sum;
}

// Version B: Column-major traversal (catastrophic spatial locality)
int sum_array_cols(int a[M][N]) {
    int i, j, sum = 0;
    for (j = 0; j < N; j++)
        for (i = 0; i < M; i++)
            sum += a[i][j];  // Access order: a[0][0], a[1][0], a[2][0]... jumps N integers each step!
    return sum;
}
```

- **Version A**: The inner loop varies column index `j`, advancing the memory address by just 4 bytes, one `int`, per step. This is a textbook **stride-1 pattern** with optimal spatial locality.
- **Version B**: Simply swapping the `for` loops causes the inner loop to vary row index `i`, leaping across **$N$ elements per step**, which is a **stride-$N$ pattern**. For large matrices, Version B runs **over an order of magnitude ($10\times+$) slower** than Version A.

#### Case 3: 3D Array Loop Reordering Challenge

Given a 3D array `int a[M][N][N]` with the inner statement fixed as `sum += a[k][i][j]`, how should you nest the three `for` loops to achieve optimal stride-1 spatial locality?

```c
int sum_array_3d(int a[M][N][N]) {
    int i, j, k, sum = 0;
    // Optimal nesting: put the rightmost array index in the innermost loop.
    for (k = 0; k < M; k++)
        for (i = 0; i < N; i++)
            for (j = 0; j < N; j++)
                sum += a[k][i][j];
    return sum;
}
```

> **Golden rule**: In row-major languages such as C and C++, the rightmost subscript varies fastest in memory. **Always bind the rightmost array index to the innermost loop variable** to guarantee contiguous stride-1 access.

---

## 4. Putting It Together: The Memory Hierarchy and Caching

Now let’s unite three foundational ideas:

1. **Hardware economics**: Faster storage costs more per byte and holds less data; slower storage is cheap and spacious.
2. **The performance bottleneck**: A massive speed gap separates the CPU from main memory and disk.
3. **Software behavior**: Well-structured programs exhibit strong temporal and spatial locality.

These three truths complement one another beautifully. Together they give rise to one of computer architecture’s crowning achievements: **the memory hierarchy**.

### 4.1 The Memory Hierarchy Pyramid

Rather than relying on a single monolithic memory, computers organize storage devices of varying speeds, capacities, and costs into a pyramid spanning levels $L0$ through $L6$:

```text
                    ▲  Smaller, faster, and costlier (per byte) storage devices
                   / \
                  /L0 \      CPU registers — hold words retrieved from L1 cache
                 /-----\
                /  L1   \    L1 cache (SRAM) — holds cache lines retrieved from L2 cache
               /---------\
              /    L2     \  L2 cache (SRAM) — holds cache lines retrieved from L3 cache
             /-------------\
            /      L3       \ L3 cache (SRAM) — holds cache lines retrieved from main memory
           /-----------------\
          /        L4         \ Main memory (DRAM) — holds disk blocks retrieved from local disks
         /---------------------\
        /          L5           \ Local secondary storage (HDD/SSD) — holds files from remote servers
       /-------------------------\
      /            L6             \ Remote secondary storage (distributed file systems, web servers)
     ▼   Larger, slower, and cheaper (per byte) storage devices
```

#### Core Operating Principle: Recursive Caching

The entire hierarchy obeys a single, elegant, recursive rule:

> **For every level $k$, the smaller, faster storage device at level $k$ acts as a cache for the larger, slower storage device at level $k+1$.**

- **What is a cache?**
  A cache is a small, fast storage device that serves as a **staging area for a subset of the data objects** stored in a larger, slower device.
- _Everyday analogy_: You live in an off-campus apartment ($L5$ disk), carry a backpack ($L4$ main memory) to campus, place the textbook and pen needed for your current lecture onto your desk ($L1$ cache), and keep the exact page you are reading open in front of your eyes ($L0$ registers). Checking a formula takes a quick glance down at register/L1 speed rather than commuting back to your apartment at disk speed.
- **Why does it work so well?**
  Thanks to the **principle of locality**, programs spend most of their time repeatedly accessing data already staged at level $k$, and rarely need to reach down into level $k+1$. Thus, level $k+1$ can safely use slow, inexpensive, high-capacity hardware.

**The big idea**: The memory hierarchy creates a unified pool of storage that **costs nearly as little per byte as the cheap storage at the bottom, yet serves data to programs at nearly the speed of the ultra-fast storage at the top.**

---

### 4.2 General Caching Mechanics: Blocks, Hits, and Misses

Although different cache levels are managed by varying combinations of hardware and software, all caches follow the same abstract operational model.

#### 1. Unit of Transfer: The Block

Data is never transferred between adjacent levels $k$ and $k+1$ one byte at a time. Instead, it is copied in fixed-size chunks called **blocks**.

- In L1/L2/L3 caches, a block is called a **cache line** and is typically 64 bytes.
- Between DRAM and disk, a block is often called a **page** or **disk block** and is typically 4 KB.

Suppose storage at level $k+1$ is partitioned into 16 blocks, numbered 0 through 15, while the cache at level $k$ has only 4 slots and can hold a subset of 4 blocks at a time. When the CPU requests a word of data, one of two events occurs.

#### 2. Cache Hit

- **Process**: The CPU requests a word inside block 14. The cache controller checks level $k$, finds block 14 already sitting in one of its slots, and immediately delivers the word to the CPU.
- **Result**: **Cache hit.** Access is ultra-fast; level $k+1$ is never disturbed.

#### 3. Cache Miss

- **Process**: The CPU requests a word inside block 12. Level $k$ currently holds blocks 8, 9, 14, and 3, so block 12 is absent.
- **Result**: **Cache miss.** The system incurs a latency penalty to resolve the miss:
  1. Level $k$ requests the entire block 12 from level $k+1$.
  2. If a free slot exists in level $k$, block 12 is placed there. If the cache is full, a **replacement policy** selects an existing block, called the **victim block**, such as block 9, to evict and overwrite with block 12. Where blocks are allowed to live is governed by the cache’s **placement policy**.
  3. Finally, the requested word inside block 12 is returned to the CPU.

> **Why transfer entire blocks instead of single bytes?**
>
> To exploit **spatial locality**. Although accessing the first byte of block 12 triggers a miss, fetching the entire 64-byte block pulls adjacent bytes into the fast cache. This turns subsequent sequential reads into a string of rapid **cache hits**.

---

### 4.3 The Three Types of Cache Misses (The 3 Cs)

Understanding *why* misses happen is the key to performance tuning. Every cache miss falls into one of three categories, known as the **3 Cs**.

1. **Cold (compulsory) misses**
   - **Cause**: When a program starts, the cache is completely empty. The very first access to any block will inevitably miss.
   - **Characteristics**: Unavoidable baseline overhead. As the program runs and populates the cache, a process called **cache warmup**, cold misses subside.

2. **Capacity misses**
   - **Cause**: The set of blocks a program actively references over a phase of execution is called its **working set**. When the working-set size **exceeds the total capacity of the cache**, for example when a loop cycles through 8 blocks in a 4-block cache, the cache continuously evicts blocks that will soon be needed again.
   - **Mitigation**: Increase hardware cache size, or restructure algorithms using **cache blocking** or **tiling** to shrink the active working set.

3. **Conflict misses**
   - **Cause**: To keep hardware lookups fast, hardware caches restrict blocks from level $k+1$ to map to only **a tiny subset of slots, or a single fixed slot,** in level $k$.
   - **Classic example**: Suppose a 4-slot cache uses the placement rule `slot = block_number mod 4`. If a program alternates between accessing block 0 and block 8, both satisfy $0 \bmod 4 = 0$ and $8 \bmod 4 = 0$. Even though slots 1, 2, and 3 sit completely empty, blocks 0 and 8 repeatedly evict each other from slot 0, causing a **100% miss rate**.
   - **Mitigation**: Increase cache associativity in hardware, allowing a block to map to multiple slots, or adjust array dimensions and padding in software so that access strides do not collide modulo the cache size.

---

### 4.4 Caches Everywhere: A System-Wide Overview

Caching is not confined to L1/L2/L3 hardware. It is a universal architectural pattern spanning hardware, operating systems, and distributed networks.

> _Note_: Cycle counts below represent **rough order-of-magnitude benchmarks** from classic systems references (such as *CS:APP*) and typical multi-GHz processors; exact values vary by microarchitecture, OS, and workload.

| Cache Type | What Is Cached (Block Unit) | Physical Storage Location | Typical Latency (CPU Cycles) | Who Manages It? |
| --- | --- | --- | --- | --- |
| **CPU registers** | 4–8 byte words | Inside CPU core | 0 cycles (instantaneous) | **Compiler** (register allocation) |
| **TLB** | Virtual-to-physical page translations | On-chip CPU MMU | 0–1 cycle | **Hardware MMU** |
| **L1 cache** | 64-byte cache lines | On-chip core SRAM | About 4 cycles | **Hardware cache controller** |
| **L2 cache** | 64-byte cache lines | On-chip core SRAM | About 10 cycles | **Hardware cache controller** |
| **L3 cache** | 64-byte cache lines | Shared on-chip SRAM | About 40–75 cycles | **Hardware cache controller** |
| **Virtual memory** | 4-KB memory pages | Main memory (DRAM) | About 100–200 cycles | **Hardware MMU and OS kernel** |
| **Buffer cache** | Parts of disk files | Main memory (DRAM) | About 100–200 cycles | **OS kernel** (page cache) |
| **Disk cache** | Physical disk sectors | Disk controller onboard RAM | About 100,000 cycles | **Disk controller firmware** |
| **Network file cache** | Parts of remote files | Local disk (HDD/SSD) | About 10,000,000 cycles | **NFS/AFS client** |
| **Browser cache** | Web pages, images, JS/CSS assets | Local disk (HDD/SSD) | About 10,000,000 cycles | **Web browser** |
| **Web proxy cache** | Popular web pages and static assets | Proxy server disk | About 1,000,000,000 cycles | **Web proxy or CDN** |

---

## 5. Deep Dive: Inside DRAM Chip Architecture

To understand why DRAM is slower than SRAM, and why sequential access is faster even *inside* DRAM, let’s look under the hood of a DRAM chip.

### 5.1 2D Supercell Arrays and Two-Step RAS/CAS Addressing

A $d \times w$ DRAM chip holds $d \times w$ total bits organized into $d$ **supercells** of $w$ bits each. For example, a $16 \times 8$ chip has 16 supercells, each holding 8 bits, or 1 byte.

Rather than arranging those $d$ supercells in a 1D line, DRAM organizes them as an $r \times c$ **2D matrix**, where $r \times c = d$.

- _Why a 2D matrix? Pin economy._ Addressing 1,000,000 supercells in 1D would require 20 dedicated address pins on the chip package, driving up packaging costs. By organizing cells in 2D, the row address and column address **share the exact same set of address pins**, cutting pin count in half.

To read supercell `(2, 1)` (row 2, column 1) from a $16 \times 8$ DRAM chip arranged as a $4 \times 4$ matrix of supercells ($r=4, c=4$, each supercell holding 8 bits), the memory controller performs a **two-step strobe sequence**:

1. **Step 1: Row Access Strobe (RAS)**
   - The memory controller sends row index `2` over the address pins and asserts the `RAS` control signal.
   - The DRAM chip copies **all 4 supercells of row 2** into an on-chip high-speed buffer called the **internal row buffer**.

2. **Step 2: Column Access Strobe (CAS)**
   - The memory controller sends column index `1` over the *same* address pins and asserts the `CAS` control signal.
   - The DRAM chip selects supercell `(2, 1)` from the **internal row buffer** and sends its 8 bits over the data pins back to the memory controller. At the same time, it writes the row buffer back into row 2’s capacitors to refresh them.

> **Low-level performance takeaway**: Once `RAS` loads a row into the internal row buffer, subsequent reads to other columns *in that same row* require only fast `CAS` strobes, bypassing the slow `RAS` step completely. Even at the silicon capacitor level, hardware rewards **spatial locality**.

### 5.2 Memory Modules and Enhanced DRAM Evolution

- **Memory modules (DIMMs)**: A single DRAM chip outputs only 8 bits (`x8` interface, 1 byte) at a time, whereas a 64-bit CPU reads and writes 64 bits (8 bytes) per transaction. Therefore, a memory module mounts **8 identical DRAM chips (e.g., $8\text{M} \times 8$ chips) in parallel**. When the memory controller broadcasts `(row=i, col=j)`, all 8 chips simultaneously read their `(i, j)` supercell, assembling a full 64-bit word for the CPU.
- **The enhanced DRAM family**: While the basic DRAM capacitor cell has not changed since its invention in 1966, interface enhancements have dramatically boosted bandwidth:
  - **SDRAM (synchronous DRAM)**: Replaces asynchronous control signals with a synchronized clock shared with the memory controller, streamlining command timing.
  - **DDR SDRAM (double data-rate SDRAM)**: Transfers data on **both the rising and falling edges** of the clock signal, doubling throughput at the same clock frequency. Subsequent generations, **DDR2, DDR3, DDR4, and DDR5**, multiply bandwidth further by widening internal **prefetch buffers**: 2 bits in DDR, 4 bits in DDR2, 8 bits in DDR3, and so on.

---

## 6. Summary

1. **Physical storage trade-offs**: Storage technologies trade off speed, capacity, cost per byte, and volatility. **SRAM** is ultra-fast and costly, so it is used for caches. **DRAM** is dense and cheap but requires refreshing, so it is used for main memory. **SSDs and HDDs** are nonvolatile and vast, so they are used for secondary storage.
2. **The CPU–memory gap**: Over decades, CPU compute speed has vastly outpaced DRAM and disk latencies, making memory access the primary bottleneck in modern computing.
3. **Locality is the key**: Programs naturally exhibit **temporal locality**, reusing recently accessed items, and **spatial locality**, accessing items adjacent to recently accessed ones.
4. **The memory hierarchy**: Arranging storage in a pyramid where level $k$ caches level $k+1$ combines with locality to deliver a memory system nearly as cheap as the bottom tier and nearly as fast as the top tier.
5. **The 3 Cs of cache misses**: Cache misses arise from **cold (compulsory)** startup accesses, **capacity** limits when the working set overflows the cache, and **conflict** collisions caused by restrictive placement rules.
6. **Practical guidance for programmers**: When writing performance-critical code, especially over large arrays and matrices, align your access patterns with memory layout, such as row-major traversal in C, and use **stride-1 sequential access** to unlock order-of-magnitude speedups on real hardware.
