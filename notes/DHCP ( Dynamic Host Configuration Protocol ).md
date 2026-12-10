- DHCP servers lease IP addresses to clients. These leases are usually no permanent, and the client must give up the address at the end of the lease. However, it is possible to configure DHCP servers to lease IP addresses permanently, though it is not the best practice.
- DHCP servers use UDP 67 and DHCP clients use UDP 68.
## DHCP D-O-R-A
- These are the message types DHCP uses while assigning IP address to clients.

| Step         |    Direction    | Transmission         |
| :----------- | :-------------: | :------------------- |
| **D**iscover | Client → Server | Broadcast            |
| **O**ffer    | Server → Client | Broadcast or Unicast |
| **R**equest  | Client → Server | Broadcast            |
| **A**ck      | Server → Client | Broadcast or Unicast |
| Release      | Client → Server | Unicast              |
It is best practice to use one centralized DHCP server. However, some network engineers might choose to configure each router to act as a DHCP server for its connected LAN.
- If the server is centralized, it won't receive DHCP client's broadcast messages, because routers don't forward broadcast messages.
- To fix this, you can configure a router to act as a **DHCP Relay Agent**. In this situation router will forward the client's broadcast DHCP messages to the remote DHCP server as unicast messages.
## Configuring a router to act as a DHCP server
- `ip dhcp excluded-address {starting-ip-address} {final-ip-address}` specifies the range of IP addresses that won't be given to the DHCP clients.
- `ip dhcp pool {POOL-NAME}` creates a DHCP pool.
	- After this command you enter the DHCP pool config mode.
	- `network {starting-ip-address} {network-mask | prefix-length}` specifies the ip address range that will be given to the DHCP clients.
	- `dns-server {ip-address}`configures the DNS server
	- `domain name {domain-name}` configures the domain name of the network.
	- `default-router {ip-address}` assign the default gateway.
	- `lease {days} {hours} {minutes}` specifies the lease time for the IP addresses that are given.
	- `lease infinite` to make the IP addresses permanent.
- `show ip dhcp binding` displays all the DHCP clients that are currently assigned with IP addresses.
## Configuring a router as a DHCP Relay Agent
- `interface {interface-name}` enters the interface config mode.
- `ip helper-address {ip-address-of-dhcp-server}` configures the IP address of the DHCP Server as the helper address.
## Configuring a router as a DHCP client
- `interface {interface-name}` enters the interface config mode.
- `ip address dhcp` tells router to learn its IP address using DHCP.