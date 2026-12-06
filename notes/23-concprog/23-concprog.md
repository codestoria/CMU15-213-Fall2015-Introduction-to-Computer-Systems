# Concurrent Programming: From Iterative Servers to Concurrent Architectures

Welcome to this tutorial on concurrent programming. If you have ever wondered how a single server can talk to many clients at the same time without forcing everyone to wait around endlessly, you are in the right place.

This guide is designed to be self-contained for beginners. Rather than just listing definitions or code snippets, we will trace the motivation and cause-and-effect behind each idea: why concurrency is difficult in the first place, why simple sequential servers fail when real users interact with them, how three classic concurrent server architectures (**process-based**, **event-based**, and **thread-based**) solve the problem, and what trade-offs each one brings.

---

## 1. Why Concurrent Programming Matters and Why It Is Hard

At its core, **concurrency** happens when multiple logical control flows overlap in time. You have likely seen a small example of this with signal handlers, where a signal handler runs concurrently with your main program flow. Application-level concurrency extends this idea so a program can actively manage multiple tasks or clients at once.

So why is concurrent programming notorious for causing bugs?

- **Human intuition is sequential:** Our minds naturally think about events happening one step at a time. Reasoning about two or more concurrent flows requires considering all possible interleavings of their instructions. As the number of flows grows, the number of possible interleavings increases exponentially, making it easy to overlook subtle timing interactions—such as when a child flow starts running before a parent or main flow finishes updating a shared data structure.
- **Scheduling and timing are unpredictable:** In a concurrent system, you generally cannot assume how the operating system kernel will schedule flows or when external events will occur.

Whenever multiple flows interact or share resources, several classic classes of problems can arise:

- **Races (Race Conditions):** The outcome of a program depends on arbitrary scheduling decisions made elsewhere in the system. For example, if two people try to claim the last seat on an airplane at the same moment, who gets it depends on how operations are interleaved. In systems programming, a race occurs when a flow reads or modifies shared state before another flow completes its step.
- **Deadlock:** Improper resource allocation or waiting conditions prevent flows from making any forward progress. A real-world analogy is four cars arriving at a four-way stop at the exact same time, each waiting for another car to go first. In software, deadlock occurs when flows wait for an event that can never happen—for instance, if a main routine calls `printf` and acquires a lock (such as a terminal lock), gets interrupted by a signal handler, and that signal handler also calls `printf` and tries to acquire the same lock: the handler waits for the main routine to finish and release the lock, while the main routine cannot finish until the handler returns.
- **Livelock, Starvation, and Fairness:** External events or system scheduling decisions prevent a sub-task from making progress even while the overall system keeps running. Starvation happens when a scheduling policy repeatedly favors other flows over a particular flow (for example, always scheduling flow A instead of flow B), while fairness concerns whether every eligible entity in the system receives a reasonable share of processor time.

Because the space of possible interleavings grows so quickly, concurrent programming is a deep topic. We will not cover every possible concurrency issue here, but we will examine the core architectural mechanisms by using network servers as a concrete, motivating example.

---

## 2. The Motivation: Why Iterative Servers Break Down

Why start with network servers? Because you cannot write a proper, general-purpose server without concurrency. To see why, let us first examine how a traditional **iterative server** works and where its fundamental flaw lies.

### How an Iterative Server Operates

An **iterative server** processes one client request completely before moving on to the next client. Consider a simple iterative echo server, where clients send lines of text and the server echoes each line back:

1. The server waits for a connection request by calling `accept`.
2. Client 1 connects, writes a line of text, and waits to read the echoed response from the server.
3. The server accepts the connection, reads the line from Client 1, writes it back, and waits for more data until Client 1 closes the connection.
4. After closing Client 1's connection, the server loops back to `accept` the next connection request. Meanwhile, Client 2—which may have already initiated a connection—must wait until the server finishes with Client 1 before getting service.

### A Subtle Detail: Where Does a Client Actually Block?

Beginners often assume that calling `connect` or writing data to a socket blocks until the connection is accepted or the server replies. In reality, networking behavior is more subtle:

- **Calling `connect` often returns immediately:** A client call to `connect` starts the connection setup in the kernel and can return even before the server calls `accept`, because the server-side TCP manager queues incoming connection requests in a structure known as the **TCP listen backlog**.
- **Writing data (such as `rio_writen`) often returns immediately:** Outgoing data can be buffered by the kernel for transmission rather than forcing the writer to wait for the full round-trip.
- **Reading data (such as `rio_readlineb` or `read`) must block:** A read call cannot return until data is actually available to read. If the server has not written a response yet, the client blocks at the read step.

### The Fundamental Flaw of Iterative Servers

Now trace what happens when a user connects with Client 1, receives an echo, and then gets up and goes out to lunch without typing another line or closing the connection:

- The server calls `read` and **blocks indefinitely**, waiting for data from Client 1 that never arrives.
- Client 2 connects and sends data (which the kernel can queue or buffer), then calls `read` and **blocks** waiting for a response from the server.
- Because the server is stuck waiting on Client 1, **no other client can make progress**. One slow, idle, or misbehaving client can block the entire service for every other user.

**The solution is a concurrent server:** instead of handling all clients sequentially within a single flow, a concurrent server uses multiple concurrent flows to serve multiple clients at the same time. That way, if one client is slow or blocks, other clients are still served by their own concurrent flows.

---

## 3. Three Approaches to Writing Concurrent Servers

There are three main ways to create concurrent flows in a server:

1. **Process-based servers:** The operating system kernel automatically interleaves multiple logical flows, each implemented as a separate process with its own private address space.
2. **Event-based servers:** The programmer manually interleaves multiple logical flows within a single process and single address space using a technique called **I/O multiplexing** (such as `select` or `epoll`).
3. **Thread-based servers:** A hybrid of the first two approaches—the kernel automatically interleaves multiple logical flows (threads), while all threads inside the same process share the same address space.

Let us walk through each approach in detail to see how it works, how it is programmed in C, and what problems you must watch out for.

---

## 4. Approach #1: Process-Based Concurrent Servers

In a **process-based concurrent server**, a listening parent process accepts a client connection and calls `fork` to spawn a separate child process to interact with that client.

### How Connection Handoff and `accept` Work

Trace the descriptors and processes during a connection:

1. The server creates a listening descriptor (for example, `listenfd = 3`) and blocks in `accept` waiting for a connection request.
2. A client creates a descriptor (`clientfd`) and calls `connect` to request a connection.
3. The server's `accept` call returns a connected descriptor (for example, `connfd = 4`), establishing a connection between `clientfd` and `connfd`.
4. The server calls `fork` to create a child process. Because of parent-child inheritance, both the parent and child have copies of the descriptor table pointing to the same open file table entries, with copies of `listenfd` and `connfd`.
5. The child process closes its copy of `listenfd` (since it does not accept new connections), services the client by calling `echo(connfd)`, closes `connfd` when finished, and calls `exit(0)`.
6. Meanwhile, the parent process closes its copy of `connfd` and loops back to `accept` the next client. Even if `child 1` blocks waiting for Client 1 (who went out to lunch), the parent can still accept Client 2 and fork `child 2` to serve Client 2 concurrently.

### Code Example: Process-Based Concurrent Echo Server (`echoserverp.c`)

Here is how a process-based concurrent echo server is structured in C using the CS:APP wrapper conventions (`Signal`, `Open_listenfd`, `Accept`, `Fork`, `Close`, `Malloc`, etc.):

```c
#include "csapp.h"

void echo(int connfd);

void sigchld_handler(int sig)
{
    while (waitpid(-1, 0, WNOHANG) > 0)
        ;
    return;
}

int main(int argc, char **argv)
{
    int listenfd, connfd;
    socklen_t clientlen;
    struct sockaddr_storage clientaddr;

    Signal(SIGCHLD, sigchld_handler);
    listenfd = Open_listenfd(argv[1]);

    while (1) {
        clientlen = sizeof(struct sockaddr_storage);
        connfd = Accept(listenfd, (SA *) &clientaddr, &clientlen);
        if (Fork() == 0) {
            Close(listenfd); /* Child closes its listening socket */
            echo(connfd);    /* Child services client */
            Close(connfd);   /* Child closes connection with client */
            exit(0);         /* Child exits */
        }
        Close(connfd);       /* Parent closes connected socket (important!) */
    }
}
```

A few implementation details matter here:

- The program takes the listening port number in `argv[1]` and uses `struct sockaddr_storage` for `clientaddr`, which is guaranteed to be large enough to hold any socket address structure (such as IPv4 or IPv6).
- `Accept` returns the connected file descriptor and fills in the actual client address length (`clientlen`).
- Inside the `if (Fork() == 0)` branch, the child handles `echo(connfd)`, closes `connfd`, and exits; outside that branch, the parent closes `connfd` and continues the infinite server loop.

### Crucial Rules and Why They Exist

Because a server is designed to run indefinitely, overlooking process or descriptor cleanup has serious consequences:

- **You must reap terminated children:** Any process that spawns children must reap them when they terminate so zombie processes do not accumulate and cause a fatal memory leak. The `sigchld_handler` above uses `while (waitpid(-1, 0, WNOHANG) > 0)` to reap all available terminated children whenever `SIGCHLD` arrives.
- **The parent must close `connfd`:** The kernel maintains a reference count for each open socket/file. After `fork`, both the parent and child reference the open file table entry for `connfd`, so its reference count is $2$. The kernel will not close the connection or remove the file table entry until the reference count drops to $0$. If the parent fails to close its copy of `connfd`, that connection state stays alive even after the child exits.
- **The child should close `listenfd`:** Closing `listenfd` in the child is also good practice because the child does not use the listening descriptor.

### Pros and Cons of Process-Based Servers

- **Pros:**
  - Handles multiple client connections concurrently without one client blocking others.
  - Provides a clean sharing model: processes have private address spaces and do not share global variables, which makes unintended sharing unlikely. They have separate descriptor tables while sharing open file tables.
  - Conceptually straightforward to design.
- **Cons:**
  - Process creation, management, and reaping add noticeable overhead.
  - Sharing application data across processes (such as a shared cache) is nontrivial and requires interprocess communication (IPC) mechanisms such as pipes/FIFOs, memory mapping, System V shared memory, or semaphores.

---

## 5. Approach #2: Event-Based Concurrent Servers

What if you want concurrency without spawning separate processes or threads? In an **event-based server**, the program uses a single process and a single logical control flow, interleaving work across connections manually via **I/O multiplexing**.

### How I/O Multiplexing Works

Instead of letting the kernel switch between multiple processes or threads, the server tracks a set of active descriptors—for example, `listenfd` plus an array of `connfd` descriptors (where inactive descriptors might be set to `-1` and unused slots also hold `-1`).

In a repeating loop, the server does the following:

1. **Detect ready descriptors (events):** Call an I/O multiplexing function such as `select` or `epoll` to find out which descriptors in the set have pending input. Because the arrival of pending input changes a descriptor's state (from having no readable data to having data ready to read), it is referred to as an **event**.
2. **Accept new connections:** If `listenfd` has pending input, call `accept` to accept the connection and add the new `connfd` to the array of active descriptors.
3. **Service active connections with pending input:** For each `connfd` that has pending input, read the data and perform the response work (such as echoing text back in an echo server, or reading an HTTP request and returning a file in a web server).

Even though this is a sequential C program without `fork` or threads, responding to events across multiple descriptors creates concurrent logical flows for servicing clients.

### Granularity: Why Writing Event-Based Servers Is Difficult

Conceptually, event-based servers are simple, but implementing them reliably is tricky—especially when choosing the **granularity** of work done in response to each event:

- **Too coarse-grained (vulnerable to stalling):** Suppose an event-driven web server waits until it reads an entire HTTP request before returning to the event loop. If a client sends only half a request and stops, the single flow gets stuck waiting on that client and cannot serve other clients.
- **Line-by-line (better, still partial):** Reading one line at a time before returning helps prevent a single-line stall, yet a misbehaving or slow client can still send only a partial line.
- **Partial-read buffering (robust, but complex):** To be truly resilient, the server must read whatever data is currently available on a descriptor, keep track of how much has been read so far, and buffer incomplete lines or headers until the rest arrives. That state bookkeeping adds considerable code complexity.

### Pros and Cons of Event-Based Servers

- **Pros:**
  - Uses a single logical control flow and single address space, making it easy to access shared state and single-step through execution with a debugger like `gdb`.
  - Has very low control overhead compared to process or thread management—the primary overhead is checking which descriptors have pending input.
  - Widely used in high-performance web servers and frameworks (such as `nginx`, Node.js, and Tornado) that handle high connection counts (such as $10{,}000+$ requests per second).
- **Cons:**
  - Significantly more complex to code than process- or thread-based servers, especially when managing partial reads/headers and fine-grained concurrency.
  - Because it relies on a single thread of control, a single event-based server instance cannot take advantage of multiple CPU cores on its own (scaling across cores requires running multiple server copies).

---

## 6. Approach #3: Thread-Based Concurrent Servers

**Thread-based servers** combine aspects of both previous designs: like process-based servers, the kernel automatically schedules and interleaves multiple logical flows; like event-based servers, all flows within a process share the same address space.

### Reimagining the Process to Understand Threads

Start with the traditional view of a process: it consists of **code, data, and stack** together with the **process context**, which contains:

- **Program context:** data registers, condition codes, stack pointer (`SP`), and program counter (`PC`).
- **Kernel context:** virtual memory structures, descriptor table, and `brk` pointer.

Now reorganize that picture slightly: group a stack with its thread context (data registers, condition codes, `SP`, and `PC`) and call that combination a **thread**. Everything else—shared code and data (shared libraries, run-time heap, read/write data, read-only code/data) and the kernel context—remains associated with the process.

If we give each thread its own stack region and its own thread context (including its own `PC`, `SP`, registers, condition codes, and **thread ID (`TID`)**), multiple threads can run inside the same process:

- Threads associated with a process form a **pool of peers**, rather than a parent-child tree hierarchy like processes created with `fork`.
- Each thread has its own logical control flow and its own stack for local variables (though stacks live in the same virtual address space and are not hardware-protected from other threads).
- All peer threads share the same code, data, and kernel context.

### Concurrency, Parallelism, and Cost vs. Processes

- Two threads are **concurrent** if their logical flows overlap in time; otherwise, they are **sequential**.
- On a **single-core** processor, the kernel simulates concurrency by time slicing across threads.
- On a **multi-core** processor, threads can execute on different cores at the same time, achieving **true parallelism**.

Threads and processes are similar in that each has its own logical control flow, can run concurrently with others, and is context-switched by the kernel. However, they differ in two key ways:

1. **Sharing:** Threads share all code and data (except local stacks), whereas processes typically do not.
2. **Overhead:** Because a thread has less context to save and restore than a full process and shares the address space, thread creation and reaping are cheaper than process creation and reaping. For example, on Linux systems in this context, creating and reaping a process takes roughly $20\text{K}$ cycles, whereas creating and reaping a thread takes roughly $10\text{K}$ cycles or fewer.

### The Pthreads Interface and `hello.c`

**POSIX Threads (Pthreads)** is a standard interface of roughly $60$ functions for manipulating threads in C programs across platforms.

Here is the classic Pthreads `hello.c` example:

```c
/*
 * hello.c - Pthreads "hello, world" program
 */
#include "csapp.h"
void *thread(void *vargp);

int main()
{
    pthread_t tid;
    Pthread_create(&tid, NULL, thread, NULL);
    Pthread_join(tid, NULL);
    exit(0);
}

void *thread(void *vargp) /* thread routine */
{
    printf("Hello, world!\n");
    return NULL;
}
```

Here is what happens when `hello.c` runs:

- A **thread routine** takes a generic pointer (`void *`) as an optional argument and returns a generic pointer (`void *`).
- `Pthread_create(&tid, NULL, thread, NULL)` creates a peer thread that executes `thread(NULL)` and stores the new thread ID in `tid`. The second argument specifies thread attributes (typically `NULL`).
- Once `Pthread_create` returns, the main thread and peer thread run as two concurrent flows.
- `Pthread_join(tid, NULL)` makes the main thread wait for the peer thread `tid` to terminate and reaps its resources. (Its second argument is a `void **` pointer to receive the thread's return value, or `NULL`.)
- Calling `exit(0)` in `main` terminates the main thread **and any peer threads** in the process. By contrast, returning from a thread routine or calling `pthread_exit` terminates only the current thread.

### Code Example: Thread-Based Concurrent Echo Server (`echoservert.c`)

In a thread-based echo server (following the CS:APP `csapp.h` wrapper conventions), the main thread accepts connections in a loop and spawns a peer thread to handle each client:

```c
#include "csapp.h"

void echo(int connfd);
void *thread(void *vargp);

int main(int argc, char **argv)
{
    int listenfd, *connfdp;
    socklen_t clientlen;
    struct sockaddr_storage clientaddr;
    pthread_t tid;

    listenfd = Open_listenfd(argv[1]);

    while (1) {
        clientlen = sizeof(struct sockaddr_storage);
        connfdp = Malloc(sizeof(int));
        *connfdp = Accept(listenfd, (SA *) &clientaddr, &clientlen);
        Pthread_create(&tid, NULL, thread, connfdp);
    }
}

/* Thread routine */
void *thread(void *vargp)
{
    int connfd = *((int *)vargp);
    Pthread_detach(pthread_self());
    Free(vargp);
    echo(connfd);
    Close(connfd);
    return NULL;
}
```

In this execution model, the listening server main thread waits for connection requests via `Accept`, and each client is served by an individual peer thread that uses the passed connection descriptor to run `echo(connfd)`.

### Joinable vs. Detached Threads and Cleanup

At any moment, a thread is either **joinable** or **detached** (threads are **joinable** by default):

- **Joinable threads** can be reaped and killed by other threads, and their memory resources are not freed until another thread reaps them with `pthread_join`.
- **Detached threads** cannot be reaped or killed by other threads; instead, the kernel automatically reaps their resources when they terminate.

In `echoservert.c`, the peer thread calls `Pthread_detach(pthread_self())` so it runs detached and its thread resources are reclaimed automatically when it finishes, avoiding a memory leak. It also dereferences `vargp` to copy `connfd`, calls `Free(vargp)` to free the heap integer allocated in `main`, runs `echo(connfd)`, and calls `Close(connfd)` to avoid leaking the descriptor.

### Why `Malloc` Is Necessary: Avoiding a Subtle Race Condition

Why does `main` allocate space on the heap with `Malloc(sizeof(int))` instead of using a local stack variable `int connfd` and passing `(void *)&connfd` (a common buggy alternative to the heap-allocated version shown above)?

Because all threads share the same virtual address space, a peer thread can read memory on another thread's stack—so passing `&connfd` in such a version introduces a **race condition**:

- Suppose `main` declares a local variable `connfd`, calls `Accept`, and calls `Pthread_create(&tid, NULL, thread, (void *)&connfd)`.
- After `Pthread_create` returns, the kernel might schedule the **main thread** to run again before the **peer thread** gets scheduled and dereferences `vargp`.
- If the main thread loops around, calls `Accept` for a second client, and overwrites the stack variable `connfd` with a **new** descriptor before the first peer thread reads `*vargp`, the first peer thread reads the second client's descriptor instead of the first client's! Two threads could end up talking over the same descriptor while another connection is mishandled.

Allocating a separate `int` on the heap for each connection gives each peer thread its own independent memory cell, preventing that race. (As noted in the lecture, another possible approach is casting the integer descriptor directly to `void *` and back without dereferencing a pointer, though heap allocation makes the ownership of each descriptor explicit.)

### Pros and Cons of Thread-Based Servers

- **Pros:**
  - Easy to share data structures between threads (such as logging information or a file cache) because they share the address space.
  - More efficient than processes and capable of leveraging multiple cores.
- **Cons:**
  - Unintentional sharing is both a strength and a major pitfall: it is easy to accidentally share state or pass stack pointers, and race conditions may have a low probability of triggering during testing while still occurring in real runs.
  - Limited control over kernel scheduling policies makes timing and bug reproduction difficult.
  - Functions called by a thread must be **thread-safe** (which we will explore in detail when studying synchronization).

---

## 7. Summary of Approaches to Concurrency

| Aspect | Process-Based | Event-Based | Thread-Based |
| :--- | :--- | :--- | :--- |
| **Scheduling & Control Flow** | Multiple processes; kernel automatically interleaves flows | Single flow; programmer manually interleaves via I/O multiplexing (`select`/`epoll`) | Multiple threads; kernel automatically interleaves flows |
| **Address Space & Sharing** | Private address spaces; hard to share data (requires IPC), easy to avoid unintended sharing | Single address space; single flow simplifies debugging (`gdb`), requires careful state handling | Shared address space (separate stacks); easy to share data, easy to share unintentionally |
| **Overhead** | Higher process creation/reaping and IPC overhead | Very low control overhead | Lower creation/reaping cost than processes; moderate overhead |
| **Multi-Core & Pitfalls** | Can use multiple cores; must reap zombies and close `connfd` in parent | Single flow uses 1 core (scale via multi-instance); partial reads/headers require careful work granularity | Can use multiple cores; watch for races, non-repeatable timing, and thread safety |

---

## 8. Review Questions

Test your understanding of the cause-and-effect relationships in this tutorial:

1. In an iterative echo server, why can a second client still block on `read` even if its `connect` and `rio_writen` calls return immediately?
2. In a process-based server, why must the parent process close its copy of `connfd` in addition to the child closing `connfd`?
3. In an event-based server, how does the granularity of work done per event (whole request vs. one line vs. partial bytes) affect robustness against a slow or misbehaving client?
4. In `echoservert.c`, trace the exact sequence of scheduling events that causes a bug if you pass `(void *)&connfd` from a local stack variable instead of using `Malloc`.