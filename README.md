# RPC Squid Game: The Glass Bridge

[![CI](https://github.com/EstebanColautti/RPC-Squid-Game/actions/workflows/ci.yml/badge.svg)](https://github.com/EstebanColautti/RPC-Squid-Game/actions/workflows/ci.yml)

A client/server implementation of the Glass Bridge game built in C using a custom RPC protocol over TCP sockets.

## Features

- RPC-style communication over TCP
- Request and response serialization
- Transaction identifiers and remote procedures
- Concurrent clients using worker threads
- Mutex-protected shared game state
- Manual, automatic, and concurrent demos

## Project Structure

- `src/`: client, server, RPC, and game implementation
- `include/`: shared headers
- `rpc_interface/`: service definition
- `evidence/`: execution logs
- `screenshots/`: execution screenshots
- `report/`: design report (RPC interface, protocol, and concurrency)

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

## Sample output

End of the automatic demo (`[S]` strong step, `[X]` broken step, `[?]` not tested yet):

```text
=== FINAL STATE ===
Clock: 89s | Survivors: 1 | Move sequence: 9
Bridge 1: [?][X][?][?][?][?][?][?][?][?]
Bridge 2: [S][S][?][S][S][?][S][S][?][S]
Bridge 3: [?][?][?][?][?][?][?][?][?][?]
Players:
  #1 Gi-hun | bridge=2 | position=11 | finished
  #2 Ali | bridge=2 | position=0 | alive
  #3 Sae-byeok | bridge=1 | position=2 | dead
```

Full logs are in `evidence/`. GitHub Actions builds the project and runs both demos on every push and pull request.

## Tech Stack

`C` · `TCP Sockets` · `RPC` · `Threads` · `Mutexes`
