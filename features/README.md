# features

Owner: Pranesh. One Python script that turns any capture into the base paper's 17 features.

| Features | Count |
|---|---|
| Packet size: max, min, mean, standard deviation, in each direction | 8 |
| Time gap between packets: max, min, mean, standard deviation, in each direction | 8 |
| IP protocol number | 1 |

The exact columns and definitions are in [columns.md](columns.md), proposed and waiting for Umasuthan to agree.

Rules:

- To match the paper, use USBVPN2022 flows exactly as they come. Their `bytes` field is the whole IP packet, not the payload.
- Everywhere else, packet size means payload size.
- To compare sources, cut flows into 40.96-second windows and drop windows with under 20 packets.
- Never output IP addresses, ports or dates as features.
- Keep the capture name in a separate column, so training and test sessions can be split. It is not a feature.
