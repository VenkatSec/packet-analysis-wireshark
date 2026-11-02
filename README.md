# Packet Analysis with Wireshark

A defensive cybersecurity portfolio project demonstrating packet analysis with Wireshark and TShark.

## Project overview

This project explores network traffic at the packet level, with practical analysis of DNS, TCP, HTTP, and HTTPS.

## Tools used

- Wireshark 4.6.9
- TShark 4.6.9
- Npcap 1.87
- curl 8.21.0
- Windows PowerShell

## Analysis areas

- DNS queries and responses
- TCP connection establishment
- SYN and SYN-ACK analysis
- HTTP request observations
- HTTPS and TLS metadata
- Packet counts and protocol summaries

## Key observations

- DNS exercise: 20 packets, including 10 queries and 10 responses.
- TCP exercise: 1,283 packets, including 42 SYN and 42 SYN-ACK packets.
- HTTP/HTTPS exercise: 16,156 captured frames.
- HTTP request frames: 1.
- TLS frames: 5,279.

See the analysis folder for detailed methodology, observations, and limitations.

## Repository structure

- analysis/ — DNS, TCP, HTTP/HTTPS, and consolidated observations
- captures/ — instructions only; raw captures are not published
- reports/ — sanitized project report
- screenshots/ — instructions only; no unreviewed screenshots are published

## Privacy and ethical use

This project is for authorized, defensive learning. Only traffic that you own or have explicit permission to analyze should be captured.

Raw PCAP and PCAPNG files are private and excluded from Git version control. Do not publish packet captures, credentials, cookies, tokens, personal data, or other sensitive traffic. Follow applicable privacy, data-protection, and cybersecurity laws.

## Limitations

Packet counts and handshake observations do not independently prove successful application communication. Refer to the individual analysis reports for specific limitations.
