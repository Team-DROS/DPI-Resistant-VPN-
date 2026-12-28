# DPI-Resistant VPN

We reproduce a 2025 machine-learning VPN detector, test it against a VPN we write ourselves, and measure how much each hiding method lowers detection and what it costs in speed.

Base paper: Fesl and Naas, "A comprehensive machine learning-based approach for virtual private network traffic detection, classification and hiding", *Computer Networks* 270 (2025) 111530. [doi:10.1016/j.comnet.2025.111530](https://doi.org/10.1016/j.comnet.2025.111530)

**Status:** folders and task lists only. No code has been written yet.

## Who owns what

| Person | Part | Folders | Tasks |
|---|---|---|---|
| Srinath ([@srinath008](https://github.com/srinath008)) | Tunnel and all hiding modes | [`vpn/core`](vpn/core), [`vpn/hiding`](vpn/hiding) | [srinath.md](docs/tasks/srinath.md) |
| Umasuthan ([@umasuthanpalaniappan](https://github.com/umasuthanpalaniappan)) | Detector | [`detector`](detector) | [umasuthan.md](docs/tasks/umasuthan.md) |
| Pranesh ([@OREWA-PRANESH](https://github.com/OREWA-PRANESH)) | TLS transport, feature script, speed tests | [`vpn/transport`](vpn/transport), [`features`](features) | [pranesh.md](docs/tasks/pranesh.md) |
| Mohalraj ([@Mohalraj](https://github.com/Mohalraj)) | Lab, comparison VPNs, captures, this README | [`lab`](lab) | [mohalraj.md](docs/tasks/mohalraj.md) |

`results` and `report` are shared. Everyone writes the tests and the report section for their own part.

- [Schedule](docs/schedule.md): the 14 weeks side by side, and who is waiting on whom
- [How we commit](CONTRIBUTING.md)

## How the parts connect

```
apps -> TUN -> vpn/core -> vpn/hiding -> UDP (vpn/core) or TLS on 443 (vpn/transport) -> network
                                                                                            |
                                                                    lab: record and label captures
                                                                                            |
                                                      features: 17 numbers per 40.96 s window
                                                                                            |
                                                         detector: VPN or not, and which protocol
```

## Ground rules

- Run and capture only on our own machines, with our own traffic.
- Never commit captures, datasets or keys. This repository is public.
- Use standard crypto libraries. Do not write our own ciphers.
- SoftEther is installed and configured only. We do not edit its code.
