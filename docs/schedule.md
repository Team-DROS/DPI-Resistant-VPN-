# Schedule

Shift the week numbers to the semester dates. The order matters more than the dates.

| Week | Srinath | Umasuthan | Pranesh | Mohalraj | Done when |
|---|---|---|---|---|---|
| 1 | Design note; choose Go or Python with Pranesh | Download and check both datasets | Agree feature columns with Umasuthan | Two VMs that can reach each other | Design note merged |
| 2 | TUN interface, plain forwarding | Load USBVPN2022, split train and test | Feature script | Capture script and label sheet | Ping works through our tunnel |
| 3 | Encrypted handshake over UDP | Random Forest and XGBoost | Test the feature script; start TLS | WireGuard and OpenVPN | **Gate 1:** encrypted tunnel, first scores |
| 4 | Fix the tunnel; help connect TLS | MLP; protocol type | TLS on 443 working in the tunnel | SoftEther | Our scores beside the paper's |
| 5 | Padding | Test on VNAT | VNAT through the feature script; speed-test script | Trial capture of every VPN | Result on another lab's data |
| 6 | Jitter and splitting | Fix what VNAT shows; freeze the detector | Baseline speed of every VPN | SoftEther delay and loss settings | **Gate 2:** detector finished |
| 7 | Support captures of our VPN | Check labels and class balance | Run captures through the feature script | Record everything, 30 minutes each | Our dataset, version 1 |
| 8 | Fix bugs the captures show | Test the detector on all captures | Features for the delay and loss captures | Repeat with delay and loss | **Gate 3:** "Is our VPN caught?" answered |
| 9 | Round 1: padding | Test, retrain, test again | Overhead of round 1 | Record round 1 | Round 1 results |
| 10 | Round 2: jitter and splitting | Test, retrain, test again | Overhead of round 2 | Record round 2 | Round 2 results |
| 11 | Round 3: best mix | Test, retrain, test again | Overhead of round 3; cost plot | Record round 3 | **Gate 4:** detection against cost |
| 12 | Freeze the VPN code | Final detection tables | Final speed tables | Finish the README | Draft report |
| 13 | Demo script | Limitations section | Slides for results | Ethics section; record the demo | Slides and demo |
| 14 | Buffer | Buffer | Buffer | Buffer | Final report, viva practice |

## Who is waiting on whom

| Needs | From | By the end of |
|---|---|---|
| Pranesh: a working tunnel to put TLS under | Srinath | Week 3 |
| Umasuthan: the feature script, for VNAT and our captures | Pranesh | Week 3 |
| Mohalraj: our VPN with every hiding switch | Srinath | Week 6 |
| Umasuthan: labelled captures as features | Mohalraj, then Pranesh | Week 7 |
| Srinath: detection scores, to choose the next round's settings | Umasuthan | Each of weeks 9 to 11 |

## When to stop early

Stop the hiding rounds if detection recall falls below 60% or bandwidth overhead passes 50%.

If we fall behind, drop these in order: dummy packets, the MLP, then the delay and loss captures. Keep our own captures and the retraining step, because the result is not valid without them.
