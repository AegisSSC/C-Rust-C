# CRC Relay — IRC Relay Server in Rust

A Rust implementation of the CRC (Chat Relay Client) IRC relay server, originally built as a Python networking course project. This rewrite serves as a learning vehicle for async Rust, systems-level networking, and Python-to-Rust interoperability via PyO3.

## Motivation

This project has three goals:

1. **Deep Rust practice** — Apply async networking, concurrency primitives, and idiomatic type design to a real protocol implementation.
2. **Python-to-Rust binding experience** — Expose the Rust implementation as a native Python module via PyO3, validating it against the original Python test suite with zero modifications to the test code.
3. **Ship something complete** — Match the original Python feature set exactly, with full test coverage against the existing test harness.

## Architecture

The system implements a multi-server IRC relay network. Servers form a spanning tree, and clients connect to individual servers. Messages are routed between servers using `first_link` routing — each server knows which adjacent neighbor to forward a message through to reach any other server in the network.

### Components

| Component          | Description                                                                                                                                                                           |
|--------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Message Parser** | Splits raw TCP byte streams on `\r\n` delimiters, extracts optional prefix, command, and parameters (including trailing params after `:`). Pure logic, no IO.                         |
| **CRC Server**     | Async TCP server built on `tokio`. Manages connections, maintains lookup tables for known servers and users, handles command dispatch and message routing.                            |
| **CRC Client**     | Lightweight client that connects to a server, sends registration, and listens for messages. Used primarily for testing.                                                               |
| **PyO3 Bindings**  | Exposes the Rust message parser (and optionally the server/client) as a native Python module, enabling the original Python test harness to validate the Rust implementation directly. |

### Connection State Machine

New TCP connections start in a `Pending` state. Upon receiving a registration message, they transition to either `Server` or `User`:

```
          SERVER msg
Pending ─────────────► Server
    │
    │    USER msg
    └────────────────► User
```

In Rust, this maps directly to an enum:

```rust
enum Connection {
    Pending(PendingData),
    Server(ServerData),
    User(UserData),
}
```

### Message Format (IRC Protocol Subset)

```
<message>  ::= [':' <prefix> ' '] <command> [<params>] '\r\n'
<prefix>   ::= <servername> | <nick>
<command>  ::= <letter>+
<params>   ::= (' ' <middle>)* [' :' <trailing>]
<middle>   ::= non-empty sequence excluding ' ', '\r', '\n', ':'
<trailing> ::= any sequence excluding '\r', '\n'
```

### Supported Commands

| Command  | Description                                                                                  |
|----------|----------------------------------------------------------------------------------------------|
| `SERVER` | Register a new server or relay server existence across the network.                          |
| `USER`   | Register a new user. Returns `RPL_WELCOME` on success, `ERR_NICKCOLLISION` if nick is taken. |
| `QUIT`   | Remove a user from the network. Broadcasts departure to all servers.                         |

### Numeric Reply Codes

| Code | Name                 | Format                                                                       |
|------|----------------------|------------------------------------------------------------------------------|
| 1    | `RPL_WELCOME`        | `:server_name 1 :Welcome to the Internet Relay Network <nick>!<user>@<host>` |
| 401  | `ERR_NOSUCHNICK`     | `:server_name 401 <nick> :No such nick`                                      |
| 436  | `ERR_NICKCOLLISION`  | `:server_name 436 <nick> :Nickname collision KILL from <user>@<host>`        |
| 461  | `ERR_NEEDMOREPARAMS` | `:server_name 461 <command> :Not enough parameters`                          |

### Message Routing

- **`send_message_to_server`** — Write to the target server's buffer. Uses `first_link` to determine which adjacent server to forward through.
- **`send_message_to_client`** — Look up the client's `servername`, then route through `first_link` to reach the server the client is registered on. If the client is local, write directly.
- **`broadcast_message_to_servers`** — Send to all adjacent servers, optionally excluding one (to prevent echo loops when forwarding).

### Network Topology Example

```
       ┌── A ─┐
       │      │
   C── B      D ──E
                  │
                  F
```

From D's perspective, `first_link` values are:

| Destination | First Link |
|-------------|------------|
|      A      |      A     |
|      B      |      A     |
|      C      |      A     |
|      E      |      E     |
|      F      |      F     |

## Project Structure

```
crc-relay/
├── Cargo.toml
├── README.md
├── src/
│   ├── lib.rs             # Module declarations and re-exports
│   ├── main.rs            # CLI entry point, server startup
│   ├── parser.rs          # IRC message parser (pure, no IO)
│   ├── connection.rs      # Connection, ServerData, UserData types
│   ├── server.rs          # CRCServer: TCP listener, event loop, routing
│   ├── handler.rs         # Command handlers (SERVER, USER, QUIT)
│   └── client.rs          # CRCClient for testing
├── python/
│   ├── crc_relay/         # PyO3 module exposing Rust to Python
│   └── pyproject.toml     # maturin build config
├── tests/
│   ├── parser_tests.rs    # Rust unit tests for the parser
│   └── integration/       # End-to-end connection tests
└── test_harness/          # Original Python test suite
    ├── CRCTestManager.py
    ├── Testers/
    └── TestCases/
```

## Implementation Phases

### Phase 1 — Message Parser + TCP Connectivity

**Scope:** Port the `MessageParser` class to Rust. Stand up a tokio TCP listener that accepts connections and reads data. Wire the parser into the read loop.

**Validates against:**
- `MessageParsing_1` through `MessageParsing_8`
- `NetworkConnectivity_1` through `NetworkConnectivity_3`

**Key Rust concepts exercised:**
- String slicing, `Option`, `Result`
- Structs, enums
- Basic `tokio` TCP listener and `AsyncRead`
- PyO3 bindings for the parser module

### Phase 2 — Stateful Server + Command Handlers

**Scope:** Implement the connection state machine, server/user registration, lookup tables, `first_link` routing, message broadcast, and QUIT handling.

**Validates against:**
- `ServerConnections_1` through `ServerConnections_3`
- `ClientServerConnections_1` through `ClientServerConnections_4`
- `QUIT_1` through `QUIT_2`

**Key Rust concepts exercised:**
- Enum-based state machine (`Connection::Pending → Server | User`)
- `HashMap` for lookup tables
- `Arc<RwLock<>>` or channels for shared state across async tasks
- Async task spawning with `tokio::spawn` and `move` closures
- Error enums for reply codes

## Dependencies

| Crate     | Purpose                                          |
|-----------|--------------------------------------------------|
| `tokio`   | Async runtime, TCP listener, channels            |
| `pyo3`    | Python bindings                                  |
| `maturin` | Build tool for PyO3 modules                      |
| `tracing` | Structured logging (replaces Python's `logging`) |
| `clap`    | CLI argument parsing                             |

## Building and Running

### Rust (standalone)

```bash
cargo build --release
cargo run -- --name theshire.nz --port 8080 --info "Home of the Hobbits"
cargo test
```

### Python bindings

```bash
cd python/
maturin develop          # Build and install into current virtualenv
python -c "from crc_relay import MessageParser; p = MessageParser(); print(p.parse_data(b'SERVER theshire.nz 1\r\n'))"
```

### Running the Python test suite against Rust

```bash
cd test_harness/
python CRCTestManager.py
```

## License

MIT