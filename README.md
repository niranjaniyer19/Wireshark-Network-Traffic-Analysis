# Wireshark Network Traffic Analysis

## Project Overview

A beginner-level project using Wireshark to capture and inspect network
traffic generated during normal activity. The exercises focused on ICMP,
DNS, TCP, and TLS.

## Objectives

-   Capture ICMP echo requests and replies.
-   Observe DNS queries and responses for `google.com`.
-   Identify source and destination IP addresses during packet
    inspection.
-   Observe TCP traffic and TLS handshake messages.
-   Practise Wireshark display filters.

## Tools

-   Wireshark
-   Windows Command Prompt
-   `ping` and `nslookup`
-   Web browser

## Practical Tasks

### 1. ICMP Traffic

Generated traffic with:

``` cmd
ping 1.1.1.1
```

Used the filters:

``` wireshark
icmp
```

``` wireshark
icmp.type == 8 || icmp.type == 0
```

Inspected Echo (ping) request and Echo (ping) reply packets and compared
their IPv4 source and destination addresses.

### 2. DNS Traffic

Generated a DNS lookup with:

``` cmd
nslookup google.com
```

Used:

``` wireshark
dns
```

Inspected the DNS query and response, including the query name and
record type. The observed A-record response included `142.250.143.102`.
DNS answers can vary by resolver, location, and time.

### 3. TCP and HTTPS/TLS Traffic

Visited `https://example.com` while capturing traffic.

Used:

``` wireshark
tcp
```

and:

``` wireshark
tls
```

Observed TCP packets and TLS handshake messages, including Client Hello
and Server Hello.

## Screenshots

Place the five reviewed, sanitised screenshots in `Screenshots/`: -
`ICMP_packets_sanitised.png` - `DNS_packets_sanitised.png` -
`DNS_details_sanitised.png` - `TLS_TCP_sanitised.png` -
`TLS_details_sanitised.png`

## Key Learning

-   How ICMP echo requests and replies appear in a packet capture.
-   How DNS queries and responses are represented in Wireshark.
-   How to inspect source and destination addresses.
-   How to use display filters to focus on particular protocols.
-   How TLS Client Hello and Server Hello messages appear during
    connection setup.

## Scope and Limitations

This is a beginner packet-capture and protocol-observation exercise. It
does not claim to perform malware analysis, intrusion detection,
vulnerability assessment, or advanced threat hunting.

Only traffic generated on my own device and normal browsing activity was
examined.

## Repository Structure

``` text
wireshark-network-traffic-analysis/
├── README.md
├── Filters_Used.md
├── Key_Findings.md
└── Screenshots/
    ├── ICMP_packets_sanitised.png
    ├── DNS_packets_sanitised.png
    ├── DNS_details_sanitised.png
    ├── TLS_TCP_sanitised.png
    └── TLS_details_sanitised.png
```

## Author

Niranjan Iyer
