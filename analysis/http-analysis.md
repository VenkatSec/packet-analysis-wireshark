# HTTP and HTTPS Packet Analysis

## Objective
Examine HTTP and HTTPS traffic using Wireshark and TShark.

## Tools
- Wireshark 4.6.9
- TShark 4.6.9
- Npcap 1.87
- curl 8.21.0

## Observed Results

| Observation | Result |
|---|---:|
| Total captured frames | 16,156 |
| HTTP request frames | 1 |
| TLS frames | 5,279 |
| TLS handshake frames | 1,901 |
| TCP port 80 frames | 16 |
| TCP port 443 frames | 16,140 |

## Analysis

- HTTP request traffic was identified.
- TLS traffic was identified within TCP port 443 traffic.
- HTTP and HTTPS use different approaches to protecting application data.
- HTTPS uses TLS to encrypt application data in transit.
- Packet metadata can remain observable even when application data is encrypted.

## Display Filters

- `http`
- `http.request`
- `tcp.port == 80`
- `tls`
- `tls.handshake`
- `tcp.port == 443`

## Limitations

- The curl exit codes were inconclusive (-1).
- The capture includes substantial port 443 traffic that may include unrelated background activity.
- The HTTP request frame cannot be conclusively attributed to the test request.
- Packet counts do not prove successful application communication.
- No TLS decryption was attempted.

## Privacy

The raw PCAPNG capture remains private and excluded from Git version control. Only aggregate observations are documented.
