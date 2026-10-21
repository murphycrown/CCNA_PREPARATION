![[IPv4 Header.png]]

- **Version** 
	- Indicates the version of the Internet Protocol (IPv4 or IPv6)
	- **Length**: 4 bits

- **IHL (Internet Header Length)**
	- It store the length of the IPv4 header.Because the last field is variable in length (**Options**), it is necessary to determine the total length of the header.
	- It identifies the length of the header by 4 byte increment.
	- Minimum value in this field is 5 (5x4 = 20 bytes) - minimum length of the IPv4 header.(no Options field).
	- Maximum value in this field is 15 (15x4=60 bytes) - minimum length of the IPv4 header(40 bytes Options field).
	- **Length**: 4 bit

- **DSCP (Differentiated Services Code Point)**
	- Used for QoS (Quality of Service)
	- **Length**: 6 bits

- **ECN (Explicit Congestion Notification)**
	- It povides end-to-end notification of network congestion without dropping the packet.
	- It is an optional feature and requires both endpoints, as well as the underlying network infrastructure, to support it.
	- **Length**: 2 bits

- **Total Length**
	- Indicates the total length of a packet( L3 header + L4 segment )
	- Measured in bytes.
	- Minimum value in this field is 20 ( 20 bytes ) ,because the minimum length if an IPv4 header is 20 bytes if there is no data is encapsulated.
	- Maximum value is 65535 (maximum 16-bit value)
	- **Length**: 16 bits

- **Identification**
	- If the packet is fragmented due to being too large, this field is used to identify which packet the fragment belongs to.
	- All fragments of the same packet will have their own IPv4 header with the same value in this field.
	- Packets are fragmented if they are larger than **MTU (Maximum Transmission Unit)** 
	- **MTU** is usually 1500 bytes, but it can be configured.
	- **Length:** 8 bit

- **Flags**
	- Used to control and identify fragments.
	- **Bit 0** is reserved and always set to 0
	- **Bit 1** is **Dont't Fragment (DF bit)**, used to indicate a packet that shouldn't be fragmented.
	- **Bit 2** is **More Fragments (MF bit)**.It is set to 1 if there are more fragments in the packet and set to 0 if it is the last fragment.
	- **Length:** 3 bits

- **Fragment Offset**
	- Used to indicate the position of the fragment within the the original, unfragmented IP packet.
	- This allows packets to reassemble accurately even if they arrive out of order.
	- **Length:** 13 bits
	
- **TTL (Time To Live)**
	- Routers drop a packet with a TTL of 0.
	- It is used to prevent infinite loops.
	- Its building purpose is to determine the packet's  maximum lifetime in seconds, but in practice, it shows the ''hop account".Whenever the packet arrives at a router, the router decreases the TTL field by 1.
	- Recommended TTL is 64.
	- **Length:** 8 bits

- **Protocol**
	- Indicates the protocol used by the encapsulated L4 PDU (segment)
	- Value of 6 means TCP
	- Value of 17 means UDP.
	- Value of 1 means ICMP.
	- Value of 89 means OSPF.
	- **Length:** 8 bits

- **Header Checksum**
	- When a router receives a packet, it calculates its checksum and compares it to that field.If they don't match, router drops the packet.
	- **Length:** 16 bits

- **Source IP Address**
	- **Length:** 32 bits

- **Destination IP Address**
	- **Length:** 32 bits

- **Options**
	- Rarely used.
	- If the **IHL** field is greater than 5, it means the Options field is present.
	- **Length:** 0-320 bits