# Network Programming: Part I

Welcome to the foundations of network programming. In computer systems courses such as CMU's 15-213 (*Computer Systems: A Programmer's Perspective*), network programming connects low-level systems concepts you have already seen—such as processes, memory, and file I/O—to communication across computers. Rather than treating the network as a black box of magic, we approach it from a **programmer's perspective**: how software processes on the same machine or across the world locate one another, establish communication channels, and exchange data reliably.

This tutorial is designed to be **self-contained**. Whenever a new idea or API appears, we will focus on **motivation** (why it exists), **mechanism** (how it works under the hood), and **practical consequences** (what it means for the C code you write).

---

## 1. The Client-Server Model and Hardware Context

### Motivation: Why Use the Client-Server Model?

Suppose two or more programs on the same computer or on different computers want to work together. To avoid chaos, they need a clear convention for who initiates contact, how requests are phrased, and who controls shared resources.

Most network applications organize this interaction using the **client-server model**:

- A **server process** manages a resource (such as a file system, database, web content, or hardware device) and provides a service by operating on that resource for clients.
- One or more **client processes** initiate communication by sending requests to the server and waiting for its responses.
- A server typically remains passive until a client request arrives—much like a vending machine that sits idle until someone inserts money and makes a selection (or like a telephone waiting for an incoming call).

Two subtle points trip up beginners early on:

- **Clients and servers are processes, not physical computers.** A single host (computer) can run multiple client processes, multiple server processes, or both simultaneously.
- **A client and server can run on the same host or on different hosts.** Running both a client and a server on a single machine is a standard, convenient way to test network code locally before deploying across separate machines.

### Hardware Organization and the Unix I/O Analogy

To see how a running program sends bits out of a computer, consider the hardware organization of a typical host:

- The **CPU chip** (containing the register file, ALU, and memory interface) connects via the system bus and I/O bridge to main memory and the **I/O bus**.
- Connected to the I/O bus are device controllers, including the disk controller and the **network adapter** (often referred to as a network interface card, or NIC, even when integrated rather than on a separate expansion card).
- When a program transmits data, bytes move from main memory across the I/O bus to the network adapter, which converts digital bits into physical signals on the network. When data arrives from the network, the adapter receives the signals and raises **hardware interrupts** so the operating system kernel can handle them.

Why does this hardware picture matter to an application programmer? Because **Unix models all I/O devices—including networks—as files.** Just as you read bytes from or write bytes to a disk file descriptor, a network program reads incoming bytes from and writes outgoing bytes to a **socket descriptor**.

Under the hood, writing to a disk file drives a disk controller, whereas writing to a socket descriptor drives the networking stack and network adapter. At the application level, however, treating network endpoints like files gives programmers a familiar, unified I/O mental model.

---

## 2. Building an Internet from the Ground Up

### Networks and Internetworks

A **network** is a hierarchical system of hardware boxes and communication wires organized largely by geographical proximity:

- **SAN (System Area Network):** Spans a cluster of machines or a single machine room (for example, switched Ethernet or specialized cluster interconnects).
- **LAN (Local Area Network):** Spans a room, building, or campus (Ethernet is the most prominent example).
- **WAN (Wide Area Network):** Spans a city, country, or globe, typically using high-speed point-to-point links.

As organizations grow and connect across regions, they rely on many different underlying link technologies—such as wired Ethernet, Wi-Fi (802.11), fiber channels, DSL, cable modems, or T1/T3 lines. Because these individual networks may use incompatible physical or link-layer mechanisms, linking separate networks together creates an **internetwork**, or **internet** (written with a lowercase `i`).

The **Internet** (written with an uppercase `I`)—more formally the **Global IP Internet**—is the most famous example of an internet. It connects networks worldwide using a shared set of protocols (the TCP/IP protocol suite) and uniform addressing conventions.

### Scaling Up: Hubs, Bridges, and Routers

Tracing how a network grows from a single room to a global internet explains why different networking devices and protocols are needed:

1. **Lowest Level—Ethernet Segment:** Hosts connect via cables (such as twisted pairs) to a **hub**. Each Ethernet adapter has a unique 48-bit hardware address (**MAC address**, such as `00:16:ea:e3:54:e6`), and hosts send bits in chunks called **frames**. A hub acts as a simple physical repeater: it copies every bit arriving on one port to every other port. Because every connected host sees every frame (similar to stations sharing a single wireless channel), hubs do not scale well as traffic or host counts grow, and modern networks have largely replaced them with switches/bridges.
2. **Next Level—Bridged Ethernet Segment:** To connect multiple segments across a building or campus without flooding every frame everywhere, **bridges** (or Layer 2 switches) observe traffic, learn which hosts are reachable through which ports, and selectively forward frames only toward the relevant segment.
3. **Connecting Different Networks—Internets and Routers:** Bridges connect compatible link-layer segments, but larger systems often link completely different or incompatible networks (such as LAN 1 and LAN 2 over WAN links) with no single rigid topology. Specialized computers called **routers** bridge distinct networks together. A packet traveling from a source host to a destination host hops from router to router across networks, and different packets in the same exchange may even take different routes.

---

## 3. Protocols, Encapsulation, and the TCP/IP Suite

### Why We Need an Internet Protocol

Suppose Host A sits on one kind of network and Host B sits on a completely different kind of network, built by different vendors and connected through intermediate routers. How can data move across incompatible networks without forcing every application to know every hardware detail along the path?

The answer is **protocol software** running on hosts and routers. A **protocol** is an agreed-upon set of rules governing how hosts and routers format, address, forward, and receive data when transferring it across networks. By following common rules, protocol software smooths out differences between heterogeneous underlying networks.

Specifically, an internet protocol provides two essential capabilities:

- **A naming scheme:** A uniform format for host addresses so every host (and router interface) has an address that uniquely identifies it in the internet.
- **A delivery mechanism:** A standard transfer unit called a **packet**, consisting of a **header** (control metadata such as packet length, source address, and destination address) and a **payload** (the data bits being carried from the source).

### Encapsulation: How Data Crosses Networks

Because each local network has its own framing rules while the internet layer uses its own packet format, outgoing data is wrapped in headers step by step as it moves down the stack—a process called **encapsulation**:

1. A client process on **Host A** (in **LAN 1**) passes application `data` down to its protocol software.
2. The internet protocol software attaches an **internet packet header** (`PH`) to form an internet packet.
3. The LAN 1 link layer attaches a **LAN 1 frame header** (`FH1`) around the packet to form a LAN 1 frame, and the LAN 1 adapter transmits the frame onto the link.
4. A **router** connected to both LAN 1 and LAN 2 receives the frame via its LAN 1 adapter, strips off `FH1`, inspects `PH` to choose the next hop, wraps the packet in a **LAN 2 frame header** (`FH2`) to form a LAN 2 frame, and transmits it through its LAN 2 adapter.
5. **Host B** (in **LAN 2**) receives the frame through its LAN 2 adapter, strips `FH2`, passes the packet to its protocol software, which strips `PH` and delivers the original `data` to the server process.

In real-world networks, systems engineers also address additional challenges—such as handling links with different maximum frame sizes (**segmentation/fragmentation**), computing forwarding paths, adapting when network topology changes, and dealing with lost packets.

### The TCP/IP Protocol Family and Kernel Architecture

The Global IP Internet is built on the **TCP/IP** protocol family. Three core protocols define how data is addressed and transported:

- **IP (Internet Protocol):** Provides the basic host-to-host naming scheme (IP addresses) and **unreliable datagram delivery**. In networking terminology, *unreliable* means IP uses a *best-effort* delivery model: it tries to forward each packet (datagram), but it does not guarantee that packets will arrive, arrive undamaged, or arrive in order.
- **UDP (Unreliable Datagram Protocol):** Uses IP to provide **process-to-process** datagram delivery without reliability or ordering guarantees. Applications that value low overhead and timely delivery over guaranteed retransmission (such as certain real-time or interactive applications) can use UDP.
- **TCP (Transmission Control Protocol):** Uses IP to provide **process-to-process** communication over a **connection** with two crucial guarantees: **reliability** (lost or out-of-order packets are handled via retransmission and sequencing) and **in-order byte-stream delivery** (bytes sent by one side arrive at the other in the exact order sent, as a continuous stream).

In a typical host's software and hardware stack:

- **User code** (the client and server applications) runs in user space and calls functions in the **sockets interface** (system calls).
- **Kernel code** implements the **TCP/IP** protocol stack and manages system resources.
- **Hardware and firmware** in the **network adapter** transmit and receive physical signals, interacting with the kernel via interrupts and bus transfers.

---

## 4. A Programmer's View of the Internet

When writing network applications, you do not need to micromanage every physical wire or router table. Instead, you work with three core abstractions:

1. Hosts are mapped to **IP addresses**.
2. IP addresses are mapped to **Internet domain names**.
3. A process on one host communicates with a process on another host over a **connection**.

### IP Addresses and Byte Order

**IPv4** uses 32-bit addresses, whereas **IPv6** (introduced by the IETF in 1996 to provide a much larger address space as IPv4 addresses ran scarce) uses 128-bit addresses. Although IPv6 is the next-generation protocol, IPv4 still carries the vast majority of traffic in many environments, so we will focus primarily on IPv4 concepts while showing how to write protocol-independent code.

In C, an IPv4 address is represented inside `struct in_addr`:

```c
/* Internet address structure */
struct in_addr {
    uint32_t s_addr; /* network byte order (big-endian) */
};
```

#### Why Network Byte Order Is Required

Different computer architectures store multi-byte integers in different byte orders—for example, x86 hosts are typically little-endian, whereas Internet protocols standardize on **big-endian** byte order, called **network byte order**. Whenever an integer transferred in a packet header—such as a 32-bit IP address or a 16-bit port number—moves between machines, storing it in **network byte order** ensures every host interprets the numeric value consistently regardless of its own CPU byte order.

#### Dotted-Decimal Notation

A raw 32-bit number is inconvenient for humans to read or type. By convention, **dotted-decimal notation** writes each of the four 8-bit bytes of an IPv4 address as a decimal number (`0` to `255`) separated by dots. For example:

$$0\text{x}8002\text{C}2\text{F}2 \equiv 128.2.194.242$$

In modern C code, rather than manually manipulating raw binary addresses or relying on older, error-prone conversion routines, you use `getaddrinfo` and `getnameinfo` to convert between string representations and socket address structures.

### Internet Domain Names and DNS

Because numeric IP addresses are hard for people to remember—and can change over time due to dynamic assignment, server migration, or load balancing—hosts are also given human-readable **Internet domain names**.

Domain names form a hierarchical tree structure:

- Below an unnamed root sit **first-level (top-level) domain names**, such as `.net`, `.edu`, `.gov`, `.com`, and country codes.
- Beneath those are **second-level domain names** (such as `mit`, `cmu`, `berkeley`, `amazon`), **third-level domain names** (such as `cs`, `ece`, `www`), and deeper host/subdomain names (such as `whaleshark.ics.cs.cmu.edu`).

The **Domain Name System (DNS)** is a massive, worldwide distributed database that maintains mappings between domain names and IP addresses. Conceptually, you can view DNS as a vast collection of host entries where each entry associates a set of domain names with a set of IP addresses.

When querying DNS (for example, with tools like `nslookup` or `dig`), you will encounter several important mapping patterns:

- **Localhost and loopback:** Every host has a locally defined name `localhost`, which always maps to the **loopback address** `127.0.0.1` (referring back to the local host itself). You can check a host's real domain name with the `hostname` command.
- **One-to-one mapping:** One domain name maps to one IP address (for example, `whaleshark.ics.cs.cmu.edu` mapping to `128.2.210.175`).
- **Many-to-one mapping:** Multiple domain names map to the same IP address (for example, `cs.mit.edu` and `eecs.mit.edu` resolving to the same address).
- **One-to-many mapping (and changing results):** A single domain name (such as `www.twitter.com` or `twitter.com`) can map to multiple IP addresses, and the returned addresses or their order can change across lookups due to load balancing, geographic routing, or DNS caching.
- **Valid domain names with no IP address:** Some valid names within the domain hierarchy (such as `ics.cs.cmu.edu`) may not map to any IP address at all.

### Connections, Sockets, and Ports

Over TCP, clients and servers communicate by sending streams of bytes across **connections**. Each TCP connection has three defining properties:

- **Point-to-point:** It connects a single pair of processes.
- **Full-duplex:** Data can flow in both directions at the same time.
- **Reliable:** The byte stream sent by the source is eventually received by the destination in the exact order it was sent.

#### Why Ports Exist Alongside IP Addresses

An IP address identifies a **host**, but a single host can run many different network services at the same time (such as an SSH server, a mail server, an echo service, and a web server) and participate in many connections simultaneously. A **port** is a 16-bit integer (`0` to `65535`) that identifies a specific endpoint/process on a host:

- **Well-known ports:** Permanently associated with standard services (for example, `7/echo`, `22/ssh`, `25/smtp`, and `80/http`). On Linux systems, standard port-to-service mappings are listed in `/etc/services`.
- **Ephemeral ports:** Assigned automatically by the client's kernel when a client initiates a connection request, giving the client a temporary local port to receive responses.

A **socket** is an endpoint of a connection, and a **socket address** is an `IP_address:port` pair (such as `128.2.194.242:51213` for a client and `208.216.181.15:80` for a web server).

Crucially, **a connection is uniquely identified by the socket addresses of its two endpoints (the socket pair)**:

$$(\text{cliaddr}:\text{cliport},\ \text{servaddr}:\text{servport})$$

Because the full socket pair includes both the client's IP and ephemeral port as well as the server's IP and port, multiple connections can coexist cleanly—even to the same server port—and the host kernel can route incoming packets to the right socket and process.

---

## 5. The Sockets Interface and Address Structures

### Sockets as File Descriptors

The **sockets interface** is a set of system-level functions used together with Unix I/O to build network applications. Created in the early 1980s in Berkeley Unix (4.2BSD), it is now available across Unix/Linux variants, macOS/iOS, Windows, and Android.

- To the **kernel**, a socket is an endpoint of communication.
- To an **application**, a socket is a **file descriptor** (a small integer) that lets the program read from and write to the network.

The main distinction between regular file I/O and socket I/O is **how the application opens and initializes the descriptor** (using socket functions rather than opening a disk file path).

### Socket Address Structures and Why Type Casting Appears in C

When the sockets interface was designed in early C, generic `void *` pointers did not exist in the language. Functions such as `connect`, `bind`, and `accept` therefore needed a common socket address pointer type that could accommodate address structures for different protocol families.

To support this, the sockets API uses a **generic socket address structure** (`struct sockaddr`):

```c
typedef struct sockaddr SA; /* Stevens convention for concise casts */

struct sockaddr {
    uint16_t sa_family;    /* Protocol family */
    char     sa_data[14];  /* Address data */
};
```

For IPv4 specifically, programmers use `struct sockaddr_in`:

```c
struct sockaddr_in {
    uint16_t       sin_family;   /* Protocol family (always AF_INET) */
    uint16_t       sin_port;     /* Port number in network byte order */
    struct in_addr sin_addr;     /* IP address in network byte order */
    unsigned char  sin_zero[8];  /* Pad to sizeof(struct sockaddr) */
};
```

You can think of `struct sockaddr_in` as filling out the family-specific layout starting with `sin_family` (matching `sa_family`), placing `sin_port` and `sin_addr` in **network byte order** (big-endian), and padding with `sin_zero` so the structure matches `sizeof(struct sockaddr)`. When passing a pointer to `struct sockaddr_in` to a sockets function that expects `struct sockaddr *` (or `const SA *`), you explicitly cast it—for example, `(struct sockaddr *)&addr_in` or `(SA *)&addr_in`.

### Overview of a Client-Server Session

Let's trace the standard sequence of steps in a client-server interaction:

1. **Start Server (`open_listenfd` flow):**
    - Call `getaddrinfo` to obtain candidate address structures for the service/port.
    - Call `socket` to create a socket descriptor.
    - Call `bind` to associate the socket with a local address and port.
    - Call `listen` to mark the socket as a **listening socket** ready to accept incoming connection requests.
2. **Start Client (`open_clientfd` flow):**
   - Call `getaddrinfo` to resolve the target server host and port/service.
   - Call `socket` to create a socket descriptor.
   - Call `connect` to request a connection to the server.
3. **Accept and Exchange Data:**
   - The server calls `accept`, which waits for a client connection request and returns a **new connected file descriptor** for communicating with that client, leaving the listening descriptor open for future connections.
   - During the **client/server session**, the two sides exchange data (for instance, using CS:APP's `rio_writen` and `rio_readlineb` functions, which build on Unix I/O to handle short counts and interrupted system calls reliably).
4. **Disconnect Client and Repeat:**
   - When the client is done, it calls `close` on its socket descriptor, delivering an end-of-file (`EOF`) condition to the server's read.
   - The server sees `EOF`, closes its connected descriptor for that client, and loops back to `accept` the next client. *(In a basic iterative/serial server, the server handles one client connection at a time; concurrent servers using processes, I/O multiplexing, or threads are covered in later lectures to handle multiple clients concurrently.)*

---

## 6. Host and Service Conversion: `getaddrinfo` and `getnameinfo`

### Why `getaddrinfo` Replaced Legacy Functions

Older conversion functions such as `gethostbyname` and `getservbyname` had two serious drawbacks:

- They were **not reentrant** (often relying on shared static buffers that get overwritten), making them unsafe in multithreaded programs.
- They were tied to older IPv4-centric assumptions rather than supporting clean, portable, protocol-independent code across IPv4 and IPv6.

`getaddrinfo` is the modern function for converting string representations of hostnames, host addresses, ports, and service names into socket address structures. Its key advantages are:

- **Reentrant:** Safe for use in multithreaded programs.
- **Protocol-independent:** Allows you to write portable code that works with both IPv4 and IPv6.

Although `getaddrinfo` involves several fields and flags that can feel verbose at first, a small set of standard usage patterns handles most situations.

### `getaddrinfo`, `freeaddrinfo`, and `gai_strerror`
Here are the function prototypes for `getaddrinfo` and its supporting routines:

```c
int getaddrinfo(const char *host,              /* Hostname or address */
                const char *service,           /* Port or service name */
                const struct addrinfo *hints,  /* Input parameters */
                struct addrinfo **result);     /* Output linked list */

void freeaddrinfo(struct addrinfo *result);  /* Free linked list */

const char *gai_strerror(int errcode);       /* Return error msg */
```

Given `host` and `service` (along with optional `hints`), `getaddrinfo` sets `*result` to point to a linked list of `addrinfo` structures:

```c
struct addrinfo {
    int              ai_flags;      /* Hints argument flags */
    int              ai_family;     /* First arg to socket function */
    int              ai_socktype;   /* Second arg to socket function */
    int              ai_protocol;   /* Third arg to socket function */
    char            *ai_canonname;  /* Canonical host name */
    size_t           ai_addrlen;    /* Size of ai_addr struct */
    struct sockaddr *ai_addr;       /* Ptr to socket address structure */
    struct addrinfo *ai_next;       /* Ptr to next item in linked list */
};
```

Why return a **linked list**? Because a query can yield multiple candidate entries (for example, when a domain name maps to multiple IP addresses or multiple address families apply).

- **Clients** walk the list, trying each entry in turn until `socket` and `connect` succeed.
- **Servers** walk the list, trying each entry in turn until `socket` and `bind` succeed.
- **Cleanup and errors:** Call `freeaddrinfo(result)` to free the entire linked list and avoid memory leaks, and call `gai_strerror(rc)` to convert a nonzero return code into a readable error message.

### `getnameinfo`: Converting Socket Addresses Back to Names or Strings

`getnameinfo` is the inverse of `getaddrinfo`: given a socket address structure, it converts it into corresponding host and service strings in a reentrant, protocol-independent manner (replacing older functions such as `gethostbyaddr` and `getservbyport`):

```c
int getnameinfo(const SA *sa,     /* In: socket addr */
                socklen_t salen,  /* In: length of socket addr */
                char *host,       /* Out: host */
                size_t hostlen,   /* In: host buffer length */
                char *serv,       /* Out: service */
                size_t servlen,   /* In: service buffer length */
                int flags);       /* In: optional flags */
```

For example, passing `NI_NUMERICHOST` in `flags` produces a numeric address string (such as a dotted-decimal IPv4 address) rather than a resolved domain name.

### Example: `hostinfo.c`

The following `hostinfo` program (from CS:APP, using its `csapp.h` / `csapp.c` error-handling wrappers such as `Getnameinfo` and `Freeaddrinfo` around standard `getnameinfo` and `freeaddrinfo`) takes a domain name or address on the command line and prints its associated IPv4 addresses:

```c
#include "csapp.h"

int main(int argc, char **argv)
{
    struct addrinfo *p, *listp, hints;
    char buf[MAXLINE];
    int rc, flags;

    if (argc != 2) {
        fprintf(stderr, "usage: %s <domain name>\n", argv[0]);
        exit(0);
    }

    /* Get a list of addrinfo records */
    memset(&hints, 0, sizeof(struct addrinfo));
    hints.ai_family = AF_INET;       /* IPv4 only */
    hints.ai_socktype = SOCK_STREAM; /* Connections only */

    if ((rc = getaddrinfo(argv[1], NULL, &hints, &listp)) != 0) {
        fprintf(stderr, "getaddrinfo error: %s\n", gai_strerror(rc));
        exit(1);
    }

    /* Walk the list and display each IP address */
    flags = NI_NUMERICHOST; /* Display address instead of name */
    for (p = listp; p; p = p->ai_next) {
        Getnameinfo(p->ai_addr, p->ai_addrlen, buf, MAXLINE, NULL, 0, flags);
        printf("%s\n", buf);
    }

    /* Clean up */
    Freeaddrinfo(listp);

    exit(0);
}
```

#### Understanding Why Each Piece of `hostinfo.c` Is Written This Way

- **Initializing `hints`:** `memset(&hints, 0, sizeof(struct addrinfo))` clears all fields so no uninitialized stack bytes remain. Setting `hints.ai_family = AF_INET` restricts results to IPv4, and `hints.ai_socktype = SOCK_STREAM` selects stream (TCP) sockets.
- **Calling `getaddrinfo`:** Passing `NULL` for `service` means we are resolving a host without specifying a port/service. Passing `&listp` lets `getaddrinfo` fill in the pointer to the first node of the returned linked list.
- **Handling errors:** A nonzero return value `rc` indicates an error, and `gai_strerror(rc)` explains what went wrong.
- **Traversing the linked list and formatting with `Getnameinfo` (`getnameinfo` wrapper):** The loop `for (p = listp; p; p = p->ai_next)` visits every `addrinfo` node. Passing `p->ai_addr` and `p->ai_addrlen` with `flags = NI_NUMERICHOST` formats the address numerically into `buf`, while `NULL, 0` for the service parameters means no service string is requested.
- **Releasing memory:** Calling `Freeaddrinfo(listp)` (wrapping `freeaddrinfo`) frees the linked list allocated by `getaddrinfo`.

Running `hostinfo` on several hosts shows how name resolution behaves in practice:

```text
whaleshark> ./hostinfo localhost
127.0.0.1
whaleshark> ./hostinfo whaleshark.ics.cs.cmu.edu
128.2.210.175
whaleshark> ./hostinfo twitter.com
199.16.156.230
199.16.156.38
199.16.156.102
199.16.156.198
```

---

## 7. Broader Internet Architecture and Evolution

To round out the big picture, it helps to see how the wider Internet is organized and why practical constraints have shaped how addresses and network boundaries are managed.

### Internet Connection Hierarchy

At a larger scale, the Internet consists of interconnected networks and transit facilities:

- **Internet backbone:** A collection of routers (spanning regions, nations, or the globe) linked by high-speed point-to-point networks.
- **Internet Exchange Points (IXPs)** (also called Network Access Points, or NAPs): Routers/interconnection points that link multiple backbones (peers) to exchange traffic. Backbone operators sometimes also form private **peering** agreements directly between two backbones, bypassing IXPs.
- **Regional networks:** Smaller backbones covering narrower geographical areas such as cities or states.
- **Point of Presence (POP):** A facility/machine connected to the Internet where networks and subscribers attach.
- **Internet Service Providers (ISPs):** Providers that give individuals, businesses, and organizations access to POPs and the Internet (for example, via DSL, cable modems, T1/T3 links, or enterprise connections).

### IPv4 Address Structure, Dynamic Addressing, and Firewalls

IPv4 addresses were historically organized into classes (`Class A`, `Class B`, `Class C`, `Class D` for multicast, and `Class E` reserved for experiments) and are commonly written in prefix notation `w.x.y.z/n` (for example, `128.2.0.0/16` for CMU). Certain blocks—such as `10.0.0.0/8`, `172.16.0.0/12`, and `192.168.0.0/16`—are designated as **unroutable (private) IP addresses** for internal networks.

An early vision of the Internet imagined every node having a unique, permanent IP address and talking directly with every other node. In practice, three forces drove important adaptations:

1. **Address limits:** With billions of devices—phones, laptops, desktops, servers, and more—32-bit IPv4 addresses are scarce, motivating schemes to conserve public addresses alongside the transition toward 128-bit IPv6.
2. **Dynamic address assignment:** Most client machines do not need a permanent, well-known address (unlike servers that clients must locate). Protocols like **DHCP (Dynamic Host Configuration Protocol)** dynamically lease addresses—for example, a laptop might have a static/institutional address on a campus network and a local private address such as `192.168.1.5` within a home network.
3. **Security and access control:** Unrestricted, unauthenticated traffic on shared links exposes hosts to eavesdropping, source-address forgery, and unwanted external access. Organizations pair **firewalls** with **Network Address Translation (NAT)** (and proxy mechanisms) to translate internal private addresses into routable external addresses—for example, an internal host `10.2.2.2` communicating externally through `176.3.3.3` with `216.99.99.99`—while controlling inbound traffic and protecting internal resources.

---

## 8. Summary

Before moving on to writing complete clients and servers, review these core takeaways:

- Network applications typically follow the **client-server model**, where servers manage resources and wait for client requests, and processes interact through **sockets** (modeled as Unix file descriptors).
- Networks scale from local segments and LANs to **internets** connected by **routers**, using **protocol software** and **encapsulation** to carry data across incompatible networks.
- **IP** provides host addressing and best-effort datagram delivery, whereas **TCP** provides reliable, ordered, full-duplex byte streams between processes.
- A connection is uniquely identified by `(cliaddr:cliport, servaddr:servport)`, pairing well-known server ports with client-side ephemeral ports.
- Multi-byte network values use **network byte order (big-endian)**, and `getaddrinfo` / `getnameinfo` offer reentrant, protocol-independent conversion between names/addresses and socket address structures.
