# vpn/hiding

Owner: Srinath. Hiding modes that can each be switched on or off.

| Mode | Settings | Round |
|---|---|---|
| Padding | 256, 512 or 1,400 bytes | 1 |
| Jitter | 0 to 50 ms | 2 |
| Splitting | on or off | 2 |
| Dummy packets | only if time allows | 3 |

Put the active settings in the log, so each capture can be labelled correctly.

Padding and splitting happen before encryption, and jitter after it. See section 6 of the [design note](../../docs/design-note.md).
