# Task 5 - Network Traffic Analysis Using Wireshark

## Objective
Capture live network traffic and identify different network protocols using Wireshark.

## Tools Used
- Wireshark
- Windows
- Web browser
- Command Prompt

## Procedure
1. Started packet capture on the active Wi-Fi interface.
2. Generated network traffic and stopped the capture.
3. Saved the captured packets in `.pcap` format.
4. Applied the `dns`, `tcp` and `tls` display filters.
5. Examined the complete capture using Protocol Hierarchy.

## Observations

| Protocol | Packets |
|---|---:|
| DNS | 345 |
| TCP | 25,566 |
| TLS over TCP | 7,153 |
| UDP (IPv4) | 323 |
| HTTP | 16 |
| QUIC | 270 |

- Total captured packets: 25,917
- Dropped packets: 0

Protocol counts overlap because protocols operate at different network layers.

## Repository Contents
- `captures/` - Network packet capture.
- `screenshots/` - Protocol analysis screenshots.
- `report/` - Network traffic analysis report.

## Conclusion
Successfully captured and analyzed network traffic using Wireshark. This task helped me understand network protocols, packet filtering and basic network troubleshooting.
