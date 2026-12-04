# Exceptional Control Flow: Signals and Nonlocal Jumps

## Why Normal Control Flow Is Not Enough

When you write a standard C program, instructions execute sequentially from one statement to the next, with occasional detours for loops, conditional branches, and function calls/returns. This predictable path is called **control flow**. However, real computer systems constantly experience events outside a single program's immediate sequence of instructions — such as a user pressing `Ctrl-c`, a timer expiring, a process accessing invalid memory, or a child process terminating.

**Exceptional Control Flow (ECF)** is the mechanism computer systems use to respond to these events by abruptly altering a program's normal sequence of instructions. Earlier ECF mechanisms operate at the boundary between hardware and the operating system kernel (such as hardware exceptions and context switches). In this tutorial, we examine two mechanisms that bridge kernel or application logic with user-level control flow:

1. **Signals:** A kernel-level notification mechanism that sends small messages to processes when events occur, allowing programs to react asynchronously.
2. **Nonlocal Jumps (`setjmp` / `longjmp`):** A user-level mechanism within a single process that transfers control directly from a deeply nested function back to an earlier caller, bypassing normal function return chains.

To see *why* signals are needed in real programs, we start by examining how a basic Unix shell runs commands and uncover a subtle resource bug involving background processes.

---

## 1. Shells and the Background Process Problem

### The Linux Process Hierarchy
Every process in a Linux system has a unique Process ID (`PID`) and is part of a parent-child tree:
- When the system boots, the kernel creates the `init` process with `PID = 1`.
- Every other process on the system is a descendant of `init`.
- Upon starting, `init` creates long-running background service processes called **daemons** (such as web servers like `httpd`) and **login shells** that provide a command-line interface when a user logs in.
- When you run a command in a shell, the shell creates a **child process** using `fork()` and replaces that child's program image with the requested executable using `execve()`. That child can create further child processes (grandchildren), and so on. *(You can view this hierarchy on a Linux system using the `pstree` command.)*

### How a Basic Shell Works
A **shell** is an ordinary user-level application program that runs other programs on behalf of the user. Historically important and widely used shells include:
- `sh`: The original Unix Bourne shell (created by Stephen Bourne at AT&T Bell Labs in 1977).
- `csh` / `tcsh`: The Unix C shell (developed with BSD Unix).
- `bash`: The "Bourne-Again" shell, which is the default shell on many Linux systems.

A shell operates as an ongoing **read-and-evaluate loop**:
1. **Read:** Print a prompt (such as `>`) and read a command line from standard input (`stdin`). If end-of-file (`feof(stdin)`) is reached (for example, when the user types `Ctrl-d` at the start of a line), exit the shell cleanly.
2. **Evaluate:** Pass the command line to an `eval()` helper function to execute it.

Inside `eval(cmdline)`:
1. Parse `cmdline` into an argument vector `argv[]` (`argv[0]` is typically the command name, followed by optional arguments) and check whether the line ends with `&`:
   - Trailing `&` (`bg = 1`): Run the job in the **background** — the shell does not wait for the job to finish before reading the next command.
   - No trailing `&` (`bg = 0`): Run the job in the **foreground** — the shell waits for the job to complete before continuing.
2. If `argv[0] == NULL`, the user entered an empty line, so return and ignore it.
3. If `argv[0]` is a **built-in command** (such as `jobs` or `fg`), execute it directly within the shell process itself.
4. Otherwise, fork a child process:
   - The **child** (`pid == 0`) calls `execve(argv[0], argv, environ)` to run the user program. Remember that `execve()` never returns when it succeeds; if it returns (for example, `< 0` when a command is not found), the child prints an error message and exits (`exit(0)`).
   - If `bg == 0` (foreground job), the **parent** shell calls `waitpid(pid, &status, 0)` to wait until the child terminates and **reap** it.
   - If `bg == 1` (background job), the parent prints the child's `PID` and command line and immediately loops back to read the next command without calling `waitpid()`.

### The Motivation for Signals: Zombies and Memory Leaks
Look at the difference between foreground and background jobs in this simple shell:
- When any child process terminates, the kernel keeps its exit status and basic process descriptor until the parent collects that status via `wait()` or `waitpid()`. Until reaped, a terminated child is a **zombie** process.
- For a **foreground** job, the shell calls `waitpid()` right away, so the child is reaped promptly.
- For a **background** job, the shell does **not** call `waitpid()` and never goes back to check on it. Because a shell typically stays running for a long time rather than exiting immediately, terminated background children remain un-reaped zombies.
- Each zombie occupies kernel memory. Over time, accumulating zombies create a **memory leak** that can exhaust kernel memory and degrade or crash the system.

**Why can't the shell just call `waitpid()` right after `fork()` for background jobs?** Because calling `waitpid()` would block the shell until the background job finishes, defeating the purpose of running in the background. **Why can't the shell simply block on `waitpid()` while waiting for the next command?** Because the shell must be waiting for user input on `stdin` at the same time.

Instead, the shell needs a way for the kernel to notify it asynchronously when a child process terminates so the shell can reap the child and then continue its normal work. In Unix/Linux, that notification mechanism is a **signal**.

---

## 2. Signal Fundamentals

### What Is a Signal?
A **signal** is a small software message that notifies a process that an event of some type has occurred in the system. Signals are similar in spirit to hardware exceptions and interrupts, except they are managed in software by the operating system kernel and delivered to processes.

Key facts to keep in mind:
- Each signal type is identified by a small positive integer ID (commonly `1` through `30` or `31`) and has a symbolic name (such as `SIGINT`).
- The **only** information carried by a signal is its signal ID and the fact that it arrived — there is no extra message payload.
- Signals are always **sent by the kernel**, either because the kernel detected a system event or because another process explicitly asked the kernel (via a system call) to send a signal to a target process.

Several important signals include:

| ID | Name | Default Action | Corresponding Event |
| :--- | :--- | :--- | :--- |
| `2` | `SIGINT` | Terminate | User typed `Ctrl-c` |
| `9` | `SIGKILL` | Terminate | Unconditional kill (cannot be caught or ignored) |
| `11` | `SIGSEGV` | Terminate & Dump | Segmentation violation (invalid memory access) |
| `14` | `SIGALRM` | Terminate | Timer signal (such as an alarm timer expiring) |
| `17` | `SIGCHLD` | Ignore | A child process stopped or terminated |

*(Because exact signal numbers can vary across Unix/Linux platforms, always use symbolic names like `SIGINT` and `SIGCHLD` in C programs rather than hardcoding numbers.)*

### Sending vs. Receiving: Two Separate Concepts
To understand signal behavior without confusion, we must carefully separate **sending** a signal from **receiving** a signal:

1. **Sending (Delivering) a Signal:** The kernel sends a signal to a destination process by updating state in that process's context (specifically, setting a bit in its pending signal state). The kernel sends a signal for one of two reasons:
   - The kernel detects a system event, such as a divide-by-zero (`SIGFPE`), an invalid memory access (`SIGSEGV`), or a child process terminating (`SIGCHLD`).
   - Another process invokes the `kill` system call to explicitly request that the kernel send a signal to a destination process.
   - *Key takeaway:* Simply sending a signal updates kernel state; it does not by itself force the destination process to react immediately.

2. **Receiving a Signal:** A destination process **receives** a signal when the kernel forces it to react in some way to the signal's delivery. Possible reactions include:
   - **Ignoring** the signal (doing nothing).
   - **Terminating** the process (optionally with a core dump).
   - **Stopping** the process until it is restarted (for example, by a `SIGCONT` signal).
   - **Catching** the signal by executing a user-level function called a **signal handler**.

### Pending and Blocked Signals (Bit Vectors)
In the context of each process, the kernel maintains two bit vectors to track signals:

- **`pending` bit vector:** Represents the set of **pending** signals — signals that have been *sent* to the process but *not yet received*.
  - When a signal of type $k$ is delivered, the kernel sets bit $k$ in `pending`.
  - When the process receives signal $k$, the kernel clears bit $k$ in `pending`.
- **`blocked` bit vector (also called the signal mask):** Represents the set of signals that the process has chosen to **block** from being received.
  - A process can block the receipt of certain signals using functions such as `sigprocmask()`.
  - A blocked signal can still be *delivered* (bit $k$ in `pending` can be set), but it will **not be received** until it is unblocked.

#### Crucial Rule: Signals Are Not Queued
A signal is **pending** if it has been sent but not yet received. Because there is only one bit per signal type in `pending`, there can be **at most one pending signal of any particular type** at any moment.

- **Signals are not queued:** If a process already has a pending signal of type $k$, any subsequent signals of type $k$ sent to that process before it is received are simply discarded (the bit is already set).
- A pending signal is received **at most once**.

This rule has a major practical implication: you cannot count events (such as how many child processes terminated) by counting how many times a signal is received. We will see this bug — and how to fix it — in Section 6.

---

## 3. Sending Signals: Process Groups, Keys, and `kill()`

### Process Groups
Every process belongs to **exactly one process group**, identified by a positive integer Process Group ID (`PGID`). Two helpful functions work with process groups:
- `getpgrp()`: Returns the process group ID of the current process.
- `setpgid()`: Changes the process group of a process (according to standard rules).

Consider a typical shell setup:
- A shell has `PID = 10` and `PGID = 10`.
- When the shell creates a foreground job (`PID = 20`), it can place it in its own process group (`PGID = 20`). Any child processes created by that job (`PID = 21`, `PID = 22`) inherit `PGID = 20`, forming **foreground process group 20**.
- Other background jobs might run in separate process groups, such as **background process group 32** (`PID = 32, PGID = 32`) or **background process group 40** (`PID = 40, PGID = 40`).

Grouping related processes together makes it easy to send a signal to an entire job at once.

### Three Ways to Send Signals

#### 1. From the Shell with `/bin/kill`
The `/bin/kill` program sends an arbitrary signal to a single process or to an entire process group:
- `/bin/kill -9 24818`: Sends `SIGKILL` (signal `9`) to process `24818`.
- `/bin/kill -9 -24817`: Because of the leading minus sign (`-`), sends `SIGKILL` to **every process in process group `24817`**.

*(Terminology note: Calling the utility and system call `kill` is slightly historical/misleading because sending a signal does not always kill a process — some signals stop or are ignored — but `kill` is the standard name for sending signals.)*

#### 2. From the Keyboard (`Ctrl-c` and `Ctrl-z`)
Typing `Ctrl-c` or `Ctrl-z` at the terminal causes the kernel to send a signal to **every process in the foreground process group**:
- `Ctrl-c` sends `SIGINT`, whose default action is to **terminate** each process in the foreground process group.
- `Ctrl-z` sends `SIGTSTP`, whose default action is to **stop (suspend)** each process in the foreground process group until it receives a signal such as `SIGCONT` (which a shell can send when you type `fg` to bring a stopped job back to the foreground).

#### 3. From C Code with the `kill()` Function
A program can send a signal to another process (or process group) using the `kill(pid, sig)` function:
- `kill(pid, sig)` sends signal `sig` to process `pid` (for `pid > 0`; `pid == 0` targets the caller's process group, and `pid < 0` targets process group `-pid`).

For example, a function `fork12()` can create `N` child processes that each run an infinite loop (`while (1) ;`), record each child's `PID`, loop over the array calling `kill(pid[i], SIGINT)` to terminate each child, and then loop calling `wait(&child_status)` to reap each terminated child and inspect how it terminated (`WIFEXITED` vs. abnormal termination).

---

## 4. Receiving Signals and Installing Handlers

### When Does a Process Receive Signals?
All context switches are initiated by calling some exception handler (such as a timer interrupt, device interrupt, or system call trap). Suppose the kernel is finishing an exception handler — perhaps after context-switching from Process A to Process B — and is about to pass control back to user code in process `p`.

Right before returning control to process `p`, the kernel checks for unblocked pending signals:

1. Compute $\text{pnb} = \text{pending} \land \sim\text{blocked}$, the set of **pending, nonblocked signals** for process `p`.
2. If $\text{pnb} == 0$:
   - Pass control to the next instruction in the normal logical flow for process `p`.
3. If $\text{pnb} \neq 0$:
   - Choose the least nonzero bit $k$ in $\text{pnb}$ and force process `p` to **receive** signal $k$.
   - Receiving the signal triggers an action by process `p` (and clears bit $k$ in `pending`).
   - Repeat for all remaining nonzero bits in $\text{pnb}$, and then pass control to the next instruction in the logical flow for process `p`.

### Default Actions and `signal()`
Each signal type has a predefined **default action**, which is one of:
- The process **terminates**.
- The process **terminates and dumps core**.
- The process **stops** until restarted by a `SIGCONT` signal.
- The process **ignores** the signal.

A program can modify the default action associated with receiving signal `signum` using `signal()`:

```c
handler_t *signal(int signum, handler_t *handler);
```

Here, `handler` can be:
- `SIG_IGN`: Ignore signals of type `signum`.
- `SIG_DFL`: Revert to the default action on receipt of signals of type `signum`.
- Otherwise, `handler` is the address of a **user-level signal handler** function (taking `int sig` and returning `void`).

Registering this function is called **installing** the handler. When the process receives `signum`, control transfers to the handler — this is called **catching** or **handling** the signal. Unlike a hardware exception handler that runs inside the kernel, a signal handler is a function in **your user-level C code** running in the process. When the handler executes its `return` statement, control passes back to the instruction in the process's normal control flow that was interrupted when the signal was received (unless the handler exits or performs a nonlocal jump).

### Example: Catching `SIGINT`
In the classic `sigint.c` example:

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <signal.h>

void sigint_handler(int sig) { /* SIGINT handler */
    printf("So you think you can stop the bomb with ctrl-c, do you?\n");
    sleep(2);
    printf("Well...");
    fflush(stdout);
    sleep(1);
    printf("OK. :-)\n");
    exit(0);
}

int main(void) {
    /* Install the SIGINT handler */
    if (signal(SIGINT, sigint_handler) == SIG_ERR) {
        perror("signal error");
        exit(1);
    }

    /* Wait for the receipt of a signal */
    pause();
    return 0;
}
```
Here, `main()` installs `sigint_handler` for `SIGINT` and then calls `pause()`, which suspends the process until a signal arrives. When the user types `Ctrl-c`, `SIGINT` is sent and received, interrupting `pause()` to run `sigint_handler` instead of immediately killing the process. *(Keep in mind that `printf` is not async-signal-safe — we use it here only to illustrate the control flow before covering safe handler rules in Section 6; in production-style handler code, prefer async-signal-safe primitives such as `sio_*` helpers and `_exit`.)*

---

## 5. Concurrent Flows, Nested Handlers, and Blocking Signals

### Signal Handlers as Concurrent Flows
Earlier, you saw concurrency across separate *processes* whose logical control flows overlap in time. Separate processes are largely isolated from one another unless they explicitly set up shared memory or IPC.

A **signal handler**, by contrast, is a **separate logical flow within the same process** (not a separate process) that runs concurrently with the main program — its execution overlaps in time with the main program's control flow (such as a `while (1)` loop). Because the handler and the main program execute in the **same process**, they **share the same global data structures**. If the main program is halfway through updating a shared data structure and a signal interrupts it to run a handler that reads or updates that same structure, the shared data can be left in an inconsistent state and become corrupted.

### Nested Signal Handlers
Signal handlers can also be interrupted by *other* signals. Suppose the main program catches signal `s` and control passes to `handler_S`. While `handler_S` is running, signal `t` (`t != s`) is caught, passing control to `handler_T`. When `handler_T` finishes, it returns to `handler_S` at the point where `handler_S` was interrupted; when `handler_S` finishes, it returns to the main program.

### Implicit and Explicit Blocking
- **Implicit blocking:** The kernel automatically blocks any pending signals of the **type currently being handled**. For example, while a `SIGINT` handler is running, another `SIGINT` will not interrupt it — though a *different* signal type (such as `SIGCHLD`) can still interrupt it.
- **Explicit blocking with `sigprocmask()`:** A program can explicitly block and unblock sets of signals using `sigprocmask()` together with these signal-set helper functions:
  - `sigemptyset(&set)`: Create an empty signal set (no signals).
  - `sigfillset(&set)`: Add every signal number to `set`.
  - `sigaddset(&set, signum)`: Add signal `signum` to `set`.
  - `sigdelset(&set, signum)`: Delete signal `signum` from `set`.

To temporarily block a signal (such as `SIGINT`) over a critical code region and then restore the previous signal mask:

```c
sigset_t mask, prev_mask;

sigemptyset(&mask);
sigaddset(&mask, SIGINT);

/* Block SIGINT and save previous blocked set */
sigprocmask(SIG_BLOCK, &mask, &prev_mask);

/* Code region that will not be interrupted by SIGINT */

/* Restore previous blocked set, unblocking SIGINT */
sigprocmask(SIG_SETMASK, &prev_mask, NULL);
```

---

## 6. Safe, Correct, and Portable Signal Handling

Signals are notoriously tricky for three main reasons:
1. It is easy to write **unsafe handlers** that corrupt shared data structures or cause deadlocks.
2. Because signals are **not queued**, it is easy to make mistakes by assuming signal receipt counts events.
3. Different versions of Unix have historically had **different signal-handling semantics**, affecting portability.

### Guidelines for Writing Safe Signal Handlers (`G0`–`G5`)

- **G0: Keep your handlers as simple as possible.** For example, set a global flag and return.
- **G1: Call only async-signal-safe functions in your handlers.** A function is **async-signal-safe** if it is either *reentrant* (for example, storing its working data on its own stack frame rather than relying on conflicting shared/static state) or cannot be interrupted by signals. POSIX guarantees 117 async-signal-safe functions (including `_exit`, `write`, `wait`, `waitpid`, and `kill`).
  - **Functions that are NOT async-signal-safe:** `printf`, `sprintf`, `malloc`, and standard `exit` are unsafe in signal handlers!
  - **Why `printf` can deadlock:** `printf` typically acquires an internal lock (for example, on terminal/I/O output) so only one `printf` writes at a time. Suppose the main program is in a loop calling `printf`, acquires that lock, and is interrupted by a signal. If the signal handler also calls `printf`, the handler tries to acquire the same lock — which cannot be released until the interrupted main program resumes, and the main program cannot resume until the handler returns. That is a classic **deadlock**.
  - **Safe output (`SIO`):** Because `write` is async-signal-safe, CS:APP provides a small reentrant Safe I/O (`SIO`) library (`sio_puts`, `sio_putl`, `sio_error`) built using `write` and safe primitives so handlers can output messages safely. (Similarly, use `_exit(0)` rather than `exit(0)` inside a handler.)
- **G2: Save and restore `errno` on entry and exit.** Many system/library functions set the global variable `errno` on error. If a handler modifies `errno` and does not save (`int olderrno = errno;`) and restore (`errno = olderrno;`) it, the interrupted code may see a corrupted `errno` value.
- **G3: Protect accesses to shared data structures by temporarily blocking signals.** If both the main program and a signal handler access a shared data structure (such as a job list), temporarily block the relevant signals during those accesses in *both* places so the handler cannot observe or modify an inconsistent, half-updated structure.
- **G4: Declare global variables as `volatile`.** A compiler may optimize a loop (such as spinning while waiting for a global variable to change) by keeping the variable's value in a CPU register instead of reloading it from memory. If a signal handler updates the variable in memory, a loop reading from a register might never see the update and spin forever. Declaring shared globals as `volatile` prevents the compiler from caching them in a register and forces reads/writes to go to memory.
- **G5: Declare global flags as `volatile sig_atomic_t`.** A **flag** is a global variable that is only *read* or *written* (such as `flag = 1;`, *not* incremented or updated via `flag++`). Declaring a flag as `volatile sig_atomic_t` guarantees that reads and writes are atomic (uninterruptible single load/store operations), so simple flags do not need signal-mask protection the way complex shared data structures do.

### Do Not Use Signals to Count Events: Reap All Terminated Children
Suppose a parent spawns `N = 5` children that each sleep briefly and exit, sets a global counter `ccount = N`, spins in `while (ccount > 0) ;`, and installs a `SIGCHLD` handler that calls `wait(NULL)` once and decrements `ccount`.

When you run this, `ccount` often will **not** reach `0`, and the parent will get stuck spinning! Why?
- Multiple children can terminate around the same time, sending multiple `SIGCHLD` signals to the parent.
- Because `SIGCHLD` is **not queued** (there is only one pending bit for `SIGCHLD`), multiple `SIGCHLD` deliveries set the same bit and collapse into a single reception. Thus, a single received `SIGCHLD` tells you that *at least one* child terminated — not how many.

**Solution:** Put `waitpid()` in a **`while` loop** to reap **all** terminated children until none remain:

```c
void child_handler2(int sig) {
    int olderrno = errno;
    pid_t pid;

    /* Reap all terminated children */
    while ((pid = waitpid(-1, NULL, 0)) > 0) {
        /* Update state / remove reaped job */
    }

    /* When no more terminated children exist, waitpid returns -1 with ECHILD */
    if (pid < 0 && errno != ECHILD) {
        sio_error("waitpid error");  /* CS:APP async-signal-safe SIO helper */
    }

    errno = olderrno;
}
```

### Portable Signal Handling with `sigaction`
Older Unix systems varied in how they handled signals:
- Some restored a signal's action to the default (`SIG_DFL`) after catching it.
- Some did not automatically block signals of the type currently being handled.
- Some **slow system calls** (system calls that can block for a long time waiting for an event, such as `read`) could return an error (`errno == EINTR`) when interrupted by a signal instead of restarting automatically.

Using `sigaction()` — for instance inside a wrapper `Signal(signum, handler)` — provides portable, predictable behavior by configuring `sa_mask` (to block signals of the type being handled) and setting `SA_RESTART` (so interrupted slow system calls restart automatically when possible).

---

## 7. Synchronizing Flows to Avoid Races and Wasteful Waiting

Even when handlers follow safety guidelines, timing differences between concurrent flows can cause **race conditions** — bugs that happen only when events occur in a particular order.

### Race Example 1: Adding vs. Deleting Jobs in a Shell
Imagine a shell that maintains a **job list**:
- The parent adds a job (`addjob(pid)`) when creating a child.
- The `SIGCHLD` handler deletes a job (`deletejob(pid)`) when reaping a terminated child.

Suppose the shell calls `Fork()` first and `addjob(pid)` afterward. What if the child runs immediately after `Fork()`, exits before the parent calls `addjob(pid)`, triggers `SIGCHLD`, and the `SIGCHLD` handler runs and calls `deletejob(pid)`?
1. `deletejob(pid)` looks for `pid` in the job list, doesn't find it yet, and does nothing.
2. Later, the parent runs `addjob(pid)` and adds the already-dead child to the job list.
3. Because the child has already exited, `deletejob(pid)` will never run for it again — leaving a "ghost" job in the job list forever.

#### Fix: Block `SIGCHLD` Before `fork()`
We cannot control whether the parent or child runs first after `fork()`, nor how fast the child finishes, but we *can* control when `SIGCHLD` is **received** by blocking it around `fork()` and `addjob()`:

1. **Before `Fork()`:** Block `SIGCHLD` with `sigprocmask(SIG_BLOCK, &mask_one, &prev_one)`. (Because the child inherits the blocked mask, unblock `SIGCHLD` in the child — such as restoring `prev_one` — before calling `execve()`.)
2. **In the Parent:** Even if the child exits right away, `SIGCHLD` stays **blocked** (pending, not yet received) while the parent calls `addjob(pid)`.
3. **After `addjob(pid)`:** Unblock `SIGCHLD` with `sigprocmask(SIG_SETMASK, &prev_one, NULL)`. Now, if the child has already terminated, `SIGCHLD` is received and `deletejob(pid)` cleanly removes the job that is already in the list.

### Race Example 2: Waiting for a Signal with `sigsuspend()`
Suppose a parent wants to wait until a `SIGCHLD` handler sets a global `volatile sig_atomic_t pid` to a nonzero value before proceeding:

- **Busy spinning (`while (!pid) ;`):** Works logically, but wastes CPU cycles spinning in a tight loop.
- **`while (!pid) pause();`:** Contains a **race condition**! If `SIGCHLD` arrives and sets `pid` *after* `while (!pid)` checks `pid` (`0`), but *before* `pause()` actually puts the process to sleep, `pause()` can block forever waiting for a signal that has already been handled.
- **`while (!pid) sleep(1);`:** Avoids the `pause()` race, but is either **too slow** (if sleeping for too long) or **inefficient** (if sleeping for too short an interval).

#### Solution: `sigsuspend()`
`sigsuspend(const sigset_t *mask)` is equivalent to an **atomic (uninterruptible)** version of temporarily setting the signal mask to `mask`, calling `pause()` to wait for a signal, and restoring the previous signal mask upon returning.

```c
volatile sig_atomic_t pid;

void sigchld_handler(int s) {
    int olderrno = errno;
    pid = Waitpid(-1, NULL, 0);
    errno = olderrno;
}

/* In main (after installing handlers and setting up mask_one containing SIGCHLD): */
sigprocmask(SIG_BLOCK, &mask_one, &prev_one);  /* Block SIGCHLD */
pid_t child_pid = fork();
if (child_pid < 0) {
    perror("fork error");
    exit(1);
}
if (child_pid == 0) {                           /* Child */
    sigprocmask(SIG_SETMASK, &prev_one, NULL);  /* Unblock SIGCHLD in child */
    exit(0);
}

/* Parent waits for SIGCHLD without a race or busy-spinning */
pid = 0;
while (!pid) {
    sigsuspend(&prev_one);
}

/* Optionally restore signal mask */
sigprocmask(SIG_SETMASK, &prev_one, NULL);

/* Do work after receiving SIGCHLD */
printf(".");
```
Because `SIGCHLD` is blocked before `fork()` and remains blocked until `sigsuspend(&prev_one)` atomically unblocks `SIGCHLD` and suspends the process in one uninterruptible step, `SIGCHLD` cannot arrive in a race window between checking `!pid` and going to sleep. (If another signal such as `SIGINT` interrupts `sigsuspend`, the loop simply checks `while (!pid)` again and calls `sigsuspend(&prev_one)` until `pid` becomes nonzero.)

---

## 8. Nonlocal Jumps: `setjmp` and `longjmp`

While signals handle asynchronous events across the kernel/user boundary, **nonlocal jumps** provide a user-level ECF mechanism **within a single process** for transferring control directly from a deeply nested function back to an earlier caller, breaking the usual one-step-at-a-time procedure call/return discipline in a controlled way. They are useful for error recovery or jumping out of a signal handler.

### How `setjmp` and `longjmp` Work
- **`int setjmp(jmp_buf j)`:**
  - Must be called **before** `longjmp()`.
  - Saves the current execution context (such as register context, stack pointer, and program counter `PC`) into jump buffer `j` and returns **`0`**.
  - Is **called once, and returns one or more times** (first returning `0`, and returning a nonzero value each time a matching `longjmp` jumps back to it).
- **`void longjmp(jmp_buf j, int i)`:**
  - Called *after* `setjmp(j)` to "return from the `setjmp` remembered by jump buffer `j` again," this time returning `i` instead of `0` (typically forcing `0` to `1` if `i == 0` so `setjmp` can distinguish a nonlocal return).
  - Restores the saved register context (stack pointer, base pointer, and `PC`) from `j`, sets the return value to `i`, and jumps to the saved `PC`.
  - Is **called once, and never returns**.

### Example: Returning Directly from a Deeply Nested Function
Suppose `main()` calls `foo()`, which calls `bar()`. If `error2` occurs inside `bar()`, `longjmp(buf, 2)` can jump straight back to `setjmp(buf)` in `main()`:

```c
#include <setjmp.h>
#include <stdio.h>
#include <stdlib.h>

jmp_buf buf;
int error1 = 0;
int error2 = 1;

void bar(void) {
    if (error2) {
        longjmp(buf, 2);
    }
}

void foo(void) {
    if (error1) {
        longjmp(buf, 1);
    }
    bar();
}

int main(void) {
    switch (setjmp(buf)) {
    case 0:
        foo();
        break;
    case 1:
        printf("Detected an error1 condition in foo\n");
        break;
    case 2:
        printf("Detected an error2 condition in foo\n");
        break;
    default:
        printf("Unknown error condition in foo\n");
        exit(0);
    }
    return 0;
}
```
On the initial call, `setjmp(buf)` returns `0`, running `case 0` -> `foo()` -> `bar()`. When `longjmp(buf, 2)` executes in `bar()`, control jumps back to `setjmp(buf)` in `main()` with return value `2`, executing `case 2`.

### Stack Discipline Limitation
Nonlocal jumps operate within the **stack discipline**: you can only `longjmp` to the environment of a function that has been **called and has not yet completed (returned)**. If a function where `setjmp(env)` was recorded has already returned before `longjmp(env, ...)` is called, its stack frame is no longer valid and jumping to it causes undefined behavior.

### Combining Signals and Nonlocal Jumps: `sigsetjmp` and `siglongjmp`
When using nonlocal jumps with signal handlers, use **`sigsetjmp(sigjmp_buf env, int savesigs)`** and **`siglongjmp(sigjmp_buf env, int val)`**:
- When `savesigs` is nonzero, `sigsetjmp` saves the current signal mask along with the execution context in `env`.
- Calling `siglongjmp(env, val)` restores both the execution context and the saved signal mask.

For instance, a program can call `sigsetjmp(buf, 1)` to establish a restart point in `main()` and have a `SIGINT` handler call `siglongjmp(buf, 1)` so pressing `Ctrl-c` prints `"restarting"` and restarts the processing loop instead of terminating the program.

---

## Summary

- **Shells and reaping:** Shells run read-evaluate loops that fork children and execute programs with `execve()`. Foreground jobs are reaped with `waitpid()`, whereas background jobs require signals (`SIGCHLD`) so terminated children are reaped and do not become zombies that leak kernel memory.
- **Signals:** Signals are small kernel notifications (`1`–`30`+) carrying only their ID and arrival. Each process tracks `pending` and `blocked` (signal mask) bit vectors; because signals are not queued, at most one pending signal of any given type exists at a time.
- **Safe, race-free handlers:** Treat handlers as concurrent flows sharing global state. Keep them simple, use async-signal-safe functions (such as `write`/SIO and `_exit`), save and restore `errno`, declare shared globals `volatile` (and flags `volatile sig_atomic_t`), reap all children in a `waitpid` loop, use `sigaction` (`Signal`) for portability, block signals around `fork`/shared-state updates to avoid races, and use `sigsuspend()` to wait cleanly without busy-waiting or race windows.
- **Nonlocal jumps:** `setjmp`/`longjmp` (and `sigsetjmp`/`siglongjmp` when preserving signal masks) let a function jump directly back to an earlier active caller within stack-discipline constraints.
