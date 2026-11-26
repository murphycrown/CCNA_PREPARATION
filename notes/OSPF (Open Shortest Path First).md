OSPF (Open Shortest Path First) is an IGP link state protocol.It uses SPF(Shortest Path First) algorithm (also known as Dijkstra ) to calculate the best route.
- OSPF configured routers use LSAs (Link State Advertisements) to share the networks with their OSPF neighbors.
- OSPF uses LSDP (Link State Database ) to store LSAs.
- An **area** is a set of routers and links that share the same LSDP.
## OSPF area

- **Internal Routers** are the routers that all interfaces exist in a single OSPF area.
- **Backbone area** (also known as area 0) is an area that all other areas must connect to.
- **Backbone routers** are the routers that connects to the backbone area.
- Routers with interfaces in multiple areas are called **ABR (Area Border Routers)**.
- It is recommended that you connect an ABR to a maximum of 2 areas, because an ABR maintain a separate LSDP for each area that they are connect to.
- An **intra-area** route is a route to a destination inside the same OSPF area.
- An **interarea** route is a route to a destination in a different OSPF area.
- An ASBR (Autonomous System Boundary Router) is a router that connects the OSPF network to the external network that is outside the OSPF domain.
## OSPF configuration
1. Use `router ospf [process-id]` to enable OSPF on the router.

2. Use `network [ip-address] [wildcard-mask] area [area-number]` to tell the router which interfaces it should enable the OSPF on.You can specify area number to 0, if you only have a single area.

3. Use `ip ospf [process-id] area [number]` to activate OSPF directly on an interface.

4. Use `router-id [ip-address]` command to change the router id.
	- The selection of ip address for the router-id is same as RIP and EIGRP, but you must use `clear ip ospf process` command, in order to changes to take effect.Keep in mind that this way is not recommended in practice.
	
5. Use `show ip ospf database` to see the OSPF database.

6. Use `show ip ospf neighbor` to show the OSPF neighbors of the router.

7. Use `show ip ospf interface [interface-name]/brief` to see the current OSPF settings on the interface.

8. Use `auto-cost reference-bandwidth [bandwidth]` to change the default **reference bandwidth**.

9. Use `ip ospf cost [number]` to change the OSPF cost of an interface.

10. Use `ip ospf network [network-type]` command to change the OSPF network type.
11. Use `ip ospf hello-interval [number]` to change the default Hello timer on an interface.
12. Use `ip ospf dead-interval [number]` to change the default Dead timer on an interface.
13. Use `ip ospf authentication-key [your-key]` to configure OSPF authentication password
	- Note that it doesn't enables the OSPF authentication.You must manually enable it by using the command `ip ospf authentication`.
- All the other commands for EIGRP and RIP also works for OSPF, so take a look at [[RIP & EIGRP]].

## OSPF cost
- OSPF metric is called cost.
- It is automatically calculated depending on the bandwidth (speed) of the interface.
- The cost is calculated bu dividing **reference bandwidth** value by interface's bandwidth.
- The default OSPF reference bandwidth is equal to 100mbps.
- Keep in mind that all costs less than **1** will be converted to **1**, so it is possible that some interface might end up having the same cost.That's why you should always configure the reference bandwidth grater than the fastest link in your network (to allow for future upgrades).
- Loopback interfaces have a cost of 1.

## OSPF neighbors

The states that a router goes through when becoming an OSPF neighbor with other routers:
1. **Down State** 
	- A router doesn't know about other routers in this state.It just sends an **Hello** messages with **Neighbor Router ID : 0.0.0.0**.
2. **Init State**
	- When a router receives an Hello messages with **Neighbor Router ID : 0.0.0.0** it enters the **Init State**, but the source router still doesn't know about the recipient router.
3. **2-way State**
	- When a recipient router replies back to the message with **Hello message** by putting its own Router ID and the Neighbor ID.The source router will insert this into its OSPF neighbor table in the **2-way state**.
	- Simply a router enters this state if he received a **Hello message** containing its own RID (Router ID).
	- If the two routers is in the 2-way state, it means all conditions have been met for them to become OSPF neighbors.They are now ready to share LSAs to build a common LSDB.
4. **Exstart State**
	- In this state, routers are preparing to share information about their LSDBs, but before that they should decide which one should start the exchange.
	- The router with the higher RID will become the master or primary and initiate the exchange.The router withe lower RID will become the slave or secondary.
	- To decide this, they exchange **DBD (Database Description)** packets.
5. **Exchange State**
	- Routers know exchange DBDs which contains a list of LSAs in their LSDB.
	- These DBDs do not include detailed information about LSAs, just basic information.
	- Then, routers compare the information in the DBD they received with their LSDB to decide with LSAs they must receive from their neighbor.
6. **Loading State**
	- In the Loading state, routers sends LSR (Link State Requests) to request any LSAs they don't have from their neighbors.
	- LSAs are sent in LSU (Link State Update) messages.
	- Finally, the router that receives LSU message sends an LSAck (Link State Acknowledgement) message to confirm that it received the LSAs.
7. **Full state**
	- In full state, the routers have a full OSPF adjacency and identical LSDBs.
	- They keep sending **Hello messages**  (every 10 seconds) to maintain the neighbor adjacency.
	- The **Dead timer** (40 seconds by default) is used for maintaining the neighbor adjacency. Every time a Hello message is received, the Dead timer is reset.However, if the Dead timer counts down to 0, the neighbor is removed. 
	- Routers will continue to share LSAs as the network changes to make sure each router has a complete and accurate map of the network.

- OSPF message types:

|**Type**|**Name**|**Purpose**|
|---|---|---|
|1|**Hello**|Neighbor discovery and maintenance.|
|2|**Database Description (DBD)**|Summary of the LSDB of the router. Used to check if the LSDB of each router is the same.|
|3|**Link-State Request (LSR)**|Requests specific LSAs from the neighbor.|
|4|**Link-State Update (LSU)**|Sends specific LSAs to the neighbor.|
|5|**Link-State Acknowledgement (LSAck)**|Used to acknowledge that the router received a message.|

### OSPF Neighboring Requirements
1. Area number must match
2. Interfaces must be in the same subnet
3. OSPF processes must not be shutdown.
4. OSPF Router IDs must be unique.
5. Hello and Dead timers must match.
6. Authentication settings must match.
7. IP MTU settings must match.
8. OSPF network type must match.
- Keep in mind that the routers can become OSPF neighbors even if the **7** and **8th** criteria didn't satisfy, but they won't operate correctly.

## OSPF network types
- It refers to the type of connection between OSPF neighbors.
- There are three main OSPF network types:
	1. **Broadcast**
		- Enabled by default on Ethernet and FDDI (Fiber Distributed Data Interfaces) interfaces by default.
	2. **Point to Point**
		- Enabled by default on PPP (Point-To-Point Protocol) and HDLC (High-Level Data Link Control) interfaces.
	3. **Non-Broadcast**
		- Enabled by default on Frame Relay and X.25 interfaces.

### Broadcast Network Type

- Routers dynamically discover neighbors by sending or receiving Hello messages using the multicast address 224.0.0.5.
- A **DR (Designated Router)** and **BDR (Backup Designated Router)** must be elected on each subnet.
- If there are no OSPF neighbors only DR should be elected.
- Routers that aren't **DR** or **BDR** will become **DROther**.
- **DR** and **BDR** election order of priority:
	1. Highest OSPF interface priority.
	2. Highest Router ID.
- First place, becomes **DR** and second place becomes **BDR**.
- The default OSPF Interface priority is 1.
- If you set the OSPF Interface Priority to **0**, the router can't be **DR** or **BDR** for the subnet.
- If you try to make a router **DR** or **BDR** after the election, it won't work because **DR** and **BDR** election is non-preemptive meaning it can't be changed unless something happens to the **DR** or **BDR**.
- In the Broadcast network type, routers will only form a full neighbor adjacency with **DR** and **BDR** of the segment.Therefore,routers only exchange LSAs with **DR** and **BDR** of the segment.**DROthers** will not exchange LSAs with each other.
### Point-to-Point Network Type

- Enabled on **Serial interfaces** using the **PPP** or **HDLC** encapsulation by default.Go to [[Serial Interfaces]] to learn more about Serial Interfaces.
- **DR** and **BDR** are not elected in this network type because as the network type name implies , this is a point to point connection meaning they are only two devices .
- Two routers will form a full adjacency with each other.

### Non-Broadcast Network Type
- default timers for Hello and Dead messages are 30 and 120 seconds.

## OSPF LSA types
- There are 11 types of LSAs, but only 3 of them are required for the CCNA:
	1. Type 1(Router LSA)
		- Every OSPF router generates this type of LSA.
		- It identifies the router using its Router ID.
		- It also lists the networks that are attached to the router's OSPF activated interfaces.
	2. Type 2(Network LSA)
		- Generated by the **DR** of each multi-access network (Broadcast network type).
		- Lists the routers which are attached to the multi-access network.
	3. Type 5(AS External LSA)
		- Generated by ASBRs to describe the routes to a destination outside the AS (OSPF domain).
