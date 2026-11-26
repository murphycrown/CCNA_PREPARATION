- The ranges have been designated by IANA (Internet Assigned Numbers Authority)
	-  **Well-known port numbers:**  0 - 1023
	- **Registered port numbers:** 1024 - 49151 
	- **Ephemeral/private/dynamic port numbers:** 49151 - 65535
## TCP (Transmission Control Protocol)
TCP is connection-oriented meaning before actually start sending data, the two hosts communicate to establish a reliable communication. Once the connection is established, the data exchange begins.

### TCP header

![[tcp_header.png]]

- **Window Size** fields allow more data to be sent before an acknowledgement is required.
### TCP Data Transmission

![[tcp_data_transmission.png]]

## UDP (User Datagram Protocol)
UDP is a connectionless protocol, meaning that it sends messages without performing an handshake.It is much faster than TCP, but less reliable.
### UDP Header

![[udp_header.png]]