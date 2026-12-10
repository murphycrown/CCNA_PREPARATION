- Manually configuring time on devices is not scalable .
- The manually configured clocks will drift, resulting in inaccurate time.
- **NTP** allows automatic syncing of time over a network.
- **NTP clients** request the time from **NTP servers**.
- A device can be an **NTP server** and an **NTP client** at the same time.
- **NTP** allows accuracy of time with ~ 1 milliseconds if the NTP server is in the same LAN, or  within ~50 milliseconds if connecting to the  **NTP server** over a WAN/The Internet.
- Some **NTP servers** are better than others. The **distance** of an **NTP server** from the original **reference clock** is called **stratum**.
- **NTP** uses UDP port 123 to communicate.
- A reference clock is usually a very accurate time device like an atomic clock or a GPS clock.
- Reference clocks are stratum 0 within the NTP hierarchy.
- **NTP servers** that are directly connected to the reference clock are stratum 1.They are also called **primary servers**, anything above considered as **secondary servers**.
- However, **Stratum 15** is the maximum. Anything above that is considered unreliable.
## NTP modes
Cisco devices can operate in three NTP modes:
- **Server mode**
	- A network device provides information about the accurate time.
- **Client mode**
	- A network device sync its clock to the **NTP server**. NTP clients can also act as an **NTP servers**.
- **Symmetric Active mode**
	- A network device becomes a peer with another network device which has the same stratum to keep its clock as accurate as possible and create a backup path if **NTP server** fails.

## Manually Configuring The Clock
- `show clock` displays the time.
- `show clock detail` shows the time source.
- `show logging` displays the logs.
- `clock set {hh:mm:ss} {day} {month}` sets the clock manually.
-  `clock calendar {hh:mm:ss} {day} {month}` sets the calendar manually.
- `clock update-calendar` matches the calendar(hardware) to the time of the clock(software).
- `clock read-calendar` matches the clock(software) to the time of the calendar(hardware).
- `clock timezone {timezone-name} {hour} [minutes]` creates the timezone and set how many times it is ahead of the UTC.
- `clock summer-time {timezone-name} {recurring | data}  {wwek-number-to-start} {weekday-to-start} {starting-month-name} {time(ex. 02:20)} {week-number-to-end} {weekday-to-end} {ending-month-name} {ending-time}` to configure Daylight Saving time aka Summer Time.
## NTP Configuration
- `ntp server {ip-address} [prefer]` configures the NTP server.
- `show ntp associations` displays all the NTP servers that are configured.
- `show ntp status` shows the current status of the **NTP** as the name implies.
- **NTP** doesn't updates the calendar (hardware clock). You should manually type `clock update-calendar` to match the software clock.
- `ntp source {interface-name}` sets the NTP to send all the NTP messages from the configured interface.
- `npt master [stratum-number]` configures the device as the NTP server even if there is no other **NTP servers** to sync to.
	- An **NTP client** can also act as an **NTP servers** if it is syncing its time with another **NTP server**.But, what if there is no **NTP server** for a network device to synchronize its clock.In this situation, we use **ntp master** command to configure this network device as the **NTP server**.
	- The default stratum of the `ntp master` command is 8.
- `ntp peer {ip-address}` enables the **Symmetric Active Mode**.

## Configuring NTP Authentication
- NTP authentication can be configured although it is optional.
- It allows **NTP clients** to ensure they only sync to the intended servers.
- `ntp authenticate` enables the **NTP Authentication**
- `ntp authentication-key {key-number} md5 {key}` configures the password for NTP.
- `ntp trusted-key {key-number}` sets the key number that should be trusted.
- `ntp server {ip-address} key {key-number}` specifies which key to use for the server.