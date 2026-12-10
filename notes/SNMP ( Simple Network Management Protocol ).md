SNMP is an industry standard framework and protocol that was originally released in 1988. SNMP can be used to monitor network devices, make configuration changes and etc.

- There are two main types of devices in SNMP:
	1. Managed devices:
		- These are the devices being managed using SNMP.
		- For example, network devices like routers and switches.
	2. Network management station (NMS)
		- These are the devices managing the managed devices.
		- These are the SNMP servers.
- There are three major SNMP versions which have achieved wide-spread use:
	- **SNMPv1**
		- The original version of SNMP.
	- **SNMPv2c**
		- Allows the NMS to retrieve huge amount of information in a single request, so in practice, it is more efficient.
		- **c** refers to the `community strings` used as password in SNMPv1. It has removed from the SNMPv2 and then added back for SNMPv2c .
	- **SNMPv3**
		- It is much more secure version of SNMP that supports strong encryption and authentication. This version should be used whenever possible.
		- 
## SNMP Operations
- There are three main operations used in SNMP:
	  1. Managed devices can notify the NMS about the events (i.e failure).
	  2. The NMS can also ask the managed devices for information about their current status.
	  3. The NMS can tell the managed devices to change aspects of their configuration.
## SNMP Components

![[snmp_components.png]]

- **NMS**
	- **SNMP Manger**  is the software on the NMS that interacts with the managed devices.
		- It receives notifications, send requests and etc.
		- Uses **UDP 162** port.
	- **SNMP Application** provides an interface for the network admin to interact with.
		- Displays alerts, statistics, charts etc.
- Managed device
	- **SNMP Agent** is the software running on the managed devices that interacts with the SNMP Manager on the NMS.
		- Uses **UDP 161** port.
		- It sends notifications, receive messages from the NMS.
	- **MIB (Management Infomation Base** is the structure that contains the variables that are managed by the NMS.
		- Each variable identified with an Object ID (OID)
		- Example variables: Interface status, CPU usage, temperature etc.
- SNMP messages exchanged between NMS manager and SNMP agent make SNMP work.

## SNMP messages

| Message Class | Description | Messages |
| :--- | :--- | :--- |
| Read | Messages sent by the **NMS** to read information from the **managed devices**. (ie. What’s your current CPU usage %?) | *Get*<br>*GetNext*<br>*GetBulk* |
| Write | Messages sent by the **NMS** to change information on the **managed devices**. (ie. change an IP address) | *Set* |
| Notification | Messages sent by the **managed devices** to alert the **NMS** of a particular event. (ie. interface going down) | *Trap*<br>*Inform* |
| Response | Messages sent in response to a previous message/request. | *Response* |
- **Read Messages**:
	- **Get** - a request sent from the manager to the agent to retrieve the values of the variable (OID), or multiple variables. The agent will send a **Response** message with the current value of each variable.
	- **GetNext** - a request sent from the manager to the agent to discover the available variables in the MIB.
	- **GetBulk** - a more efficient version of **GetNext** message.It has introduced in SNMPv2.
- **Write Messages**:
	- **Set** - a request sent from the manager to the agent to change the value of one or more variables. The agent will send a **Response** message with the new values.
- **Notification Messages**:
	- **Trap** - a notification sent from the agent to the manager. The manager doesn't send a **Response** message to acknowledge that it received the Trap, so these messaged are 'unreliable'.
	- **Inform** - a notification message that is acknowledged with a **Response** message.Originally used for communication between managers, but later updates allow agents to send **Inform** messages to managers too.
- **Response message**:
	- **Response** - a message that is sent for acknowledgement.

## Configuring SNMP agent on a router
- **Optional**:
	- `snmp-server contact {email-address}` sets the contact information.
	- `snmp-server location {location}` sets the location.
- `snmp server community {community-string} {ro (read-only) / rw (read-write)}` configures the SNMP **community string** (password).
- `snmp-server host {ip-address-of-NMS} version {version-number (2c) {community-string}}` specifies the NMS, SNMP version and community string.
- `snmp-server enable traps snmp {trap-types (linkdown, linkup)}` sets the trap types to send to the NMS.
- `snmp-server enable traps config` If configuration changes are made trap will be sent.