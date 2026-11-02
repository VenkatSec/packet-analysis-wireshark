# Consolidated Traffic Observations

## DNS
- Total packets: 20
- DNS queries: 10
- DNS responses: 10
- IPv4 packets: 10
- IPv6 packets: 10
- Query-response correlation was not verified.

## TCP
- Total packets: 1,283
- IPv4 packets: 1,072
- IPv6 packets: 211
- TCP packets: 1,283
- TLS packets: 519
- SYN packets: 42
- SYN-ACK packets: 42
- Unique SYN streams: 42
- Unique SYN-ACK streams: 42
- Streams containing both: 42
- Final ACK completion was not independently verified.

## HTTP and HTTPS
- Total frames: 16,156
- HTTP request frames: 1
- TLS frames: 5,279
- TLS handshake frames: 1,901
- TCP port 80 frames: 16
- TCP port 443 frames: 16,140
- curl exit codes were inconclusive (-1).
- Captured background traffic may be present.

## Learning Outcomes
1. DNS translates domain names into network addresses.
2. TCP provides connection-oriented communication.
3. SYN and SYN-ACK packets are part of TCP connection establishment.
4. HTTP does not encrypt application data by itself.
5. HTTPS uses TLS to protect application data in transit.
6. Packet counts must be interpreted carefully.

## Privacy and Limitations
- Only authorized traffic should be analyzed.
- Raw PCAP and PCAPNG files remain private.
- No credentials, cookies, tokens, or private packet contents are published.
- No unauthorized interception or TLS decryption was performed.
