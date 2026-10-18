Serial connections are an old technology that is not very common in this days.
- One side of the serial connection operates as **DCE (Data Communications Equipment)** and the other side functions as **DTE (Data Terminal Equipment)**.
- In Serial Connections, **DCE** needs to set the **clock rate** (speed) of the connection.
- They use **PPP (Point-to-Point Protocol)** or **HDLC (High-Level Data Link Control)** encapsulation instead of **Ethernet**.
## Configuring Serial Interfaces
1. Type `interface serial[number]/[number]` to enter the interface configuration mode.
2. Use `clock rate [bits-per-second]` to set the clock rate.
3. Use `encapsulation [ppp/hdlc]`command for changing the encapsulation type.
4. Use `show controllers [interface-name]` to confirm the interface is **DCE** or **DTE**.