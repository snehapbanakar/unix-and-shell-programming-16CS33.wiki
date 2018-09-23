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
OPTIONS:
 -f     Flood ping. For  every  ECHO_REQUEST  sent  a  period  ``.''  is
              printed,  while  for  ever  ECHO_REPLY  received  a backspace is
              printed.  This provides a rapid display of how many packets  are
              being  dropped.   If  interval is not given, it sets interval to
              zero and outputs packets as fast as they come back or  one  hun‐
              dred  times  per second, whichever is more.  Only the super-user
              may use this option with zero interval.

       -F flow label
              ping6 only.  Allocate and set 20 bit flow label (in hex) on echo
              request packets.  If value is zero, kernel allocates random flow
              label.

       -h     Show help.

       -i interval
              Wait interval seconds between sending each packet.  The  default
              is  to  wait for one second between each packet normally, or not
              to wait in flood mode. Only super-user may set interval to  val‐
              ues less 0.2 seconds.

       -I interface
              interface is either an address, or an interface name.  If inter‐
              face is an address, it sets source address to  specified  inter‐
              face address.  If interface in an interface name, it sets source
              interface to specified interface.  For ping6, when doing ping to
              a link-local scope address, link specification (by the '%'-nota‐
              tion in destination, or by this option) is required.

