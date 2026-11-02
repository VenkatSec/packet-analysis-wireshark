# TCP Packet Analysis

## Objective
Examine TCP traffic and identify connection-establishment flags in a packet capture.

## Tools
- Wireshark 4.6.9
- TShark 4.6.9
- Npcap 1.87

## Capture Details
- Interface: Wi-Fi
- Capture duration: 30 seconds
- Capture format: PCAPNG
- Capture file: tcp-practice.pcapng (private, not for GitHub)
- Capture file size: 651,832 bytes

## Display Filters
- `tcp`
- `tcp.flags.syn == 1 && tcp.flags.ack == 0`
- `tcp.flags.syn == 1 && tcp.flags.ack == 1`
- `tls`

## Verified Observations

| Observation | Result |
|---|---:|
| Total packets | 1,283 |
| IPv4 packets | 1,072 |
| IPv6 packets | 211 |
| TCP packets | 1,283 |
| TLS packets | 519 |
| TCP SYN packets | 42 |
| TCP SYN-ACK packets | 42 |

## Analysis

- The capture contained TCP traffic over IPv4 and IPv6.
- TLS traffic was identified within the TCP traffic.
- SYN packets were identified using TCP flag filters.
- SYN-ACK packets were identified using TCP flag filters.
- The observed SYN and SYN-ACK counts were equal.
- Individual TCP handshakes have not yet been correlated.

## Limitations

- Equal SYN and SYN-ACK counts do not independently prove successful connection establishment.
- The individual connections and their handshake sequences have not been verified.
- The curl request made after the capture ended cannot be confirmed as part of this capture.
- Raw packet captures are excluded from GitHub.

## Conclusion

This exercise demonstrated how TShark can examine TCP traffic, identify connection-establishment flags, and summarize protocol statistics.

## TCP Stream Correlation

| Observation | Result |
|---|---:|
| Unique streams with SYN packets | 42 |
| Unique streams with SYN-ACK packets | 42 |
| Streams containing both | 42 |
| SYN-only streams | 0 |
| SYN-ACK-only streams | 0 |

### Interpretation

- All 42 identified SYN streams also contained SYN-ACK packets.
- No SYN-only or SYN-ACK-only streams were identified by this comparison.
- The final ACK stage has not yet been independently verified for every stream.
- These results support SYN/SYN-ACK correlation but do not establish that every connection completed successfully.
