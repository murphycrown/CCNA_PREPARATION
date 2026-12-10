- DNS **A** record used to map names to IPv4 addresses.
- DNS **AAAA (quadruple)** used to map names to IPv6 addresses.
- Standard DNS queries/reponses typically use **UDP**.
- **TCP** is used for messages greater than 512 bytes. In either case, port 53 is used.
- **CNAME (Canonicial Name)** simply maps a name to another name.
- A Cisco router can be configured as a DNS sever, although it is rare.
- If an internal DNS server is used. It is probably a Windows or Linux server.
- A Cisco router can also be configures as a DNS client.

## Configuring Cisco Router as a DNS server
- `ip dns server` to configure router to act as DNS server.
- `ip host {hostname} {ip-address}` to configure a list of records.
- `ip name-server {ip-address}` to configure an external DNS server for a router as a backup if the request record is not in its host table.
- `ip domain lookup` to enables router to perform DNS queries (enabled by default).
- `show hosts` to show the DNS  records.
## Configuring Cisco Router as DNS Client
- `ip name-server {ip-address}` to configure an external DNS server for a router.
- `ip domain lookup` to enables router to perform DNS queries (enabled by default).
- `ip domain name {domain-name}` to configure a default name for the router.