# vpn/core

Owner: Srinath. The TUN interface, encrypted handshake and UDP transport.

The language (Go or Python) is not chosen yet, so there are no source files or build setup.

To settle in the week 1 design note, so other parts can plug in:

- **Transport:** UDP and TLS offer the same four actions: connect, send one packet, receive one packet, close. The core should not care which is in use.
- **Hiding:** sits between encryption and the transport. State whether padding is added before encryption, so its length is not visible on the network.
