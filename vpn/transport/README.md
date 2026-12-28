# vpn/transport

Owner: Pranesh. Carries tunnel packets over TLS on port 443.

It offers the same connect, send, receive and close actions as the UDP transport in `vpn/core`. TLS is a stream with no packet boundaries, so each packet needs its length sent before it.

## Language: Go

**Status: proposed by Pranesh, to be settled with Srinath in the week 1 design note.** This is for the VPN only. The feature script and detector stay in Python.

| | Go | Python |
|---|---|---|
| TLS | `crypto/tls`, in the standard library | `ssl`, in the standard library |
| X25519 and ChaCha20-Poly1305 | `crypto/ecdh` and `golang.org/x/crypto`, both from the Go team | `cryptography`, a separate package |
| TUN interface | Maintained library: `golang.zx2c4.com/wireguard/tun` | No standard choice; written by hand with `fcntl` |
| Moving packets both ways at once | Goroutines, on several cores | Threads take turns, unless using processes or a free-threaded build |
| Running it on the VMs | One file to copy | Python and packages on each VM |
| Learning it | Takes time if it is new to us | The rest of the project already uses it |

The main reason is the speed tests. We want to measure what hiding costs, and a slow program would hide that cost behind its own. We expect Python to be the slower one but have not measured it.

## Notes for TLS in Go

- **Turn off changing record sizes.** Set `DynamicRecordSizingDisabled: true` in `tls.Config`. By default Go limits the first record to about 1,200 bytes and raises the limit from there, so a first packet padded to 1,400 bytes is split in two. Turning it off makes every packet one record from the start.
- **Send the length and the packet in one `Write`.** Two writes make two TLS records, and the extra small one is a pattern of its own.
- **Leave `TCP_NODELAY` on.** It is Go's default, and stops small packets waiting for each other.
- **Keep certificate checking on.** Never set `InsecureSkipVerify`. For our own certificate, put its CA in `RootCAs`.
- **Know the limit.** TLS on 443 looks like web traffic by port and protocol, but Go's TLS handshake differs from a browser's, so a DPI tool that fingerprints handshakes can tell them apart.
