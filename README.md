# HTTP Server in C++

A lightweight HTTP server implemented in C++23 using
Linux TCP sockets and epoll for event-driven I/O.

This project was developed as part of the
[CodeCrafters Build Your Own HTTP Server challenge](https://app.codecrafters.io/courses/http-server/overview), with the goal of
exploring low-level networking, HTTP request handling,
socket programming, and systems-level development in C++.

> **Project status**: Educational project / Work in progress.
> This implementation is not production-ready and does not
> aim to provide full HTTP/1.1 compliance.

## Overview

The server listens for incoming TCP connections and processes
HTTP requests using a Linux epoll event loop.

Rather than relying on a high-level HTTP framework, the project
implements its own request parsing, response construction, routing,
and gzip compression logic.

The implementation focuses on understanding the building blocks behind an HTTP server:
- TCP socket creation, binding, listening, and accepting connections.
- Non-blocking socket configuration.
- Event-driven I/O using epoll.
- Basic HTTP request parsing and response serialization.
- Filesystem operations for file retrieval and creation.
- Gzip compression using zlib.

## Technology stack

- **Language**: C++23
- **Build system**: CMake
- **Networking**: POSIX sockets
- **I/O multiplexing**: Linux `epoll`
- **Compression**: zlib
- **Platform** Linux

## Requirements

To build and run the project locally, you will need:

- A Linux environment
- A C++ compiler with C++23 support
- CMake 3.13+
- zlib development libraries
- pthreads/POSIX threading support

## Building

clone the repository:
```bash
git clone https://github.com/yorha-dev/codecrafters-http-server-cpp.git

cd codecrafters-http-server-cpp
```

Configure the project for compilation:
```bash
cmake . -B nuild
```

Build the project:
```bash
cmake --build build
```

## Running

Start the server:
```bash
./build/http-server
```

By default, the server listens on port 4221.

To specify the directory used by the file endpoints:
```bash
./build/http-server --directory /tmp/http-files
```

You can use `-d` instead of `--directory`.

## How to use

Once the server is running, you can interact with it using curl.

### Basic request

```bash
curl -i http://localhost:4221/
```

### Echo endpoint

```bash
curl -i http://localhost:4221/echo/hello-world
```

### User-Agent endpoint

```bash
curl -i http://localhost:4221/user-agent
```

### Create a file

```bash
curl -i \
  -X POST \
  --data-binary "Hello from the HTTP server" \
  http://localhost:4221/files/example.txt
```

### Retrieve a file

```bash
curl -i http://localhost:4221/files/example.txt
```

### Request gzip compression

```bash
curl -i \
  -H "Accept-Encoding: gzip" \
  http://localhost:4221/echo/compressed-response
```

## Considerations and limitations

This project is an exploration of HTTP server internals,
not a production-grade web server.

The current implementation has several known limitations
that are relevant to its development:

- **HTTP parsing**: Request parsing is intentionally basic
and does not yet implement complete HTTP message validation or framing.

- **Partial reads**: TCP is a byte stream; the current request-handling
flow does not fully preserve connection state across incomplete reads.

- **Partial writes**: Non-blocking socket writes do not yet have a
complete mechanism for buffering and retrying unsent response data.

- **Connection management**: Persistent connections and the complete
HTTP/1.1 keep-alive lifecycle are not fully implemented.

- **Request bodies**: Content-Length handling is limited; chunked
transfer encoding and request-size limits are not implemented.

- **Compression**: Gzip handling has limitations in buffer management
and content negotiation.

- **Filesystem security**: File path validation and directory confinement
require additional work before the file endpoints can be considered safe.

These limitations define the current development scope and provide
concrete opportunities for further work.

## Learning objectives

This project provided practical experience with:

- Low-level TCP socket programming in C++
- Linux non-blocking I/O and epoll
- HTTP request and response structure
- Binary data handling and filesystem operations
- CMake project configuration

## Acknowledgements

This project was developed as part of the
[CodeCrafters HTTP Server challenge](https://app.codecrafters.io/courses/http-server/overview).
