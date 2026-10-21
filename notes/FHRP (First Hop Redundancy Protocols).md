A **First Hop Redundancy protocol (FHRP)** is a computer networking protocol that is designed to protect the default gateway used on subnetwork by allowing two or more routers to provide backup for that address.In the event of failure of an active routers, the backup router will take over the address, usually within a few seconds.

- You configure the PC on the network to use the VIP( Virtual IP) addresses as their default gateway, instead of the actual ip address of the router.
- To negotiate the roles, they send multicast Hello messages  to each other.In the end,one router becomes **Active** and the other becomes **Standby**.**Standby** router only takes the over when the **Active** router fails.
- If we send an ARP request to learn the mac address of FHRP configured router, it will reply back by including the **Virtual Mac address** in the response.
- If the **Active** router fails , **Standby** router becomes the **Active** router and it will send Gratuitous ARP to all interface to update their CAM table.
- However, if the former **Active** router becomes online , it won't be the **Active** router again because like OSPF DR/BDR election, FHRP router states are non-preemptive.You can actually disable this behavior from CLI.
## FHRP types
### HSRP (Hot Standby Router Protocol) 

- **HSRP** is a cisco proprietary protocol.
- An **Active** and **Standby** routers are elected.
- There are two versions of **HSRP**: version 1 and version 2.
- Version 2 adds IPv6 support and increases the number of groups that can be configured.
- Multicast IPv4 addresses are 2224.0.0.2 for version 1 and 224.0.0.102 for version 2.
- Virtual Mac Addresses:
	1. v1=0000.0c07.ac**XX** (**XX**= HSRP group number).
	2. v2=0000.0c9f.f**XXX** (**XXX**= HSRP group number).
- In a situation with multiple subnets/VLANs, you can configure a different active router in each subnet/VLAN to load balance.
#### Active router determination order:

1.  Highest Priority
2. Highest IP address
### VRRP (Virtual Router Redundancy Protocol)
- It is a open standard
- A **Master** and **Bakcup** routers are elected.
- Multicast IPv4 address: 224.0.0.18
- Virtual MAC Address: 0000.5e00.01**XX**  (XX= VRRP group )

### GLBP (Gateway Load Balancing Protocol)

- GLBP is also Cisco proprietary protocol (like HSRP)
- It can load balances among multiple routers within a single subnet.
- An **AVG (Active Virtual Gateway )** is elected.
- Up to four **AVFs (Active Virtual Forwarders)** are assigned by the **AVG** (AVG itself can be an AVF too).
- Each **AVF** acts as a default gateway for a proportion of the hosts in the subnet.
- Multicast IPv4 address is 224.0.0.102
- Virtual MAC address: 0007.b400.**XXYY** (**XX** =GLBP group number, **YY**= AVF number)
## Comparison between FHRPs
| **FHRP** | **Terminology** | **Multicast IP**                               | **Virtual MAC**                                        | **Cisco proprietary?** |
| -------- | --------------- | ---------------------------------------------- | ------------------------------------------------------ | ---------------------- |
| **HSRP** | Active/Standby  | v1: 224.0.0.2<br><br>  <br><br>v2: 224.0.0.102 | v1: 0000.0c07.acXX<br><br>  <br><br>v2: 0000.0c9f.fXXX | Yes                    |
| **VRRP** | Master/Backup   | 224.0.0.18                                     | 0000.5e00.01XX                                         | No                     |
| **GLBP** | AVG / AVF       | 224.0.0.102                                    | 0007.b400.XXYY                                         | Yes                    |
## HSRP Configuration

HSRP is configured directly from the interface config mode (Make sure to configure in the correct interface).
- Use `standby version 2` to change from HSRP version 1(default) to version 2 that allows you to configure group numbers within an extended range (0-4095).
- Use `standby [group-number]` to configure the HSRP group number.The group number must match between the two routers, so choose it wisely.It is considered best practice to set the group number identical to the VLAN ID.
- Use `standby [group-number] ip [ip-address]` command to set the Virtual IP Address.
- Use `standby [group-number] priority [priority-number]` to set the HSRP priority to the interface which determines which routers should be an active router.
- Use `standby preempt` command to enable preemption on the router.**Preempt** causes the router to take the role of the **Active** router, even if another router already has the role.It only happens if the certain [[#Active router determination order | criteria]] are satisfied.
- Use `show standby` command to see the detailed information about the HSRP enabled interfaces.