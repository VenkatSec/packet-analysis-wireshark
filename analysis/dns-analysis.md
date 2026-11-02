# DNS Packet Analysis

## Objective
Understand DNS query and response communication through packet analysis.

## Tools
- Wireshark 4.6.9
- TShark 4.6.9
- Npcap 1.87

## Capture Details
- Interface: Wi-Fi
- Capture duration: 20 seconds
- Capture format: PCAPNG
- Total packets: 20
- Capture file: dns-practice.pcapng (private, not for GitHub)

## Display Filters
- `dns`
- `dns.flags.response == 0`
- `dns.flags.response == 1`

## Verified Observations

| Observation | Result |
|---|---:|
| Total packets | 20 |
| DNS queries | 10 |
| DNS responses | 10 |
| IPv4 packets | 10 |
| IPv6 packets | 10 |
| Transport protocol | UDP |

## Analysis

- The capture contained DNS queries and responses.
- DNS traffic was observed over IPv4 and IPv6.
- All identified DNS packets used UDP.
- Query and response counts were equal.
- Individual query-response matching has not yet been verified.

## Conclusion

This exercise demonstrated how Wireshark and TShark can identify DNS traffic, distinguish queries from responses, and display protocol statistics.

## Limitations
- Individual DNS transactions have not yet been correlated.
- The exact test-generated traffic has not been confirmed.
- Raw packet captures are excluded from GitHub.
