# RPC Squid Game: The Glass Bridge

A client/server implementation of the Glass Bridge game built in C using a custom RPC protocol over TCP sockets.

## Features

- RPC-style communication over TCP
- Request and response serialization
- Transaction identifiers and remote procedures
- Concurrent clients using worker threads
- Mutex-protected shared game state
- Manual, automatic, and concurrent demos

## Project Structure

- `src/` — client, server, RPC, and game implementation
- `include/` — shared headers
- `rpc_interface/` — service definition
- `evidence/` — execution logs
- `screenshots/` — execution screenshots

## Build and Run

### Windows

```bat
RUN_PROJECT.bat
```

### Linux / WSL / MSYS2

```bash
make all
./build/demo
```

## Tech Stack

`C` · `TCP Sockets` · `RPC` · `Threads` · `Mutexes`
