IPv6 header has a fixed length of 40 bytes.

![[ipv6_header.png]]

1. **Version**
	- Indicates the version of ip that is used
	- **Length:** 4 bits
2. **Traffic class**
	- Used of QoS (Quality of Service) to indicate the high-priority traffic.
	- **Length:** 8 bits
3. **Flow Label**
	- Used to identify specific traffic flows (communication between specific  source and destination)
	- **Length:** 20 bits
4. **Payload Length**
	- Indicates the length of the payload L4PDU segment in bytes
	- **Length:** 16 bits
5. **Next Header**
	- Indicates the type of the next-header.Whether it is TCP or UDP.
	- **Length:** 8 bits
6. **Hop Limit**
	- The value on this field is decremented by 1 by each router that forwards it.Just like in the **TTL** field form IPv4 header.
	- **Length:** 8 bits
7. **Source Address**
	- **Length:** 128 bit
8. **Destination Address**
	- **Length:** 128 bit