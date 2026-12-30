# Packet Analysis with Wireshark

A defensive cybersecurity portfolio project demonstrating packet analysis with Wireshark and TShark.

## Project overview

This project explores network traffic at the packet level, with practical analysis of DNS, TCP, HTTP, and HTTPS.

## Tools used

- Wireshark
- TShark
- Npcap
- curl
- Windows PowerShell

Tool versions and environment-specific details are intentionally omitted from this overview.

## Analysis areas

- DNS queries and responses
- TCP connection establishment
- SYN and SYN-ACK analysis
- HTTP request observations
- HTTPS and TLS metadata
- Packet counts and protocol summaries

## Key observations

The exercises include DNS query/response analysis, TCP handshake observations, and HTTP/HTTPS traffic inspection. Detailed measurements and methodology are documented in the individual analysis reports rather than summarized here.

## Repository structure

- analysis/ — DNS, TCP, HTTP/HTTPS, and consolidated observations
- captures/ — instructions only; raw captures are not published
- reports/ — sanitized project report
- screenshots/ — instructions only; no unreviewed screenshots are published

## Privacy and ethical use

This project is for authorized, defensive learning. Only traffic that you own or have explicit permission to analyze should be captured.

Raw PCAP and PCAPNG files are private and excluded from Git version control. Do not publish packet captures, credentials, cookies, tokens, personal data, or other sensitive traffic. Review screenshots and reports for hostnames, addresses, usernames, and other environment-specific metadata before publishing. Follow applicable privacy, data-protection, and cybersecurity laws.

## Limitations

Packet counts and handshake observations do not independently prove successful application communication. Refer to the individual analysis reports for specific limitations.
