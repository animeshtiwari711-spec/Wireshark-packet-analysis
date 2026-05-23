# Wireshark Packet Analysis

## Project Overview

This project demonstrates network packet capture and traffic analysis using Wireshark. The objective was to capture live network traffic, identify communication protocols, analyze packet structures, inspect TCP flags, and detect suspicious or unusual network behavior.

The project provides hands-on experience in packet analysis techniques commonly used in cybersecurity monitoring, network troubleshooting, and incident investigation.

---

## Objectives

- Capture network packets
- Analyze HTTP traffic
- Analyze DNS traffic
- Understand TCP three-way handshake
- Examine packet structure
- Inspect TCP flags
- Identify suspicious or malformed packets
- Document findings and observations

---

## Tools Used

- Wireshark
- Windows Command Prompt
- Browser (Chrome/Firefox)
- Internet Connection

---

## Environment Setup

System Environment:

```
Windows System
       ↓
Wireshark Packet Capture
       ↓
Traffic Generation
(HTTP / DNS / TCP)
```

---

## Protocols Analyzed

### HTTP (Hypertext Transfer Protocol)

Purpose:

- Analyze web communication
- Inspect HTTP requests and responses

Wireshark Filter:

```text
http
```

Example:

```http
GET / HTTP/1.1
Host: example.com
```

---

### DNS (Domain Name System)

Purpose:

- Observe domain resolution process

Traffic Generated:

```cmd
nslookup google.com
```

Wireshark Filter:

```text
dns
```

Observation:

```
Standard Query

Standard Query Response
```

---

### TCP (Transmission Control Protocol)

Purpose:

- Analyze connection establishment

Wireshark Filter:

```text
tcp
```

TCP Three-Way Handshake:

```
Client → Server : SYN

Server → Client : SYN ACK

Client → Server : ACK
```

---

## Packet Structure Analysis

Packet layers inspected:

```
Frame

Ethernet II

Internet Protocol (IP)

Transmission Control Protocol (TCP)

Application Layer Protocol
```

Packet details analyzed:

- Source IP Address
- Destination IP Address
- Source Port
- Destination Port
- Sequence Number
- Acknowledgment Number
- TCP Flags
- Payload Information

---

## TCP Flags Observed

| Flag | Description |
|-------|-------------|
| SYN | Start connection |
| ACK | Acknowledge received data |
| FIN | Close connection |
| RST | Reset connection |
| PSH | Push data immediately |
| URG | Urgent packet |

---

## Suspicious Traffic Analysis

Filters used:

TCP Retransmissions:

```text
tcp.analysis.retransmission
```

Connection Reset Packets:

```text
tcp.flags.reset == 1
```

Malformed Packet Detection:

```text
_malformed
```

Checksum Errors:

```text
tcp.checksum_bad == 1
```

---

## Findings

### Protocols Identified

- HTTP
- DNS
- TCP

### Observations

- DNS queries and responses captured
- HTTP communication observed
- TCP three-way handshake verified
- Packet headers successfully analyzed
- Network traffic patterns examined

### Suspicious Activity Investigation

- Checked retransmissions
- Checked reset packets
- Checked malformed packets
- Reviewed unknown traffic patterns

---

## Project Structure

```

Wireshark-Packet-Analysis/
│
├── packet_capture.pcapng
├── screenshots/
│   ├── dns_analysis.png
│   ├── http_capture.png
│   ├── tcp_handshake.png
│   └── packet_structure.png
│
├── analysis_report.pdf
└── README.md

```

---

## Skills Demonstrated

- Packet Capture
- Network Traffic Analysis
- TCP/IP Fundamentals
- DNS Analysis
- HTTP Inspection
- Protocol Identification
- Traffic Monitoring
- Suspicious Activity Detection
- Cybersecurity Monitoring

---

## Learning Outcomes

This project strengthened understanding of:

- Network communication protocols
- Packet inspection techniques
- TCP connection establishment
- Network troubleshooting methods
- Security traffic monitoring

---

## Future Improvements

- HTTPS traffic analysis
- TLS handshake inspection
- Network anomaly detection
- SIEM integration
- Advanced packet filtering

---

## Ethical Notice

Packet analysis was performed only on authorized systems and networks for educational purposes.

---

## Author

**Animesh Tiwari**

Cybersecurity Enthusiast | Python Learner | AI & Security Explorer
