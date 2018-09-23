Welcome to the unix-and-shell-programming-16CS33 wiki!
NAME
       ping, ping6 - send ICMP ECHO_REQUEST to network hosts

SYNOPSIS
       ping  [-aAbBdDfhLnOqrRUvV]  [-c  count] [-F flowlabel] [-i interval] [-I interface] [-l preload] [-m mark] [-M pmtudisc_option] [-N
       nodeinfo_option] [-w deadline] [-W timeout] [-p pattern] [-Q tos] [-s packetsize] [-S sndbuf] [-t ttl] [-T timestamp  option]  [hop
       ...] destination

DESCRIPTION
       ping uses the ICMP protocol's mandatory ECHO_REQUEST datagram to elicit an ICMP ECHO_RESPONSE from a host or gateway.  ECHO_REQUEST
       datagrams (``pings'') have an IP and ICMP header, followed by a struct timeval and then an arbitrary number of ``pad''  bytes  used
       to fill out the packet.

       ping6 is IPv6 version of ping, and can also send Node Information Queries (RFC4620).  Intermediate hops may not be allowed, because
       IPv6 source routing was deprecated (RFC5095).
