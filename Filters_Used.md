# Wireshark Display Filters Used

  ------------------------------------------------------------------------
  Filter                               Purpose
  ------------------------------------ -----------------------------------
  `icmp`                               Displays ICMP packets.

  `icmp.type == 8 || icmp.type == 0`   Displays ICMP Echo requests (type
                                       8) and Echo replies (type 0).

  `dns`                                Displays DNS packets.

  `tcp`                                Displays TCP packets.

  `tls`                                Displays TLS packets.
  ------------------------------------------------------------------------

## Notes

-   These are Wireshark **display filters**. They control which captured
    packets are shown; they do not limit what the capture interface
    records.
-   The ICMP type filter isolates ping request and reply packets.
-   The DNS filter was used to inspect a lookup for `google.com`.
-   The TCP and TLS filters were used to inspect traffic generated while
    visiting `https://example.com`.
