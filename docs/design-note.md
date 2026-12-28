# VPN design note (week 1)

Owner: Srinath. Reviewer: Pranesh. Status: **draft, not yet reviewed**.

This settles how the tunnel works, so that TLS, hiding and captures can be built against it.

## 1. Language and libraries

The VPN is written in **Go** and runs on **Linux**. The detector and feature script stay in Python.

| Need | Use |
|---|---|
| Handshake and encryption | `github.com/flynn/noise` v1.1.0, which uses Go's standard X25519 and ChaCha20-Poly1305 code |
| Replay check | `golang.zx2c4.com/wireguard/replay`, the window from WireGuard's Go version |
| TUN interface | `/dev/net/tun`, opened through `golang.org/x/sys/unix` |
| TLS, config, logs | Go standard library: `crypto/tls`, `encoding/json`, `log/slog` |

The Go module lives in `vpn/`, with the program in `vpn/cmd/vpn`.

## 2. The path of a packet

```
app -> TUN -> split -> pad -> encrypt -> jitter -> UDP or TLS -> network
app <- TUN <- join <- unpad <- decrypt + replay check <- UDP or TLS <- network
```

Hiding acts in **two places**. Splitting and padding happen before encryption, so nobody on the network can see the real length. Jitter happens after it, because it only changes when a packet leaves.

## 3. Handshake

We use the Noise **IK** pattern: `Noise_IK_25519_ChaChaPoly_BLAKE2s`. Each side has a long-term key pair. The client's config holds the server's public key, and the server's config lists the client public keys it allows.

1. **Client to server (97 bytes):** a fresh one-time public key, and the client's long-term public key, encrypted.
2. **Server to client (53 bytes):** a fresh one-time public key, and a random 4-byte session id, encrypted.
3. **Client to server:** one empty data packet. The server uses the new session only after this arrives.

- **Identity:** only the owner of a long-term private key can finish the handshake. The server drops unknown clients without replying.
- **Keys:** both sides mix the X25519 results into two keys, one for each direction. New one-time keys mean new session keys on every connection.
- **Step 3** stops an attacker from replaying an old message 1 to replace a working session.
- **Lost messages:** the client starts again with a new one-time key after 1 second, and gives up after 5 tries.
- Keys are not changed during a session. Reconnecting makes new ones.

## 4. Packet format

Every packet starts with a type byte: `1` and `2` are the handshake messages, `3` is data. A data packet is:

| Part | Bytes | Encrypted? | Purpose |
|---|---|---|---|
| Type | 1 | No | Always `3` |
| Session id | 4 | No | Which session this belongs to |
| Counter | 8 | No | Nonce and replay check |
| Real length | 2 | Yes | Bytes of real data. `0` means nothing to deliver |
| Fragment id | 2 | Yes | Which original packet this piece belongs to |
| Fragment index, count | 1 + 1 | Yes | Piece 0 of 3, and so on. An unsplit packet is 0 of 1 |
| Data | varies | Yes | The IP packet, or one piece of it |
| Padding | varies | Yes | Zeros |
| Tag | 16 | n/a | Detects any change |

Total overhead: 13 + 6 + 16 = **35 bytes**. Numbers are big-endian.

- The first 13 bytes are not secret, but the tag covers them, so changing them is detected.
- **The counter is the nonce.** It starts at 0, goes up by one per packet, and is never reused with the same key.
- The receiver checks the tag first, then the replay window. A forged packet must not be able to move the window.

## 5. Sizes and MTU

**All sizes in our settings mean the UDP payload**, because that is what the feature script measures.

The largest payload is 1,400 bytes, so the **TUN MTU is 1,400 - 35 = 1,365**. On the network this fits the usual 1,500 limit:

- **UDP:** 1,400 + 8 (UDP) + 20 (IP) = 1,428
- **TLS:** 1,400 + 2 (length) + 22 (TLS 1.3) + 32 (TCP with timestamps) + 20 (IP) = 1,476

Example: a normal `ping` is an 84-byte IP packet. It becomes 84 + 35 = 119 bytes. With padding at 256, we add 137 zeros and send 256.

## 6. Hiding modes

Each mode has its own setting and can be used alone.

| Mode | What the sender does | What the receiver does |
|---|---|---|
| Padding: 256, 512 or 1,400 | Rounds the payload up to the next multiple, never above 1,400 | Keeps `real length` bytes and drops the rest |
| Splitting: on or off, piece size 512 | Cuts packets so that no payload is above 512 | Joins the pieces. Drops an incomplete set after 1 second |
| Jitter: 0 to 50 ms | Holds each packet for a random time, keeping the order | Nothing |
| Dummy packets (round 3, if time allows) | Sends packets with real length 0 | Checks and drops them |

A full 1,365-byte packet with splitting on becomes three payloads of 512, 512 and 446 bytes.

Keeping the order means a packet can also wait for the one before it, so the average delay under load is higher than 25 ms. We measure it rather than assume it.

## 7. Transport interface

UDP (`vpn/core`) and TLS (`vpn/transport`) both provide this. The core never checks which one it has.

```go
// One connection to one peer.
type Conn interface {
	Send(packet []byte) error           // send exactly one packet
	Receive(buf []byte) (int, error)    // wait for exactly one packet
	Close() error
}

// Client side.
type Dialer interface {
	Dial(ctx context.Context, address string) (Conn, error)
}

// Server side. Accept returns one Conn for each client.
type Listener interface {
	Accept() (Conn, error)
	Close() error
}
```

- `Send` and `Receive` may run at the same time, but each is called from only one goroutine.
- Packets are at most 1,400 bytes. UDP may lose or reorder them, and the core handles that.
- TLS sends a 2-byte big-endian length before each packet, and must turn that stream back into exact packets. Write the length and the packet in one call, so they share one TLS record.
- TLS encryption is an outer layer only. The core still encrypts everything and checks who the peer is.

## 8. Config and logs

One JSON file for each side. The private key stays in a separate `.key` file, which git ignores.

```json
{
  "role": "client",
  "label": "ourvpn_pad512_clean_s1",
  "transport": "udp",
  "address": "192.168.56.10:51000",
  "tun_name": "tun0",
  "tun_address": "10.8.0.2/24",
  "private_key_file": "client.key",
  "peer_public_keys": ["<server public key>"],
  "hiding": { "pad": 512, "split": false, "jitter_ms": 0, "dummy": false }
}
```

Hiding acts on sending, so **both sides need the same `hiding` settings** or only one direction is hidden.

At startup the VPN logs one JSON line with the time, `label`, git commit, transport, MTU and every hiding setting. The label matches the capture file name, so captures can be labelled from the log. We never log keys or packet contents.

## 9. Limits we accept

- The type byte, session id and counter are visible. A rule-based DPI tool could learn that pattern over UDP. Our detector uses only sizes, times and the protocol number.
- Handshake packets are not padded, so each connection starts with a 97-byte and a 53-byte packet.
- Over TLS, TCP decides the final packet sizes, so padding may not show up exactly on the network. We test padding on UDP first.
- Inside the tunnel we carry IPv4 only.

## 10. For Pranesh to confirm

1. Go for `vpn/transport`.
2. The interface in section 7, above all `Accept` on the server side.
3. The 2-byte length before each packet over TLS.
4. "Packet size" means the UDP payload in the feature script too.
