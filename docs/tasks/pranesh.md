# Pranesh: TLS transport, features and speed tests

Folders: `vpn/transport`, `features`. The feature script comes first, because the detector needs it.

- [ ] **Week 1.** With Srinath, choose Go or Python for the VPN
- [ ] **Week 1.** Agree the feature columns with Umasuthan
- [ ] **Week 2.** Write the feature script in Python: a capture in, the base paper's 17 features out as CSV
- [ ] **Week 2.** Cut flows into 40.96-second windows and drop windows with under 20 packets
- [ ] **Week 3.** Test it on a tiny capture whose answers you worked out by hand
- [ ] **Week 3.** Start the TLS transport with a small client and server, before joining it to the tunnel
- [ ] **Week 4.** Run the tunnel over TLS on port 443, using a standard TLS library with certificate checking on
- [ ] **Week 5.** Run VNAT through the feature script for Umasuthan
- [ ] **Week 5.** Write a speed-test script with ping and iperf3
- [ ] **Week 6.** Measure every VPN with hiding off: speed (Mbit/s), added delay (ms) and extra bytes (%)
- [ ] **Weeks 7 and 8.** Turn Mohalraj's captures into feature files
- [ ] **Weeks 9 to 11.** Each round: make the feature files and measure the cost of the new hiding settings
- [ ] **Week 11.** Plot detection against cost. **Gate 4**
- [ ] **Week 12.** Final speed tables; write the report section on transport, features and cost
- [ ] **Week 13.** Make the results slides

**Be ready to explain in the viva:** why TLS on 443 looks like normal web traffic, what the 17 features are, and why TCP inside TLS can slow a tunnel down.
