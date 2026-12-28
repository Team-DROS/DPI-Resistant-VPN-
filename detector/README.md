# detector

Owner: Umasuthan. Answers two questions: is this VPN traffic, and which protocol is it?

Each data source has one job, so test data never leaks into training.

| Data | Train | Test |
|---|---|---|
| USBVPN2022 | Yes | Yes, on a held-out part |
| VNAT | No | Yes, VPN or not only |
| Our WireGuard, OpenVPN and plain captures | Yes | Yes, on separate sessions |
| Our SoftEther captures | No | Yes |
| Our VPN | From round 1 | Yes, on separate sessions |
