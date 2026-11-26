## EUI - 64

EUI stands for Extended Unique Identifier and it is a method of converting a MAC address (48 bits) into a 64 bits interface identifier. The interface identifier can then become the a **host portion** of a /64 IPv6 address.

- The process of conversion:
	1. Divide the MAC address in half.
	2. Insert **FFFE** in the middle.
	3. Invert the 7th bit.(If it is 1 make it 0 or vice versa).
	
- **MAC addresses** can be divided into two types:
	1. **UAA (Universally Administered Adresses)**
		- Uniquely assigned to the device by the manufacturer.
	2. **LAA (Locally Administered Addresses)** 
		- Manually assigned by an admin via `mac-address` command or a protocol. Doesn't have to be globally unique.
	- You can identify a UAA or LAA by looking at the 7th bit of the mac address.7th bit is called the U/L (Universal/Local) bit.
	- In the context of IPv6 addresses/EUI-64,  the meaning of the U/L bit is reversed:
		1. U/L bit set to 0 = The MAC address the EUI-64 interface ID was made from was an **LAA**
		2. U/L bit set to 1 = The MAC address the EUI-64 interface ID was made from was an **UAA**
![[EUI-64.png]]

## IPv6 address types
1.  **Global Unicast Adderesses** 
	- IPv6 addresses are public addresses which can be used over the internet.
	- They must be registered before being used.
	- Originally defined as the 2000 : : / 3 block.
	![[global_unicast.png]]
2.   **Unique Local Addresses**
	- IPv6 addresses are private addresses which can't be used over the internet.
	- Don't need need to be registered before being used.
	- Can't be routed over the internet.
	- Uses the address block FC00 : : / 7 block.However the 8th bit must be set to 1, so the address always starts with FD prefix.![[unique_local.png]]
	- The **global ID**, so the addresses don't overlap when the two companies merge.
3. **Link Local Addresses**
	- These addresses are automatically generated on IPv6 enabled interfaces.
	- Uses the address block FE80 : : / 10. However the 54 bits after FE80 : : / 10 should be all 0, so the address will always start with FE80 : : 
	- The interface ID (host proportion) is generated using the EUI-64 rules.
	- These addresses are only used for communication within a single link (subnet). Routers won't route a packet with link-local destination IPv6 address.
	- Common use of link local addresses:
		- routing protocol peerings (OSPFv3 uses link local addresses for neighbor adjacencies ).
		- next-hop addresses for static routes.
		- **NDP (Neigbor Discovery Protocol)** (IPv6 replacement for ARP) uses link local addresses to function.
4. **Multicast Addresses**
	- Uses the address block FF00 : : / 8 for multicast. 
	- **IPv6 DOESN'T HAVE A BROADCAST ADDRESS**.
	- IPv6 defines multiple multicast 'scopes' to define how fat the package should be forwarded.
	- The addresses in the table below all use the **link-local** scope (FF02), which stays in the local subnet.
	- IPv6 multicast scopes:
		1. **Interface local (FF01):** The packet doesn't leave the local device.Can be used to send a traffic to a service within the local device.
		2. **Link local (FF02):** The packet remains in the local subnet and routers won't forward the packages between subnets.
		3. **Site local (FF05):**  The packet can be forwarded by routers. Should be limited into a single physical location (not Forwarded over a WAN).
		4. **Organization local (FF08):** Wider in scope than site local.
		5. **Global (FF0E):** No boundaries.Possible to be routed over the internet.

| Purpose                                    | IPv6 Address | IPv4 Address |
| :----------------------------------------- | :----------: | :----------: |
| All nodes/hosts (functions like broadcast) |  `FF02::1`   | `224.0.0.1`  |
| All routers                                |  `FF02::2`   | `224.0.0.2`  |
| All OSPF routers                           |  `FF02::5`   | `224.0.0.5`  |
| All OSPF DRs/BDRs                          |  `FF02::6`   | `224.0.0.6`  |
| All RIP routers                            |  `FF02::9`   | `224.0.0.9`  |
| All EIGRP routers                          |  `FF02::A`   | `224.0.0.10` |
 5.  **Anycast Addresses**
	 - Anycast is one to one-of-many.
	 - Multiple routers are configures with the same IPv6 address.
	 - They use a routing protocol to advertise the address.
	 - When host sends packet to that destination address, routers will forward to the nearest router configured with that IP address.
	 - There is no specific address range for anycast addresses. Use regular unicast address (global unicast , unique local unicast) and specify it as anycast address.
	 - `ipv6 address 20001:db8:1:1::99/128 anycast`.
6. **Other Addresses**
	- The unspecified address
		- **: :** = it can be used when a device doesn't know its IPv6 address yet.
		- The IPv6 default routes are configured to : : / 0
	- Loopback addresses
		- : : 1 = Used to test the protocol stack on the device.
		- Massages are sent to this address are processed within a local device.
## IPv6 Configuration

- `ipv6 unicast-routing`  to enable the IPv6 on a network device.
- `ipv6 address [ipv6-address/64]` to assign the IPv6 address to the interface.
- `ipv6 address [2001:db8::/64] eui-64` to assign an IPv6 address which auto-generates its host proportion by using EUI.
- `ipv6 enable` enables the IPv6 on the interface.
- `show ipv6 interface [interface_name]` to see the details about the interface.
- `ipv6 address [ip]/128 anycast` to specify anycast addresses.
- `ipv6 neighbor table` to see the neighbor table generated by  [[NDP (Neighbor Discovery Protocol)]].
- `ipv6 route [destination]/[prefix-length] [next-hop] [ad]` to configure the IPv6 static route.

Take a look at the [[IPv6 Header]]  to fully understand how the IPv6 works.