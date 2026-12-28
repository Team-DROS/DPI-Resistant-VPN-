# Feature columns

**Status: proposed by Pranesh, waiting for Umasuthan to agree.**

The feature script writes one CSV row per flow, or per 40.96-second window of a flow. The columns are always in the order below.

## Columns

These identify the row. They are **not** features, so never train on them.

| Column | Meaning |
|---|---|
| `capture` | Name of the capture or dataset file. Used to keep training and test sessions apart, and to look up labels |
| `flow_id` | Number of the flow within that capture |
| `window` | Number of the window within that flow, from 0. Always 0 for whole flows |
| `n_fwd`, `n_bwd` | Packets in each direction |
| `n_merged` | Records that hold more than one packet (see "Merged records") |

These are the 17 features.

| # | Column | Unit |
|---|---|---|
| 1 to 4 | `fwd_size_max`, `fwd_size_min`, `fwd_size_mean`, `fwd_size_std` | bytes |
| 5 to 8 | `bwd_size_max`, `bwd_size_min`, `bwd_size_mean`, `bwd_size_std` | bytes |
| 9 to 12 | `fwd_gap_max`, `fwd_gap_min`, `fwd_gap_mean`, `fwd_gap_std` | seconds |
| 13 to 16 | `bwd_gap_max`, `bwd_gap_min`, `bwd_gap_mean`, `bwd_gap_std` | seconds |
| 17 | `ip_proto` | IP protocol number: TCP 6, UDP 17, GRE 47 |

Labels are not in this file. Join them on `capture`, so a wrong label can be fixed without running the script again.

## Definitions

- **Flow:** all packets with the same two addresses, two ports and protocol, in both directions.
- **Forward:** the direction of the first packet seen in the flow. It is fixed for the whole flow, not chosen again in each window. For USBVPN2022, use the sign of `bytes`: positive is forward.
- **Gap:** time between one packet and the next one **in the same direction**. Gaps that cross a window edge are not counted.
- **Standard deviation:** population (divide by n), so one packet gives 0 and not an empty value.
- **Too few packets:** a direction with no packets has 0 in all its columns. With one packet, its gaps are 0. `n_fwd` and `n_bwd` show when this happened.
- **Empty packets:** packets with no payload, such as TCP ACKs, are kept with size 0.
- **Windows:** the first starts at the flow's first packet. They are 40.96 seconds long and do not overlap. Drop a window with under 20 packets, counting both directions together.

## Two modes

| Mode | Used for | Rows | Packet size |
|---|---|---|---|
| `paper` | Matching the base paper on USBVPN2022 | Whole flows | `bytes`, exactly as it comes |
| `window` | Comparing USBVPN2022, VNAT and our own captures | 40.96-second windows | Payload |

The modes need separate detectors. A model trained on one must not be tested on the other.

## USBVPN2022 `bytes` is not the payload

The [dataset paper](https://doi.org/10.1016/j.dib.2023.108945) calls `bytes` the payload size. The files show it is the whole IP packet, headers included:

- TCP packets with only an ACK have `bytes` = 52, which is a 20-byte IP header, a 32-byte TCP header and no payload.
- In five SSTP mail flows, the TCP sequence number moved forward by `bytes` minus both headers in 1,078 of 1,078 steps. It never moved by `bytes`.
- The smallest WireGuard packet has `bytes` = 60. A WireGuard keepalive is 32 bytes, plus 8 for UDP and 20 for IP.

VNAT gives [payload sizes](https://arxiv.org/abs/2205.05628), so using `bytes` unchanged in `window` mode would make the two datasets differ by 28 to 52 bytes a packet for no real reason. In `window` mode the script therefore converts it:

| Protocol | Payload size |
|---|---|
| TCP | `bytes` - `ip_header_len` - `tcp_header_len` |
| UDP | `bytes` - `ip_header_len` - 8 |
| GRE | `bytes` - `ip_header_len` (the GRE header stays in, because its length is not recorded) |

This was checked on the start of 19 of the 35 files, not the whole dataset.

## Merged records

Some USBVPN2022 records hold several packets:

- Records with `packets` above 1 have the total size of all of them and no header lengths. They are about 8% to 12% of records in the WireGuard, PPTP and L2TP/IPsec `meet` files. In `window` mode, subtract the headers once for each packet: 20 for IP, plus 8 for UDP or 32 for TCP.
- Some TCP records say `packets` = 1 but are over 1,500 bytes, up to 9,894. The capture machine probably joined them.

The sizes of the separate packets are lost, so the script keeps these records as they are and counts them in `n_merged`. A record counts as merged if `packets` is above 1 or it is over 1,500 bytes.

This matters for the results: our own captures should have no merged packets, so a detector could learn the difference between capture machines instead of the difference between VPNs.

## To agree or check with Umasuthan

1. Are these column names, their order and the two modes fine for the detector?
2. Does the base paper say which standard deviation it uses, and how it fills empty directions? If so, `paper` mode should follow it.
3. In the VNAT file: is the protocol in the `connection` field, are packets with no payload included, and how is direction written?
4. The `Non VPN` files contain GRE flows, and PPTP is GRE too. Why are they there, and are they really not VPN?
