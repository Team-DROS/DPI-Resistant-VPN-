# vpn/transport

Owner: Pranesh. Carries tunnel packets over TLS on port 443.

It offers the same connect, send, receive and close actions as the UDP transport in `vpn/core`. TLS is a stream with no packet boundaries, so each packet needs its length sent before it.
