Welcome to the unix-and-shell-programming-16CS33 wiki!
# Command:ping6

OPTIONS:

# 1)-f option:


 -f     Flood ping. 

 Description:For  every  ECHO_REQUEST  sent  a  period  ``.''  is
 printed,  while  for  ever  ECHO_REPLY  received  a backspace is
 printed.  This provides a rapid display of how many packets  are
 being  dropped.   If  interval is not given, it sets interval to
 zero and outputs packets as fast as they come back or  one  hun‐
 dred  times  per second, whichever is more.  Only the super-user
 may use this option with zero interval.

 Output:
![screenshot 8 2](https://user-images.githubusercontent.com/43512748/46100088-39227b00-c1e6-11e8-8497-96b837577fa6.png)



# 2)-F option:

 -F flow label

 Description: ping6 only.  Allocate and set 20 bit flow label (in hex) on echo
 request packets.  If value is zero, kernel allocates random flow
 label.

 Output:
![screenshot 8 3](https://user-images.githubusercontent.com/43512748/46100150-5bb49400-c1e6-11e8-970d-da35d7c06123.png)



# 3)-h option:
 -h     Show help.

  Description: -i interval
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

  Output:
![screenshot 8 4](https://user-images.githubusercontent.com/43512748/46100249-8acb0580-c1e6-11e8-912c-761579e50211.png)


# 4)-i option:

 -i interval

  Description: Wait interval seconds between sending each packet. The default is to wait for one second between each 
  packet normally, or not to wait in flood mode. Only super-user may set interval to values less 0.2 seconds. 

  Output:
![screenshot 8 5](https://user-images.githubusercontent.com/43512748/46100338-c1088500-c1e6-11e8-81b8-ecc78e2464b0.png)


# 5)-I option:

  -I interface address

  Description: Set source address to specified interface address. Argument may be numeric IP address or name of device. 
  When pinging IPv6 link-local address this option is required. 

  Output:
![screenshot 8 6](https://user-images.githubusercontent.com/43512748/46100392-e85f5200-c1e6-11e8-8275-085294346c51.png)



