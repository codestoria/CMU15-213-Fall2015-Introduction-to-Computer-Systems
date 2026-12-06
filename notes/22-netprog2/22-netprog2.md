# Network Programming Part II: Sockets, HTTP, and Tiny Web Server

In network programming, two processes — typically a **client** and a **server** — communicate across a network using operating system abstractions. While underlying protocols such as IP and TCP handle packet delivery, routing, and reliable byte streams, application programmers interact with the network through **sockets** and **application-layer protocols** such as **HTTP**.

This guide explains both *how* to write client-server and web programs in C and *why* each abstraction, data structure, and system call exists. Along the way, we connect address translation, socket descriptors, iterative servers, `telnet` testing, HTTP transactions, static/dynamic content, CGI, and web proxies into a single coherent picture.

---

## Table of Contents

- [1. The Big Picture: Client-Server Model and Sockets Workflow](#1-the-big-picture-client-server-model-and-sockets-workflow)
- [2. Address Translation and Protocol Independence (`getaddrinfo` and `getnameinfo`)](#2-address-translation-and-protocol-independence-getaddrinfo-and-getnameinfo)
- [3. Socket Address Structures and Type Casting in C](#3-socket-address-structures-and-type-casting-in-c)
- [4. Core Sockets System Calls and Descriptor Types](#4-core-sockets-system-calls-and-descriptor-types)
- [5. Protocol-Independent Helper Functions: `open_clientfd` and `open_listenfd`](#5-protocol-independent-helper-functions-open_clientfd-and-open_listenfd)
- [6. Building an Iterative Echo Client and Server](#6-building-an-iterative-echo-client-and-server)
- [7. Testing Network Servers with `telnet`](#7-testing-network-servers-with-telnet)
- [8. Web Fundamentals: Content, URLs/URIs, and HTTP](#8-web-fundamentals-content-urls-uris-and-http)
- [9. The Tiny Web Server: Static and Dynamic Content](#9-the-tiny-web-server-static-and-dynamic-content)
- [10. Common Gateway Interface (CGI) and the `adder` Program](#10-common-gateway-interface-cgi-and-the-adder-program)
- [11. Additional Web Architecture Concepts: HTTP Versions, Chunked Encoding, and Proxies](#11-additional-web-architecture-concepts-http-versions-chunked-encoding-and-proxies)
- [12. Summary and Next Steps](#12-summary-and-next-steps)

---

## 1. The Big Picture: Client-Server Model and Sockets Workflow

### Why We Need a Standard Sockets Interface
Network communication requires coordinating many low-level details: IPv4 (32-bit addresses, typically written in dotted-decimal notation with four decimal bytes from $0$ to $255$) versus IPv6 (128-bit addresses, typically written in colon-separated hexadecimal notation), port numbers, network byte order (big-endian) versus host byte order, connection setup, and byte-stream transfer. Rather than forcing every application to manage network hardware directly, Unix systems expose the **Sockets Interface**.

The key design insight of the sockets interface is that a network connection endpoint can be represented by a small integer **descriptor**, similar to a file descriptor. Once a connection is established, programs can read and write bytes over the network using I/O routines — such as the CS:APP Robust I/O (RIO) package (`rio_writen`, `rio_readlineb`) — much like reading and writing a file.

### Chronological Order of Events
A common pitfall for beginners is forgetting that a **server** must start *before* a **client** tries to connect. A client cannot reach a server that has not yet created a listening endpoint and waited for requests.

A complete client-server interaction unfolds across five stages:

1. **Start server:** The server resolves address/port information, creates a socket descriptor, binds it to a local port, marks it as a listening socket, and calls `accept` to block and wait for an incoming client connection request.
2. **Start client:** The client resolves the server's hostname and port, creates a socket descriptor, and calls `connect` to initiate a connection request to the server (analogous to dialing a phone number).
3. **Exchange data (Client / Server Session):** Once `connect` and `accept` complete, a session is established. The client and server exchange messages over the connection — for example, sending lines with `rio_writen` and reading them with `rio_readlineb`.
4. **Disconnect client:** When the client finishes its session, it closes its socket (`close`), which causes the server's read operation on that connection to observe an End-of-File (EOF) condition.
5. **Drop client:** When the server detects EOF from the client, it closes its connected descriptor and (in an iterative server) loops back to `accept` to await a connection request from the next client.

Notice an important detail about **iterative servers**: they handle one client connection at a time. While a server is busy serving a connected client, a second client attempting to connect will wait until the current client disconnects and the server returns to `accept`. Handling multiple clients simultaneously requires concurrency techniques such as threads or forked processes.

### Key Takeaway
The server must listen before clients can connect, network endpoints behave like descriptors for reading and writing bytes, and an iterative server serves one client session before accepting the next.

---

## 2. Address Translation and Protocol Independence (`getaddrinfo` and `getnameinfo`)

### Why Address Translation Is Necessary and Why It Can Be Tricky
Humans prefer readable domain names (such as `www.cmu.edu`) and service/port names, whereas network protocols route packets using numeric IP addresses and port numbers. Furthermore, IP address mappings are **many-to-many**:

- A single domain name can map to multiple IP addresses (for example, both IPv4 and IPv6 addresses, or multiple servers across the globe for load balancing and geographic routing).
- A single IP address can be associated with multiple domain names (for example, shared hosting where many domains resolve to one server host).

Because a query can return multiple valid addresses and must work cleanly across both IPv4 and IPv6 without forcing programmers to manually convert ports/addresses and worry about byte order, modern network code uses `getaddrinfo` and `getnameinfo`.

### How `getaddrinfo` Works
`getaddrinfo` acts as a unified, protocol-independent lookup interface that translates host and service/port specifications into a dynamically allocated linked list of `struct addrinfo` results:

- **Inputs:** You provide a `host` string (such as a domain name, dotted-decimal IPv4 address, or IPv6 address), a `service` string (such as a numeric port string like `"15213"` or `"80"`, or a standard service name like `"http"` or `"ssh"`), and a `hints` structure (`struct addrinfo`) specifying constraints such as `SOCK_STREAM` (TCP), `AI_NUMERICSERV`, `AI_ADDRCONFIG`, or `AI_PASSIVE`. Typically one of `host` or `service` can be `NULL` depending on whether you are looking up a remote host to connect to or a local passive endpoint to bind to.
- **Byte-order convenience:** Passing a numeric port as a decimal string (such as `"15213"`) allows `getaddrinfo` to convert it into a 16-bit integer in network byte order automatically, reducing manual byte-order mistakes.
- **Output (linked list):** `getaddrinfo` populates a pointer to a linked list of `addrinfo` nodes (`listp`), where each node contains ready-to-use socket parameters (`ai_family`, `ai_socktype`, `ai_protocol`, `ai_addr`, `ai_addrlen`) and a pointer (`ai_next`) to the next candidate.
- **Cleanup and error handling:** Because `getaddrinfo` allocates a linked list, you must call `freeaddrinfo(listp)` when finished to avoid memory leaks. If `getaddrinfo` returns a non-zero error code, `gai_strerror` translates that code into a human-readable error message.

### How `getnameinfo` Works (The Reverse Direction)
Whereas `getaddrinfo` turns names/services into socket addresses, `getnameinfo` takes a socket address structure and produces human-readable host and service strings (such as a hostname or numeric address string and a port string) into caller-provided buffers (`host` and `serv` of length `hostlen` and `servlen`). Depending on the flags passed to `getnameinfo`, it can perform reverse name resolution or format numeric addresses/ports directly into strings without requiring you to manually unpack and flip bytes from the underlying address structure.

### Key Takeaway
`getaddrinfo` returns a linked list of protocol-independent `addrinfo` structures (remember to call `freeaddrinfo`), while `getnameinfo` converts a socket address back into host and port strings.

---

## 3. Socket Address Structures and Type Casting in C

### Why Generic and Protocol-Specific Address Structures Both Exist
When the BSD sockets API was first introduced in the early 1980s (prior to `void *` becoming a standardized generic pointer type in ANSI C / C89), C lacked a universal generic pointer type for APIs like `void *` today. Functions such as `bind`, `connect`, and `accept` needed a single pointer parameter type that could accept address structures for different protocol families without writing separate functions for every protocol.

C achieves a form of subtyping/polymorphism here through **struct layout conventions and pointer casting**:

- A **generic socket address structure** (`struct sockaddr`) appears in the function prototypes of `bind`, `connect`, and `accept`.
- **Protocol-specific socket address structures** (such as `struct sockaddr_in` for IPv4) start with the same 16-bit family field (`sin_family` aligns with `sa_family`) and are cast to `struct sockaddr *` (often written `SA *` using `typedef struct sockaddr SA;`) when passed to sockets functions.

### Generic Socket Address (`struct sockaddr`)
```c
typedef struct sockaddr SA;

struct sockaddr {
    uint16_t sa_family;    /* Protocol family */
    char     sa_data[14];  /* Address data */
};
```
The first two bytes (`sa_family`) identify the protocol family, and the remaining 14 bytes hold protocol-specific address data.

### Internet-Specific Socket Address (`struct sockaddr_in`)
For IPv4 (`AF_INET`), `struct sockaddr_in` organizes the fields explicitly:

```c
struct sockaddr_in {
    uint16_t       sin_family;  /* Protocol family (always AF_INET) */
    uint16_t       sin_port;    /* Port number in network byte order */
    struct in_addr sin_addr;    /* IP address in network byte order */
    unsigned char  sin_zero[8]; /* Pad to sizeof(struct sockaddr) */
};
```

Keep two rules in mind when working with `struct sockaddr_in`:

- `sin_port` (16-bit) and `sin_addr` (32-bit IPv4 address) must be stored in **network byte order** when assigned directly.
- When passing a pointer to `struct sockaddr_in` into functions taking `SA *` (`struct sockaddr *`), you must cast `(struct sockaddr_in *)` to `(SA *)`.

### Using `struct sockaddr_storage` for Unknown Addresses
When a server calls `accept`, it does not know in advance whether the incoming client uses IPv4, IPv6, or another address family. Declaring `struct sockaddr_storage clientaddr;` provides a buffer large and properly aligned enough to hold any supported socket address structure safely.

### Key Takeaway
Historical C sockets APIs use `SA *` (`struct sockaddr *`) as a generic address pointer type, requiring pointer casts from specific structures like `struct sockaddr_in` and large containers like `struct sockaddr_storage` when receiving client addresses.

---

## 4. Core Sockets System Calls and Descriptor Types

Let us trace each core sockets function, why it is needed, and how it affects kernel state.

### `socket`: Creating a Socket Descriptor
```c
int socket(int domain, int type, int protocol);
```
- **Motivation:** Before a process can communicate over the network, the kernel must allocate internal data structures for an endpoint and return a small integer descriptor.
- **Arguments:**
  - `domain`: Protocol/address family (such as `AF_INET` for 32-bit IPv4 addresses, or `p->ai_family` from `getaddrinfo` so code works across IP versions).
  - `type`: Communication semantics, such as `SOCK_STREAM` (connection-oriented byte stream, typically TCP).
  - `protocol`: Protocol identifier (often `0` or `p->ai_protocol` from `getaddrinfo`).
- **Crucial detail:** By default, the kernel assumes a descriptor created by `socket` is an **active socket** (intended for the client side of a connection). Calling `socket` creates a local endpoint descriptor; it does not yet connect to a peer or accept incoming connections.

### `bind`: Associating a Local Socket Address with a Descriptor (Server)
```c
int bind(int sockfd, SA *addr, socklen_t addrlen);
```
- **Motivation:** A server needs a well-known local address and port so clients can find it. Because ports are shared across applications on a host — and privileged ports (typically below $1024$) require root privileges — the server must ask the kernel to associate `sockfd` with a specific local socket address (`addr` of length `addrlen`).
- **Effect:** Once bound, bytes arriving for `addr` can be read from `sockfd`, and bytes written to `sockfd` are sent along connections with endpoint `addr`. Using `getaddrinfo` to supply `addr` and `addrlen` avoids manual address construction.

### `listen`: Converting to a Listening Socket (Server)
```c
int listen(int sockfd, int backlog);
```
- **Motivation:** Because `socket` defaults to an active socket, `bind` alone does not tell the kernel that this descriptor will receive incoming client connection requests. Calling `listen` converts `sockfd` from an active socket into a **listening socket**.
- **The `backlog` parameter:** `backlog` is a hint to the kernel about how many pending (unaccepted) connection requests to queue up before refusing new requests. Setting it too low can cause connection failures under bursts of requests, whereas setting it excessively high can increase exposure to certain denial-of-service conditions.

### `accept`: Waiting for and Accepting a Client Connection (Server)
```c
int accept(int listenfd, SA *addr, socklen_t *addrlen);
```
- **Motivation:** Once the server is listening, it needs to wait for a client to arrive and obtain a descriptor dedicated to talking with that specific client.
- **Behavior:**
  - Blocks until a connection request arrives on `listenfd`.
  - Fills in the client's socket address in `addr` and the address size in `*addrlen`.
  - Returns a new **connected descriptor** (`connfd`) that the server uses to exchange data with the client (for example, via Unix I/O or RIO functions).

### `connect`: Initiating a Connection to a Server (Client)
```c
int connect(int clientfd, SA *addr, socklen_t addrlen);
```
- **Motivation:** A client needs to establish a connection with a server listening at `addr`.
- **Behavior:**
  - Attempts to connect `clientfd` to the server at `addr` (typically blocking until the connection is established or a timeout/error occurs).
  - If successful, `clientfd` is ready for reading and writing.
  - The resulting connection is characterized by the **socket pair**:
    $$(x:y,\; \text{addr.sin\_addr}:\text{addr.sin\_port})$$
    where $x$ is the client's IP address and $y$ is an **ephemeral port** assigned by the client host to uniquely identify the client process on that host.

### Listening Descriptors vs. Connected Descriptors
Understanding the difference between `listenfd` and `connfd` is essential for server design:

- **Listening descriptor (`listenfd`):**
  - Acts as an endpoint for *incoming client connection requests*.
  - Created once and typically remains open for the lifetime of the server.
- **Connected descriptor (`connfd`):**
  - Acts as an endpoint for an *established connection* between the client and server.
  - A fresh `connfd` is returned each time `accept` completes a client connection, and it lasts only as long as the server is servicing that client.

**Why this separation matters:** Separating `listenfd` from `connfd` makes **concurrent servers** possible. For example, a server can accept a connection to get `connfd`, fork a child process to handle that client over `connfd`, and immediately continue accepting new connection requests on `listenfd`.

### Key Takeaway
`socket` creates a descriptor; servers call `bind`, `listen`, and `accept` to get a per-client `connfd` while keeping `listenfd` open for new requests, and clients call `connect` to form a connection identified by a socket pair.

---

## 5. Protocol-Independent Helper Functions: `open_clientfd` and `open_listenfd`

Writing `getaddrinfo`, loop retries, `socket`, `bind`, `listen`, and cleanup code repeatedly is tedious and error-prone. CS:APP provides two helper functions in `csapp.c` — `open_clientfd` and `open_listenfd` — that are **independent of any specific IP version** (such as IPv4 vs. IPv6).

### Client Helper: `open_clientfd(char *hostname, char *port)`
Why loop through the `addrinfo` list returned by `getaddrinfo`? Because a hostname can resolve to multiple candidate addresses (for example, IPv4 and IPv6, or multiple servers). Trying each address until `connect` succeeds improves reliability.

```c
int open_clientfd(char *hostname, char *port) {
    int clientfd;
    struct addrinfo hints, *listp, *p;

    /* Get a list of potential server addresses */
    memset(&hints, 0, sizeof(struct addrinfo));
    hints.ai_socktype = SOCK_STREAM;      /* Open a connection */
    hints.ai_flags = AI_NUMERICSERV;      /* ...using numeric port arg. */
    hints.ai_flags |= AI_ADDRCONFIG;      /* Recommended for connections */
    Getaddrinfo(hostname, port, &hints, &listp);

    /* Walk the list for one that we can successfully connect to */
    for (p = listp; p; p = p->ai_next) {
        /* Create a socket descriptor */
        if ((clientfd = socket(p->ai_family, p->ai_socktype, p->ai_protocol)) < 0)
            continue; /* Socket failed, try the next */

        /* Connect to the server */
        if (connect(clientfd, p->ai_addr, p->ai_addrlen) != -1)
            break; /* Success */

        /* Connect failed, try another */
        Close(clientfd);
    }

    /* Clean up */
    Freeaddrinfo(listp);
    if (!p) /* All connects failed */
        return -1;
    else    /* The last connect succeeded */
        return clientfd;
}
```

Why each step is there:

- `memset(&hints, 0, sizeof(struct addrinfo))` zeroes all bytes of `hints` (the standard way to clear a struct's bytes, preferable to older `bzero`) so unset fields do not contain random garbage.
- `hints` requests `SOCK_STREAM` (TCP), `AI_NUMERICSERV` (numeric port string), and `AI_ADDRCONFIG`.
- Each iteration creates a socket with `p->ai_family`, `p->ai_socktype`, and `p->ai_protocol`, then calls `connect`. If `connect` fails, it closes `clientfd` and moves to `p->ai_next`.
- `Freeaddrinfo(listp)` frees the address list before returning `clientfd` on success or `-1` if no connection succeeded.

### Server Helper: `open_listenfd(char *port)`
Why pass `NULL` as the hostname to `getaddrinfo` and include `AI_PASSIVE`? Because the server is creating a passive listening endpoint on the local host for the given `port` rather than connecting to a remote hostname.

```c
int open_listenfd(char *port) {
    struct addrinfo hints, *listp, *p;
    int listenfd, optval = 1;

    /* Get a list of potential server addresses */
    memset(&hints, 0, sizeof(struct addrinfo));
    hints.ai_socktype = SOCK_STREAM;             /* Accept connections */
    hints.ai_flags = AI_PASSIVE | AI_ADDRCONFIG; /* ...on any IP addr */
    hints.ai_flags |= AI_NUMERICSERV;            /* ...using port no. */
    Getaddrinfo(NULL, port, &hints, &listp);

    /* Walk the list for one that we can bind to */
    for (p = listp; p; p = p->ai_next) {
        /* Create a socket descriptor */
        if ((listenfd = socket(p->ai_family, p->ai_socktype, p->ai_protocol)) < 0)
            continue; /* Socket failed, try the next */

        /* Eliminates "Address already in use" error from bind */
        Setsockopt(listenfd, SOL_SOCKET, SO_REUSEADDR,
                   (const void *)&optval, sizeof(int));

        /* Bind the descriptor to the address */
        if (bind(listenfd, p->ai_addr, p->ai_addrlen) == 0)
            break; /* Success */

        /* Bind failed, try the next */
        Close(listenfd);
    }

    /* Clean up */
    Freeaddrinfo(listp);
    if (!p) /* No address worked */
        return -1;

    /* Make it a listening socket ready to accept conn. requests */
    if (listen(listenfd, LISTENQ) < 0) {
        Close(listenfd);
        return -1;
    }
    return listenfd;
}
```

Why each step is there:

- `Setsockopt(..., SO_REUSEADDR, ...)` helps avoid `"Address already in use"` errors when restarting a server bound to a port recently in use.
- The loop tests candidate addresses with `socket` and `bind`, closing failed descriptors and stopping at the first successful `bind`.
- After freeing `listp` and checking `!p`, `listen(listenfd, LISTENQ)` marks `listenfd` as a listening socket ready to queue incoming connection requests.

### Key Takeaway
`open_clientfd` and `open_listenfd` hide `getaddrinfo` address-list traversal and retry/setup boilerplate behind protocol-independent descriptors.

---

## 6. Building an Iterative Echo Client and Server

An **echo server** is a straightforward program for verifying socket communication: whatever line of text a client sends, the server reads and echoes right back. Because this server is **iterative**, it services one client at a time in an infinite loop; any second client trying to connect while a session is active waits until the active client finishes and disconnects.

### 1. Echo Client (`echoclient.c`)
```c
#include "csapp.h"

int main(int argc, char **argv)
{
    int clientfd;
    char *host, *port, buf[MAXLINE];
    rio_t rio;

    host = argv[1];
    port = argv[2];

    clientfd = Open_clientfd(host, port);
    Rio_readinitb(&rio, clientfd);

    while (Fgets(buf, MAXLINE, stdin) != NULL) {
        Rio_writen(clientfd, buf, strlen(buf));
        Rio_readlineb(&rio, buf, MAXLINE);
        Fputs(buf, stdout);
    }
    Close(clientfd);
    exit(0);
}
```
How it works:

- Connects to `(host, port)` via `Open_clientfd` and initializes buffered RIO reading (`rio`) on `clientfd`.
- Reads lines from `stdin` with `Fgets` until EOF (such as pressing `Ctrl+D`).
- Writes each line to the server (`Rio_writen`), reads the echoed line back (`Rio_readlineb`), and prints it to `stdout` (`Fputs`).
- Closes `clientfd` when input finishes, sending EOF to the server, and exits.

### 2. Echo Function (`echo.c`)
```c
void echo(int connfd)
{
    size_t n;
    char buf[MAXLINE];
    rio_t rio;

    Rio_readinitb(&rio, connfd);
    while ((n = Rio_readlineb(&rio, buf, MAXLINE)) != 0) {
        printf("server received %d bytes\n", (int)n);
        Rio_writen(connfd, buf, n);
    }
}
```
How it works:

- Initializes buffered RIO reading on `connfd`.
- Reads lines in a loop using `Rio_readlineb`.
- When the client calls `close(clientfd)`, `Rio_readlineb` eventually encounters **EOF** and returns `0`, ending the `while` loop so `echo` returns.
- For each non-zero line (`n != 0`), the server prints the byte count received and writes the same `n` bytes back to `connfd`.

### 3. Iterative Echo Server (`echoserveri.c`)
```c
#include "csapp.h"

void echo(int connfd);

int main(int argc, char **argv)
{
    int listenfd, connfd;
    socklen_t clientlen;
    struct sockaddr_storage clientaddr; /* Enough room for any addr */
    char client_hostname[MAXLINE], client_port[MAXLINE];

    listenfd = Open_listenfd(argv[1]);
    while (1) {
        clientlen = sizeof(struct sockaddr_storage); /* Important! */
        connfd = Accept(listenfd, (SA *)&clientaddr, &clientlen);
        Getnameinfo((SA *)&clientaddr, clientlen,
                    client_hostname, MAXLINE, client_port, MAXLINE, 0);
        printf("Connected to (%s, %s)\n", client_hostname, client_port);
        echo(connfd);
        Close(connfd);
    }
    exit(0);
}
```
How it works:

- Calls `Open_listenfd(argv[1])` to listen on the specified port (for example, `15213`; regular users generally pick ports from $1024$ up to the 16-bit unsigned maximum of $65535$).
- Reinitializes `clientlen = sizeof(struct sockaddr_storage)` before every `Accept` call because `Accept` updates `*addrlen` to the actual returned address size.
- Uses `Getnameinfo` to format the connected client's hostname and port into strings, logs the connection, runs `echo(connfd)` until client EOF, closes `connfd`, and repeats the loop for the next client (typically stopped with `Ctrl+C`).

### Key Takeaway
`echoclient` and `echoserveri` show how `clientfd`, `listenfd`, and `connfd` work together over RIO line I/O, with client `close` triggering server EOF and `Close(connfd)` completing one client's turn.

---

## 7. Testing Network Servers with `telnet`

### Why Use `telnet`?
`telnet` is a practical command-line tool for testing TCP servers that exchange text/ASCII lines — such as our echo server, web servers, or mail servers — without writing a custom client program first:

```text
linux> telnet <host> <portnumber>
```

> **Practical note:** `telnet` transmits data in unencrypted plain text, so many modern networks block `telnet` or prefer encrypted tools like `ssh` for remote shells; however, it remains convenient for inspecting text protocols like echo and HTTP when permitted.

### Example Echo Server Session with `telnet`
Suppose `./echoserveri 15213` is running on `whaleshark.ics.cs.cmu.edu`, and we connect from `makoshark`:

```text
makoshark> telnet whaleshark.ics.cs.cmu.edu 15213
Trying 128.2.210.175...
Connected to whaleshark.ics.cs.cmu.edu (128.2.210.175).
Escape character is '^]'.
Hi there!
Hi there!
Howdy!
Howdy!
^]
telnet> quit
Connection closed.
makoshark>
```

On the server machine (`whaleshark`), the output looks like:

```text
whaleshark> ./echoserveri 15213
Connected to (MAKOSHARK.ICS.CS.CMU.EDU, 50280)
server received 11 bytes
server received 8 bytes
```
Here, `50280` is the client's ephemeral port, each line sent by `telnet` is echoed back and counted by the server, and pressing `Ctrl+]` (`^]`) followed by `quit` closes the session.

### Key Takeaway
`telnet <host> <port>` lets you open a direct TCP connection to type lines and observe server responses for text-based protocols.

---

## 8. Web Fundamentals: Content, URLs/URIs, and HTTP

The World Wide Web is a classic client-server system. A web client (such as a browser) and a web server communicate over **TCP** using the **HyperText Transfer Protocol (HTTP)** (with $HTTP/1.1$ defined in RFC 2616).

A typical web transaction follows this sequence:

1. The client and server establish a TCP connection.
2. The client sends an **HTTP request** for content.
3. The server sends an **HTTP response** containing status information, headers, and requested content.
4. The client and server close the connection (either after the transaction or later if persistent connections are used).

### Web Content and MIME Types
In HTTP, **content** is a sequence of bytes paired with a **MIME** (Multipurpose Internet Mail Extensions) type that tells the client how to interpret those bytes:

- `text/html`: HTML document
- `text/plain`: Unformatted text
- `image/gif`: Binary GIF image
- `image/png`: Binary PNG image
- `image/jpeg`: Binary JPEG image

### Static vs. Dynamic Content
Web content corresponds to files managed by the server and falls into two categories:

- **Static content:** Content stored in files on the server and returned as-is in response to a request (such as HTML files, images, or audio clips).
- **Dynamic content:** Content generated on-the-fly by running a program on the server in response to a request, then returning the program's output as the response content.

### URLs and URIs
A **URL** (Universal Resource Locator) is a kind of **URI** (Uniform Resource Identifier) that names a web resource. Consider:

```text
http://www.cmu.edu:80/index.html
```
- **Clients use the prefix** (`http://www.cmu.edu:80`) to determine:
  - Which protocol to use (`http`)
  - Where the server is located (`www.cmu.edu`)
  - Which port to connect to (`80`)
- **Servers use the suffix** (`/index.html`) to:
  - Locate the corresponding file on the server's file system (with `/` denoting the content root directory; a bare `/` typically maps to a default file such as `index.html`)
  - Decide whether the request targets static or dynamic content (for example, by convention, executable programs often live in a `cgi-bin` directory)

### HTTP Request Format
An HTTP request has a **request line** followed by zero or more **request headers**, terminated by a blank line (`\r\n`):

```text
<method> <uri> <version>\r\n
<header name>: <header data>\r\n
...
\r\n
```
- `<method>`: HTTP method such as `GET`, `POST`, `OPTIONS`, `HEAD`, `PUT`, `DELETE`, or `TRACE`.
- `<uri>`: Typically the URL suffix (path and optional query string) for origin servers, or a full URL for proxies.
- `<version>`: Protocol version such as `HTTP/1.0` or `HTTP/1.1`.
- Request headers supply additional client information (for instance, `Host: www.cmu.edu` is required in $HTTP/1.1$ so a server hosting multiple domains knows which site is requested).

### HTTP Response Format
An HTTP response has a **response line** followed by zero or more **response headers**, a blank line (`\r\n`), and optional response **content** (body):

```text
<version> <status code> <status msg>\r\n
<header name>: <header data>\r\n
...
\r\n
<content bytes>
```
Common status codes and status messages include:

- `200 OK`: Request was handled without error.
- `301 Moved Permanently`: Requested resource has moved to another URL (often given in a `Location` header).
- `404 Not Found`: Server could not find the requested file.

Key response headers include:

- `Content-Type`: The MIME type of the response body.
- `Content-Length`: The byte length of the response body.

### Example HTTP Transaction Using `telnet`
HTTP text lines end with `\r\n`, and an empty line (`\r\n`) terminates the headers. Below is a classic CS:APP lecture trace connecting to `www.cmu.edu` on port `80` and requesting `/index.shtml` (note that live servers today may return redirects such as `301`/`302` or `HTTPS` upgrades, and chunk sizes vary dynamically):

```text
whaleshark> telnet www.cmu.edu 80
Trying 128.2.42.52...
Connected to WWW-CMU-PROD-VIP.ANDREW.cmu.edu.
Escape character is '^]'.
GET /index.shtml HTTP/1.1
Host: www.cmu.edu
<blank line>
HTTP/1.1 200 OK
Date: Wed, 05 Nov 2014 17:37:26 GMT
Server: Apache/1.3.42 (Unix)
Transfer-Encoding: chunked
Content-Type: text/html; charset=...
<blank line>
1000
<html>
...
</html>
0
<blank line>
Connection closed by foreign host.
```

### Key Takeaway
HTTP transactions over TCP consist of text lines ending in `\r\n`, a blank line separating headers from body content, status codes (`200`, `301`, `404`), and headers (`Host`, `Content-Type`, `Content-Length`) that coordinate client and server expectations.

---

## 9. The Tiny Web Server: Static and Dynamic Content

CS:APP's **Tiny** Web server is a compact (~239 lines of commented C code), **sequential** web server capable of serving static content (text, HTML, GIF, PNG, JPEG) and dynamic content to real browsers. Because Tiny is designed for clarity rather than production hardening, it makes simplifying assumptions (such as expecting `\r\n` line endings and checking whether the URI contains `"cgi-bin"`).

### Tiny's Operational Flow
For each accepted client connection, Tiny follows these steps:

1. Accept a connection request from a client (`connfd`).
2. Read the HTTP request from `connfd` and parse it into `<method> <uri> <version>`.
3. If `<method>` is not `GET`, return an error response.
4. Inspect the URI to classify the request as dynamic (for example, containing `"cgi-bin"`) or static.
5. If dynamic, fork a child process to run the CGI program and return its output.
6. Otherwise, serve static content by sending headers and copying the requested file to the client.

### Serving Static Content (`serve_static`)
Why does `serve_static` use `mmap` to map the file into memory instead of reading into a separate user-space buffer first? Mapping the file directly with `mmap` avoids an extra copy step into an intermediate buffer before writing to the socket.

*(Note: The code below follows CS:APP's textbook Tiny implementation for clarity; in production C code, prefer bounded formatting such as `snprintf` and explicit buffer-size checks rather than chained `sprintf` calls on a fixed buffer.)*

```c
void serve_static(int fd, char *filename, int filesize)
{
    int srcfd;
    char *srcp, filetype[MAXLINE], buf[MAXBUF];

    /* Send response headers to client */
    get_filetype(filename, filetype);
    sprintf(buf, "HTTP/1.0 200 OK\r\n");
    sprintf(buf, "%sServer: Tiny Web Server\r\n", buf);
    sprintf(buf, "%sConnection: close\r\n", buf);
    sprintf(buf, "%sContent-length: %d\r\n", buf, filesize);
    sprintf(buf, "%sContent-type: %s\r\n\r\n", buf, filetype);
    Rio_writen(fd, buf, strlen(buf));

    /* Send response body to client */
    srcfd = Open(filename, O_RDONLY, 0);
    srcp = Mmap(0, filesize, PROT_READ, MAP_PRIVATE, srcfd, 0);
    Close(srcfd);
    Rio_writen(fd, srcp, filesize);
    Munmap(srcp, filesize);
}
```
Step-by-step flow in `serve_static`:

- `get_filetype(filename, filetype)` determines the MIME type from the filename extension.
- Tiny formats the `HTTP/1.0 200 OK` status line along with `Server`, `Connection: close`, `Content-length`, and `Content-type` (ending with `\r\n\r\n`), then writes the headers to `fd`.
- Tiny opens `filename` read-only (`O_RDONLY`), maps `filesize` bytes with `Mmap`, closes `srcfd`, writes `filesize` bytes from `srcp` to `fd`, and unmaps with `Munmap`.

### Key Takeaway
Static serving sends a `200 OK` header block (including `Content-length` and `Content-type`) followed by the file bytes, using `mmap` to avoid an extra user-space copy.

---

## 10. Common Gateway Interface (CGI) and the `adder` Program

### Why We Need CGI
When a client requests dynamic content — such as:

```text
GET /cgi-bin/adder?15213&18213 HTTP/1.1
```
the server cannot just return a pre-existing file; it must execute a program (`adder`) to compute the response dynamically. Doing so cleanly requires answering three questions:

- How does the client pass program arguments to the server?
- How does the server pass those arguments (and request context) to the child process that runs the program?
- How does the server capture the output produced by the child process and send it back to the client?

The **Common Gateway Interface (CGI)** specification defines a simple, standard interface between web servers and child processes to solve these problems. (Creating a new process for every request is relatively expensive and slow, so production systems often use faster mechanisms like FastCGI, web server modules, Java servlets, or framework controllers — yet CGI clearly illustrates the underlying process and I/O mechanics.)

### 1. Client-to-Server Arguments via the URI
In an HTTP `GET` request, arguments can be appended to the URI after `?`, with multiple arguments separated by `&` (and spaces encoded as `+` or `%20`). In `/cgi-bin/adder?15213&18213`:

- `/cgi-bin/adder` names the CGI executable.
- `15213&18213` is the argument string following `?`.

### 2. Server-to-Child Arguments via `QUERY_STRING`
The server places the argument string (for example, `"15213&18213"`) into the `QUERY_STRING` environment variable before running the child program. The CGI program can then retrieve it with `getenv("QUERY_STRING")` and parse the arguments:

```c
/* Extract the two arguments */
if ((buf = getenv("QUERY_STRING")) != NULL) {
    p = strchr(buf, '&');
    *p = '\0';
    strcpy(arg1, buf);
    strcpy(arg2, p + 1);
    n1 = atoi(arg1);
    n2 = atoi(arg2);
}
```
Here, `strchr(buf, '&')` finds `&` and overwrites it with `'\0'` so `buf` becomes the first argument string and `p + 1` starts the second argument string, which `atoi` converts into integers `n1` and `n2`.

### 3. Capturing Child Output with `fork`, `dup2`, and `execve` (`serve_dynamic`)
Rather than inventing a special protocol to read from the child, the server lets the child write normal output to standard output (`stdout`) and uses `dup2` in the child before `execve` so `STDOUT_FILENO` points directly to the client's connected socket `fd`:

```c
void serve_dynamic(int fd, char *filename, char *cgiargs)
{
    char buf[MAXLINE], *emptylist[] = { NULL };

    /* Return first part of HTTP response */
    sprintf(buf, "HTTP/1.0 200 OK\r\n");
    Rio_writen(fd, buf, strlen(buf));
    sprintf(buf, "Server: Tiny Web Server\r\n");
    Rio_writen(fd, buf, strlen(buf));

    if (Fork() == 0) { /* Child */
        /* Real server would set all CGI vars here */
        setenv("QUERY_STRING", cgiargs, 1);
        Dup2(fd, STDOUT_FILENO);         /* Redirect stdout to client */
        Execve(filename, emptylist, environ); /* Run CGI program */
    }
    Wait(NULL); /* Parent waits for and reaps child */
}
```

And here is how the CGI child (`adder.c`) parses `QUERY_STRING` (in production code, check `p != NULL` before dereferencing `*p`), builds the HTML body, and emits the content headers and body on `stdout`:

```c
/* Extract the two arguments */
if ((buf = getenv("QUERY_STRING")) != NULL) {
    p = strchr(buf, '&');
    *p = '\0';
    strcpy(arg1, buf);
    strcpy(arg2, p + 1);
    n1 = atoi(arg1);
    n2 = atoi(arg2);
}

/* Make the response body */
sprintf(content, "Welcome to add.com: ");
sprintf(content, "%sTHE Internet addition portal.\r\n<p>", content);
sprintf(content, "%sThe answer is: %d + %d = %d\r\n<p>",
        content, n1, n2, n1 + n2);
sprintf(content, "%sThanks for visiting!\r\n", content);

/* Generate the HTTP response */
printf("Content-length: %d\r\n", (int)strlen(content));
printf("Content-type: text/html\r\n\r\n");
printf("%s", content);
fflush(stdout);
exit(0);
```

Notice why the responsibilities are divided this way:

- The **parent server** sends the initial status/server lines, forks a child, sets `QUERY_STRING`, redirects `STDOUT_FILENO` to `fd` via `Dup2`, executes the CGI program via `Execve`, and waits for/reaps the child via `Wait(NULL)`.
- The **CGI child** computes the dynamic content, so only it knows the exact byte length and MIME type — making it responsible for printing `Content-length` and `Content-type` (followed by a blank line `\r\n`), printing `content`, and calling `fflush(stdout)` before exiting.

When tested with `telnet` using `GET /cgi-bin/adder?15213&18213 HTTP/1.0`, the combined response is:

```text
HTTP/1.0 200 OK
Server: Tiny Web Server
Content-length: 117
Content-type: text/html

Welcome to add.com: THE Internet addition portal.
<p>The answer is: 15213 + 18213 = 33426
<p>Thanks for visiting!
```

### Key Takeaway
CGI passes URI query arguments in `QUERY_STRING`, redirects the child's `stdout` to the client socket with `dup2`, runs the program via `execve`, and lets the CGI program output `Content-length`, `Content-type`, and the dynamic body.

---

## 11. Additional Web Architecture Concepts: HTTP Versions, Chunked Encoding, and Proxies

### Key Differences Between HTTP/1.0 and HTTP/1.1
- **Persistent connections:** $HTTP/1.0$ typically opens a new connection per transaction, whereas $HTTP/1.1$ supports **persistent connections** (such as `Connection: Keep-Alive`) allowing multiple transactions over a single connection.
- **`Host` header:** $HTTP/1.1$ requires a `Host` header (for example, `Host: www.cmu.edu`), making it possible to host multiple websites on a single host/IP address.
- **Chunked encoding and caching:** $HTTP/1.1$ adds `Transfer-Encoding: chunked` and expanded caching support.

### Data Transfer Mechanisms: `Content-Length` vs. Chunked Encoding
A receiver reading an HTTP response body over a byte stream needs a clear framing rule for body length:

- **Standard (`Content-Length`):** Declares the total byte length of the response body up front, which requires knowing or buffering the full body length before completing the headers.
- **Chunked encoding (`Transfer-Encoding: chunked`):** Splits the body into blocks ("chunks") so the sender can stream pieces dynamically without buffering the entire message in advance. Each chunk begins with its byte count in **hexadecimal** followed by `\r\n`, then the chunk payload and `\r\n`, ending with a `0`-length chunk (`0\r\n\r\n`).

For example, a chunk header line of `d75\r\n` specifies `0xd75` ($13 \times 16^2 + 7 \times 16 + 5 = 3445$) bytes in that chunk, and a final `0\r\n\r\n` indicates the last chunk.

### Web Proxies and Why They Matter
A **proxy** sits as an intermediary between a **client** and an **origin server**:

- To the **client**, the proxy behaves like a **server** (receiving client requests and returning responses).
- To the **origin server**, the proxy behaves like a **client** (forwarding requests to the origin server and reading responses).

Why introduce a proxy? Because as traffic passes through, a proxy can perform useful functions:

- **Caching:** A proxy cache can store responses (such as `foo.html`) locally so subsequent requests from clients (such as Client A and Client B) can be satisfied over a fast, inexpensive local network rather than repeatedly crossing a slower, more expensive global/wide-area network to the origin server.
- **Other value-added functions:** Logging, anonymization, filtering, and transcoding.

### Key Takeaway
$HTTP/1.1$ adds persistent connections, required `Host` headers, and chunked transfer encoding for streaming bodies, while proxies mediate between clients and origin servers to enable caching and other traffic-handling functions.

---

## 12. Summary and Next Steps

You now have a complete, end-to-end overview of how network programs and web servers work from sockets up to HTTP and CGI:

- **Sockets mechanics:** Servers bind, listen, and accept on `listenfd` to create per-client `connfd` descriptors, while clients resolve targets and call `connect` on `clientfd` to form a connection identified by a socket pair.
- **Protocol independence:** `getaddrinfo` (paired with `freeaddrinfo`), `getnameinfo`, `open_clientfd`, and `open_listenfd` allow code to work across IP versions without hardcoding address families or manually managing byte order.
- **Iterative execution and testing:** An iterative server (`echoserveri`) processes one client until EOF before accepting the next, and `telnet` provides a direct way to test text-based TCP protocols like echo and HTTP.
- **HTTP and CGI:** Web clients and servers exchange `\r\n`-delimited HTTP messages over TCP; servers deliver static files or fork/redirect (`dup2`)/execute (`execve`) CGI programs that read `QUERY_STRING` and emit headers and dynamic content on `stdout`.

To reinforce these concepts, try running `echoclient` and `echoserveri` on a port $\ge 1024$, inspect HTTP responses using `telnet`, and trace how Tiny distinguishes static files from CGI dynamic requests.