# Volley

A small C++ UDP transport library: reliable and unreliable messaging over UDP, with connection management, acks, and live network stats.

> Work in progress.

## Architecture

Built bottom up, one layer at a time:

1. **Socket**: non-blocking UDP socket wrapper
2. **Network simulator**: injected latency, packet loss, and jitter for testing
3. **Packet**: protocol ID, sequence numbers, ack + 32-bit ack bitfield, RTT and loss tracking
4. **Connection**: salted handshake, keepalive, timeout state machine
5. **Channels**: unreliable and reliable-ordered
6. **Public API**: `Client` / `Server` with send, receive, and an update tick

The core is engine-agnostic; an engine adapter sits on top.

## Building

_TBD_

## Design tradeoffs

_TBD_

## License

MIT. See [LICENSE](LICENSE).
