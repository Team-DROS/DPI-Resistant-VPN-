# Srinath: tunnel and hiding

Folders: `vpn/core`, `vpn/hiding`. The rest of the team needs a working tunnel by the end of week 3.

- [ ] **Week 1.** With Pranesh, choose Go or Python for the VPN
- [x] **Week 1.** Write a one-page design note in `docs/`: packet format, handshake steps, where hiding and transports plug in
- [ ] **Week 2.** Create the TUN interface and forward packets unencrypted between the two VMs. *Done when ping works through the tunnel*
- [ ] **Week 3.** Add the handshake (X25519) and packet encryption (ChaCha20-Poly1305) over UDP, using standard libraries
- [ ] **Week 3.** Check the peer's identity in the handshake, never reuse a nonce, and reject replayed packets
- [ ] **Week 3.** Tests: wrong key, changed packet and replayed packet are all rejected. **Gate 1**
- [ ] **Week 4.** Fix tunnel bugs and help Pranesh connect TLS
- [ ] **Week 5.** Padding to 256, 512 and 1,400 bytes, with the TUN MTU set so padded packets are not fragmented
- [ ] **Week 6.** Timing jitter of 0 to 50 ms, and packet splitting
- [ ] **Week 6.** Give every hiding mode its own on/off setting. Test that data arrives unchanged in each mode
- [ ] **Weeks 7 and 8.** Support the captures and fix the bugs they show
- [ ] **Week 9.** Round 1: choose padding settings
- [ ] **Week 10.** Round 2: choose jitter and splitting settings
- [ ] **Week 11.** Round 3: combine the best settings, with dummy packets if time allows
- [ ] **Week 12.** Freeze the VPN code; write the report section on VPN design and hiding
- [ ] **Week 13.** Write the demo script

**Be ready to explain in the viva:** what a TUN interface does, how the handshake agrees on a key, and why each hiding mode changes the features the detector uses.
