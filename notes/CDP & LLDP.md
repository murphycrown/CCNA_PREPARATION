- **CDP & LLDP** are Layer 2 discovery protocols that share information with and discover information about neighboring (connected) devices.
- Although they are Layer 2 protocols, they can share Layer 3 information such as IP addresses too.
- Because they share information about the devices in the network, they can be considered as a security risk and are often not used.
## CDP (Cisco Discovery Protocol)

- CDP is s Cisco Proprietary protocol.
- It is enabled in Cisco devices by default.
- CDP messaged are periodically sent to multicast **MAC Address** 0100:0ccc:cccc
- When a device receives an CPD message , it processes an discards. It doesn't forward it to  other devices.
- By default, CDP messages are sent once every **60 seconds.**
- Once the device the CDP message, it adds the neighbor to its CDP neighbor table.
- BY default, the CDP holdtime is **180 seconds**. If a message is not received from a neighbor for 180 seconds, the device removes the neighbor from its  CDP neighbor table.
- There are two versions of CDP: CDPv1 and CDPv2
- But, CDPv2 is used by default.
### CDP Configuration
- `show cdp` shows us the Global CDP information, such as version, timer and etc.
- `show cdp traffic` shows the CDP messages that are sent and received.
- `show cdp interface [interface-name]` gives information about each interface.
- `show cdp neighbors [detail]` shows the CDP neighbor table.
- `show cdp entry [entry-name]` displays the same information as the command above, but for specified neighbor.
- `[no] cdp run` disables the CDP
- `[no] cdp enable`  disables the CDP for an interface.
- `cdp timer [timer-in-seconds]` changes the CDP timer.
- `cdp holdtime [holdtimer-in-seconds]` changes the CDP holdtimer.
- `[no] cdp advertise-v2` enables/disables the CDPv2.

## LLDP (Link Layer Discovery Protocol)
 - LLDP is an industry standard ( IEEE802.1AB )
 - It is disabled on Cisco devices by default, it should be manually enabled.
 - A device can run CDP and LLDP at the same time.
 - LLDP messages are periodically sent to the multicast **MAC address** 0180:c200:000e
 - When a device receives an LLDP message , it processes an discards. It doesn't forward it to  other devices.
 - By default, LLDP messages are sent in every **30 seconds.**
 - By default, LLDP holdtime is **120 seconds.**
 - LLDP has an additional timer called **reinitialization delay**. If LLDP is enabled either from global or interface config mode, this timer will delay the actual initialization of LDDP. It is **2 seconds** by default.
 
### LLDP Configuration
- `lldp run` to globally enable LLDP
- `lldp transmit` to enable sending  LLDP on specific interface.
-  `lldp receive` to enable receiving LLDP on specific interface.
- First you need to enable LLDP globally before configuring any specific interface.
- `lldp timer {timer-in-seconds}` change the LLDP timer
- `lldp holdtime {holdimte-in-seconds}` changes the LLDP holdtime.
- `lldp reinit {reinit-in-seconds}` change the default LLDP reinitialization timer.
- `show lldp` shows us the Global LLDP information, such as version, timer and etc.
- `show lldp traffic` shows the LLDP messages that are sent and received.
- `show lldp interface [interface-name]` gives information about each interface.
- `show lldp neighbors [detail]` shows the LLDP neighbor table.
- `show lldp entry [entry-name]` displays the same information as the command above, but for specified neighbor.
