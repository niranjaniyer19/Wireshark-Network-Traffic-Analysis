# Key Findings

## ICMP

-   Captured Echo (ping) request and Echo (ping) reply packets after
    running `ping 1.1.1.1`.
-   Observed that source and destination addresses reverse direction
    between the request and reply.

## DNS

-   Captured a DNS lookup for `google.com` using `nslookup`.
-   Inspected the DNS query and its response.
-   Observed an A-record response containing `142.250.143.102`. DNS
    responses may differ across resolvers and over time.

## TCP and TLS

-   Captured TCP traffic while visiting `https://example.com`.
-   Used the `tcp` and `tls` display filters.
-   Observed TLS Client Hello and Server Hello handshake messages.

## What I Practised

-   Starting and stopping packet captures.
-   Applying Wireshark display filters.
-   Selecting packets and expanding protocol details.
-   Identifying packet direction using source and destination addresses.
-   Saving packet captures for later analysis.

## Limitations

This project demonstrates introductory packet capture and protocol
inspection only. It does not claim to detect attacks, identify malware,
or perform advanced security analysis.
