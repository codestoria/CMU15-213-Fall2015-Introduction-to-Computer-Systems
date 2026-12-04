# Exceptional Control Flow: Exceptions and Processes

## 1. Normal Control Flow and Why Systems Need Exceptions

From the moment you power on a computer until you shut it down, each processor core does essentially one thing: it reads and executes (interprets) a sequence of machine instructions, one after another. This sequence of instructions is the processor's **physical control flow**.

In a simple, strictly sequential program, instructions advance one step at a time unless redirected by standard control-flow mechanisms:

1. **Jumps and branches:** Conditional and unconditional transfers of control driven by program state (such as comparing values and inspecting condition codes).
2. **Procedure calls and returns:** Transferring control to a subroutine and returning to the caller when that subroutine finishes.

Jumps, branches, calls, and returns are well suited for reacting to changes inside a program's own state, such as loop counters or conditional branches. However, they are **insufficient** for building a useful, responsive computer system. A real system must also react to changes in **system state** — events that are not simply part of a single instruction's normal progress:

- A disk controller finishes transferring data into memory, or a network adapter receives a packet.
- A program executes an instruction that divides by zero or references an unmapped memory address.
- A user presses `Ctrl-C` at the keyboard to interrupt a running program.
- A hardware timer expires, signaling that the operating system should check whether another program needs the CPU.

To respond to these events cleanly, hardware and operating system software work together to provide **Exceptional Control Flow (ECF)**. ECF refers to changes in control flow that go beyond normal sequential execution, jumps, branches, calls, and returns. It exists at multiple levels of a computer system:

- **Low-level mechanisms:**
  1. **Exceptions:** Changes in control flow triggered by low-level system events, implemented using a combination of hardware and operating system (OS) kernel software.
- **Higher-level mechanisms:**
  2. **Process context switches:** Switching execution from one process to another, implemented by OS kernel software and a hardware timer.
  3. **Signals:** Software notifications delivered to processes by the OS kernel.
  4. **Nonlocal jumps (`setjmp` and `longjmp`):** Transferring control directly out of one function to another location or caller higher up the call stack, implemented by the C runtime library.

This guide covers **exceptions**, **processes**, and **process control** — the core mechanisms that let an operating system respond to hardware and instruction events, run multiple programs safely, and create or replace processes.

---

## 2. Exceptions: Controlled Entry into the OS Kernel

### What Is an Exception?

An **exception** is a transfer of control from a running program to the **OS kernel** in response to an **event** (a change in processor or system state).

Here, the **kernel** is the memory-resident portion of the operating system. While an operating system includes many programs and utilities (such as shells, file tools, and system monitors), the kernel resides in protected memory and manages core resources — including memory, processes, and hardware devices. User programs cannot directly invoke kernel functions or read and write kernel data structures directly because unguarded access would break system isolation and stability. Exceptions provide the controlled mechanism that transfers execution into the kernel when an event occurs.

When an event happens while executing instruction $I_{\text{current}}$ (with $I_{\text{next}}$ as the next instruction in sequence):

1. The processor detects the event and transfers control via an exception to an **exception handler** in the kernel.
2. The kernel performs **exception processing** to handle the event.
3. After handling finishes, execution takes one of three paths:
   - **Return to $I_{\text{current}}$:** Control returns to the instruction that triggered the exception so it can be re-executed (used for recoverable faults such as page faults).
   - **Return to $I_{\text{next}}$:** Control resumes at the next instruction that would have run had the event not occurred.
   - **Abort:** The program is terminated because execution cannot safely continue or recover.

### Hardware and Kernel Collaboration: Exception Tables

Exceptions require both **hardware** and **OS kernel software** working in tandem:

- **Hardware role:** When an event occurs, processor hardware detects it and transfers control (updating the program counter / instruction pointer) by indexing into a table.
- **OS kernel role:** During system startup (boot), the kernel allocates and initializes the **exception table** (also known as an **interrupt vector**) so that each entry holds the memory address of the corresponding exception handler routine.

Each event type has a unique non-negative integer **exception number** $k$. This number $k$ acts as an index into the exception table: whenever event $k$ occurs, the hardware looks up entry $k$ and transfers control to **exception handler $k$**.

---

## 3. Types of Exceptions

Exceptions are classified into two main categories — **asynchronous** and **synchronous** — depending on whether the triggering event originates outside the processor core or directly from executing an instruction.

### Asynchronous Exceptions (Interrupts)

**Asynchronous exceptions**, commonly called **interrupts**, are caused by events **external** to the processor. Because they originate outside the processor core, they are not triggered by executing a specific instruction and can occur between instructions during program execution.

- **How hardware signals an interrupt:** External hardware signals the processor by asserting (setting high) the processor's **interrupt pin**.
- **Return behavior:** After the interrupt handler finishes running, control typically returns to the **next instruction** ($I_{\text{next}}$) that the interrupted program was about to execute. As a result, most interrupts happen transparently in the background from the perspective of ordinary program logic.

Key examples include:
- **Timer interrupts:** A hardware timer chip generates an interrupt every few milliseconds. **Why this matters:** Without periodic timer interrupts, a user program stuck in an infinite loop could hold onto the CPU indefinitely, leaving the kernel with no opportunity to regain control and schedule other processes.
- **I/O interrupts:** External devices notify the processor of state changes, such as a user typing `Ctrl-C` on a keyboard, a packet arriving at a network interface, or a disk controller finishing a data transfer into memory.

### Synchronous Exceptions

**Synchronous exceptions** happen **as a direct result of executing an instruction**. Because they are caused by instruction execution, they occur at well-defined points in a program's instruction stream. They fall into three categories:

| Category | Cause & Recoverability | Control Transfer / Outcome | Examples |
| :--- | :--- | :--- | :--- |
| **Traps** | Intentional | Returns to **next instruction** ($I_{\text{next}}$) | System calls, breakpoint traps, special instructions |
| **Faults** | Unintentional, possibly recoverable | Re-executes **current instruction** ($I_{\text{current}}$) or **aborts** | Page faults (recoverable), protection faults (unrecoverable), floating-point exceptions |
| **Aborts** | Unintentional, unrecoverable | **Aborts** current program | Illegal instructions, parity errors, machine checks |

#### Traps and System Calls
A **trap** is an intentional exception caused by a program. Its primary role is implementing **system calls**, which give user programs a controlled way to request kernel services (such as opening, reading, or writing files, creating processes, or exiting).

Although calling a system call in C looks like calling a regular function, it transfers control into the OS kernel. On Linux x86-64, each system call has a unique number (for example: `0` for `read`, `1` for `write`, `2` for `open`, `3` for `close`, `4` for `stat`, `57` for `fork`, `59` for `execve`, `60` for `exit`, and `62` for `kill`).

Tracing `open(filename, options)` shows how user code invokes a system call:
1. The C library wrapper function (`__open`) loads the system call number (`2` for `open`) into `%eax` (the lower 32 bits of `%rax`) and places arguments in registers (`%rdi`, `%rsi`, `%rdx`, `%r10`, `%r8`, `%r9`).
2. It executes the `syscall` instruction to enter the kernel's system-call handler (analogous to a trap into the OS kernel).
3. The kernel performs the file-open operation and places the return value in `%rax`. A non-negative return value is a small integer **file descriptor** used in subsequent I/O calls; a negative return value indicates an error (corresponding to a negative `errno` value).
4. After `syscall` returns to user code, instructions such as `cmp` check `%rax` for error values before the wrapper returns.

#### Faults: Recoverable vs. Unrecoverable
A **fault** is an unintentional error condition caused by an instruction that may either be fixed by the kernel or result in aborting the process:

- **Recoverable fault (Page fault):** Suppose a program writes to a valid memory location, such as `a[500] = 13` (using an illustrative instruction such as `movl $0xd, 0x8049d10` with a sample address), where the corresponding page of the program's virtual memory is currently on disk rather than in physical memory. Writing to that address triggers a **page fault**. The kernel's page-fault handler copies the needed page from disk into physical memory and returns to the **faulting (`movl`) instruction**. When `movl` re-executes, the page is now in memory and the write succeeds. This mechanism makes **virtual memory** possible.
- **Unrecoverable fault (Invalid memory reference):** Suppose instead a program writes out of bounds to an invalid address, such as `a[5000] = 13` (for `int a[1000]`). The `movl` instruction triggers a page fault, and the kernel's fault handler checks the faulting address. Because the address does not lie in a valid region of the process's address space, there is no valid page on disk to load. Instead, the kernel sends a `SIGSEGV` signal to the process, causing it to terminate with a **segmentation fault**.

#### Aborts
An **abort** is an unintentional and unrecoverable error — such as an illegal instruction, a memory parity error, or a hardware machine check. An abort never re-executes the instruction; it immediately aborts the current program.

---

## 4. Processes: Abstractions and Concurrency

### Program, Processor, and Process

A **process** is an instance of a running program. It is one of the most important ideas in computer science, and it is not the same thing as a **program** or a **processor**:

- A **program** is static code and data — it can exist as source code in a `.c` file, as an executable binary file on disk, or as bytes loaded into memory.
- A **processor** is the hardware that reads and executes instructions.
- A **process** is a dynamic, running execution instance of a program.

### Two Key Abstractions: Logical Control Flow and Private Address Space

A modern system runs many processes at the same time (as seen when running a process viewer like `top`, where each process has a unique integer **Process ID**, or **PID**). Even when sharing hardware with many other processes, a process gives each running program two key abstractions:

1. **Logical control flow:** Each program appears to have exclusive use of the CPU — its own sequence of instruction executions over time — provided by the kernel mechanism of **context switching**.
2. **Private address space:** Each program appears to have exclusive use of main memory, with its own isolated regions (such as code, data, heap, and stack), provided by the kernel mechanism of **virtual memory**.

### Multiprocessing: Single Core vs. Multicore

- **Traditional single-core execution:** A single processor core executes one instruction at a time. Multiple processes make progress concurrently by **interleaving** their executions over time (**multitasking**). When a process is not actively executing on the CPU, its register values are saved in memory so they can be restored later.
- **Modern multicore execution:** Multicore processors place multiple CPU cores on a single chip that share main memory (and some cache levels). Multiple cores can execute separate processes simultaneously in parallel, while the OS kernel schedules processes onto cores and performs context switches whenever there are more runnable processes than cores.

### Concurrency vs. Sequential Execution

Because each process has a logical control flow, we can compare two processes by whether their flows overlap in time:

- Two processes are **concurrent** if their logical control flows **overlap in time**.
- Otherwise, if one completes before the other begins, they are **sequential**.

For example, consider Process A, Process B, and Process C on a single core where Process A starts, is interrupted so Process B runs and finishes, then Process C runs and finishes, and finally Process A finishes:
- Process A and Process B are **concurrent** (their executions overlap in time).
- Process A and Process C are **concurrent** (their executions overlap in time).
- Process B and Process C are **sequential** (Process B finishes before Process C starts).

This definition of concurrency holds regardless of how many cores the system has. Even though concurrent flows on a single core are physically disjoint at any single instant, programmers often think of concurrent processes as running in parallel with one another.

### Context Switching

Processes are managed by the OS kernel. Crucially, **the kernel is not a separate process**; instead, kernel code runs as part of an existing process.

A **context switch** transfers control from one process to another by saving the current process's saved context (such as general-purpose registers), scheduling another process, and restoring the target process's saved context and virtual address space.

Specifically, a context switch happens as follows:

1. While Process A is running, an exception occurs (for example, a periodic timer interrupt or a system call/trap), transferring control into the kernel.
2. The kernel calls its **scheduler** to decide whether to continue running Process A or switch to another process, such as Process B.
3. If switching to Process B, the kernel saves Process A's current context (such as general-purpose registers, stack pointer, and program counter) into memory, switches to Process B's virtual address space, restores Process B's saved context into the CPU registers, and transfers control to Process B.
4. Process B resumes from where it left off. Later, another exception can bring control back to the kernel and resume Process A at its next instruction.

---

## 5. Process Control: Error Handling, States, and `fork`

Linux provides **system-level functions** that user programs call to create, inspect, and control processes (most of which invoke underlying system calls).

### Checking Return Values and Error Wrappers

On Linux, system-level functions typically return `-1` on error and set the global variable `errno` to indicate the cause.

**Hard-and-fast rule:** You **must check the return status of every system-level function** you call. The only exception is the small set of functions that return `void` (such as `exit` or `free`).

To keep examples concise while still checking errors, we can define an error-reporting helper `unix_error` (assuming standard headers such as `<stdio.h>`, `<stdlib.h>`, `<string.h>`, and `<errno.h>` are included):

```c
void unix_error(char *msg)  /* Unix-style error */
{
    fprintf(stderr, "%s: %s\n", msg, strerror(errno));
    exit(1);
}
```

And Stevens-style wrapper functions (capitalizing the first letter of the wrapped function) that check for errors and invoke unix_error (using `<sys/types.h>` and `<unistd.h>` for `pid_t` and `fork`):

```c
pid_t Fork(void)
{
    pid_t pid;

    if ((pid = fork()) < 0)
        unix_error("Fork error");
    return pid;
}
```

### Process IDs, States, and Termination

You can query process identifiers using:
- `pid_t getpid(void);` — returns the PID of the current process.
- `pid_t getppid(void);` — returns the PID of the parent process.

From a programmer's perspective, a process is in one of three states:
- **Running:** The process is either currently executing or waiting to be scheduled by the kernel.
- **Stopped:** The process's execution is suspended and it will not be scheduled until further notice (studied in detail with signals).
- **Terminated:** The process has stopped permanently and will not be scheduled again.

A process terminates for one of three reasons:
1. Receiving a signal whose default action is to terminate.
2. Returning from the `main` routine.
3. Calling `exit`:

```c
void exit(int status);
```

By convention, `0` indicates normal termination and a nonzero value indicates an error. Unlike typical functions that are called once and return once, `exit` is called once and **never returns**.

### Creating Processes with `fork`

A parent process creates a new running **child process** by calling `fork`:

```c
pid_t fork(void);
```

What makes `fork` distinctive — and initially surprising — is that **it is called once, but it returns twice**:
- It returns `0` to the **child process**.
- It returns the child's PID to the **parent process**.

The newly created child process is almost identical to the parent:
- It receives an **identical, yet separate**, copy of the parent's virtual address space (code, data, heap, and stack). Variables start with the same values after `fork` returns, but changes in one process do not modify variables in the other.
- It receives identical copies of the parent's open file descriptors (so parent and child share access to open files, such as `stdout`).
- It has a **different PID** from the parent.

Look at `fork.c`:

```c
int main()
{
    pid_t pid;
    int x = 1;

    pid = Fork();
    if (pid == 0) { /* Child */
        printf("child : x=%d\n", ++x);
        exit(0);
    }

    /* Parent */
    printf("parent: x=%d\n", --x);
    exit(0);
}
```

When `fork.c` runs:
- Right after `Fork()` returns, `x` equals `1` in both the parent and the child.
- The child increments `x` to `2` and prints `child : x=2`.
- The parent decrements `x` to `0` and prints `parent: x=0`.
- **Important consequence:** You **cannot predict** whether the parent or the child will execute first after `fork`. The kernel scheduler may run either process first and may switch between them. Never assume a fixed execution order between parent and child.

---

## 6. Modeling `fork` Programs with Process Graphs

When a program calls `fork` multiple times or nests `fork` calls inside conditionals, keeping track of all possible execution orders by hand can be tricky. A **process graph** models the partial ordering of statement executions in a concurrent program.

### Process Graph Rules

- Each **vertex** represents the execution of a statement.
- A directed **edge** $a \rightarrow b$ means statement $a$ **happens before** statement $b$.
- Edges can be labeled with variable values, and `printf` vertices can be labeled with their printed output.
- Each graph starts with a vertex that has no incoming edges.
- A **topological sort** is a linear (total) ordering of all vertices such that every edge points from left to right (every source vertex appears before its target vertex).
- Any topological sort of the process graph represents a **feasible total ordering** of statement executions. Any ordering that places a target vertex before a source vertex violates a happens-before constraint and is **infeasible**.

### Example 1: Feasible vs. Infeasible Orderings

Consider a process graph with vertices `a`, `b`, `c`, `d`, `e`, `f` and edges $a \rightarrow b$, $b \rightarrow c$, $c \rightarrow d$, $b \rightarrow e$, and $e \rightarrow f$:
- `a b e c f d` is a **feasible total ordering** because every edge points from left to right (`a` before `b`, `b` before `e` and `c`, `e` before `f`, and `c` before `d`), even though execution interleaves across branches.
- `a b f c e d` is an **infeasible total ordering** because `f` appears before `e`, violating $e \rightarrow f$. Within a single process's sequential code, statements execute in their written order.

### Example 2: Two Consecutive `fork` Calls (`fork2`)

```c
void fork2()
{
    printf("L0\n");
    fork();
    printf("L1\n");
    fork();
    printf("Bye\n");
}
```

In `fork2`:
1. The initial process prints `L0` once.
2. The first `fork()` creates one child (2 processes total), and both print `L1` (`L1` appears 2 times).
3. The second `fork()` creates one child from each of the 2 processes (4 processes total), and all 4 print `Bye` (`Bye` appears 4 times).

Because `L0` happens before the first `fork()`, which happens before `L1`, which happens before the second `fork()`, which happens before `Bye`:
- Outputs such as `L0`, `L1`, `L1`, `Bye`, `Bye`, `Bye`, `Bye` are **feasible**.
- An output where `Bye` appears before `L1` (such as `L0`, `Bye`, `L1`, ...) is **infeasible** because `L1` precedes the second `fork()` and `Bye` in every process.

### Example 3: Nested `fork` Calls (`fork4` and `fork5`)

In `fork4`, the branch `if (fork() != 0)` runs in the **parent** at each step:

```c
void fork4()
{
    printf("L0\n");
    if (fork() != 0) {
        printf("L1\n");
        if (fork() != 0) {
            printf("L2\n");
        }
    }
    printf("Bye\n");
}
```

Here, 3 processes exist in total: `L0` is printed once, `L1` once, `L2` once, and `Bye` three times (once by each of the 3 processes), always respecting the happens-before order `L0` $\rightarrow$ `L1` $\rightarrow$ `L2` along the parent's path.

In `fork5`, the condition is `if (fork() == 0)`, so the **child** enters the `if` body and forks again:

```c
void fork5()
{
    printf("L0\n");
    if (fork() == 0) {
        printf("L1\n");
        if (fork() == 0) {
            printf("L2\n");
        }
    }
    printf("Bye\n");
}
```

Again, 3 processes exist in total and `Bye` is printed three times, with `L0` happening before `L1` and `L1` happening before `L2` along the child chain.

---

## 7. Reaping Children and Synchronizing with `wait` and `waitpid`

### Zombies and Orphans

When a process terminates for any reason, the kernel does not immediately remove it completely from the system. Instead, the terminated process stays in a **zombie** state until its parent **reaps** it. The reason is that the parent may want to check how the child terminated and read its exit status, which are kept in kernel tables. A zombie is a terminated process whose exit status and associated OS table entries still consume kernel resources until reaped.

If a parent does not reap a terminated child, what happens?
- **Parent continues without reaping (`fork7`):** If a parent enters an infinite loop without calling `wait` or `waitpid`, a terminated child remains `<defunct>` (a zombie) in process listings like `ps` while the parent is alive. In long-running programs such as shells or servers that create many child processes, failing to reap children leaks kernel memory and can exhaust system resources or crash the kernel.
- **Parent terminates before child (`fork8`):** If a parent exits while a child is still running (for example, in an infinite loop), the child is not terminated automatically; if that child later terminates while its parent is already gone, the kernel arranges for the `init` process (`PID == 1`) — or an appropriate subreaper on modern Linux systems — to adopt and reap it.

### Reaping with `wait`

A parent reaps a terminated child and waits for a child to finish using `wait`:

```c
pid_t wait(int *child_status);
```

Calling `wait(&child_status)`:
- **Suspends** the calling process until **one** of its children terminates.
- Returns the `pid` of the child process that terminated.
- If `child_status != NULL`, sets the integer it points to with status information describing why the child terminated and its exit status. You inspect this value using macros from `<sys/wait.h>`:
  - `WIFEXITED(status)`: true if the child terminated normally (via `exit` or returning from `main`).
  - `WEXITSTATUS(status)`: returns the child's exit status when `WIFEXITED(status)` is true.
  - `WIFSIGNALED(status)` and `WTERMSIG(status)`: check termination due to an uncaught signal.
  - `WIFSTOPPED(status)`, `WSTOPSIG(status)`, and `WIFCONTINUED(status)`: check stopped or continued status.

In `fork9`:
- The child prints `HC: hello from child\n` and exits.
- The parent prints `HP: hello from parent\n`, calls `wait(&child_status)`, and after the child terminates, prints `CT: child has terminated\n`.
- Because child termination happens before `wait` returns in the parent, `CT` always occurs after the child terminates (so an ordering where `CT` appears before `HC` is infeasible).

When multiple children are created and terminate in an unpredictable order (as in `fork10`), calling `wait(&child_status)` in a loop reaps children in whichever order they finish.

### Waiting for a Specific Child with `waitpid`

To wait for a **specific** child process rather than whichever child finishes first, use `waitpid`:

```c
pid_t waitpid(pid_t pid, int *status, int options);
```

In `fork11`, after creating `N` children where child `i` exits with status `100 + i`, the parent loops from `i = N - 1` down to `0` and calls `waitpid(pid[i], &child_status, 0)`, waiting for and reaping each child in that specific order and checking `WIFEXITED` and `WEXITSTATUS`.

---

## 8. Loading and Running Programs with `execve`

Calling `fork` creates a new process, but that child initially runs the **same program** as the parent. To load and run a **different program** inside the current process, use `execve`:

```c
int execve(char *filename, char *argv[], char *envp[]);
```

### How `execve` Works

`execve` loads and runs the executable `filename` within the current process:
- `filename` can be a compiled object/binary file or a script file starting with `#!interpreter` (such as `#!/bin/bash`), which runs the specified interpreter on the script.
- `argv` is a `NULL`-terminated array of pointers to argument strings; by convention, `argv[0]` is `filename` (the program name/path).
- `envp` is a `NULL`-terminated array of pointers to `name=value` environment strings (such as `USER=droh`), related to functions like `getenv`, `putenv`, and `printenv` and the global `environ` variable.

When `execve` runs:
- It **overwrites** the current process's code, data, and stack (setting up a fresh address space image for the new program), resets caught signal handlers to their default actions (`SIG_DFL`), and preserves signals set to be ignored (`SIG_IGN`).
- It **retains** the same **PID** and open file descriptors.
- It is called once and **never returns** — except when an error occurs (for example, if `filename` does not exist), in which case it returns `-1` and sets `errno`.

### Stack Structure When a New Program Starts

When a new program begins after `execve`, its initial stack layout (growing downward toward lower addresses) includes:
- Null-terminated environment variable strings and command-line argument strings.
- The `envp` pointer array (`envp[0]` through `envp[n-1]` followed by `envp[n] == NULL`), with `envp` passed in `%rdx` and accessible via `environ`.
- The `argv` pointer array (`argv[0]` through `argv[argc-1]` followed by `argv[argc] == NULL`), with `argv` passed in `%rsi` and `argc` passed in `%rdi`.
- The stack frame for `__libc_start_main`, which prepares for and invokes the future stack frame for `main`.

### Using `fork` and `execve` Together

Calling `execve` directly replaces the calling program and does not return to it. To run another program while keeping the current process going (for instance, running a command from a shell), a program typically forks a child and calls `execve` in the child:

```c
/* Executes "/bin/ls -lt /usr/include" in a child process */
if ((pid = Fork()) == 0) { /* Child runs program */
    if (execve(myargv[0], myargv, environ) < 0) {
        printf("%s: Command not found.\n", myargv[0]);
        exit(1);
    }
}
```

Why separate process creation (`fork`) from loading a new program (`execve`)? Keeping them separate has two practical benefits:
1. You can spawn multiple processes running the **same** program (such as worker processes in a concurrent server) using `fork` alone.
2. You can run custom setup code in the child **between `fork` and `execve`** — such as adjusting file descriptors or modifying signal behavior — before the new program starts.

---

## 9. Summary

- **Exceptions** transfer control to the OS kernel in response to changes in system state using an exception table indexed by exception number $k$. They include **asynchronous interrupts** (external events such as timer and I/O interrupts) and **synchronous traps** (intentional, such as system calls), **faults** (unintentional and potentially recoverable such as page faults, or fatal such as invalid memory references), and **aborts** (unintentional and unrecoverable).
- **Processes** are running instances of programs that provide two illusions: **logical control flow** (via context switching) and a **private address space** (via virtual memory). Processes are **concurrent** when their logical control flows overlap in time.
- **`fork()`** creates a child process with a separate copy of the address space and copied open file descriptors; it is called once and **returns twice** (`0` to the child, child PID to the parent), with unpredictable scheduling order.
- **`exit(status)`** terminates a process; it is called once and **never returns**.
- **`wait(&status)`** and **`waitpid(pid, &status, options)`** synchronize with child termination and reap terminated children so they do not remain **zombies**.
- **`execve(filename, argv, envp)`** loads and runs a new program in the current process while preserving the PID and open files; it is called once and **never returns** unless an error occurs.
