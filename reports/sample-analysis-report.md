# Packet Analysis with Wireshark — Project Report

## Objective
Practice defensive packet analysis using Wireshark and TShark.

## Tools
- Wireshark 4.6.9
- TShark 4.6.9
- Npcap 1.87
- curl 8.21.0
- Windows PowerShell

## Completed Areas
- DNS packet analysis
- TCP connection flag analysis
- TCP stream correlation
- HTTP request identification
- HTTPS and TLS metadata analysis

## Key Results

### DNS
20 packets, including 10 queries and 10 responses.

### TCP
1,283 packets, including 42 SYN and 42 SYN-ACK packets. All 42 identified SYN streams also contained SYN-ACK packets. Final ACK completion was not verified.

### HTTP and HTTPS
16,156 frames, including 1 HTTP request frame and 5,279 TLS frames. The curl exit codes were inconclusive, and unrelated background traffic may be present.

## Limitations
Packet counts do not independently establish successful application communication. Individual DNS query-response correlation and every TCP final ACK were not verified. No TLS decryption was attempted.

## Privacy
Raw PCAP and PCAPNG files are excluded from version control. Only sanitized documentation and aggregate observations are intended for publication.
