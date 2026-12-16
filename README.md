# Wireshark Network Traffic Analysis

## Project Overview
Conducted hands-on network traffic analysis using Wireshark within a Kali Linux virtual environment. This project focuses on packet capture, protocol analysis, network communication, and the differences between encrypted and unencrypted traffic.

## Tools and Technologies
- Wireshark
- Kali Linux
- Oracle VirtualBox
- Linux Terminal
- TCP/IP
- ICMP
- DNS
- HTTP
- HTTPS/TLS

## Lab Environment
- Operating System: Kali Linux
- Virtualization Platform: Oracle VirtualBox
- Network Interface: eth0

## 1. ICMP Traffic Analysis
Captured and analyzed four ICMP Echo Requests and four Echo Replies to verify network connectivity.

Display filter:
`icmp && ip.addr == 1.1.1.1`

![ICMP Analysis](01-ICMP-Traffic-Analysis.png)

[View Packet Capture](ICMP-Capture.pcapng)

## 2. DNS Traffic Analysis
Generated DNS requests and analyzed query and response packets to examine domain name resolution.

Display filter:
`dns && ip.addr == 1.1.1.1 && dns.qry.name == "example.com"`

![DNS Analysis](02-DNS-Traffic-Analysis.png)

[View Packet Capture](DNS-Capture.pcapng)

## 3. TCP Three-Way Handshake
Captured and identified the three stages of TCP connection establishment:
- SYN
- SYN-ACK
- ACK

Display filter:
`frame.number == 5 || frame.number == 6 || frame.number == 7`

![TCP Handshake](03-TCP-Handshake-Analysis.png)

[View Packet Capture](TCP-Handshake-Capture.pcapng)

## 4. HTTP Traffic Analysis
Captured and analyzed HTTP requests and responses to demonstrate the visibility of unencrypted network communications.

Display filter:
`http`

![HTTP Analysis](04-HTTP-Traffic-Analysis.png)

[View Packet Capture](HTTP-Capture.pcapng)

## 5. HTTPS Traffic Analysis
Examined encrypted network communications and identified TLS Client Hello, Server Hello, and Application Data packets.

Display filter:
`tls`

![HTTPS Analysis](05-HTTPS-Traffic-Analysis.png)

[View Packet Capture](HTTPS-Capture.pcapng)

## Key Findings
- ICMP can be used to verify network connectivity.
- DNS translates domain names into IP addresses.
- TCP uses a three-way handshake to establish connections.
- Unencrypted HTTP traffic exposes request and response information.
- TLS protects application data through encryption.
- Wireshark display filters help isolate relevant network traffic.

## Skills Demonstrated
- Network traffic analysis
- Packet capture and inspection
- Network troubleshooting
- TCP/IP protocol analysis
- DNS analysis
- TCP connection analysis
- Encrypted traffic analysis
- Linux command-line operations
- Virtual machine management
- Technical documentation

## Conclusion
This project demonstrates practical experience with network monitoring, packet analysis, and fundamental cybersecurity concepts using Wireshark in a virtual lab environment.
