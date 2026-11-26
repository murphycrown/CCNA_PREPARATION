## Solicited-Node Multicast Address
- IPv6 Solicited-Node multicast address is calculated from a unicast address.
![[solicited-node_multicast_address.png]]

- **NDP** is a protocol that is used with IPv6. It has various functions and one of them is to replace **ARP**.
- **NDP** uses ICMPv6 and solicited node multicast addresses to learn the **MAC Address** of other hosts.
- Two ICMPv6 message types is used by NDP:
	1. Neighbor Solicitation (NS) = ICMPv6 Type 135
	2. Neighbor Advertisement (NA) = ICMPv6 Type 136
- Another function of NDP allows hosts to automatically discover routers on the local network.
- Two message types are used for this process:
	1. Router Solicitation (RA) = ICMPv6 Type 133
		- Sent to Multicast Address FF02 : : 2 (all routers)
		- Ask all routers on the local link to identify themselves
		- Sent when an interface is enabled or the host is connected to the network.
	2. Router Advertisement (RA) = ICMPv6 Type 134
		- Sent to Multicast Address FF02 : : 1 (all hosts)
		- The router announces its presence, as well as other information about the link.
		- These messages are sent periodically even if the router hasn't received an RS.
## SLAAC (Stateless Address Auto-Configuration)
- The host uses RS/RA messages to learn the IPv6 prefix of the local link and the automatically generates the IPv6 address.
- You need to manually configure the prefix while using EUI-64 command, `ipv6 address prefix/prefix-length eui-64`.
- Using the `ipv6 address autoconfig` command, you can automatically generate the IPv6 address using SLAAC. The device will use NDP to learn the prefix used for the local link.After that the deivce will use eui-64 to generate the host proportion of the IPv6 address.It is possible that the host proportion is randomly generated depending on the vendor.
## DAD (Duplicate Address Detection)
- It allows hosts to check it other devices on the local link are using the same IPv6 address.
- Every time IPv6-enabled interface initializes or an IPv6 address is configured on an interface, it performs DAD.
- It uses two messages NA and NS.
- The host will send an NS to its own IPv6 address. If it doesn't get a reply. it knows the address is unique.

