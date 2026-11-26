## RSTP Port Costs

|  Speed   | STP Cost | RSTP Cost |
| :------: | :------: | :-------: |
| 10 Mbps  |   100    | 2,000,000 |
| 100 Mbps |    19    |  200,000  |
|  1 Gbps  |    4     |  20,000   |
| 10 Gbps  |    2     |   2,000   |
| 100 Gbps |    X     |    200    |
|  1 Tbps  |    X     |    20     |
## RSTP Port States

| STP Port State | Send/Receive BPDUs | Frame forwarding (regular traffic) | MAC address learning | Stable/Transitional |
| :---: | :---: | :---: | :---: | :---: |
| **Discarding** | NO/YES | NO | NO | Stable |
| **Learning** | YES/YES | NO | YES | Transitional |
| **Forwarding** | YES/YES | YES | YES | Stable |
- If a port is administratively down, it will be in a **discarding state**.
- If a port is enabled but blocking traffic to prevent Layer loops, it will be in a **discarding state**.
# RSTP Port Roles
- **Root Port**
	- **Root Port** - the port that is closest to the root bridge (lowest cost).
	- The Root Bridge is the only switch that doesn't have a root port.
- **Designated Port**
	- The port on a segment (collision domain) which sends the best BPDUs is that segment's designated port(only one per segment).
- **Non-Designates Port**
	- Split into two port roles: 
		- **Alternate port** is a discarding port that receives superior BPDUs from another switch.
			- Functions as a backup to the root port.
			- If a root port fails, switch can immediately move its best alternate port to a forwarding.
		- **Backup port** is a discarding port that receives superior BPDU from another interface on the same switch.
			- Functions as a backup for the designated port.
			- This only happens when two interfaces connected to the same collision domain (via hub).
			- The interface with the lowest port id will become the designated port.
	
- In Rapid STP all switches originate their own BPDUs.
- The Switch consider its neighbor lost if it misses 3 BPDUs(6 seconds) , then it will 'flush' all MAC addresses learned from that interface.
## RSTP Link Types

RSTP has three link types:
1. **Edge** - a port that is connected to an end host. Moves directly to forwarding without negotiations.
2. **Point to Point** - a direct connection between two switches.
3. **Shared** - a connection to a hub . Must operate in half-duplex.