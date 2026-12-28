# lab

Owner: Mohalraj. VM setup, comparison VPN installs, and the capture script and labels.

## Capture names

`<vpn>_<mode>_<network>_s<session>.pcap`, for example `ourvpn_pad512_clean_s1.pcap`

- **vpn:** `plain`, `wireguard`, `openvpn`, `softether`, `ourvpn`
- **mode:** `none`, or the hiding settings
- **network:** `clean` or `lossy`
- **session:** 1, 2, 3 and so on

## Label sheet

One row for each capture in `captures.csv`, with these columns:

`file, vpn, transport, mode, network, session, activity, minutes, recorded_by`

Captures stay out of git. Record only our own machines and traffic.
